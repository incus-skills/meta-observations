# Continuation trace — comparative reconstruction approaches

**Date:** 2026-12-17  
**Trace type:** Experimental-method comparison and repository boundary decision.  
**Status:** Initial comparative position recorded; independent validation and raw-session test remain open.

## Trigger and participant direction

The participant directed that the initial work remain in `meta-observations` so resulting approaches can be compared with the respective skills-development repository skills. The participant agreed to a comparative investigation and requested that the repository and continuation trace be updated before proceeding.

## Repository decision

The experimental workspace is `incus-skills/meta-observations`. This is where source-bounded experiments, candidate reconstructions, substrate variants, comparison records, validation outcomes and continuation traces are maintained.

`skills-development` remains the source of existing methodological approaches to inspect and compare. No skill has been modified or selected as the winner.

`reconstructive-knowledge-ecology` remains an architectural reference for later OE₁/OE₂ and component-interface implications. It is not the initial experimental workspace and does not predetermine the substrate.

MFHIS source documents remain source evidence and are not replaced by experimental artefacts.

## Method sources inspected

Inspected current default-branch content in skills-development:
- `session-thread-mining/README.md`
- `session-thread-mining/SKILL.md` (version 1.3.2)
- `session-thread-mining/CHUNKING-APPLICATION.md`
- `cross-terrain-structural-chunking/SKILL.md` (version 0.1.0)

The current procedures establish a substantive boundary:
- CTSC is the shared capability for observing load-bearing structure and constructing purpose-relative, task-sufficient representations without a universal chunk schema.
- STM applies that capability to conversation sources and adds source-dependent message/branch relationships, observation-point selection, traversal, reconstructive and intentional observer positions, A–B–C and scoped C import.
- Source, reconstructed structure, analytical chunks, import and downstream interpretation remain distinct.
- Source limitations are not method failures; missing source relationships must not be invented.
- Lineage preservation and reconstructive sufficiency remain distinct preservation concerns.

## First comparison performed

The common source was `MFHIS/chats/001_MFHIS_Reconstruction_Vector_chat.md`, retrieved in full at 6,098 characters, blob SHA `8f83fb0caf7944fcc0db40929847bc30e3ba9ad5`.

It is a composed Markdown projection with ten numbered inversions and a closing reflection. It has no message IDs, speaker turns, timestamps, reply ancestry or branch metadata. Therefore:
- CTSC is applicable to the document-level source units and reconstructed relationships.
- STM's conversation-specific message/branch operations are not testable on this source. This is non-applicability due to source affordance, not a negative result for STM.
- The existing substrate v1 is a candidate CTSC-compatible construction, not a validated outcome.
- Inversion-preserving units remain the safer provisional base than broad arcs; arc groupings are a secondary navigation projection with inferred membership explicitly marked.
- A hybrid layered substrate remains a candidate and must earn its additional complexity through testing.

Detailed comparison and protocol are recorded in [Investigation 04](../investigations/04-comparative-reconstruction-and-substrate-approaches.md).

## What changed in the investigation

The work is now explicitly comparative rather than a single substrate-development path. Candidate approaches are retained side by side. A common purpose-relative comparison is used where meaningful, while method-specific capabilities and source non-applicability are recorded separately.

No method is ranked by an arbitrary score. No skill is edited. No new skill is drafted. No OE architecture is committed. No MFHIS primary source is modified.

## Next traversal actually required

1. Independently challenge the substrate's draft load-bearing reference and candidate chunkings.
2. Conduct fresh-context re-entry using only the substrate, then check the reconstruction against the source.
3. Select a genuinely flattened raw MFHIS session export and document what structural metadata it exposes.
4. Apply STM and CTSC to the same bounded conversation sample, alongside a candidate substrate derived without assuming a schema.
5. Compare participant effort, source fidelity, reconstructability, provenance, unresolved insufficiency and method-specific value.
6. Consider any skills-development changes only after evidence shows a reusable capability gap.

## Re-entry instruction

Start from Investigation 04, especially its source-affordance distinction and comparative test protocol. Do not force STM's conversation model onto a composed document. Do not treat the current substrate as the preferred answer. Preserve independent candidate constructions and their failure evidence. The purpose is to find what each approach makes visible, what it cannot recover, and what conditions support continued reconstruction.


## Additional source discovery

Located a candidate raw conversation export in MFHIS: `archive/chats/2026-06-04_14-49-51_ChatGPT_MFHIS_Architecture_Overview.md`. Marker inspection found 736 unique turn UUIDs, 368 user and 368 assistant turns, and sequential turn numbering. The file is 322,441 characters (blob SHA `ea946c8102bb9341f25d037c1aae69cb435125ef`). This is enough to select it for STM testing, but not to claim full semantic inspection or recovery of the original conversation tree. Parent/reply ancestry, branches, timestamps and attachment completeness remain unverified. See the [source assessment](../collation/session-thread-mining-source-assessment-2026-06-04-architecture-overview.md).

The next operation is to inspect the export and choose a bounded, evidence-bearing episode. A sample must be selected by its structural relationships, not by arbitrary adjacency or turn count.


## Correction: export ancestry and importer architecture

The earlier marker-level inspection was insufficient to assess branching ancestry. It established turn identity, role and ordering in the retrieved MFHIS archive copy, but did not parse the complete structural representation. The absence of parent/branch fields in that narrow scan must not be treated as evidence that the original ChatGPT export lacks ancestry. The participant clarified that both DeepSeek and ChatGPT export formats retain some branching ancestry.

The intended work is a pair of source-format importers (DeepSeek and ChatGPT) feeding a shared, branch-preserving conversation representation. The implementation reference identified in the prior project discussion is [xiaomiba0904/dsh-obsidian-export](https://github.com/xiaomiba0904/dsh-obsidian-export).

Its source was inspected. The reusable pattern is a framework-independent engine separated from a thin DSH host adapter; source loading through explicit seams; content hashing; manifest-driven create/skip/update/overwrite/dry-run; and independent rendering/indexing. However, its current DSH `buildTranscript()` / `renderTranscript()` path renders an ordered event log and does not itself constitute a branch-preserving canonical graph. We should mirror the modular architecture, not inherit the linear transcript as the canonical representation or take a DSH runtime dependency.

The generalised importer must:
- parse DeepSeek and ChatGPT source formats independently;
- preserve original message/node IDs and parent/child/alternate branch relationships where present;
- preserve active/current-node selection separately from the full available branch graph;
- retain timestamps, roles, tool activity, attachments, metadata and source provenance where supplied;
- record format/version and transformation losses explicitly;
- construct a shared canonical graph before generating Markdown, Obsidian notes or linear transcript projections;
- keep import/reconstruction distinct from downstream analytical chunking and MFHIS interpretation.

The original export schema and the derivative MFHIS archive copy must be inspected separately to identify what ancestry each retains. The [source assessment](../collation/session-thread-mining-source-assessment-2026-06-04-architecture-overview.md) has been corrected accordingly. This correction supersedes the earlier statement that the raw export's branch ancestry was unverified based solely on the marker scan.

## Next traversal

Inspect the exact DeepSeek and ChatGPT export structures, select representative branched conversations, and specify a minimal common graph contract with format-specific provenance retained. Then compare the imported graph against the original export and test lossless branch traversal before rendering or chunking. Keep this design and experiments in meta-observations; do not modify skills-development or the reference importer.


## Correction: supplied code was a perturbation, not an implementation request

The JavaScript example was supplied to expose differences in source structure and retained relationships, not as code to adopt. The correct separation is source reconstruction -> investigative reconstruction (STM/CTSC or derived methods) -> substrate construction. See [Investigation 05](../investigations/05-source-structure-investigative-chunking-and-substrate.md). The flattened MFHIS cut-and-paste transcripts and Perplexity-like arrays require more reconstructive chunking; native ChatGPT/DeepSeek ancestry and fragment structure should be retained and exploited, but their conversation graphs are not the MFHIS target representation. Locate corresponding complete ChatGPT exports for saved cut-and-paste sessions where possible.
