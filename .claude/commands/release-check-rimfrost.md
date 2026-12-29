---
name: release-check-rimfrost
description: >
  Checks all non-archived Rimfrost repos for pending release work: compares
  the latest semver git tag against the latest published Maven version and
  counts commits after the latest tag. Writes a report to
  ./release-check-report.md.
---

Check all non-archived Rimfrost repos for unreleased tags or commits after the latest tag.

Run the following Python script exactly as written. It uses `gh api` and `curl` for all
GitHub and registry calls — no local clones required.

```python
import subprocess, base64, xml.etree.ElementTree as ET, os, json
from datetime import datetime

ORG = "Forsakringskassan"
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

def latest_semver_tag(tags_json):
    try:
        tags = [t["name"] for t in json.loads(tags_json)]
    except Exception:
        return None
    valid = [(parse_semver(t), t) for t in tags if parse_semver(t)]
    return sorted(valid)[-1][1] if valid else None

def latest_published_version(gid, aid):
    actor = os.environ.get("GITHUB_ACTOR", "")
    token = os.environ.get("GITHUB_TOKEN", "")
    if not actor or not token:
        return None
    gid_path = gid.replace(".", "/")
    url = f"https://maven.pkg.github.com/Forsakringskassan/repository/{gid_path}/{aid}/maven-metadata.xml"
    r = subprocess.run(["curl", "-s", "-u", f"{actor}:{token}", url],
                       capture_output=True, text=True)
    if not r.stdout or "<metadata>" not in r.stdout:
        return None
    try:
        tree = ET.fromstring(r.stdout)
        versions = [v.text for v in tree.findall(".//version") if v.text]
        valid = [(parse_semver(v), v) for v in versions if parse_semver(v)]
        return sorted(valid)[-1][1] if valid else None
    except Exception:
        return None

def commits_after_tag(repo, tag, default_branch):
    raw = gh_nopaginate(f"repos/{ORG}/{repo}/compare/{tag}...{default_branch}")
    if not raw:
        return None
    try:
        data = json.loads(raw)
        if "message" in data:
            return None
        commits = data.get("commits", [])
        return sum(
            1 for c in commits
            if (c.get("author") or {}).get("login") != "renovate[bot]"
            and (c.get("commit", {}).get("committer") or {}).get("name") != "Github Actions"
        )
    except Exception:
        return None

# ── Step 1: fetch all non-archived rimfrost repos ────────────────────────────
print("Fetching repos...", flush=True)
all_repos_raw = gh(f"orgs/{ORG}/repos?per_page=100&type=all")
all_repos = []
for line in all_repos_raw.splitlines():
    try:
        chunk = json.loads(line)
        if isinstance(chunk, list):
            all_repos.extend(chunk)
    except Exception:
        pass

repos = [
    r for r in all_repos
    if not r.get("archived") and r["name"].startswith("rimfrost-")
]
print(f"  {len(repos)} non-archived rimfrost repos found", flush=True)

# ── Step 2: check each repo ──────────────────────────────────────────────────
print("Checking repos...", flush=True)
results = []

for i, repo_info in enumerate(sorted(repos, key=lambda r: r["name"]), 1):
    repo = repo_info["name"]
    default_branch = repo_info.get("default_branch", "main")
    print(f"  [{i}/{len(repos)}] {repo}", end="\r", flush=True)

    # latest semver tag — skip if none
    tags_raw = gh_nopaginate(f"repos/{ORG}/{repo}/tags?per_page=100")
    if not tags_raw:
        continue
    latest_tag = latest_semver_tag(tags_raw)
    if not latest_tag:
        continue

    # commits after tag on default branch
    ahead = commits_after_tag(repo, latest_tag, default_branch)

    # latest published — read pom.xml for project coordinates
    published = None
    pom_raw = gh_nopaginate(f"repos/{ORG}/{repo}/contents/pom.xml")
    pom_xml = decode_content(pom_raw)
    if pom_xml:
        try:
            tree = ET.fromstring(pom_xml)
            gid = (tree.findtext("m:groupId", "", MAVEN_NS) or "").strip()
            if not gid:
                parent = tree.find("m:parent", MAVEN_NS)
                gid = (parent.findtext("m:groupId", "", MAVEN_NS) if parent else "").strip()
            aid = (tree.findtext("m:artifactId", "", MAVEN_NS) or "").strip()
            if gid and aid:
                published = latest_published_version(gid, aid)
        except Exception:
            pass

    # AC3 filter
    has_version_gap = published is not None and published != latest_tag
    has_commits     = ahead is not None and ahead > 0
    no_maven        = published is None

    if no_maven and not has_commits:
        continue
    if not no_maven and not has_version_gap and not has_commits:
        continue

    results.append({
        "repo":               repo,
        "latest_published":   published or "—",
        "latest_tag":         latest_tag,
        "commits_after_tag":  ahead if ahead is not None else "?",
    })

print(f"\n  {len(results)} repos with pending work found", flush=True)

# ── Step 3: write report ─────────────────────────────────────────────────────
now = datetime.now().strftime("%Y-%m-%d %H:%M")
lines = []
lines.append("# Rimfrost Release Check Report")
lines.append("")
lines.append(f"Generated: {now}")
lines.append("")

if results:
    lines.append("## Repos with pending work")
    lines.append("")
    lines.append("| Repo | Latest published | Latest tag | Commits after tag |")
    lines.append("|------|------------------|------------|-------------------|")
    for r in results:
        lines.append(
            f"| {r['repo']} | {r['latest_published']} | {r['latest_tag']}"
            f" | {r['commits_after_tag']} |"
        )
    lines.append("")
else:
    lines.append("## ✅ All repos up to date")
    lines.append("")

lines.append("---")
lines.append("")
lines.append(f"**{len(results)} repo(s) with pending work.**")

report = "\n".join(lines)
print("\n" + report)

with open("release-check-report.md", "w") as f:
    f.write(report + "\n")

print(f"\nReport written to ./release-check-report.md")
```

Save the script above to a temporary file and run it:

```bash
python3 /tmp/release-check-rimfrost.py
```

After the script completes, the report is available at `./release-check-report.md`.
