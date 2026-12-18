# Source structure, investigative chunking and substrate construction

**Status:** Working distinction established; empirical comparison pending.
**Purpose:** Clarify the role of source-format structure in the MFHIS collation experiment.

## 1. Status of the supplied importer code

The supplied JavaScript graph engine and Perplexity, DeepSeek and ChatGPT adapters were introduced as a **perturbation/example**, not as code to be adopted or copied into this repository. Its value is that it makes variation in source structure and retained relationships concrete.

Do not treat the proposed class, schema, hashing strategy or adapter implementation as an approved design. Extract questions and testable distinctions from it. The implementation reference discussed separately, `dsh-obsidian-export`, is an architectural comparison, not a mandate to reproduce its runtime or data model.

## 2. Three source conditions

### A. Flattened transcript: MFHIS archive and Perplexity-like source

A flattened transcript may retain message order and visible speaker turns while losing or omitting the original conversation tree. The MFHIS archive includes sessions that were cut and pasted from live ChatGPT conversations because they appeared important to preserve. Such a transcript is a valuable historical artefact, but it is not necessarily the complete native export.

For this source condition, the investigative task is substantially reconstructive:
- recover thread structure and interactional transitions using Session Thread Mining (STM);
- use Cross-Terrain Structural Chunking (CTSC) to preserve load-bearing relationships, non-contiguous dependencies and boundaries;
- distinguish directly visible sequence from inferred relationships;
- locate the original complete ChatGPT export corresponding to the saved cut-and-paste session, if it remains available, and compare the two representations.

Perplexity's array-like export is a useful contrasting example of a source that may provide little beyond ordered entries. Any synthesized links from array order must remain labelled as importer inference, not native ancestry.

### B. ChatGPT export: retained conversation graph

The ChatGPT export may retain message mapping, parent/child relationships, alternate branches and a current-node pointer. These affordances should be inspected and preserved before any analytical transformation.

The original export structure is not the desired MFHIS knowledge representation. It records conversation topology, not necessarily the investigative significance of its turns. STM/CTSC or derived strategies may use the graph as evidence to identify:
- alternative formulations and abandoned paths;
- correction and challenge relationships;
- non-adjacent dependencies;
- branch-specific development;
- observer-position changes and re-entry;
- relationships that cross native conversation branches.

The analytical method must not assume that every native branch is a meaningful MFHIS thread, nor that every important investigative relation follows a native parent-child edge.

### C. DeepSeek export: explicit message ancestry and typed fragments

DeepSeek's export can retain explicit parent identifiers and fragment-level distinctions. These are additional source affordances, not a ready-made knowledge ontology.

A derived chunking strategy may use both the message graph and fragment structure. It should preserve the distinction between user requests, assistant responses, reasoning fragments, tool activity and other source types where the source actually supplies them. The method must document what it uses, what it excludes from a particular projection, and what remains recoverable from the raw source.

## 3. Keep three operations distinct

1. **Source reconstruction:** Parse the original export and recover the structure it actually retains. Preserve raw source, identifiers, ancestry, branch alternatives, fragment order, timestamps, attachments and provenance where available. Record transformation loss and uncertainty.
2. **Investigative reconstruction:** Apply STM, CTSC or derived methods to identify investigative threads, distinctions, dependencies, observer positions, perturbations, lineage and reconstructive sufficiency. These relationships may cross, combine or diverge from the source conversation graph.
3. **Substrate construction:** Select and organize the resulting evidence and investigative relationships into a purpose-relative representation suitable for future AI/human re-entry, challenge and reconstruction under context-window and operational constraints.

The source graph is therefore an input and evidential layer. It is not automatically the chunk graph, the interpretation graph, or the final substrate.

## 4. Substrate requirement

The target is not a faithful visual rendering of the original conversation tree. Nor is it a flattened summary.

The substrate must preserve sufficient information to:
- reconstruct the relevant investigative trajectory;
- distinguish evidence, interpretation, inference and unresolved questions;
- recover why distinctions and boundaries were made;
- traverse relevant alternatives and re-enter earlier positions;
- retain lineage where it is load-bearing;
- support independent challenge and further decomposition;
- remain useful when the entire original source cannot fit in a context window.

A minimal Markdown substrate with semantically compressed terms and Mermaid diagrams under the diagram policy is a candidate starting form, not a predetermined final answer. Obsidian, LLM Wiki and Hermes with a memory plugin are possible eventual environments. Their affordances should be compared only after the substrate's information and re-entry requirements are better established.

## 5. Comparative experiment

Use three source conditions where available:
- the cut-and-paste MFHIS transcript and its corresponding complete ChatGPT export, if located;
- a ChatGPT export with retained branching;
- a DeepSeek export with explicit ancestry and typed fragments.

Include a Perplexity-like flat export as a contrast only if a representative source is available.

For each:
1. Record native source structure and evidence coverage before transformation.
2. Preserve a source-faithful reconstruction independently of analytical chunking.
3. Apply STM and CTSC where appropriate; derive a graph-aware strategy where source affordances make that productive.
4. Record which investigative relationships are native, inferred, analytically reconstructed or unresolved.
5. Construct a candidate substrate against a declared investigative purpose.
6. Test fresh-context re-entry, source verification, challengeability and context-window efficiency.
7. Compare what is recoverable, what becomes visible, what is lost and what additional work the method requires.

Do not score a method poorly for a source limitation, or claim superiority merely because a source supplies richer metadata. Compare like purposes and record method-specific applicability.

## 6. Re-entry instruction

The next investigator should not implement the supplied code as the next step. First use it to perturb the current assumptions about source structure and analytical representation. Locate the complete ChatGPT export corresponding to a saved MFHIS transcript if possible. Inspect native ChatGPT and DeepSeek exports, then develop a bounded comparison of source reconstruction, investigative chunking and substrate construction.

Keep the experiment and its findings in `meta-observations`. Do not change `skills-development` or create a new skill until the comparison identifies a reusable capability gap.
