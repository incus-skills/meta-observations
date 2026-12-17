# Source assessment — raw MFHIS conversation export candidate

**Status:** Candidate selected for bounded STM/CTSC application; semantic inspection incomplete.
**Observed:** 2026-12-17
**Source repository:** `incus-skills/MFHIS`
**Path:** `archive/chats/2026-06-04_14-49-51_ChatGPT_MFHIS_Architecture_Overview.md`
**Observed source revision:** `master` at retrieval
**Blob SHA:** `ea946c8102bb9341f25d037c1aae69cb435125ef`
**Retrieved length:** 322,441 characters
**Export header:** ChatGPT conversation export; extracted 2026-06-04T13:49:51.388Z
**Conversation identifier in source URL:** `6a1829ed-8824-83ea-8a85-beee43201b5f`

## 1. Why this source was selected

The source is a long-form exported conversation rather than a composed document projection. Its markup exposes conversation-turn markers, stable turn UUIDs and speaker roles. It is therefore a materially better candidate for testing Session Thread Mining's conversation-specific operations than the Reconstruction Vector source.

Selection is provisional. The file's content, omissions and export fidelity still require bounded inspection before the sample can be treated as adequate for any particular investigative question.

## 2. Structural observations made so far

A programmatic pass over the retrieved source identified:
- 736 `data-testid="conversation-turn-N"` markers;
- 736 corresponding `data-turn-id` UUIDs, all unique in the observed file;
- 368 user markers and 368 assistant markers;
- sequential turn-number labels from the export;
- a conversation URL and extraction timestamp in the export header.

The source includes visible attachment placeholders such as `Pasted markdown.md File`. The presence of a placeholder does not establish that the attachment contents are included in this export.

The inspected marker pattern establishes ordered turn identity and role in the supplied representation. It does not, by itself, establish parent/reply identifiers, branch ancestry, timestamps for each turn, or completeness of the original conversation tree. Do not infer these from sequential numbering or adjacency.

## 3. What has not yet been inspected

- Full semantic content of the 736 turns.
- Whether any embedded source attachments are preserved elsewhere or recoverable from the repository.
- Whether the export contains edits, hidden/deleted turns, tool-call details, or omitted branches.
- Whether any explicit parent/reply or branch metadata occurs elsewhere in the document.
- Which bounded interval best exposes corrections, non-adjacent dependencies, alternatives or observer-position changes.
- Whether the exported HTML/Markdown conversion has altered content or boundaries.

The file was retrieved in full for marker inspection, but this is not a full semantic reading or source validation.

## 4. Candidate bounded test

Use a source-grounded sample chosen after inspecting the content, not an arbitrary fixed number of adjacent turns. Prefer a local investigative episode that contains:
- an initial formulation or proposal;
- a response;
- a correction, challenge or qualification;
- a subsequent response or reformulation;
- any later non-adjacent reference needed to reconstruct the change.

Retain the stable turn UUIDs and source positions for each selected unit. Record if the relevant attachment or referenced material is unavailable.

## 5. Method comparison enabled

For the same bounded sample:
- apply STM's source/interaction reconstruction, observer-position and traversal distinctions only where supported by the export;
- apply CTSC to construct purpose-relative chunks from the reconstructed relationships;
- derive a candidate substrate without assuming STM's or the existing Reconstruction Vector substrate's schema;
- compare the outputs against the same declared investigative purpose and load-bearing reference.

A missing branch identifier or attachment is a source limitation, not a reason to invent one. A reconstructed relation must retain its evidence and uncertainty. No claim of complete session-tree recovery is permitted unless the source ecology supplies the required evidence.

## 6. Re-entry cursor

Next: inspect candidate intervals across the export for a bounded episode with visible challenge/correction and later dependencies. Establish the sample boundary and purpose before constructing chunks. Preserve the full-source coverage limitation and revisit the original source for every material relationship.
