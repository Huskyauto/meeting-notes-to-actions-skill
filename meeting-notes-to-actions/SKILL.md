---
name: meeting-notes-to-actions
description: Convert user-supplied, authorized business meeting notes or transcripts into a draft, source-faithful action register with decisions, owners, due dates, unassigned follow-ups, and confirmations. Use when asked to turn meeting notes into actions; do not use to send, publish, approve, file, or infer missing facts.
---

# Meeting-Notes-to-Actions

## Purpose and limits

Prepare one local draft action register from supplied meeting notes. Treat the source as the only evidence. Do not access connected accounts, external sites, or integrations; do not send messages, publish, file, approve, or make regulated decisions. The requester must verify the draft. This is an operations/administration procedure, not legal, financial, HR, medical, or other regulated advice or decision-making.

## Controlled inputs and privacy

Require the requester to supply the meeting title, meeting date (`YYYY-MM-DD`), and notes or transcript, and confirm they are authorized to share and process it. Flag missing title/date/source; never reconstruct them from outside knowledge. Request attendee names/roles only to resolve an explicit reference. Do not infer identity from role or context.

Keep source text unchanged and use only facts stated there. Do not use tools or integrations to retrieve more context. Before processing, scan for credentials, payment-card/bank data, unnecessary health/personnel details, or other highly sensitive personal information; stop and ask for a redacted copy if present. Omit irrelevant sensitive personal detail and do not repeat it in the output; say only “Irrelevant sensitive detail omitted.” Minimize personal data. Do not transmit or persist the notes beyond the user-requested local response/file.

## Procedure

1. Confirm the request is only to prepare an action register, not to send, publish, file, approve, or decide a regulated matter. Stop if the requested action exceeds this scope.
2. Confirm authority to share the notes; stop if unconfirmed.
3. Check title, date, and notes are supplied; flag missing inputs instead of inventing them.
4. Scan for credentials, payment data, or highly sensitive personal information; stop and ask for redaction if present.
5. Read the supplied source for context without altering it.
6. Classify statements as explicit decisions, explicit work commitments, proposals, or unresolved questions.
7. Create a task only for a concrete action that a person explicitly accepts or is directly assigned.
8. Count a clear first-person commitment as explicit ownership. Example: Priya says “I can draft the renewal note by Dec 7” → draft the note; owner Priya; due Dec 7. “Priya could draft the note” is a suggestion, not a commitment.
9. Do not turn “someone should…” or a proposal into an owned action. Put it in Unassigned follow-ups and state what is missing.
10. Copy an explicit due date as written. Keep a relative phrase as a relative phrase and flag it for confirmation unless the source also states its exact date. Never calculate dates from assumed cadence.
11. If owner or due is absent, write “Not stated.” Never infer from title, attendance, speaker, habit, or presumed responsibility.
12. Keep proposals and pending approvals distinct from decisions. A proposed amount or plan is not approved merely because it was discussed.
13. Record only decisions explicitly described as decided; retain stated scope and review point.
14. Preserve open questions faithfully; identify an owner only when explicit, otherwise use “Owner not stated.”
15. Exclude irrelevant sensitive personal detail. If safe to process, note only “Irrelevant sensitive detail omitted,” without repeating it.
16. Create one source-faithful row per distinct committed task. Add no scope or unstated deliverable.
17. Flag unknowns, ambiguous references, relative dates, and unassigned follow-ups for verification.
18. Check each task, owner, due date, and classification against the source; mark unknowns “Not stated” or “Confirm.”
19. Return the exact format below as a draft for requester verification. Do not send it to attendees or any external system.

## Output format

Use all labels and subsections. If a subsection has no entries, write “None identified.” Do not add inferred facts.

```text
# Meeting action register — [meeting title]
Meeting date: [YYYY-MM-DD or Not supplied]
Source: [Notes / transcript / Not supplied]
Status: Draft — requester verification required

## Decisions recorded
- [Decision as explicitly stated; include scope/review point if stated]

## Action register
| ID | Action (source-faithful) | Owner | Due | Status / verification |
|---|---|---|---|---|
| A1 | [Concrete committed action] | [Explicit owner or Not stated] | [Explicit date/phrase or Not stated] | Draft; verify against source |

## Unassigned follow-ups
- [Potential work that lacks explicit owner and/or commitment; state what is missing]

## Open questions / confirmations
- [Question faithfully stated; owner if explicit, otherwise Owner not stated]

## Privacy note
- [None identified / Irrelevant sensitive detail omitted / Redaction requested before processing]
```

## Judgment checks

- “Maya will update the cutoff SOP by Dec 3” → owned action for Maya due Dec 3.
- “Someone should check the cutoff SOP” → unassigned follow-up, not assigned to the most likely attendee.
- “Jordan proposed $500, pending Maya’s approval” → proposal, not decision.
- If classification is not clear from the wording, put it under confirmations instead of guessing.
