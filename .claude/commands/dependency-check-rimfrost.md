---
name: dependency-check-rimfrost
description: >
  Checks all active Rimfrost repos in the Forsakringskassan GitHub org for
  outdated internal (se.fk.rimfrost) dependencies. Compares declared versions
  against latest GitHub tags, respects ignoreVersions, and writes a report to
  ./dependency-check-report.md.
---

Check all active Rimfrost repos for outdated internal dependencies.

Run the following Python script exactly as written. It uses `gh api` for all
GitHub calls — no local clones required.

```python
import subprocess, base64, xml.etree.ElementTree as ET, sys, os
from datetime import datetime

ORG = "Forsakringskassan"
INTERNAL_NS = "se.fk.rimfrost"
MAVEN_NS = {"m": "http://maven.apache.org/POM/4.0.0"}

def gh(path):
    r = subprocess.run(["gh", "api", path, "--paginate"],
                       capture_output=True, text=True)
    return r.stdout if r.returncode == 0 else ""

def gh_nopaginate(path):
    r = subprocess.run(["gh", "api", path],
                       capture_output=True, text=True)
    return r.stdout if r.returncode == 0 else ""

def decode_content(raw_json):
    import json
    try:
        obj = json.loads(raw_json)
        return base64.b64decode(obj["content"].replace("\n", "")).decode("utf-8")
    except Exception:
        return ""

def parse_semver(tag):
    try:
        parts = tag.split(".")
        if len(parts) == 3:
            return tuple(int(p) for p in parts)
    except Exception:
        pass
    return None

def latest_tag(tags_json):
    import json
    try:
        tags = [t["name"] for t in json.loads(tags_json)]
    except Exception:
        return None
    valid = [(parse_semver(t), t) for t in tags if parse_semver(t)]
    return sorted(valid)[-1][1] if valid else None

def semver_lt(a, b):
    return parse_semver(a) < parse_semver(b)

BUILD_ONLY_FILENAMES = {
    "CHANGELOG.md", "build.gradle", "gradle.properties", "settings.gradle",
    "pom.xml", "package.json", "README.md", ".gitkeep", ".gitignore", "renovate.json",
}

def is_spec_file(filename):
    if "/.github/" in filename or filename.startswith(".github/"):
        return False
    ext = os.path.splitext(filename)[1].lower()
    if ext in {".yaml", ".yml", ".json"}:
        return True
    if ext == ".java" and any(h in filename for h in ("jaxrs-spec", "openapi", "asyncapi")):
        return True
    return False

def classify_bump(source_repo, v_from, v_to):
    import json as _json
    raw = gh_nopaginate(f"repos/{ORG}/{source_repo}/compare/{v_from}...{v_to}")
    if not raw:
        return "⚠ compare failed"
    try:
        data = _json.loads(raw)
    except Exception:
        return "⚠ parse error"
    if "message" in data:
        return f"⚠ {data['message']}"
    files = data.get("files", [])
    if not files:
        return "✅ straightforward"
    spec = [f for f in files
            if is_spec_file(f["filename"])
            and os.path.basename(f["filename"]) not in BUILD_ONLY_FILENAMES]
    other = [f for f in files
             if not is_spec_file(f["filename"])
             and os.path.basename(f["filename"]) not in BUILD_ONLY_FILENAMES]
    if not spec and not other:
        return "✅ straightforward (build/CI only)"
    if not spec:
        names = ", ".join(f["filename"].split("/")[-1] for f in other[:2])
        return f"✅ straightforward (non-spec: {names})"
    actual = [f for f in spec if f.get("status") != "renamed"]
    deletions = sum(f["deletions"] for f in actual)
    additions = sum(f["additions"] for f in actual)
    names = ", ".join(f["filename"].split("/")[-1] for f in actual[:2])
    if deletions == 0:
        return "✅ straightforward (spec additions only)"
    if additions > deletions * 3:
        return f"✅ likely straightforward (+{additions}/-{deletions})"
    return f"⚠ requires review (+{additions}/-{deletions} in {names})"

# ── Step 1: build jaxrs-spec → openapi repo lookup ──────────────────────────
print("Building jaxrs-spec lookup table...", flush=True)
import json
all_repos_raw = gh(f"orgs/{ORG}/repos?per_page=100&type=all")
# --paginate returns concatenated JSON arrays; parse each line that is a list
all_repos = []
for line in all_repos_raw.splitlines():
    try:
        chunk = json.loads(line)
        if isinstance(chunk, list):
            all_repos.extend(chunk)
    except Exception:
        pass

openapi_repos = [
    r["name"] for r in all_repos
    if not r.get("archived") and r["name"].startswith("rimfrost-") and r["name"].endswith("-openapi")
]
service_repos = [
    r["name"] for r in all_repos
    if not r.get("archived")
    and r["name"].startswith("rimfrost-")
    and not r["name"].endswith("-openapi")
    and not r["name"].endswith("-asyncapi")
]

jaxrs_lookup = {}  # artifactId -> openapi repo name
for repo in openapi_repos:
    contents_raw = gh_nopaginate(f"repos/{ORG}/{repo}/contents/")
    try:
        entries = json.loads(contents_raw)
        for e in entries:
            if e["type"] == "dir" and e["name"].endswith("-jaxrs-spec"):
                jaxrs_lookup[e["name"]] = repo
    except Exception:
        pass

# Manual overrides for artifacts whose Maven artifactId differs from the
# jaxrs-spec directory name, or whose source repo has been renamed.
ARTIFACT_REPO_OVERRIDES = {
    # Maven artifactId "rimfrost-individ-api-jaxrs-spec" lives in the
    # "rimfrost-service-individ-openapi-jaxrs-spec" dir of this repo:
    "rimfrost-individ-api-jaxrs-spec": "rimfrost-service-individ-openapi",
    # Repo renamed from rimfrost-service-kundbehovsflode-openapi:
    "rimfrost-service-kundbehovsflode-openapi-jaxrs-spec": "rimfrost-service-handlaggning-openapi",
}
jaxrs_lookup.update(ARTIFACT_REPO_OVERRIDES)

print(f"  {len(jaxrs_lookup)} jaxrs-spec artifacts mapped across {len(openapi_repos)} openapi repos", flush=True)
print(f"  {len(service_repos)} service repos to scan", flush=True)

# ── Step 2: collect deps and ignoreVersions per repo ────────────────────────
print("Scanning repos...", flush=True)

# repo_deps: { repo -> [(gid, aid, declared_version)] }
# repo_ignored: { repo -> {(gid, aid, version)} }
repo_deps = {}
repo_ignored = {}

for i, repo in enumerate(sorted(service_repos), 1):
    print(f"  [{i}/{len(service_repos)}] {repo}", end="\r", flush=True)

    # fetch pom.xml
    pom_raw = gh_nopaginate(f"repos/{ORG}/{repo}/contents/pom.xml")
    pom_xml = decode_content(pom_raw)
    if not pom_xml:
        continue
    try:
        tree = ET.fromstring(pom_xml)
    except Exception:
        continue

    deps = []
    seen = set()
    for dep in tree.findall(".//m:dependency", MAVEN_NS):
        gid = (dep.findtext("m:groupId", "", MAVEN_NS) or "").strip()
        aid = (dep.findtext("m:artifactId", "", MAVEN_NS) or "").strip()
        ver = (dep.findtext("m:version", "", MAVEN_NS) or "").strip()
        if gid.startswith(INTERNAL_NS) and ver and (gid, aid) not in seen:
            seen.add((gid, aid))
            deps.append((gid, aid, ver))
    if not deps:
        continue
    repo_deps[repo] = deps

    # fetch ignoreVersions
    rules_raw = gh_nopaginate(f"repos/{ORG}/{repo}/contents/.mvn/versions-rules.xml")
    rules_xml = decode_content(rules_raw)
    ignored = set()
    if rules_xml:
        try:
            rtree = ET.fromstring(rules_xml)
            for rule in rtree.findall(".//rule"):
                rgid = rule.get("groupId", "").strip()
                raid = rule.get("artifactId", "").strip()
                for v in rule.findall(".//ignoreVersion"):
                    if v.text:
                        ignored.add((rgid, raid, v.text.strip()))
        except Exception:
            pass
    repo_ignored[repo] = ignored

print(f"\n  {len(repo_deps)} repos with internal deps found", flush=True)

# ── Step 3: resolve latest tag per unique artifact repo ─────────────────────
print("Resolving latest tags...", flush=True)

# collect unique artifact repos needed
artifact_repos = set()
for deps in repo_deps.values():
    for gid, aid, ver in deps:
        source_repo = jaxrs_lookup.get(aid, aid)
        artifact_repos.add((aid, source_repo))

tag_cache = {}   # source_repo -> latest_version | None | "NOT_FOUND"
for aid, source_repo in artifact_repos:
    if source_repo in tag_cache:
        continue
    tags_raw = gh_nopaginate(f"repos/{ORG}/{source_repo}/tags?per_page=100")
    if not tags_raw or "Not Found" in tags_raw:
        tag_cache[source_repo] = "NOT_FOUND"
    else:
        result = latest_tag(tags_raw)
        tag_cache[source_repo] = result if result else "NO_SEMVER_TAGS"

print(f"  {len(tag_cache)} unique artifact repos resolved", flush=True)

# ── Step 3b: resolve latest published version per unique artifact ────────────
print("Checking GitHub Package Registry...", flush=True)

import os

def latest_published_version(gid, aid):
    actor = os.environ.get("GITHUB_ACTOR", "")
    token = os.environ.get("GITHUB_TOKEN", "")
    if not actor or not token:
        return None
    gid_path = gid.replace(".", "/")
    url = f"https://maven.pkg.github.com/Forsakringskassan/repository/{gid_path}/{aid}/maven-metadata.xml"
    r = subprocess.run(
        ["curl", "-s", "-u", f"{actor}:{token}", url],
        capture_output=True, text=True
    )
    if not r.stdout or "<metadata>" not in r.stdout:
        return None
    try:
        tree = ET.fromstring(r.stdout)
        versions = [v.text for v in tree.findall(".//version") if v.text]
        valid = [(parse_semver(v), v) for v in versions if parse_semver(v)]
        return sorted(valid)[-1][1] if valid else None
    except Exception:
        return None

# collect unique (gid, aid) pairs
unique_artifacts = set()
for deps in repo_deps.values():
    for gid, aid, ver in deps:
        unique_artifacts.add((gid, aid))

published_cache = {}  # (gid, aid) -> latest_published_version | None
for gid, aid in unique_artifacts:
    published_cache[(gid, aid)] = latest_published_version(gid, aid)

print(f"  {sum(1 for v in published_cache.values() if v)} artifacts with published versions found", flush=True)

# ── Step 4: compare and collect results ─────────────────────────────────────
outdated = []    # (repo, gid, aid, declared, latest_tag, latest_published, classification)
warnings = []    # (repo, aid, message)
skipped  = []    # (repo, aid, latest, reason)

classify_cache = {}  # (source_repo, declared, latest_tag) -> classification

for repo in sorted(repo_deps):
    ignored = repo_ignored.get(repo, set())
    for gid, aid, declared in repo_deps[repo]:
        source_repo = jaxrs_lookup.get(aid, aid)
        tag_result = tag_cache.get(source_repo)

        if tag_result == "NOT_FOUND":
            warnings.append((repo, aid, "repo not found in org"))
            continue
        if tag_result == "NO_SEMVER_TAGS":
            warnings.append((repo, aid, "no semver tags found"))
            continue
        latest_tag_ver = tag_result
        latest_pub = published_cache.get((gid, aid))

        # skip if latest tag is in ignoreVersions for this dep
        if (gid, aid, latest_tag_ver) in ignored:
            skipped.append((repo, aid, latest_tag_ver, "ignoreVersions"))
            continue

        if parse_semver(declared) and parse_semver(latest_tag_ver) and semver_lt(declared, latest_tag_ver):
            ckey = (source_repo, declared, latest_tag_ver)
            if ckey not in classify_cache:
                classify_cache[ckey] = classify_bump(source_repo, declared, latest_tag_ver)
            outdated.append((repo, gid, aid, declared, latest_tag_ver, latest_pub, classify_cache[ckey]))

# ── Step 5: format and output ────────────────────────────────────────────────
now = datetime.now().strftime("%Y-%m-%d %H:%M")
lines = []
lines.append("# Rimfrost Dependency Check Report")
lines.append("")
lines.append(f"Generated: {now}")
lines.append("")

if outdated:
    lines.append("## Outdated dependencies")
    lines.append("")
    lines.append("| # | Repo | Dependency | Declared | Latest published | Latest tag | Classification |")
    lines.append("|---|------|------------|----------|------------------|------------|----------------|")
    for i, (repo, gid, dep, declared, latest_tag_ver, latest_pub, verdict) in enumerate(outdated, 1):
        pub_col = latest_pub if latest_pub else "—"
        lines.append(f"| {i} | {repo} | {dep} | {declared} | {pub_col} | {latest_tag_ver} | {verdict} |")
    lines.append("")
else:
    lines.append("## ✅ All dependencies up to date")
    lines.append("")

if warnings:
    lines.append("## Warnings")
    lines.append("")
    for repo, dep, msg in warnings:
        lines.append(f"- **{repo}** / {dep}: {msg}")
    lines.append("")

if skipped:
    lines.append("## Skipped (ignoreVersions)")
    lines.append("")
    for repo, dep, ver, reason in skipped:
        lines.append(f"- **{repo}** / {dep} @ {ver}")
    lines.append("")

lines.append("---")
lines.append("")
lines.append(f"**{len(outdated)} repo(s) with outdated dependencies**, "
             f"{len(warnings)} warning(s), {len(skipped)} skipped.")

report = "\n".join(lines)

print("\n" + report)

with open("dependency-check-report.md", "w") as f:
    f.write(report + "\n")

print(f"\nReport written to ./dependency-check-report.md")

# ── Step 6: dependency graph and fix waves ───────────────────────────────────
from collections import defaultdict, deque

def dep_source_repo(dep_artifact):
    return jaxrs_lookup.get(dep_artifact, dep_artifact)

consumer_set = set(repo for repo, _, _, _, _, _, _ in outdated)

edges = defaultdict(set)
reverse_edges = defaultdict(set)

for repo, gid, dep, declared, latest_tag_ver, latest_pub, _ in outdated:
    source = dep_source_repo(dep)
    if source in consumer_set and source != repo:
        edges[source].add(repo)
        reverse_edges[repo].add(source)

in_degree = {n: len(reverse_edges[n]) for n in consumer_set}
queue = deque(sorted(n for n in consumer_set if in_degree[n] == 0))
visited = set()
waves = []

while queue:
    wave = []
    while queue:
        node = queue.popleft()
        if node not in visited:
            visited.add(node)
            wave.append(node)
    if wave:
        waves.append(sorted(wave))
        for node in wave:
            for downstream in sorted(edges.get(node, set())):
                in_degree[downstream] -= 1
                if in_degree[downstream] == 0 and downstream not in visited:
                    queue.append(downstream)

source_only = set()
for repo, gid, dep, declared, latest_tag_ver, latest_pub, _ in outdated:
    s = dep_source_repo(dep)
    if s not in consumer_set:
        source_only.add(s)

def node_id(name):
    return name.replace("-", "_")

mermaid = ["```mermaid", "flowchart TD", ""]
seen_edges = set()
for repo, gid, dep, declared, latest_tag_ver, latest_pub, _ in outdated:
    source = dep_source_repo(dep)
    src = node_id(source)
    dst = node_id(repo)
    edge_key = (src, dst)
    if edge_key in seen_edges:
        continue
    seen_edges.add(edge_key)
    if source in source_only:
        mermaid.append(f'    {src}(("{source}")) --> {dst}["{repo}"]')
    elif source in consumer_set and source != repo:
        mermaid.append(f'    {src}["{source}"] --> {dst}["{repo}"]')
mermaid.append("```")

row_index = {(r, dep): i for i, (r, gid, dep, *_) in enumerate(outdated, 1)}

wave_lines = []
for i, wave in enumerate(waves, 1):
    wave_lines.append(f"### Wave {i}")
    wave_lines.append("")
    wave_lines.append("| # | Repo | Dependency | Declared | Latest tag | Latest published | Classification |")
    wave_lines.append("|---|------|------------|----------|------------|------------------|----------------|")
    for repo in wave:
        for r, gid, dep, declared, latest_tag_ver, latest_pub, verdict in outdated:
            if r != repo:
                continue
            row_num = row_index[(r, dep)]
            pub_cell = latest_pub if latest_pub else "—"
            wave_lines.append(f"| {row_num} | {repo} | {dep} | {declared} | {latest_tag_ver} | {pub_cell} | {verdict} |")
    wave_lines.append("")

graph_section = "\n".join([
    "",
    "## Dependency graph",
    "",
    *mermaid,
    "",
    "## Fix order (waves)",
    "",
    "> Repos in each wave can be updated in parallel. Complete a wave before starting the next.",
    "",
    *wave_lines,
])

with open("dependency-check-report.md", "a") as f:
    f.write(graph_section + "\n")

print(graph_section)
```

Save the script above to a temporary file and run it:

```bash
python3 /tmp/dependency-check-rimfrost.py
```

After the script completes, the report is available at `./dependency-check-report.md`.
