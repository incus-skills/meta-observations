# Investigation 03 — Reconstructive synthesis as an AI-assisted investigative operation

**Status:** Candidate local skill design; observed in one session, not yet validated as reusable.  
**Source event:** 2026-12-17 MFHIS reconstruction session.

## Finding

The session exposed a distinct class of AI-assisted work. The agent must not merely summarise available context or generate a plausible synthesis. It must preserve the difference between a provisional projection, participant correction, recovered historical evidence and the resynthesised account.

The productive operation involved recognising when the initial conceptual decomposition distorted relationships; recovering distributed context; treating the participant's effortful reconstruction as provenance; and revising the synthesis without collapsing recursion levels, observer positions or unresolved relationships.

This is a candidate project-local capability. It should compose with oe-skills ingress, re-entry, reconstruction, widening and observation/revision separation rather than duplicate them.

## Observed failure and correction pattern

| Session event | Risk exposed | Required agent behaviour |
|---|---|---|
| Initial synthesis offered tensions | False dichotomies, linearisation, premature closure | Mark synthesis provisional; retain source and uncertainty |
| Participant challenged framing | Treating corrections as local edits | Re-evaluate the organising model and affected relationships |
| Historical position needed recovery | Requiring participant to recreate recoverable context | Search source repositories and prior records first |
| Clarifications crossed recursion levels | Collapsing same operation into separate categories | Preserve level-specific expressions and recursive relation |
| Resynthesis produced coherence | Replacing one crystallisation with another too quickly | Compare against evidence and retain alternatives |
| Session generated repository work | Treating documentation as post-hoc output | Record provenance, observer position, decisions and limits |

## Candidate local skill: mfhis-reconstructive-synthesis

### Purpose

Help agents working on MFHIS-related material produce, challenge, reconstruct and preserve provisional syntheses without collapsing observer positions, recursion levels, hysteresis or unresolved distinctions.

### Required capabilities

1. Ingress before synthesis: read project ingress, current-position records, continuation traces and relevant sources.
2. Source topology recovery: search MFHIS and linked application repositories for formulations, provenance notes, chat records and supersession relationships.
3. Evidence typing: distinguish participant assertion, source-defined statement, historical record, agent inference, candidate homology, unresolved question and superseded formulation.
4. Projection awareness: treat every synthesis as a projection from an observer position, not a complete state-space representation.
5. Relational integrity: avoid turning reciprocal relationships into lists, simultaneous projections into alternatives, or operations at different recursion levels into unrelated types.
6. Challenge handling: identify which underlying distinctions and relationships are affected; do not merely patch wording.
7. Context recovery before questioning: search available records before asking the participant to repeat context.
8. Resynthesis: reconstruct from the changed observer position and source evidence, retaining unresolved alternatives.
9. Provenance preservation: record initial projection, challenge, position-changing corrections, recovered sources, resynthesis and remaining limits.
10. Sufficiency and re-entry: stop when sufficient for the bounded purpose; preserve triggers for another traversal.

### Non-goals

- Do not present initial synthesis as canonical MFHIS.
- Do not force clarifications into the agent's original categories.
- Do not treat polished resynthesis as proof all history is reconciled.
- Do not invent mappings among AOR, TLR, RSR, RSS or triangulation regimes.
- Do not convert candidate homology into equivalence.
- Do not replace source documents with a top-level summary.
- Do not treat crystallisation as a reconstruction foundation.
- Do not infer OE property in a target from investigator decomposition.
- Do not draw a diagram before intended structure and independent reference are established.

## Relationship to oe-skills

Potential composition points:
- entrain-existing: enter the actual repository topology;
- map-entropy and re-enter: preserve changed positions, gates and gradients;
- reconstruct: independently re-derive distinctions under changed conditions;
- widen and expand-position-space: identify missing observer positions;
- snapshot: preserve a reference state when warranted;
- gait: distinguish perturbation types;
- SELF-REFERENTIAL-APPLICATION: separate observation from revision.

These are candidate compositions based on source inspection. The local skill must not import oe-skills vocabulary as MFHIS definitions or assume instruments are interchangeable.

## Candidate operating behaviours

The following are agent control concerns, not a mandatory cognitive sequence:
- establish external anchor and current observer position;
- recover relevant primary sources and provenance;
- produce a provisional projection with explicit uncertainty;
- expose candidate tensions without presuming contradictions;
- receive challenge and identify affected relationships;
- recover missing context before asking the participant to repeat it;
- resynthesise from the changed observer position;
- record what changed, what remains open and why the result is sufficient;
- create a continuation trace that supports independent reconstruction.

## Evaluation criteria

Do not accept the skill because it produces coherent-looking documents. Test it against independent sessions and known source histories.

A successful run should demonstrate fewer requests for recoverable context; explicit separation of source evidence and inference; preservation across recursion levels; recognition of false dichotomies and linearised reciprocal relationships; meaningful resynthesis after challenge; reconstructable provenance; accurate uncertainty and sufficiency boundaries; and successful re-entry by another agent without repeating the participant's original reconstruction effort.

Failures should be preserved as perturbation evidence and used to revise the skill in a separate observation/revision cycle.

## Diagram-policy reflection

No diagram is proposed. The operation is not yet sufficiently formalised to establish an independent intended structure.

If useful later, first establish an intended-structure reference independently of the diagram. Decide whether the concern is process/control flow (flowchart) or state-dependent behaviour with hysteresis and guarded transitions (stateDiagram-v2). If both are independently material, use complementary diagrams. Preserve feedback, re-entry, recursion-level distinctions, observer-position changes and sufficiency gates. A linear flowchart must not imply that the investigator's cognitive trajectory is a fixed pipeline.

The canonical policy requires Mermaid source, explicit edge semantics and cycles, one concern per diagram, and semantic validation against an independent intended-structure reference. If intended relationships remain ambiguous, retain prose and tables.

## Next work

1. Compare this candidate operation against existing MFHIS material on clean-session calibration, context recovery, AI collation, provenance and recursion-level shifts.
2. Identify behaviours already specified in existing project skills or OE instruments.
3. Draft a local SKILL.md only after overlap and missing capability are understood.
4. Test against a second session with a different observer position and source history.
5. Preserve failures and successful re-entry evidence before promoting the skill to project guidance.


## Additional composition: session mining and load-bearing structural chunking

The candidate local synthesis skill must not reinvent source reconstruction or chunking methods already developed in skills-development.

- Session Thread Mining is the conversation-terrain application. It provides the source/reconstructed-structure/AI-interpretation distinction; separate reconstructive and intentional observer positions; A–B–C analysis; and explicit boundaries between source-supported reconstruction, inferred supplementation and unresolved insufficiency.
- Cross-Terrain Structural Chunking is the shared capability. It distinguishes source units, reconstructed structure and analytical chunks; identifies load-bearing relationships relative to a declared purpose; supports non-contiguous and cross-boundary relationships; and tests task sufficiency without a universal chunk schema.

The local MFHIS capability should compose these rather than duplicate them. Its additional concern is to preserve MFHIS-specific observer-position, recursion-level, lineage, stabilisation, crystallisation and reconstructive-sufficiency distinctions where evidenced in the source. It must not assume every session exhibits every such distinction.

### Required boundary between recovery and interpretation

For each reconstructed session structure, retain separate provenance for:
- source content and source-unit identity;
- explicit source relationships;
- reconstructed relationships supported by source evidence;
- observer interpretation of those relationships;
- AI-inferred supplementation or candidate explanation;
- unresolved or inaccessible relationships.

The intentional observer position in Session Thread Mining must not be used to claim access to private mental states. Corrections and reformulations can evidence communicated changes; claims about unexpressed intent remain qualified interpretations.

### Load-bearing validation

The candidate skill should maintain a purpose-relative load-bearing reference for each collation task. New chunk boundaries or derived structures are tested against it for loss of interpretive constraints, dependencies, provenance, alternatives, contradictions, qualifications, observer-position changes and reconstructability. This reference is a testable and revisable aid, not a new canonical MFHIS ontology.

The skill should route board/paper material to Cross-Terrain Structural Chunking's terrain-specific observation, not apply conversation thread assumptions by default.

### Revised next work

1. Read the complete session-thread-mining SKILL.md and CHUNKING-APPLICATION.md, not only its README.
2. Read the complete cross-terrain-structural-chunking SKILL.md and its validation/continuation material.
3. Recover MFHIS repository ingress and the existing collating contract before designing an additional local skill.
4. Select a small set of MFHIS chat files with demonstrable corrections, branch/continuation structure or recursion-level change; reconstruct them with source references.
5. Compare alternative analytical chunk constructions against a declared load-bearing reference; record what is lost or preserved.
6. Only then decide what MFHIS-specific agent skill behaviour is genuinely missing.
