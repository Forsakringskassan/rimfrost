---
name: ignore-versions
description: >
  Lists all <ignoreVersions> entries across rimfrost repos in the Forsakringskassan
  GitHub org. Fetches data via GitHub API (gh api) — no local clones required.
  Primary source: .mvn/versions-rules.xml. Secondary source: inline ignoreVersions
  in pom.xml (only for repos without a versions-rules.xml).
  Reports per-repo tables with groupId, artifactId, ignored version and XML comment,
  followed by a summary count.
---

List all ignored Maven versions across all rimfrost repos in the Forsakringskassan GitHub org.

**All data must be fetched via GitHub API (`gh api`). Do not read local files under `/Users/ulf/fk/github/`.**

## Steps

### 1. Discover rimfrost repos

```bash
gh api 'orgs/Forsakringskassan/repos?per_page=100&type=all' --paginate \
  --jq '.[].name' | grep '^rimfrost-' | sort
```

Collect the full list of repo names.

### 2. For each repo — check for `.mvn/versions-rules.xml`

```bash
gh api "repos/Forsakringskassan/<repo>/contents/.mvn/versions-rules.xml" \
  --jq '.content' 2>/dev/null | base64 -d
```

If the API returns a 404 (file missing), skip to step 3 for that repo.

Parse the XML with Python to extract all `<rule>` blocks. For each rule, collect:
- `groupId` — from `<groupId>` element
- `artifactId` — from `<artifactId>` element
- `ignoreVersions` — list of `<ignoreVersion>` values (there may be more than one)
- `comment` — the XML comment (`<!-- ... -->`) immediately preceding the `<rule>` element, if present

Since Python's `xml.etree.ElementTree` does not preserve comments, extract them with a regex pass on the raw XML **before** parsing. Note that `groupId` and `artifactId` are **XML attributes** on the `<rule>` element, not child elements:

```python
import re, sys, xml.etree.ElementTree as ET

xml_text = sys.stdin.read()

# Map each <rule> to the comment that immediately precedes it (group 1 = comment text)
rule_comments = [m.group(1).strip() for m in re.finditer(r'<!--(.*?)-->\s*<rule\b', xml_text, re.DOTALL)]

tree = ET.fromstring(xml_text)
rules = tree.findall('.//rule')
for i, rule in enumerate(rules):
    gid = rule.get('groupId', rule.findtext('groupId') or '').strip()
    aid = rule.get('artifactId', rule.findtext('artifactId') or '').strip()
    versions = [v.text.strip() for v in rule.findall('.//ignoreVersion') if v.text]
    comment = rule_comments[i] if i < len(rule_comments) else ''
    for v in versions:
        print(f"{gid}\t{aid}\t{v}\t{comment}")
```

Run as: `echo "<xml content>" | python3 -c "<script above>"`

### 3. For repos without `.mvn/versions-rules.xml` — check `pom.xml`

```bash
gh api "repos/Forsakringskassan/<repo>/contents/pom.xml" \
  --jq '.content' 2>/dev/null | base64 -d
```

Search the content for `<ignoreVersions>` blocks inside a `maven-versions-plugin` configuration. If found, extract groupId/artifactId/ignoreVersion the same way as above. Skip repos where `pom.xml` also has no `ignoreVersions`.

### 4. Build the report

Output a single flat table with one row per ignored version. The `#` column is a sequential line number starting at 1. The `Källa` column is `.mvn/versions-rules.xml` or `pom.xml`.

```
| # | Repo | groupId | artifactId | Ignorerad version | Kommentar | Källa |
|---|---|---|---|---|---|---|
| 1 | rimfrost-framework-regel-manuell | se.fk.rimfrost.framework.regel | rimfrost-framework-regel | 1.7.2 | Breaking change i SpecVersion, se FKPOC-1676 | .mvn/versions-rules.xml |
```

Repos with no ignored versions are silently skipped.

### 5. Summary

After all repo sections, output:

```
---
**Sammanfattning:** X repos med ignorerade versioner, totalt Y ignorerade versioner.
```
