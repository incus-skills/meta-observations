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

The inspected marker pattern establishes ordered turn identity and role, but this marker-only pass was not a complete parse of the export's structural fields. The absence of ancestry fields from the marker pattern is not evidence that the source export lacks them. The participant has clarified that both DeepSeek and ChatGPT export formats retain some branching ancestry. The importer investigation must inspect and parse the relevant format-specific relationship fields (including parent references, message-node identity, child/alternate-node references and active/current-node pointers where present) before assessing what ancestry is preserved. Do not infer absence from the limited marker scan or infer relationships from sequential numbering and adjacency.

## 3. What has not yet been inspected

- Full semantic content of the 736 turns.
- Whether any embedded source attachments are preserved elsewhere or recoverable from the repository.
- Whether the export contains edits, hidden/deleted turns, tool-call details, or omitted branches.
- Which parent/reply, branch, child-node, active/current-node or equivalent ancestry fields are retained in the actual ChatGPT export format and in this repository's rendered archive representation.
- Whether the current MFHIS archive copy is a lossy rendering of a richer original export, and which structural fields it retained or discarded.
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

Parse format-specific ancestry where available and preserve it as source evidence. If a particular derivative archive has discarded a field, record that as a transformation loss, not as a property of the original export format. A reconstructed relation must retain its evidence and uncertainty. Do not claim complete session-tree recovery until all relevant source fields and export transformations have been inspected.

## 6. Re-entry cursor

Next: inspect candidate intervals across the export for a bounded episode with visible challenge/correction and later dependencies. Establish the sample boundary and purpose before constructing chunks. Preserve the full-source coverage limitation and revisit the original source for every material relationship.


## 7. Importer architecture reference — dsh-obsidian-export

The participant's previously identified implementation reference is [xiaomiba0904/dsh-obsidian-export](https://github.com/xiaomiba0904/dsh-obsidian-export). Its README and source were inspected during this correction.

The useful architectural pattern is:
- a framework-independent `src/engine.js` that parses input, constructs a representation, renders output and manages a manifest;
- a thin host/plugin adapter in `src/index.js` that resolves source data and supplies host services;
- an explicit source-loading seam supporting current sessions, persisted session IDs and imported JSONL / JSONL.ZSTD files;
- deterministic content hashing and explicit create/skip/update/overwrite/dry-run semantics;
- output indexing/dashboard and vault read/search/backlink operations.

**Important boundary:** the current DSH engine's `buildTranscript()` and `renderTranscript()` produce an ordered transcript from DSH event-log events. That is a useful modular engineering pattern, but its current renderer is not a branch-preserving canonical conversation graph. The proposed generalised importer must extend the pattern: source-specific DeepSeek and ChatGPT adapters should reconstruct and preserve each export's message graph before any linear transcript or Obsidian view is rendered.

Do not copy the DSH-specific runtime dependency or assume DSH's event model is the canonical model. Mirror the separation of pure engine, source loading/adapters, host integration, rendering and manifest/deduplication; generalise the data model to preserve ancestry, alternate branches, current-node selection, tool activity, attachments, timestamps and provenance wherever each source format supplies them.

This makes the importer a suitable evidence-ingress component for the MFHIS collation investigation: raw source and reconstructed conversation graph remain distinct from downstream analytical chunks, interpretation and knowledge-vault projections.
