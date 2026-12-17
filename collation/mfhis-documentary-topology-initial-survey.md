# MFHIS documentary topology — initial survey and collation proposal

**Status:** Initial orientation; not a completed corpus audit.  
**Source inspected:** incus-skills/MFHIS, master, 2026-12-17.

## Initial observation

The MFHIS repository contains a heterogeneous documentary corpus: conceptual and interpretive documents, observer-position and topology material, coherent-separation and alignment work, operational invocation and instrumentation, stage/stability records, operational ecology material, provenance notes, and long-form conversation-derived records.

The 3-layer-handoff area contains transfer specifications, context, glossary, ontology, AOR/TLR/RSR/RSS material and numerous chat-derived records. This is evidence of a rich documentary history, not yet a coherent information topology. Names and directory placement alone do not establish authority, status, dependency, supersession or conceptual equivalence.

## Candidate source clusters

These are navigation hypotheses based on repository paths and names, not an MFHIS taxonomy.

| Candidate cluster | Example records | Collation question |
|---|---|---|
| Foundational interpretation and scope | 000_What-is-MFHIS.md; 000_What-MFHIS-brings.md; 000_MFHIS-Modes_interpretive_generative.md | Which claims are foundational, contextual or projections from particular observer positions? |
| Coherent separation and stabilisation | 000_MFHIS_Coherent-separation.md and calendar companion | How do stabilisation relationships relate; which formulations are historical or current? |
| Observer position and topology | 000_Observer_position.md; 000_MFHIS_what-topology-means.md | Which observer-position distinctions and topological claims are source-grounded? |
| Diagrammatic representation | 000_MFHIS_Diagram.md | What intended structure does the diagram encode, and is an independent reference available? |
| Recursion and provenance | 000_MFHIS_Provenance_Note__Recursion-Level_Shifts.md and recursive traversal records | How are recursion-level changes distinguished from observer-position changes? |
| Operational invocation and instrumentation | OIP, minimal instrumentation threshold, stage stability records | Which procedures are defined, provisional, tested or superseded? |
| OE and external terrain | operational ecology unified model, OE seed profile, external terrain transition seed | Which claims concern the investigative ecology and which the target terrain? |
| Three-layer handoff and historical conversations | 3-layer-handoff specifications, context, glossary and chat records | Which records are provenance, derived synthesis or later superseding formulations? |

## Collation method

For each document or coherent family, record:
- stable path and immutable source revision;
- document type (primary formulation, interpretation, chat provenance, handoff, protocol, diagram, application, retrospective note);
- authoring context and known observer position;
- target question and recursion level where identifiable;
- claims and distinctions supported;
- dependencies and source references;
- status: current, historical, provisional, superseded, contested, unresolved or unknown;
- supersession relationship, with evidence and direction;
- unresolved tensions and alternative interpretations;
- related applications and cross-terrain homologies;
- re-entry value: what a later observer can reconstruct.

Do not infer supersession from numbering, timestamps, directory placement or later-looking filenames. Do not collapse different observer positions into one chronology. Preserve parallel formulations where they represent distinct projections.

## Role of meta-observations

Meta-observations should provide high-level orientation, candidate relationships and tensions, provenance-aware cross-links, observations about information topology and re-entry, and candidate homologies across MFHIS applications.

It should not become a replacement MFHIS canon, rewrite primary documents, rank documents by apparent maturity without evidence, convert navigation clusters into ontology, or declare supersession without source-backed relationships. Chat records are neither automatically authoritative doctrine nor disposable noise.

## Diagram-policy implications

The existing 000_MFHIS_Diagram.md is a source artifact to inspect, not an independent intended-structure reference for validating itself.

Any new documentary-topology diagram first needs an independently established intended-structure reference identifying nodes, relationships, boundaries, uncertainty and provenance. The canonical policy requires Mermaid, explicit relationship semantics and cycles, one concern per diagram, and semantic validation beyond rendering.

A single graph of the whole repository would likely conflate conceptual relationships, provenance/derivation, observer-position traversal and document navigation. Use separate diagrams only if each concern has independently established structure. Until then, use source-linked tables and prose.

## Limits and next traversal

This is an initial inventory and orientation, not a full corpus read. The examples are candidate clusters based on observed paths and names. No claim is made that listed files are authoritative, consistent or exhaustive.

Next: inspect repository ingress; read foundational interpretation, coherent-separation, observer-position, topology and provenance documents; inspect the existing diagram and its intent reference; trace the three-layer handoff material; build a provenance and supersession register; compare that topology against the 2026-12-17 session clarifications. Record conflicts rather than resolving them by filename order or agent preference.


## 2026-12-17 refinement: recover structure from flattened session records

Many MFHIS files are flattened exports or reconstructions of AI chat sessions. They are source records from which interactional and investigative structure must be recovered, not already-structured conceptual documents and not merely prose to summarise.

The applicable sources are [Session Thread Mining](https://github.com/incus-skills/skills-development/tree/master/session-thread-mining) and [Cross-Terrain Structural Chunking](https://github.com/incus-skills/skills-development/tree/master/cross-terrain-structural-chunking).

Session Thread Mining separates source units, reconstructed structure and AI interpretation. A linear export is not necessarily a complete conversation tree; an absent relationship in the supplied record is a limit on reconstruction, not proof that no such relationship existed. It distinguishes reconstructive and intentional observer positions, and preserves A–B–C (source contribution, associated AI response, independent observer interpretation) without treating C as a paraphrase of B or an account of hidden model reasoning.

Cross-Terrain Structural Chunking supplies the shared capability: identify load-bearing structure relative to a declared investigative purpose; distinguish source units from reconstructed relationships and analytical chunks; retain non-contiguous relationships and cross-boundary dependencies; and assess sufficiency by whether another observer can reconstruct, interpret and challenge the selected matter. It prescribes no universal chunk size, schema or extraction algorithm. Terrain-specific application must re-observe what is load-bearing.

### Consequence for MFHIS collation

The collation process has distinct but connected responsibilities:

1. Source preservation and inspection: retain original file, path, revision, format, scope and whatever message/thread identifiers or metadata the export actually exposes.
2. Structural reconstruction: recover supported interactional and investigative relationships, including thread/branch relations where present, challenges, corrections, alternatives, observer-position shifts, recursion-level shifts, dependencies, qualifications, unresolved tensions and emergence of formulations.
3. Analytical chunk construction: select task-sufficient, potentially non-contiguous portions of reconstructed structure for a stated collation question. Retain references to source units and cross-chunk dependencies.
4. Interpretation and collation: compare reconstructed structures across sessions and documents. Keep source-supported reconstruction distinct from AI-inferred supplementation and unresolved insufficiency.
5. Load-bearing validation: test each proposed chunk or newly derived structure against preserved load-bearing relationships and reconstruction requirements. If removing an element breaks reconstruction, challengeability, provenance or a material distinction, the representation is inadequate for that purpose.
6. Re-entry: preserve source references, observer position, purpose, boundary rationale and uncertainty so a later agent can inspect and challenge the reconstruction independently.

These are responsibility boundaries, not a mandatory linear cognitive sequence. Later findings may require returning to source inspection or revising a candidate structure. Preserve each revision and its reason.

### Transcript-specific cautions

- Do not equate message adjacency with conceptual dependency.
- Do not assume every exported turn is an independent analytical unit.
- Do not assume a chat file represents one uninterrupted thread or one observer position.
- Do not flatten participant corrections into wording edits; they may change the organising structure.
- Do not infer private intention from a transcript. Record communicated formulations and evidence-backed changes; keep intentional interpretations qualified.
- Do not treat an AI response as an authoritative account of the participant's position.
- Do not merge multiple C interpretations or observer positions merely to produce one clean narrative.
- Do not turn an inferred solution into historical source evidence.
- Do not assume conversation-specific chunking transfers unchanged to papers, boards, diagrams or other terrains.

### Board, paper and other non-chat terrains

Where the source is a board of text or paper, apply Cross-Terrain Structural Chunking rather than forcing it through Session Thread Mining's conversation-specific source model. Observe the board's own units, spatial or material relations, grouping, annotations, revisions, provenance and cross-surface references where available. Establish load-bearing relations from that terrain. Conversation thread concepts are not presumed to map onto spatial/document structures.

### Load-bearing reference and structural testing

For each bounded collation purpose, maintain an explicit reference of the relationships and distinctions whose preservation is necessary for reconstruction and challenge. A newly derived structure is a candidate, not an automatic replacement for that reference. Test it by asking what changes if a candidate element or relationship is removed, merged, reordered or reclassified. Record the test, observed consequence, supporting source evidence and uncertainty.

The reference itself remains revisable through evidence and investigation; it is not an immutable ontology. Changes must be traceable, and previous reference states must remain available so structural drift or unjustified loss of distinctions can be detected.

This refinement is grounded in the two skills' repository documentation and the MFHIS collating contract. It does not claim that an MFHIS-wide structural reference has already been fully recovered. The next task is to inspect the full skill procedures and apply them to a small, source-grounded set of MFHIS chat records before scaling the collation.
