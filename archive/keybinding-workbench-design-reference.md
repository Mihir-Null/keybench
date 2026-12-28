# Interactive Keybinding Workbench

## Recovered design and implementation reference

**Compiled:** 26 December 2026  
**Scope:** The interactive keymapper ideas developed around Kittymacs/Meow, their later Helheim/Hel direction, and the smaller `hel-keymap` compiler proposal.  
**Status:** Historical design consolidation. Established decisions, proposals, and open questions are identified separately. No implementation or current repository audit is claimed.

## 1. Read this first

The central idea is an independent Emacs tool that helps a user understand existing bindings, describe a preferred interaction grammar, generate proposed bindings, resolve conflicts, test changes, and persist approved configuration. Its output uses native Emacs keymaps. The editor and generated bindings remain usable without the workbench UI or an AI service.

Three independently useful implementation scopes emerged:

| Scope | Main question | Intended result | Historical standing |
|---|---|---|---|
| Read-only inspector | Why does this key invoke this command here? | Contextual inventory, resolution explanation, source and provenance navigation | Repeatedly proposed first experiment |
| Native translation compiler | Can selected existing bindings be exposed through a leader layout? | Inspectable, reversible native maps for a bounded source inventory | December `hel-keymap` experiment |
| Interactive grammar workbench | How should my commands be organized, and how can I change that safely? | Rules, candidate assignments, conflict resolution, previews, live tests, persistence | Broader original design |

These are related scopes, not three approved repositories or a mandatory delivery sequence. A compiler does not require a full graphical workbench; an inspector can be useful without generation. [S1 §§4, 7, 22; H5]

The most consequential distinctions are:

1. **Observation versus intent:** What Emacs does is separate from what the user wants.
2. **Translation versus semantic assignment:** Translating an existing sequence is different from choosing a new mnemonic sequence for a command.
3. **Editing versus invocation:** Selection behavior belongs to the editing system; the keymapper describes and configures invocation.
4. **Proposal versus mutation:** Generating or previewing a plan does not activate it.
5. **Activation versus persistence:** Trying a plan does not automatically save it.
6. **Generation versus effective behavior:** A valid generated map may still fail to supply the binding that actually wins.
7. **Inspection versus reconstruction:** Runtime inspection does not recover every historical declaration, author intention, or arbitrary source program.

### 1.1 Evidence labels

| Label | Meaning |
|---|---|
| **Established** | Explicitly retained in the saved charter or recovered as a user-selected constraint |
| **Historical request** | A user idea or preference recovered from earlier conversations |
| **Proposed** | Earlier assistant design or a draft mechanism, not an adopted implementation |
| **Open** | Deliberately unresolved or not recoverable from the sources |
| **Synthesis** | Organization, interpretation, or implementation-readiness guidance added by this report |
| **(verify)** | A named API, package behavior, translation rule, or configuration that must be checked against the selected source revision before use |

The sources are linked in §22. References such as **S1 §9** identify sections in the saved charter. References **H1–H6** identify recovered conversation evidence, not independently accessible transcripts. Source links, source sections, and the limits of recovery are retained so a future implementation does not mistake a draft for a verified contract.

### 1.2 Navigation

| Need | Read |
|---|---|
| Recover the evolution of the idea | [§2](#2-historical-development-and-changes-in-direction) |
| Identify settled constraints | [§§3–4](#3-established-architectural-charter) |
| Understand the core model | [§§5–6](#5-conceptual-model) |
| Design generation and conflicts | [§§7–9](#7-grammar-classification-and-user-intent) |
| Build the smaller translation experiment | [§10](#10-inverse-translation-and-the-hel-keymap-experiment) |
| Design activation and persistence | [§§11–12](#11-compilation-activation-verification-and-rollback) |
| Design the UI and adapters | [§§13–14](#13-workbench-user-experience) |
| Choose implementation boundaries | [§§15–16](#15-candidate-module-boundaries) |
| Plan experiments and acceptance checks | [§§17–18](#17-recovered-experimental-programme) |
| Find unresolved decisions and risks | [§§19–20](#19-open-decision-register) |
| Hand this report to a developer | [§21](#21-developer-handoff) |

## 2. Historical development and changes in direction

The timestamps below were returned by conversation recovery. IST dates are provided for navigation; UTC timestamps preserve the evidence as retrieved. Exact chat titles, conversation IDs, and direct chat links were not recovered.

| When, IST | Source timestamp, UTC | User idea or decision | Earlier proposed elaboration | Source |
|---|---|---|---|---|
| 29 Nov 2026, 01:38 | 28 Nov, 20:08 | An inverse-Meow approach: derive native leader bindings from existing package keymaps | Layered generated maps, provenance, context handling, caching and invalidation, fallback for unsupported behavior | H1 |
| 29 Nov, 01:46 | 28 Nov, 20:16 | Extend the binding inspector into an interactive workbench with grammar preferences and conflict resolution | Registry/model, rule engine, candidate generation, solver, interactive UI, native compiler, profiles | H1 |
| 29 Nov, 03:01 | 28 Nov, 21:31 | The interactive keymapper motivates the Kittymacs v4 design; develop through close pair programming | A bidirectional compiler/workbench with separate observed, desired, and realized states | H2 |
| 29 Nov, 09:32–12:07 | 29 Nov, 04:02–06:37 | Deterministic transformation of packages/keymaps into useful keymaps; arbitrary queryable views; design a skeleton before coding | A queryable model with stable identities, source-linked views, explicit transformations, generated documentation and diagnostics | H3 |
| 30 Nov, 22:48 | 30 Nov, 17:18 | Select the ten architectural principles later preserved in the charter | Native execution, independent package, reversible layers, stable assignments, explicit intent, optional adapters and AI | H2; S1 §3 |
| 1 Dec, 02:18–02:22 | 30 Nov, 20:48–20:52 | Use Helix initially and build gradually with Helheim; adapt the original workbench idea to Hel | Independent inspector/generator with separate Hel and leader adapters | H4; S1 §0 |
| 2 Dec, 04:01–04:39 | 1 Dec, 22:31–23:09 | Explore Hel ecosystem extensions and a simple one-time native translation experiment; ask whether a runtime state machine is needed | `hel-keymap`: discover, translate, validate, compile readable native maps, activate reversibly; later add contextual generation and reverse inspection | H5 |
| 2 Dec, 07:28 onward | 2 Dec, 01:58 onward | Move Helheim configuration/extensions to the separate Emacs repository | Installation/dependency handoff explicitly excluded the larger keymapper/workbench | H6 |

### 2.1 What was superseded

**Established in the saved direction:** the fixed v3.1/v3.2/v4 rewrite sequence, Centaur reconstruction, mandatory package coverage, and Meow-first integration were superseded. Hel became the first intended modal adapter; Meow became a reference or optional later adapter. Helix was allowed to remain independently useful while Emacs work progressed. [S1 §§0, 22; S2 §§1–2]

Earlier requests to preserve a Meow-centered stage-zero workflow are historical context, not a reason to reverse the later Helix/Hel decision. The old phased proposal that included a compulsory Kittymacs migration should likewise not be treated as current scope. [H2–H4]

The December contributor-style Hel extension discussion also asked for no Kittymacs references in the resulting extensions. This report retains Kittymacs in its historical account because it explains where the design came from; that history does not select a public package name or dependency. [H5]

### 2.2 What remains consistent

The independent, inspectable tool; deterministic transformations; native maps; explicit user decisions; reversible application; and maintainer understanding survived the changes in editor and distribution direction. The workbench remained optional for everyday editing. [S1 §§0, 3, 23]

## 3. Established architectural charter

These ten principles are explicitly identified as established in S1 §3. The implementation consequences below paraphrase the charter rather than introduce a new API.

### 3.1 Execution and ownership

| ID | Principle | Consequence |
|---|---|---|
| C01 | Native Emacs execution | Generate ordinary maps, prefixes, and appropriate native remappings. Do not introduce a proprietary dispatcher simply to support the workbench. |
| C02 | Observation differs from desired configuration | Report actual runtime behavior, proposed changes, applied state, and post-application behavior separately. |
| C03 | Independent general-purpose tool | Inspection and core transformations must not require Kittymacs, Hel, Hyperbole, Org, or Nix. |
| C04 | Preserve upstream bindings | Prefer separately owned, removable generated layers. Keep original and generated assignments inspectable. Document any exceptional direct upstream-map mutation. |
| C05 | Persist declarative intent | Store rules, reserved keys, assignments, contexts, and user conflict decisions rather than the UI's internal state. |

### 3.2 Stability, integration, and development

| ID | Principle | Consequence |
|---|---|---|
| C06 | Preserve learned assignments | Unrelated changes should not silently reorganize bindings. Global reoptimization requires an explicit previewable operation. |
| C07 | Independent interaction adapters | Hyperbole, Embark, and modal systems cooperate through narrow interfaces; a native command symbol may be enough shared identity. |
| C08 | Human-readable sources and generated inventories | Author explanations and decisions; derive mechanical tables from authoritative data. Mark intended versus observed behavior. |
| C09 | Live incremental validation | Establish behavior with small experiments and runtime inspection before generalizing an architecture. |
| C10 | AI-independent runtime | Binding generation, conflicts, persistence, and activation remain deterministic and usable offline. AI suggestions remain reviewable proposals. |

The charter leaves a narrow possibility of custom dispatch if an essential requirement cannot reasonably be represented natively. This is not evidence that such a requirement has been established. [S1 §3.1]

## 4. Intended capabilities and scope boundaries

### 4.1 Capability groups

| Area | Recovered responsibilities | Source |
|---|---|---|
| Discover and inspect | Active and inactive maps; commands; existing sequences; effective resolution; origins; remapping and shadowing | S1 §§7–9 |
| Describe intent | Command categories, interaction grammars, explicit assignments, exclusions, contexts, reserved keys | S1 §§8, 10 |
| Generate and resolve | Candidate assignments; preference ranking; contextual conflict diagnostics; explicit resolutions | S1 §§10–11 |
| Compile and activate | Native maps; reversible layers; appropriate context and precedence; verification after application | S1 §12 |
| Interact | Search, browse, explain, edit, simulate, compare, preview, test, apply, revert | S1 §14; H1–H2 |
| Persist and reproduce | Readable grammar and decisions; stable assignments where required; portable configuration | S1 §13 |
| Document and navigate | Binding tables, grammar summaries, source links, rationale, related commands and tests | S1 §§16, 18 |

These are eventual responsibilities, not a requirement to build them simultaneously.

### 4.2 Initial non-goals

1. Replace Emacs input handling, the command system, or Hel's editing semantics.
2. Infer the full semantics or intended classification of arbitrary commands.
3. Guarantee optimal keyboard ergonomics or solve a global layout optimization problem first.
4. Introduce a mandatory universal registry for all packages, features, configuration, and knowledge objects.
5. Require an LLM, Nix, a distribution migration, or a particular workbench UI.
6. Guarantee compatibility with every dynamic keymap arrangement or arbitrary handwritten generated-code edits.
7. Reconfigure the whole distribution or install the old package inventory as a prerequisite.
8. Make every configuration object interactively editable before useful bounded operations exist.

Focused, understood changes to Hel remain allowed by the historical direction; they are separate editing work unless a concrete keybinding integration requires them. [S1 §§7.2, 19, 26]

### 4.3 Related but separate work

The later agent workbench is a different design. Vertico Buffer, Typst, Org extras, WSL support, feature inspectors, and the wider distribution configuration may supply use cases, but they are not dependencies of the keymapper. [H5–H6; S1 §§20, 29]

## 5. Conceptual model

### 5.1 Four representations

**Proposed model, retained in the saved charter:** distinguish observed, desired, proposed, and realized state. Do not force them into one universal record type. [S1 §8]

| Representation | Question answered | Candidate contents | Lifecycle |
|---|---|---|---|
| Observed | What exists and resolves in this context now? | Command, sequence, map identity, source, package provenance, parents, major/minor modes, modal state, remappings, effective binding, relevant precedence | Becomes stale as runtime/context changes |
| Desired | What does the user want? | Grammar, categories, mnemonic rules, preferred/reserved keys, assignments, exclusions, contexts, stability preferences, conflict policy | Human-readable portable configuration |
| Proposed | What would these rules do to this inventory? | Candidates, scores/priorities, rule provenance, conflicts, unclassified commands, assignment diff, unresolved decisions | Reviewable result; does not mutate runtime |
| Realized | What generated configuration was actually applied? | Owned maps/layers, activation conditions, assignments, original bindings, effective results, rollback information | Runtime installation and its observed consequences |

Plain Lisp data was preferred initially: property lists, association lists, hash tables, or structures were all candidates. The exact representation was not selected. [S1 §8.5]

### 5.2 A second, complementary distinction

The queryable-model discussion separated **declared, generated, loaded, and effective** bindings. These labels are not synonyms for the four representations above. [H3]

| Label | Intended meaning |
|---|---|
| Declared | What an authoritative source says should be configured |
| Generated | What a transformation produced |
| Loaded | What has entered the running environment |
| Effective | What actually wins in a particular context |

**Synthesis:** use these as lifecycle/evidence distinctions where useful, without immediately introducing four additional mandatory object types. A generated declaration can be loaded yet shadowed; an observed map can contain a binding that is not currently effective.

### 5.3 Queryable views without duplicated ownership

**Historical request:** allow arbitrary indexed or regrouped views over packages, commands, bindings, modules, documentation, and tags. Colocation in a view should not require physical duplication of the source. Deterministic algorithms, rather than opaque LLM edits, should generate bindings. [H3]

**Proposed elaboration:** stable identities, explicit relationships, faceted views, provenance, source-linked rebuildable indexes, and named edit operations. A command can appear in a package view, grammar view, conflict view, and documentation view while retaining one authoritative declaration. An edit in a derived view should have an explicit target and operation; arbitrary editing of presentation text was not promised as a general inverse transformation. [H3]

**Open:** identity for anonymous maps, persistence of identity across sessions, completeness of an inventory, and representation of incomplete or stale knowledge. A universal cross-package object registry is not required by the later charter. [S1 §§15.7, 28]

## 6. Discovery and runtime inspection

### 6.1 Questions the inspector should answer

1. What command does this sequence execute in the selected buffer, position, and editing state?
2. Which active map supplies the assignment, and what alternatives are shadowed?
3. Does command remapping change the resolved command?
4. Where is the command defined, and what other bindings refer to it?
5. How does the result change with major mode, minor modes, modal state, or multiple-selection context?
6. What was physically typed, what native sequence resulted, and what command ultimately resolved?
7. Which claims are observed, inferred, unavailable, or stale?

These questions come from S1 §9; the explicit evidence-status wording in item 7 combines §§9.3 and 28.1.

### 6.2 Contexts the model must investigate

The charter names global maps, major-mode maps, minor-mode maps, emulation maps, overriding maps, parent maps, text/overlay maps, prefix maps, command remapping, leader/keypad input translations, deferred loading, and transient interaction states. This is an investigation inventory, not a validated total-precedence algorithm. [S1 §9]

Flattening all bindings into one sequence-to-command table would discard distinctions the design explicitly wants to explain. A read-only inventory may include inactive maps, but it must not label every entry as effective.

### 6.3 Historical native API investigation list

The following symbols were named in the saved design. **All API signatures, version compatibility, and suitability are (verify); this report preserves an investigation list rather than supplying an implementation recipe.** [S1 §9.2]

| Investigation area | Symbols named in the source |
|---|---|
| Active maps | `current-active-maps`, `current-minor-mode-maps` |
| Lookup and resolution | `key-binding`, `lookup-key`, `command-remapping` |
| Traversal and inheritance | `map-keymap`, `keymap-parent` |
| Reverse lookup | `where-is-internal` |
| Definitions and origin | `symbol-function`, `symbol-file` |
| Native reference/help | `describe-key`, `describe-bindings`, `where-is` |

### 6.4 Limits of recovered provenance

A runtime map may show that a command is bound to a sequence without explaining the author's mnemonic, semantic category, importance to the user, or historical order of mutations. Additional declarations or instrumentation might recover some missing information, but the design does not authorize inventing it. Command-definition origin and binding-assignment origin should not be conflated. The latter distinction is a synthesis of the charter's provenance limits. [S1 §§9.3, 28.1]

### 6.5 Discovery, caching, and invalidation

**Early proposal:** cache per source map and invalidate on package load, major-mode changes, or relevant context changes. Preserve ordinary Keypad fallback for cases not safely compiled. Dynamic maps and contextual behavior were explicit concerns. [H1]

**Open:** event-driven versus on-demand versus periodic discovery; unloaded-package representation; how to detect arbitrary mutations; what constitutes a complete inventory; and how to identify stale plans. No cache key, invalidation hook set, or concurrency contract was recovered. [S1 §28.2]

**Synthesis for implementation planning:** record the scope and relevant conditions of an observation before treating it as a reusable input. A snapshot should not silently imply continuous synchronization.

## 7. Grammar, classification, and user intent

### 7.1 Grammar responsibilities

The grammar expresses grouping, preferred keys, mnemonic rules, prefixes, explicit assignments, reservations, exclusions, contexts, and conflict decisions. It should not itself perform low-level map mutation. [S1 §§3.5, 10]

### 7.2 Preserved illustrative grammar

This is a transcription of the conceptual choices in S1 §10.1, rendered as tables. **It is not a selected key layout, a verified Hel mapping, or executable syntax.** The root native prefix remains to be chosen after inspecting the selected environment.

| Domain | Preferred key |
|---|---|
| File | `f` |
| Buffer | `b` |
| Project | `p` |
| Search | `s` |
| Window | `w` |
| Major mode | `m` |

| Action | Ordered preferences |
|---|---|
| Find | `f`, `o` |
| Create | `n`, `c` |
| Rename | `r`, `n` |
| Delete | `d`, `x` |
| Inspect | `i`, `h` |

The example preserves existing assignments and uses interactive conflict resolution. Its historical label was `hel-leader-experiment`; that label does not establish a package or API.

### 7.3 Earlier DSL sketches

Conversation recovery returned this grammar shape:

> A binding consists of a leader, a domain, an action, and an optional qualifier.

Two illustrative forms were also recovered:

```lisp
;; Historical sketches only — not executable definitions or approved APIs.
(keymap-profile personal
  ...
  (grammar (sequence leader domain action))
  ...
  (bind magit-status "SPC g g"))

(kitty-keymap-grammar meow-leader
  :prefix "SPC"
  ...
  :conflict-policy 'interactive)
```

The ellipses are part of incomplete recovered examples, not omitted working code. The first appeared in the interactive-workbench proposal; the second in the early Kittymacs/Meow architecture. Neither naming scheme should be treated as selected for a Hel extension. [H1–H2; H5]

### 7.4 Classification sources

The draft allowed classification from command names, existing bindings, package conventions, documentation, explicit package metadata, integration metadata, user-authored rules, and manually approved suggestions. It explicitly allowed partial knowledge: unclassified commands remain inspectable instead of being assigned invented meanings. [S1 §10.2]

**Open:** precedence among user classifications and package metadata, useful classification granularity, and whether classification is a separate module or part of grammar evaluation.

### 7.5 Grammar alternatives

| Candidate representation | Question to investigate |
|---|---|
| Assignment/classification rules | Can a small rule set express the real preferences clearly? |
| Tree of valid sequences | Does prefix structure deserve to be the primary representation? |
| Composable transformations | Can the desired layout be expressed as inspectable steps over inventories? |
| Constraints and optimization | Which restrictions must hold, and which preferences can be ranked? |
| A combination | Which combination is justified by experiments rather than speculative completeness? |

These alternatives were left open in S1 §10.4. Potential future grammars included native Emacs, Hel leader, Evil-oriented, mode/application-specific, mobile/tablet, and accessibility layouts. The source proposed validating one concrete grammar first. [S1 §10.3]

## 8. Candidate generation and assignment stability

### 8.1 Proposed transformation stages

The historical proposals repeatedly separated discovery/normalization, grammar evaluation, candidate generation, conflict resolution, compilation, and activation. Early versions described a registry or intermediate representation; later text warned against making a universal registry a prerequisite. [H1–H3; S1 §§4, 15.7]

| Stage | Intended output | Boundary |
|---|---|---|
| Discover and normalize | Contextual records with known and unknown metadata | Describe what was found |
| Apply grammar | Classifications and candidate sequences | Preserve rule provenance |
| Validate and resolve | Assignments, conflicts, and unresolved decisions | Do not mutate runtime |
| Preview | Differences from current and approved assignments | Make changes inspectable |
| Compile | Native binding constructs and readable output | Keep activation separate |
| Activate and verify | Owned installation plus effective-behavior observations | Distinguish installation from success |
| Persist | Approved portable intent and necessary stable assignments | Explicit save boundary |

### 8.2 Hard and soft constraints

**Earlier proposal:** hard constraints included collisions, reserved keys, maximum sequence length, mandatory assignments, and terminal/prefix conflicts. Soft preferences included mnemonic consistency, ergonomic cost, stability, and sequence length. Context compatibility is also present in the later charter. [H1–H2; S1 §11]

No complete hard/soft taxonomy was adopted. In particular, the term “terminal/prefix conflict” in the recovered summary should not be expanded into a terminal-emulator specification without the original transcript or a new design decision.

### 8.3 Proposed resolution order

S1 §11.1 proposes this order and explicitly says it requires testing:

1. Explicit user decisions.
2. Reserved namespaces.
3. Preservation of existing assignments.
4. Compatibility with active contexts.
5. Grammar preferences.
6. Deterministic fallback candidates.
7. Interactive resolution when ambiguity remains.

**Synthesis:** this list is not a complete contradiction policy. For example, an explicit assignment can itself violate a reservation or collide with another explicit assignment. The implementation must expose that disagreement rather than assume the earlier item silently overrides every later condition. How such cases are resolved remains a design decision.

### 8.4 Preserve four different operations

| Operation | Intended scope |
|---|---|
| Assign new commands | Add assignments without reorganizing approved ones |
| Repair invalid assignments | Address bindings that no longer satisfy applicable constraints |
| Reconsider one group | Reevaluate a selected domain or context |
| Reoptimize a whole grammar | Explicit broad redesign with preview and review |

The later charter treats approved assignments as constraints in ordinary operation. Adding a package should not become an implicit global reoptimization. [S1 §§3.6, 11.2]

### 8.5 Historical scoring sketches

The recovered assistant proposals included the following illustrative expressions:

$$S(c,b)=w_m M+w_s P+w_e E+w_u U-w_l L.$$

$$C(B)=w_m C_{\mathrm{mnemonic}}+w_e C_{\mathrm{ergonomic}}+w_s C_{\mathrm{stability}}+w_c C_{\mathrm{conflict}}.$$

These are **historical sketches, not adopted objectives**. Exact definitions for all terms in the first expression, weights, normalization, tie-breaking, and an operational optimizer were not recovered. The second expression names cost categories, but does not establish their definitions or relative priorities. Neither formula should be implemented by guessing missing semantics. [H1–H2]

The saved charter narrows the initial ambition to an explainable deterministic resolver. Global optimization should follow a working simpler mechanism, if needed. Whether that mechanism is greedy ranked assignment or another strategy remains open. [S1 §§11.3, 28.4]

## 9. Conflict taxonomy

S1 §11 distinguishes eight types. The examples below are **new illustrative examples**, not observed bugs in the user's configuration.

| Type | Source definition | Illustrative diagnostic |
|---|---|---|
| Exact | Two commands have the same sequence in overlapping contexts | Two proposed file actions both receive the same sequence |
| Prefix | A command occupies a sequence another binding needs as a prefix | A command at a proposed leader/domain sequence blocks longer children |
| Shadowing | Another active map takes precedence | A generated assignment is present but an active override wins |
| Remapping | The effective command differs through command remapping | Inspection resolves a different command from the one shown in the source map |
| Modal | Availability or meaning differs across editing states | A proposed key is available in one state but occupied in another |
| Contextual | A conflict occurs only when modes/features coexist | Two locally valid assignments overlap in one combined context |
| Temporal | Loading or mutation invalidates a formerly valid assignment | A deferred package introduces a higher-priority assignment |
| Semantic | A technically valid assignment contradicts the grammar | A command is placed under a domain the user's rules exclude |

**Synthesis:** diagnostics should distinguish a proven conflict from a possible overlap that has not been resolved. The sources do not specify a general decision procedure for arbitrary context predicates. A finite experiment may validate selected contexts without proving universal compatibility.

Resolution views were intended to show competing commands, candidate alternatives, relevant constraints, provenance, and the resulting diff. The exact diagnostic data schema and whether any conflict categories block compilation or only activation remain open.

## 10. Inverse translation and the `hel-keymap` experiment

### 10.1 Original inverse-Meow motivation

**Historical request:** reuse existing package bindings by compiling a leader-oriented native layout instead of manually defining every package integration. Early proposals preserved contextual behavior, layered overrides, provenance, dynamic-map invalidation, and ordinary Keypad fallback. [H1]

The following examples were recovered from an earlier assistant proposal. **They are illustrative historical mappings (verify), not verified Meow or Hel translation rules.**

| Existing sequence | Proposed compiled sequence |
|---|---|
| `C-x C-f` | `SPC x f` |
| `C-x C-s` | `SPC x s` |
| `C-x b` | `SPC x b` |
| `C-x 4 f` | `SPC x 4 f` |
| `M-x` | `SPC m x` |

A separate semantic-assignment example mapped `dired-do-rename`, originally illustrated at `R`, to `SPC m r`. This is a different operation: it uses a desired major-mode/action organization rather than merely translating the original event sequence. The command name and original binding are historical examples (verify). [H2]

### 10.2 December bounded compiler proposal

The recovered `hel-keymap` brief proposed:

1. Discover a selected set of source bindings.
2. Translate using the selected Hel Leader rules.
3. Check duplicates and prefix conflicts.
4. Produce readable sparse native keymaps.
5. Activate through a reversible mechanism.
6. Add contextual generation, live composition, and reverse inspection later if justified.

The conversation referred to “Hel Leader v2” rules (verify). No pinned revision, complete rule table, executable implementation, or validated compatibility matrix was recovered. `hel-keymap` is a proposed name, not a verified existing package. [H5]

The immediate question was whether a runtime state machine was necessary for the first test. The earlier answer proposed a static snapshot compiler without a new runtime dispatcher. That was a bounded design suggestion, not a proof that arbitrary leader translation can always be compiled statically. [H5]

### 10.3 Cases the early design did not assume safe to compile

Recovered caveats covered dynamic or position-dependent bindings, transient/menu behavior, command remapping, keyboard macros, commands that inspect their invoking key sequence, and arbitrary dynamic behavior. They should be investigated or excluded from a bounded experiment instead of flattened into unconditional static assignments. [H1]

This is compatible with the broader charter's ability to inspect remappings and potentially generate native remapping constructs. A broad inspection capability does not establish semantic equivalence for compiling every dynamic source behavior. [S1 §§9, 12]

### 10.4 Three meanings of “bidirectional”

The recovered conversations use “inverse,” “bidirectional compiler,” and “reverse translation” without yielding one complete formal definition. Keep these possible meanings separate:

| Meaning | What the evidence supports | What remains open |
|---|---|---|
| Sequence translation | Relating a physical leader/keypad sequence to a native sequence; generating a native leader layout from source bindings | Ambiguity, collisions, context dependence, and whether an inverse is unique |
| Inspection/generation loop | Discover runtime bindings, edit explicit intent, generate changes, inspect resulting behavior | Exact import/edit/export contracts |
| Source round-trip | Recover declarative intent from edited generated output | Unrestricted conversion is explicitly not promised |

This table is a **synthesis**, not a recovered formal definition. S1 §13.4 specifically warns that arbitrary generated-Elisp edits may not be reconstructible as grammar data. A developer should select the supported meaning before promising bidirectionality.

### 10.5 Hel, leader, collection, and the independent core

The retained direction separates Hel editing state from physical-to-native leader translation. Inspect the actual states and mechanisms at the selected revision rather than borrowing Meow's Keypad state model. Selection highlights, extension previews, point/mark behavior, multiple cursors, and undo belong primarily to the editing integration. [S1 §§15.1, 24; S2 §6]

A recovered assistant comparison described `hel-collection` as modifying package maps with snapshot/restore, in contrast to the proposed owned generated layers. This is an **unverified historical implementation claim (verify)**. It does not establish the current package behavior or select how the new tool should integrate with it. [H4]

## 11. Compilation, activation, verification, and rollback

### 11.1 Native output choices

The draft lists sparse maps, prefix maps, minor-mode maps, emulation maps, context-specific maps, native command remappings, and human-readable Elisp as possible outputs. The correct mechanism depends on required precedence and activation semantics. No universal activation mechanism was selected. All concrete API usage remains (verify). [S1 §12.1]

Generated bindings should remain visible through ordinary Emacs inspection. The workbench should not be required to execute the compiled result; any continuing adapter dependency must be made explicit. [S1 §§3.1, 12]

### 11.2 Lifecycle boundaries

| Operation | Intended effect | Must not be silently implied |
|---|---|---|
| Propose | Produce candidate assignments and diagnostics | Runtime mutation |
| Preview | Show assignment and ownership changes | Applying the changes |
| Compile | Construct native output | Installing it |
| Activate | Enable/install the selected owned configuration | Correct effective behavior or persistence |
| Verify | Compare effective behavior with intended assignments | A proof for untested contexts |
| Persist | Save approved configuration | Saving transient UI state as authority |
| Revert | Remove/reverse owned changes | Reconstructing upstream maps from incomplete observations |

This table organizes S1 §§4.4, 12–14. It is not a finalized transaction API.

### 11.3 Activation requirements proposed in the charter

Ownership, idempotent application, context-aware activation, reversibility, detection of unexpected shadowing, and compatibility with deferred loading were proposed. Successful compilation, successful installation, and correct effective behavior must be distinguished. [S1 §§12.2–12.3]

### 11.4 Rollback and manual changes

Separately owned layers were preferred because disabling them can reveal original bindings without reconstructing an upstream map. The charter explicitly leaves feasibility and limits to experiment. [S1 §12.4]

**Open:** what happens if the user edits a generated map, an upstream package mutates a map during a trial, a temporary map changes precedence, or activation partially fails. **Synthesis:** a prototype should document which objects it owns and which intervening changes it can preserve before claiming reliable rollback. No transactional implementation was recovered.

## 12. Persistence and reproduction

### 12.1 Durable configuration

Persist user-authored grammars, explicit assignments, reserved keys, excluded commands, approved classifications, conflict decisions, contextual preferences, and stable generated assignments where necessary. [S1 §13.1]

Expanded UI sections, search filters, cursor position, ephemeral map identities, unreviewed proposals, and cached runtime inventories should not become authoritative configuration. Some can be saved as convenience state, clearly separated. [S1 §13.2]

### 12.2 Candidate formats and ownership

Readable Elisp, S-expressions, literate Org blocks, generated Elisp with a declarative source, and a versioned data format were candidates. A non-Lisp configuration language was not justified by the sources. [S1 §13.3]

| Ownership question | Historical direction | Unresolved detail |
|---|---|---|
| Rules versus generated maps | User intent is authoritative; maps are compiled artifacts | Exact source/output file split |
| Handwritten overrides | Preserve explicit user choices | Location and precedence contract |
| Stable assignments | Preserve learned bindings where needed | Which assignments must be persisted independently of grammar |
| Generated source edits | Do not promise unrestricted round-trip | Import, reject, or preserve policy |
| Reproduction | Reconstruct under the same relevant conditions | Version/environment recording and migration format |

The broader draft also names distribution defaults, profiles, host configuration, user configuration, project settings, and interactive changes as potential sources. It calls for explicit precedence and ownership but does not select their total ordering. [S1 §20.3]

## 13. Workbench user experience

### 13.1 Inspector and workbench are distinct

An inspector supports browse, search, filter, explain, compare, navigate, source inspection, and provenance inspection. It must remain useful without modification privileges or generation enabled. A workbench adds edit, generate, resolve, preview, validate, apply, revert, and persist. [S1 §14]

### 13.2 Proposed primary views

| View | Intended contents | Primary action |
|---|---|---|
| Binding inventory | Commands, sequences, maps, contexts | Sort, search, and filter |
| Keymap tree | Prefixes and descendants | Explore hierarchical structure |
| Command inspector | Documentation, source, original/generated assignments | Explain and navigate |
| Grammar editor | User rules, classifications, preferences | Change declarative intent |
| Conflict resolver | Competing candidates, constraints, explanations | Record an explicit resolution |
| Diff view | Current, proposed, and previously approved assignments | Review change scope |
| Live test view | Temporary activation and observed behavior | Try and revert a bounded change |

Earlier proposals additionally mentioned dashboards, context views, keyboard-utilization views, profiles, and a dedicated provenance view. These remain optional ideas; no keyboard visualization, profile schema, or dashboard framework was selected. [H1]

### 13.3 End-to-end interaction

The later success scenario was: enable a capability; discover its commands and bindings; inspect source and documentation; apply a grammar; generate candidates; resolve conflicts; test; persist; reproduce elsewhere; later explain why the binding exists. [S1 §30]

**Illustrative worked example — synthesis, not a tested configuration:**

1. Select a small Dired command inventory and inspect its current bindings and contexts.
2. Classify a rename command under a major-mode domain, or leave it unclassified until the user decides.
3. Apply the illustrative `major-mode → m`, `rename → r,n` preferences under a separately chosen prefix.
4. Preserve approved assignments; show an occupied first candidate and a proposed alternative.
5. Record the user's resolution and preview only the affected bindings.
6. Temporarily activate the chosen native layer and inspect what actually wins in the selected context.
7. Revert the trial or explicitly save the approved intent and necessary assignments.

The example illustrates a reviewable loop. It does not choose the prefix, assert that any candidate key is free, or prescribe how the map is installed.

### 13.4 Presentation technologies

Historical candidates were `special-mode`, `tabulated-list-mode`, `magit-section`, `widget.el`, Transient, VUI, native buttons, Embark, and Hyperbole. **Availability, APIs, and suitability are (verify).** The model and transformations should be usable independently of any of these choices. The source favors a simple first interface and adding richer presentation only for demonstrated needs. [S1 §14.4]

## 14. Adapters and semantic navigation

### 14.1 Integration responsibilities

| Integration | Proposed responsibility | Boundary |
|---|---|---|
| Hel | Supply relevant editing-state/context information | Do not absorb selection semantics into binding generation |
| Leader translator | Explain physical input and resulting native sequence | Separate from modal editing state |
| Meow | Optional historical/future modal/keypad integration | No longer the mandatory first adapter |
| which-key | Discovery/hints consistent with relevant bindings | Do not make hint presentation the authoritative model |
| Embark / Consult | Contextual actions, completion, search, or navigation | Optional interfaces over useful underlying data |
| Hyperbole | Navigate meaningful command/key/rule references | Inspection does not imply execution |
| Transient / Casual | Related command/argument menus | Generated menus remain an open possibility |

This table consolidates proposed roles; it is not a compatibility claim. Package APIs and actual adapter seams are (verify). [H1; S1 §§3.7, 15–16]

### 14.2 Actionable documentation

The Hyperbole-related design considered command symbols, key sequences, packages, variables, grammar rules, tests, feature identifiers, Org IDs, and Nix options as meaningful objects. Useful actions included opening definitions, inspecting effective values, finding provenance, opening the workbench, showing bindings, and navigating to related tests or documentation. [S1 §16]

The goal was architectural navigation, not simply executable buttons. Plain documentation must remain understandable without the semantic adapter. Context-sensitive key recognition, project/global HyWiki state, button portability, Org conflicts, and Hel/Koutline interactions were recorded as integration concerns (verify), not resolved compatibility claims. [S1 §16]

### 14.3 Wider queryable-development references

S2 §6 preserves examples to study: advice/hook inspection; Embark prefix traversal and filtering; Hydra indexing; Consult data-derived domains and preview policy; Cape composition; Corfu-to-Consult transfer; Ibuffer metadata grouping; Elfeed tag presentation; Org Babel execution-context integration; Popper display policy; and platform predicates. These are conceptual references, not an installation list. Each package behavior is historical and (verify).

## 15. Candidate module boundaries

The early workbench proposal named many potential modules. The later charter favors small inspectable pieces and extracting shared abstractions only after concrete need. The following groups preserve the proposal without committing to one file per row. [H1–H2; S1 §§4, 21]

| Group | Responsibilities | Intended dependency boundary |
|---|---|---|
| Discovery and context | Maps, bindings, applicable context, runtime observations | Native Emacs plus optional adapters |
| Model and provenance | Records, identities, relationships, known/unknown origin | Independent of UI |
| Grammar and candidates | Classification, rule evaluation, candidate sequences | Data transformations |
| Constraints and resolution | Conflict detection, ranking, explicit decisions | No activation side effects |
| Compiler and activation | Native output, owned installation, verification, rollback | Explicit runtime boundary |
| Persistence, cache, profiles | Durable intent, approved assignments, disposable observations | Separate authority from convenience data |
| Inspector and workbench | Inventory, tree, rules, conflicts, diff, tests | Consume core operations |
| Adapters | Hel/leader/Meow and optional semantic/UI integrations | Depend on core; core does not depend on them |

An early version called the intermediary a registry or IR. A later version called for plain Lisp structures and cautioned against premature consolidation. These are evolution in scope, not proof that a single registry schema has been selected.

### 15.1 Repository and source organization

An independent package need not immediately live in a separate repository. The charter allows independently structured packages inside a monorepo, a later separate repository, or executable files generated from canonical literate sources. Avoid circular dependencies. Choose layout after ownership boundaries become clear. [S1 §21]

Literate sources should explain concepts, implementation, decisions, and experiments. Generate binding inventories, grammar summaries, command indexes, and similar mechanical views. Do not require converting all inherited Helheim files into Org before experimenting. [S1 §18; S2 §7]

## 16. Implementation scopes to compare

**Synthesis:** these alternatives organize the recovered design for a future decision. None is newly approved by this report.

| Scope | Smallest useful deliverable | Explicit limitations to choose | Expansion path |
|---|---|---|---|
| A. Inspector | Explain one sequence and browse a bounded inventory in selected contexts | Supported map kinds, context capture, provenance completeness | Diffing, state comparison, adapters |
| B. Translation compiler | Compile an explicit source inventory through a verified translation rule set into owned native maps | Snapshot scope, unsupported dynamic entries, conflict behavior, adapter dependencies | Contextual regeneration and reverse inspection |
| C. Grammar engine | Generate deterministic proposals for a small classified inventory | Grammar semantics, explicit constraints, stable-assignment contract | Interactive resolution, compilation, persistence |
| D. Full workbench | Combine inspected observations, proposals, trials, and saved intent | No universal compatibility or unrestricted source round-trip | Additional grammars and richer views |

The saved progression suggests read-only inspection first. The later conversation also identifies a small static translation compiler as a worthwhile bounded test. These can inform different experiments; no source requires finishing the entire inspector UI before any compiler experiment. [S1 §22; H5]

### 16.1 Avoid conflating acceptance targets

For A, success is accurate explanation within a stated scope. For B, success is preserved intended behavior for the selected translation cases. For C, success is explainable deterministic proposals respecting chosen constraints. For D, success includes a reliable user-controlled lifecycle. These targets are report synthesis, derived from S1 §§24–25.

## 17. Recovered experimental programme

The charter lists ten experiments. They are optional bounded investigations, not a mandatory project schedule. [S1 §24]

### 17.1 Representation and runtime experiments

| Experiment | Investigate | Success criterion |
|---|---|---|
| E01 Native representation | Sparse/full maps, prefixes, parents, traversal, named/anonymous maps | Explain and reproduce hierarchical sequence representation |
| E02 Effective resolution | Global/local/minor/emulation/overriding maps and remapping | Explain the actual winning command in a controlled setting |
| E03 Hel and leader | Actual states, selection/multiple-cursor context, translation, transitions, major-mode interaction | Inspect state-specific behavior without assuming a universal precedence model |
| E04 Discovery | Dired, Org, Magit, and one simple third-party package as candidates | Produce a useful inventory retaining context and unknown metadata |
| E05 Reversible layers | Candidate native override mechanisms | Observe correct behavior before, during, and after applying/removing generated bindings |

### 17.2 Generation and interaction experiments

| Experiment | Investigate | Success criterion |
|---|---|---|
| E06 Declarative grammar | Small inventory and simple rules | Deterministic proposals with understandable reasons |
| E07 Conflict detection | Exact, prefix, shadowing, modal, deferred-loading examples | Detect and distinguish cases actually observable or predictable |
| E08 Persistence | Readable grammar and explicit decisions | Reconstruct intended assignments in a fresh session under the same relevant conditions |
| E09 Minimal workbench | Inventory, proposals, conflicts in a simple buffer | Make a bounded interactive modification without coupling core logic to UI |
| E10 Semantic adapter | One command/binding exposed through Embark or Hyperbole | Navigate to inspection while preserving subsystem independence |

Package candidates and APIs in these experiments are (verify). No experiment results were recovered in this compilation.

## 18. Invariants and acceptance evidence

The charter calls these **proposed testable invariants**. They reflect established principles but are not evidence that tests already exist. [S1 §25]

### 18.1 Native behavior and configuration

| ID | Invariant | Evidence to collect in a prototype — synthesis |
|---|---|---|
| V01 | Generated bindings are native constructs | Inspect generated maps with ordinary native tooling |
| V02 | Upstream bindings remain recoverable | Compare relevant behavior before a trial and after removing its layer |
| V03 | Disabling a layer preserves unrelated capabilities | Check representative unrelated bindings through the same lifecycle |
| V04 | Unrelated keys are not silently redefined | Compare the scoped assignment diff with the intended change |
| V05 | Effective behavior is checked after activation | Record the winning command in supported contexts |
| V06 | Proposed state does not mutate runtime | Compare scoped observations before and after proposal/preview |
| V07 | Explicit decisions outrank automatic suggestions | Use controlled examples with conflicting preferences and report contradictions |
| V08 | Equivalent relevant inputs yield deterministic proposals | Repeat with controlled inputs and compare outputs, including explanations |

### 18.2 Stability, modularity, and documentation

| ID | Invariant | Evidence to collect in a prototype — synthesis |
|---|---|---|
| V09 | Unrelated changes preserve approved assignments | Add a disjoint command/group and examine assignment changes |
| V10 | Persistence is readable without the UI | Review source and reproduce the bounded configuration independently |
| V11 | Core inspection does not require Kittymacs or modal adapters | Run the supported core scenario without those integrations |
| V12 | Editing and compiled bindings do not require the workbench UI | Exercise the declared runtime dependency boundary |
| V13 | Core transformations do not require presentation or AI | Invoke the same operations through a non-UI path |
| V14 | Generated documentation identifies its source | Inspect exported inventory metadata and context |
| V15 | Intent and observation remain distinguishable | Show a controlled example where configured and effective bindings differ |
| V16 | Decisions remain reviewable and understood | Record rationale, alternatives, verification, and rollback for a bounded change |

The original modularity invariants additionally preserve Helix independence, optional Hyperbole, and optional Nix. These remain deployment boundaries rather than mandatory dependencies of a test suite. [S1 §25]

### 18.3 Particularly valuable edge cases

The following combines recovered concerns into an implementation checklist; the grouping is **synthesis**:

1. An exact collision and a command-versus-prefix collision.
2. A present but shadowed assignment, including a remapped effective command.
3. A binding whose meaning differs across two supported modal or mode contexts.
4. A delayed package load or map mutation that invalidates an observation or proposal.
5. A leader translation that is ambiguous, unsupported, or different from a semantic reassignment.
6. A trial followed by rollback, including an intervening manual change if claimed as supported.
7. Persistence/reload that preserves explicit decisions and learned assignments.
8. Unknown provenance or classification reported as unknown rather than inferred certainty.

No claim of exhaustive coverage is implied. Scope the tests to implemented contracts.

## 19. Open decision register

These questions were deliberately left open in S1 §28 or the recovered discussions. The final column identifies the kind of evidence that would help; it is report synthesis.

### 19.1 Model, discovery, and grammar

| Area | Open decisions | Useful evidence |
|---|---|---|
| Records | Plists, alists, structures, or another form; distinct types versus shared fields | Small records from real maps |
| Identity | Anonymous-map identity; session-local versus durable identity | Discovery/reload experiments |
| Context | Which state matters; how to represent overlap and uncertainty | Controlled mode/state examples |
| Provenance | Observed versus inferred origin; stale/incomplete markers | Cases where source history cannot be recovered |
| Discovery | On demand, events, periodic refresh; unloaded packages; completeness | A bounded inventory and its change triggers |
| Grammar meaning | Rules, trees, transformations, constraints, or a mixture | One real command inventory and desired layout |
| Composition | Combining grammars, contextual exceptions, metadata precedence | Two small overlapping grammars |
| Classification | Useful granularity and precedence of user/package data | Commands that are ambiguous or unclassified |

### 19.2 Assignment, activation, and persistence

| Area | Open decisions | Useful evidence |
|---|---|---|
| Resolver | Greedy/ranked strategy or another algorithm; tie-breaking | Determinism and conflict examples |
| Constraints | Hard versus soft; competing explicit decisions | Contradictory preference cases |
| Stability | Which assignments freeze; repair versus reoptimization | Incremental changes to an approved layout |
| Activation | Native map mechanism per supported context | Before/during/after resolution checks |
| Dynamic behavior | Deferred loads, temporary maps, source mutation | Clearly scoped invalidation experiments |
| Manual changes | Editing generated maps/output; ownership and rollback | A trial with an intervening user edit |
| Persistence | Canonical format; whether generated Elisp is committed; stable assignments | Fresh-session reproduction |
| Evolution | Format migrations and source/output compatibility | A deliberately changed configuration schema |

### 19.3 Integration, presentation, and project boundary

| Area | Open decisions | Useful evidence |
|---|---|---|
| Hel integration | State exposure, leader interface, required upstream changes | Selected-revision source inspection |
| Bidirectionality | Sequence inverse, inspect/generate loop, or limited source round-trip | An explicit example and declared unsupported cases |
| Semantic adapters | Shared object references; optional generated menus | One independently useful integration |
| UI | Minimal inspector; tables versus trees; widget/reactive UI need | Concrete navigation and edit tasks |
| Naming and repository | Independent package boundaries and public name | Ownership/dependency decisions |
| Literate layout | Authoritative source, generated files, documentation placement | One maintained small subsystem |
| Distribution changes | Which Helheim pieces or Hel behavior to change | A specific workflow; avoid broad migration by default |
| First implementation | Inspector, static compiler, grammar engine, or a bounded combination | Maintainer-selected goal and acceptance criteria |

No API, repository layout, solver, UI framework, or release sequence is selected by this report.

## 20. Risks and retained mitigations

### 20.1 Correctness and maintenance

| Risk | Retained mitigation | Source |
|---|---|---|
| Simplified resolution model gives wrong answers | Compare with actual native resolution and controlled examples | S1 §§9, 27 |
| Generated maps diverge from intended behavior | Verify effective behavior after activation | S1 §12 |
| Incomplete provenance becomes invented certainty | Mark unknown/inferred facts and investigate instrumentation separately | S1 §9.3 |
| Derived views become competing sources of truth | Assign ownership; generate mechanical inventories | S1 §§18, 27; H3 |
| Regeneration breaks learned bindings | Preserve approved assignments; explicit reoptimization | S1 §§3.6, 11 |
| Adapter depends on fragile internals | Prefer public interfaces; isolate and test private dependencies when necessary | S1 §27 |
| Unsupported dynamic behavior is compiled incorrectly | Bound the supported subset and preserve/expose unsupported cases | H1; S1 §26 |

### 20.2 Scope and comprehension

| Risk | Retained mitigation | Source |
|---|---|---|
| Framework construction precedes utility | Start with independently useful inspection and experiments | S1 §§4, 27 |
| Universal registry obscures native mechanisms | Extract shared interfaces only from demonstrated needs | S1 §§15.7, 27 |
| UI complexity consumes the project | Keep data/transformations independent; begin with simple views | S1 §14 |
| Everyday work depends on unfinished experiments | Keep editing and the workbench independently usable | S1 §§0, 22 |
| Untracked Hel divergence becomes hard to maintain | Record upstream revision, reason, focused change, checks, rollback | S1 §§19, 27; S2 §7 |
| Code accumulates faster than understanding | Bounded pair-programming changes with human-owned design | S1 §23 |
| Semantic navigation unexpectedly executes actions | Separate inspection and execution; make consequential actions explicit | S1 §16 |

## 21. Developer handoff

### 21.1 Working method retained from the design

The maintainer owns requirements, architecture, semantics, trade-offs, acceptance criteria, and approval. Assistance can locate sources, explain Lisp, construct small experiments, propose alternatives, implement bounded changes, review, and maintain documentation. [S1 §23]

The original loop can be condensed into seven bounded actions:

1. Select one real binding question and an implementation scope.
2. Inspect the relevant native and upstream source at known revisions.
3. Reproduce and explain the behavior with a small experiment.
4. Present consequential alternatives and agree on the boundary.
5. Implement one understandable change.
6. Verify its contract, effective behavior, and rollback where applicable.
7. Record the result and commit the bounded change for review.

Do not combine unrelated representation, algorithm, UI, persistence, activation, and documentation-system changes simply to complete a speculative architecture. [S1 §23.4]

### 21.2 A bounded implementation brief template

The following is a **new synthesis** for turning this reference into a specific request:

| Field | Fill in before implementation |
|---|---|
| User-facing result | One binding question or workflow the experiment will address |
| Supported inputs and contexts | Maps, commands, states, package revisions, and explicit exclusions |
| Chosen design | Record representation, rule meaning, activation boundary, and rationale |
| Ownership | Authoritative user intent, generated output, runtime objects, manual overrides |
| Evidence | Native reference behavior, expected diagnostics, effective-behavior checks |
| Reversibility | How to disable/revert and what intervening changes are supported |
| Deliverable | Inspectable source, focused documentation, relevant tests, reviewable change |
| Open follow-up | Questions intentionally outside this bounded implementation |

### 21.3 Verification before code

This report does not establish the current state of `.emacs.d`, Kittymacs, Hel, Helheim, hel-leader, or hel-collection. It also does not establish that `hel-keymap` exists. Before using historical API names or package behavior, inspect the actual repository and pinned upstream revisions. The report supplies requirements and design history; source inspection supplies implementation facts.

## 22. Sources and recovery limits

### 22.1 Saved primary design documents

| ID | Source | Relevant sections | Evidence status |
|---|---|---|---|
| S1 | Kittymacs-v3.x.md — internal title: *Kittymacs — Architectural Charter and Learning Direction* | §§0–4 direction/charter; §§7–14 keymapper; §§15–16 adapters; §§18, 21–28 documentation, experiments, invariants, risks, open decisions; §§30–32 success and handoff | Read directly; updated 30 November 2026; future architecture remains draft |
| S2 | Architecture-and-design-principles.md — internal title: *Kittymacs — Helix Stage 0 and Incremental Emacs Build* | §§1–2 direction; §5 historical interaction inventory; §§6–9 workbench references, source approach, implementation principles, handoff; §10 audit limitations | Read directly; updated 30 November 2026; implementation choices remain open |

The saved sources take precedence over conflicting older design summaries where they explicitly record a changed direction. Later recovered conversations are identified separately rather than silently rewriting the saved charter.

### 22.2 Recovered conversation evidence

| ID | Discussion identified by content and UTC time | Attribution and limits |
|---|---|---|
| H1 | 28 Nov 2026, 20:08–20:16 — inverse-Meow and interactive-workbench expansion | User requests and earlier assistant proposals recovered; examples and DSL fragments are sketches |
| H2 | 28 Nov, 21:31 through 30 Nov, 17:18 — Kittymacs v4 architecture and charter selection | User emphasis on pair programming and adopted constraints; surrounding mechanism proposals remain drafts |
| H3 | 29 Nov, 04:02–06:37 — deterministic keymaps, queryable views, skeleton design | User request for queryable/reindexable views and algorithmic generation; model elaboration from prior assistant output |
| H4 | 30 Nov, 20:48–20:52 — Helix stage zero, Helheim/Hel adaptation | User change of direction; adapter decomposition proposed by assistant |
| H5 | 1 Dec, 22:31–23:09 — Hel ecosystem analysis and smaller compiler | User interest in one-time native translation; `hel-keymap` name and static compiler brief proposed by assistant |
| H6 | 2 Dec, 01:58 onward — configuration/dependency handoff | Workbench was excluded from that implementation handoff |

These rows describe retrieval evidence; they are not recovered chat titles. No direct chat URL or conversation ID was available. Some retrieval outputs contained inconsistent relative-age labels; this report uses their explicit timestamps and corroborating saved-document chronology, not the relative labels. Exact quotations and a complete transcript were not available for independent review.

### 22.3 What was not found

1. A complete approved grammar DSL, record schema, or public API.
2. Exact definitions/weights for the historical scoring sketches, or a selected solver.
3. A formal bidirectional translation contract or unrestricted source round-trip mechanism.
4. A complete cache/invalidation algorithm or activation/rollback transaction design.
5. A pinned Hel Leader rule table or current upstream compatibility results.
6. A selected UI framework, repository layout, package name, or current implementation status.
7. Source code, commits, PRs, test results, or runtime evidence establishing a completed workbench in this retrieval.

“Not found” describes this recovery, not proof that an implementation or another conversation does not exist.

### 22.4 Scope of consolidation

This document consolidates all recovered **keybinding-workbench-related** material from the two design files and relevant conversation retrievals. The originals also contain broad package inventories, knowledge-management plans, deployment ideas, and distribution work unrelated to the keymapper. Those remain linked reference material rather than being copied into an implementation dependency list. No fresh external documentation research, current repository audit, runtime validation, or package installation was performed for this report.

