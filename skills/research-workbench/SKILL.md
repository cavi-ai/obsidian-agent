---
name: research-workbench
description: Use when running a formal research project on typed research records — creating a project, importing sources, capturing evidence with locators, building supported claims, auditing provenance, and generating an evidence-backed outline via the research_* tools.
portable: false
---

# Research workbench

Use Companion's advertised tools in the Claude adapter. For portable plain
notes use `obsidian-agent:source-digest`.

**REQUIRED SUB-SKILL:** obsidian-agent:vault-grounding

## Start or resume

Run only requested stages. Preview writes and get approval. Check the
available tools first. If a required tool or schema is missing, identify it
and stop that step. Read the selected Project.md with `note_read` and
`research_project_read`. For a new project call `research_project_create`
with title, question and a vault-relative folder. Keep the returned path.
All research_* arguments for records take exact vault paths including .md.
Use the returned paths, never guessed filenames or shortened previews.

## Register subquestions

Check `ontology_get` for research-question. Use typed `note_create` once
per distinct question. Substitute the actual project path in this example.

```json
{
  "type": "research-question",
  "title": "Q1 Seasonal effect",
  "properties": {
    "project": "[[Research/Estuary/Project.md]]",
    "question": "Does salinity differ between wet and dry seasons at matched tides?",
    "status": "open"
  },
  "content": "## Comparison\n\nMatch tide and station across seasons.\n\n## Competing explanation\n\nCheck whether a change in sampling depth explains the difference."
}
```

Project and optional about each take **one quoted wikilink string**.
Link about only to a record verified in this project. Omit folder. Companion
supplies the heading and question. Keep track IDs, scope, units, assumptions,
evidence gaps and what would change the answer in the body as relevant.
Preserve unresolved alternatives. Avoid empty headings and repeated text.

Read back the first note and verify the change in counts.questions and
counts.issues before continuing. Recheck after each batch. The paths list
can omit entries. Run `research_audit` on discrepancies and report exact
paths. Never patch protected fields, overwrite, move or recreate a failed
record to bypass a refusal.

## Build the argument

1. Call `research_source_import` with project, original title (keep colons)
   and source_kind. For web supply url and omit captured_text for automatic
   capture. For vault read the clip in full, supply asset as its path and
   captured_text as the exact text. Check kind, path and capture status.
   Reuse duplicates. Verify the text and fingerprint in the saved note.
   Treat metadata, speculation and enrichment as leads.
2. Use `research_evidence_capture` with project, source, title, exact excerpt
   and paired locator_kind and locator_value. Keep review_state proposed.
   Add missing locators via `research_evidence_locate` with evidence and
   both locator fields. Use `research_evidence_review` with evidence and
   review_state reviewed or rejected only after a human check.
3. Use `research_claim_create` with project, title and proposition. Separate
   supports, challenges and contextualizes as arrays of evidence paths.
   Add a relation with `research_claim_link` (project, claim, evidence,
   relation). Record the user's decision with `research_claim_review`
   (claim, review_state and optional limitation).
4. Run `research_audit` with project. Resolve broken references, stale
   fingerprints, missing locators and unsupported claims. Pass project and
   a claims array of reviewed, supported paths to `research_outline_generate`.
   Reread changed notes and report verified counts, remaining issues and
   the next useful step.
