# /feature-subtasks — Create standard subtasks for a feature story

Creates the 11 standard subtasks under a given Jira story, with the feature slogan interpolated into each subtask name.

## Arguments

`$ARGUMENTS` must contain two values separated by a space:
- **Jira story key** — e.g. `FKPOC-1531`
- **Slogan** — short feature name, e.g. `ändra-underlag`

Example: `/feature-subtasks FKPOC-1531 ändra-underlag`

If either argument is missing, halt and show the usage above.

## Steps

1. Parse `$ARGUMENTS`:
   - First token = Jira story key (e.g. `FKPOC-1531`). If it is a bare number (e.g. `1531`), treat it as `FKPOC-1531`.
   - Remaining tokens joined = slogan (e.g. `ändra-underlag`)
   - If either is missing, halt with usage instructions.

2. Fetch the Jira story using `getJiraIssue` to verify it exists and is of type Story. If it does not exist or is not a Story, halt with a clear error.

3. For each of the 11 subtasks below, **before creating it**, display its number and proposed summary and ask the user `Create? [y/n/A]` (A = yes to all remaining). Wait for the response:
   - `y` — create this subtask, then ask for the next.
   - `n` — skip this subtask, note it as skipped, move to the next.
   - `A` — create this and all remaining subtasks without further prompting.

   Use `createJiraIssue` for each. Set `parent` to the story key and `issuetype` to `Sub-task`.

   | # | Summary |
   |---|---------|
   | 1 | Sekvensdiagram — {slogan} |
   | 2 | Krav — {slogan} |
   | 3 | Plandokument — {slogan} |
   | 4 | OpenAPI — {slogan} |
   | 5 | AsyncAPI — {slogan} |
   | 6 | Implementation — {slogan} |
   | 7 | Adapter — {slogan} |
   | 8 | Integration tests rimfrost-kubernetes — {slogan} |
   | 9 | rimfrost-guide — {slogan} |
   | 10 | Release-notes — {slogan} |
   | 11 | Demo-manus — {slogan} |

   Replace `{slogan}` with the slogan argument in each summary.

4. After all subtasks have been processed, add the Rimfrost Checklist checklist to the story description by following the same steps as `/feature-checklist`: check whether the description already contains `Rimfrost Checklist`, and if not, append the heading and ADF task list as defined in that skill. Report whether the checklist was added or already present.

5. Report a summary table with each created subtask's key and summary, note any skipped ones, and include a link to the parent story.
