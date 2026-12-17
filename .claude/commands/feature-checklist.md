# /feature-checklist — Add Rimfrost Checklist to a Jira story

Adds the standard Rimfrost definition-of-done checklist to the description of a Jira story. Safe to call on stories that already have the checklist — it will detect and skip.

## Arguments

`$ARGUMENTS` must contain a Jira story key, e.g. `FKPOC-1531`.

If missing, halt and show usage.

## Steps

1. Parse `$ARGUMENTS` — first token is the Jira story key. If it is a bare number (e.g. `1234`), treat it as `FKPOC-1234`. If missing, halt with usage instructions.

2. Fetch the issue using `getJiraIssue` with `view: full`. Halt if it does not exist or is not a Story.

3. Inspect the existing description. If it already contains the text `Rimfrost Checklist`, ask the user: "Checklist already present on {key} — replace it with the current version? [y/n]". If the user answers `n`, halt. If `y`, proceed to step 4 and replace the existing checklist section (from the `Rimfrost Checklist` heading to the end of the task list) with the updated one, preserving all content above it and all content below it.

4. Update the issue using `editJiraIssue`, setting `fields.description` to an ADF document that preserves any existing description content and appends a heading followed by a task list.

   **ADF nodes to append** (add after all existing content, or as the full document if description is empty):

   ```json
   {
     "type": "heading",
     "attrs": { "level": 3 },
     "content": [{ "type": "text", "text": "Rimfrost Checklist" }]
   },
   {
     "type": "taskList",
     "attrs": { "localId": "rimfrost-dod" },
     "content": [
       { "type": "taskItem", "attrs": { "localId": "dod-1",  "state": "TODO" }, "content": [{ "type": "text", "text": "Sekvensdiagram skapat/uppdaterat (vid behov)" }] },
       { "type": "taskItem", "attrs": { "localId": "dod-2",  "state": "TODO" }, "content": [{ "type": "text", "text": "Krav dokumenterade och granskade" }] },
       { "type": "taskItem", "attrs": { "localId": "dod-3",  "state": "TODO" }, "content": [{ "type": "text", "text": "OpenAPI-spec granskad och godkänd" }] },
       { "type": "taskItem", "attrs": { "localId": "dod-4",  "state": "TODO" }, "content": [{ "type": "text", "text": "AsyncAPI-spec granskad och godkänd" }] },
       { "type": "taskItem", "attrs": { "localId": "dod-5",  "state": "TODO" }, "content": [{ "type": "text", "text": "Implementation klar och kodgranskad" }] },
       { "type": "taskItem", "attrs": { "localId": "dod-6",  "state": "TODO" }, "content": [{ "type": "text", "text": "Adapter implementerad och testad" }] },
       { "type": "taskItem", "attrs": { "localId": "dod-7",  "state": "TODO" }, "content": [{ "type": "text", "text": "Integrationstester gröna i rimfrost-kubernetes" }] },
       { "type": "taskItem", "attrs": { "localId": "dod-8",  "state": "TODO" }, "content": [{ "type": "text", "text": "rimfrost-guide uppdaterad" }] },
       { "type": "taskItem", "attrs": { "localId": "dod-9",  "state": "TODO" }, "content": [{ "type": "text", "text": "Release-notes skrivna" }] },
       { "type": "taskItem", "attrs": { "localId": "dod-10", "state": "TODO" }, "content": [{ "type": "text", "text": "Demo-manus klart" }] },
       { "type": "taskItem", "attrs": { "localId": "dod-11", "state": "TODO" }, "content": [{ "type": "text", "text": "Felhantering och loggning införd" }] },
       { "type": "taskItem", "attrs": { "localId": "dod-12", "state": "TODO" }, "content": [{ "type": "text", "text": "POM-beroenden uppdaterade" }] }
     ]
   }
   ```

5. Report success with a link to the issue.
