# Suggest a pull request title and description

Inspects the current branch's commits and diff, suggests a PR title and description, and creates the PR on approval.

If $ARGUMENTS contains `--test`, run in test mode: show what commands would be executed and what actions would be taken, but do not execute anything or ask for approval.

If $ARGUMENTS contains `--source dependency-upgrade-pr`, prefix the Slack message with `[dependency-upgrade-pr] `. Otherwise use no prefix.

1. Run `git branch --show-current` to get the branch name.
2. Run `git log main..HEAD --oneline 2>/dev/null || git log master..HEAD --oneline` to list commits on this branch.
3. Run `git diff main...HEAD 2>/dev/null || git diff master...HEAD` to see all changes.
4. **Check for local-only dependencies** before suggesting or creating the PR:
   - Look for a local releases file at `/Users/ulf/fk/github/local-releases.md` (produced by `/release-local`).
   - If found, compare all dependency versions in the project's build file (e.g. `pom.xml`, `build.gradle`) against entries marked `⏳ local only` in that file.
   - If any local-only matches are found, record them — they affect both the suggested title and the `gh pr create` command below.
5. Based on the branch name, commits, and diff, suggest:
   - A concise PR **title** (under 70 characters, imperative mood). If local-only dependencies were found, prefix with `[BLOCKED] `.
   - A **description** with a brief summary of what changed and why. If local-only dependencies were found, open with a `## Blocked` section listing each offending artifact (name + version) and stating that CI cannot resolve them until they are properly released. No test plan section.
6. If NOT in test mode: ask the user to confirm with `Create this PR? (y/n)`, then create the PR with `gh pr create`.
   - If local-only dependencies were found, add `--draft` to the `gh pr create` command so the PR cannot be merged until it is explicitly marked ready.
   - After the PR is created, output a single line in this exact format: `PR created: <URL> <title>`
   - Then ask: `Post to #rimfrost-pr? (y/n)`. If y, send a Slack notification to `#rimfrost-pr` (channel ID `C0BPF29EJL9`) using the `slack_send_message` MCP tool. Message format: `<URL> — <title>` or `[dependency-upgrade-pr] <URL> — <title>` if `--source dependency-upgrade-pr` was passed (plain text, no markup).
   If in test mode: display the `gh pr create` command that would be run with the title and body filled in, without executing it.

Do not add Claude branding anywhere.
