# How Aletheia works, and what we found

A teaching guide to the project (Graph2Text AML): the problem, the data, the machinery, and the results. Numbers come from `RESULTS.md`, `PHASE_LOG.md`, `DECISIONS.md` and `docs/results_review_2026-12-14.md`; those files win if this guide drifts.

## Part 1: The problem, the data, and the pipeline

Aletheia (developed as Graph2Text AML; the package is still `g2t_aml`) is a research system with a measuring instrument built in. This part covers its purpose, its data, how the work is staged, and the rules that keep the numbers honest.

### The problem: a reason, not just a score

Classification tells an investigator *that* an account is suspicious, as a score such as 0.87. Explanation tells them *why*. An anti-money-laundering (AML) investigator needs the second. Aletheia drafts the narrative of a Suspicious Activity Report (SAR), the report a financial institution files when it suspects money laundering. A narrative looks like this (README):

> This account received funds from three counterparties previously associated with illicit activity, then dispersed them to nine fresh accounts within 22 hours — a pattern consistent with layering.

Three constraints shape the design:

- **One fabricated fact makes a SAR unfileable,** whatever else it gets right. So faithfulness is scored per narrative, not averaged over claims (D-077).
- **A SAR states suspicion, not guilt.** Calling someone a launderer overclaims (class H7).
- **No corpus exists.** Real SARs are confidential by statute, so no public set of (graph, narrative) pairs exists. The project builds one.

The architecture is a GAT graph encoder (a graph attention network), a fusion projector, and a QLoRA-tuned Llama-3.1-8B (a language model fine-tuned through small adapter layers on a compressed base). The fusion recipe itself is established: at least five published systems use it (AGENTS §1). The contribution is the corpus, a fact layer that runs in both directions, a per-narrative faithfulness metric, a measure of omitted exculpatory facts (H9), and a pre-registered test (Gate 8) of whether fusion beats a shuffled control.

### The two datasets, and why both

**IBM AMLworld** (variant HI-Small) is synthetic and primary, because it has complete ground truth to measure against. It holds 515,088 accounts and 5,078,345 transactions over 17.7 days. Of those transactions, 5,177 are laundering (1 in 981). Each one belongs to one of eight typologies (structural patterns) or to `unclassified`, meaning flagged but in no pattern. Counts below are transactions / streams:

- **Fan-out** (342 / 48): one account sends to many.
- **Fan-in** (318 / 40): many accounts send to one.
- **Gather-scatter** (716 / 51): money gathered from several accounts, then dispersed to several more.
- **Scatter-gather** (626 / 44): money spread to intermediaries, then reconverged in one account.
- **Simple cycle** (287 / 54): money returns to its origin through a loop.
- **Random** (191 / 41): no fixed shape, so the salient facts are totals, timing and counterparties.
- **Bipartite** (263 / 49): two groups of accounts, with transfers between them.
- **Stack** (466 / 43): funds pass through successive layers of accounts.

These one-liners paraphrase the structural fields in `salience.md`, not the source paper. Check the AMLworld paper before quoting a formal definition.

**Elliptic2** is real, anonymised Bitcoin data: about 122,000 labelled subgraphs (slices of the graph) inside a background of roughly 49 million cluster nodes (published figures, not yet measured here). Its unit is a *cluster* of addresses, not an account, and "suspicious" describes where money came from, not a proven offence. It is access-gated, no licence has been located, and **access has not been requested**, so the project treats it as closed.

Each substrate declares which fact families it can support, and generation must respect that (invariant 4; data cards §5):

| Fact family | AMLworld | Elliptic2 |
|---|---|---|
| Timestamps | yes (minute-level) | no |
| Monetary amounts, currencies | yes (15 currencies) | no |
| Bank identity | yes | no |
| Entity types ("mixer", "exchange") | no | no |
| Node labels | per transaction | subgraph-level only |
| Typology ground truth | yes | no |
| Semantic node features | no | no (anonymised) |

AMLworld shows the method can be measured. Elliptic2 would show it survives real, anonymised data.

### The corpus: three tiers, one verifier

With no corpus to borrow, the project builds three tiers:

- **Bronze:** templates render the fact record into text. It is faithful by construction and stylistically flat, so it is the floor every other tier must beat. 15,707 narratives.
- **Silver:** a language model rewrites each Bronze narrative, and the verifier checks every rewrite. A rewrite gets at most two targeted repairs; if it still asserts an unsupported or masked fact, it is discarded and logged. Two teachers from different model families are required, and the code refuses to run with one. *Not built: no API credentials.*
- **Gold:** small, human-written, held out, never trained on. *Not written: no annotator recruited.*

The verifier is the measuring instrument, and it runs in both directions. `extract_facts()` builds a case's record. `check_claim()` checks a narrative's claims against that same record. Silver uses it to gate rewrites, and evaluation uses it to score any system's narratives. Each claim gets one verdict: SUPPORTED (within frozen tolerances), CONTRADICTED (the record disagrees), or UNVERIFIABLE (the record cannot speak to it). Adverse verdicts carry one of nine classes, H1 to H9. H4, H6 and H7 are critical.

```mermaid
flowchart LR
  REC["case_facts record"] --> CHK["check_claim: one verifier"]
  NAR["Claims from Bronze, Silver, Gold or any model"] --> CHK
  CHK --> GATE["Corpus gate: keep, or repair at most twice, then discard"]
  CHK --> EVAL["Evaluation: ZHR and Critical Error Rate"]
```

Read Bronze's numbers with care. Its Zero-Hallucination Rate of 1.0000 is a regression test on the instrument, not an achievement: the templates are faithful by design. The informative figure is H9 = 0.9179. That means 92% of narratives omit a fact that weakens the suspicion they describe, a gap no claim-by-claim check can see.

### The pipeline: fourteen phases

Each phase has an entry script under `scripts/`. Phases 1 to 6 and 10 are CPU-only (AGENTS §4). Status is one of **done**, **built-not-run** (code and tests exist, the run does not), or **blocked** (needs something outside the repo). In the diagram, green is done, amber is built-not-run and red is blocked.

```mermaid
flowchart LR
  subgraph Corpus
    P1["1 Data"] --> P2["2 Splits"] --> P3["3 Facts"] --> P4["4 Bronze"] --> P5["5 Silver"]
    P3 --> P6["6 Gold"]
  end
  subgraph Models
    P7["7 Encoder"] --> P8["8 Fusion"] --> P9["9 Generator"]
  end
  subgraph Measurement
    P10["10 Evaluation"] --> P11["11 Matrix"]
    P12["12 Study"] -.-> P10
    P13["13 Efficiency"]
  end
  P14["14 Release"]
  P2 --> P7
  P4 --> P9
  P5 -.-> P9
  P3 --> P10
  P9 --> P10
  P9 --> P12
  P11 --> P14
  P13 --> P14
  classDef ok fill:#d4edda,stroke:#2e7d32,color:#000
  classDef partial fill:#fff3cd,stroke:#b58900,color:#000
  classDef blocked fill:#f8d7da,stroke:#b71c1c,color:#000
  class P1,P2,P3,P4,P7,P8,P10,P13,P14 ok
  class P9,P11 partial
  class P5,P6,P12 blocked
```

| # | Phase | What it does | Status |
|---|---|---|---|
| 1 | Data | Ingests AMLworld, checksum-verified; reproduces published counts exactly | done (Elliptic2 pending access) |
| 2 | Splits | Freezes temporal train, validation and test cases: 10,932 / 2,028 / 3,196 | done |
| 3 | Facts | One `case_facts` record per case (16,156); schema frozen at 1.0.0 | done |
| 4 | Bronze | Renders 15,707 template narratives, gated by the ten-point harness | done |
| 5 | Silver | Verified LLM rewrites, with repair and discard | blocked: no API credentials; 300-case pilot discarded 94% |
| 6 | Gold | Annotation kit, sampling and ingestion | blocked: no annotator |
| 7 | Encoder | Six graph-encoder arms, three seeds each; GATv2 is primary | done |
| 8 | Fusion | Projector that turns graph embeddings into soft tokens | done (projector trained only inside S1 and A1) |
| 9 | Generator | QLoRA fine-tune of Llama-3.1-8B across arms | built-not-run, except S1 and A1 at seed 42 |
| 10 | Evaluation | Faithfulness (Layer 2) and overlap (Layer 1) scoring | done; Method B agreement and Layer 3 still open |
| 11 | Matrix | The 17-system grid, aggregated into `RESULTS.md` | built-not-run, except 4 real rows |
| 12 | Study | Human metric-validation and decision-setting study | blocked: no ethics approval, no raters |
| 13 | Efficiency | VRAM, throughput, latency and cost | done for 2 of 17 systems |
| 14 | Release | Packaging, verification, quickstart, licence bundles | done; Zenodo DOI and HuggingFace upload open |

**Where the sources disagree.** Resolve these before you quote a number:

- The README banner says zero of 17 systems have been trained. AGENTS §9 records S1 and A1 trained at seed 42, and the Gate 8 pilot answered. This part follows §9; confirm against `RESULTS.md` §4.9.
- AGENTS §4 labels Phases 8, 9 and 11 "untrained" or "not run". §9 reports trained S1 and A1 runs and four matrix rows.
- The README's blocker is a 4 GB GPU against a model needing 24 GB or more. §9's runs used a 16 GB card at batch size 1.
- The 449-record gap between 16,156 fact records and 15,707 narratives is not explained in the files read here.
- The demo's retrained arms use a 15% training subset (D-120), so their numbers are not full-split numbers.

### The ten invariants, in plain language

AGENTS §5 calls these non-negotiable: breaking one silently corrupts the paper.

1. **The fact layer is a measuring instrument.** A bug there moves every headline number, so it needs at least 90% test coverage and an independent oracle, a separately written reference. A round-trip test alone checks a wrong value against itself (D-034).
2. **Splits are temporal and frozen.** Test cases come from a different period than training. Committed ID lists with content hashes stop any run from quietly redrawing them.
3. **Schema versions appear in every derived artifact.** A schema change means regenerating everything downstream.
4. **Nothing may assert a fact its substrate lacks.** Elliptic2 has no amounts or timestamps, so no narrative may state them.
5. **Every run records its provenance:** git commit, resolved config, data hash, seeds and library versions.
6. **Results files are never overwritten.** Each run writes a new timestamped directory.
7. **Nulls and failures are reported.** Positional encodings (+0.002) and focal loss (−0.006) stay in the results as nulls.
8. **No real personal data or identifiers enter the repository,** fixtures included. IDs are synthetic, and a secret scan runs in the release checks.
9. **`case_facts` is frozen at 1.0.0.** Changing any field, type or availability rule invalidates every record and number built from it. It needs a version bump, a DECISIONS entry and regeneration. The version is declared in five places, and one test checks they agree.
10. **Absence is a typed sentinel, never 0 and never a bare None.** "The substrate cannot hold this" differs from "measured, and none exists." Confusing them either punishes a narrative for facts it cannot have, or excuses a real error as unverifiable (D-025).

### Glossary

| Term | Plain meaning |
|---|---|
| **Case** | The subgraph around one focal account, capped at a 48-hour window. The cap keeps about 65% of a stream's transactions, so a case is partial by design. |
| **case_facts** | The frozen JSON record of everything checkable about one case: counts, amounts, timings, labels, typology. |
| **Availability mask** | For each substrate, the fact families that may be asserted. |
| **Unavailable sentinel** | A typed marker meaning "this substrate cannot hold this fact." A check against it returns UNVERIFIABLE. |
| **Measured null** | A bare `None` meaning "we looked, and none exists," such as no cycle in the graph. It is a real comparison, unlike a sentinel. |
| **Verdict** | Per claim: SUPPORTED, CONTRADICTED or UNVERIFIABLE. UNVERIFIABLE is never a softer CONTRADICTED. |
| **Zero-Hallucination Rate (ZHR)** | The share of narratives with no adverse verdict. The headline metric. |
| **Critical Error Rate** | The rate of H4 (attribution), H6 (regulatory) and H7 (guilt) errors, reported separately. |
| **H9** | Omission of an exculpatory fact. The only class found by what a narrative leaves out. |
| **Typology** | AMLworld's laundering pattern label. It means "part of a stream of this typology," not "exhibits it in full." |
| **Temporal split** | Time-separated train, validation and test partitions, committed as files. |
| **Salience list** | The fields an adequate narrative must mention, per typology. Fixed before any narrative existed, so adequacy cannot be fitted to model output. |
| **Bronze / Silver / Gold** | Template, verified LLM rewrite, human-written: the three corpus tiers. |
| **Fusion projector, soft tokens** | The learned map that turns graph embeddings into vectors placed beside the text tokens in the LLM's input. |
| **Gate 8, A1 control** | Gate 8 asks whether fusion beats its own shuffled control. A1 is that control: each graph is swapped for another case's, in a derangement with no fixed points. The seed-42 pilot found S1 and A1 indistinguishable. |
| **AUC-PR** | Area under the precision-recall curve, the encoder's metric. The control with no message passing reaches 0.80, so message passing's margin is about 0.07, not 0.87. |

## Part 2: How the machinery works

The project answers one question: is a generated SAR (suspicious activity report, the filing whose narrative section the model drafts) true of its case? A **case** is a two-hop neighbourhood of transactions around a focal account, cut to a 48-hour window. A **typology** is a laundering pattern type (eight in AMLworld). A **claim** is one checkable statement lifted from a narrative. Unprefixed paths are under `src/g2t_aml/`; "paper" is `docs/paper_draft.md`.

### 1. The fact layer: one ruler, two directions

The fact layer is a measurement instrument. A bug there corrupts every headline number, so it carries at least 90% test coverage and an independent oracle (AGENTS.md §5 item 1).

- **Forward.** `extract_facts` (`facts/extractor.py`) turns a case into a `case_facts` record: entities, motifs, flows, timing, labels, and what the substrate cannot say. The schema is frozen at 1.0.0.
- **Reverse.** `check_claim` (`facts/checkers.py`) checks one claim against that record and returns **SUPPORTED**, **CONTRADICTED** (checkable and conflicting), or **UNVERIFIABLE** (the record cannot adjudicate it, e.g. "registered in Panama" on a substrate with no jurisdictions). Counts must match exactly, and UNVERIFIABLE is never counted as support.

**Worked example** (schematic; real cue rules are `DEFAULT_RULES` in `eval/claim_extraction/deterministic.py`). The narrative says "the subject received funds from 14 distinct counterparties." A cue phrase binds that number to the record's count of distinct inbound counterparties, which is 9. Counts are exact, so the verdict is CONTRADICTED, classed H2 (numeric error). Had the text said "from a large number of counterparties", nothing would bind, and the verdict would be UNVERIFIABLE.

**Why a round trip is not enough.** If a probe takes its claims from the record, a wrong value gets verified against itself. Three injected extractor bugs left the probe at 100% SUPPORTED (AGENTS.md §9 note 7; D-034). The fix is `tests/oracle.py`, which derives expected facts without importing `g2t_aml.facts`.

Absence is typed: an unsupported fact family gets an `Unavailable` sentinel with a reason, while a measured null ("no cycle exists") stays `None` (`facts/schema.py`).

### 2. Bronze, Silver, and the verify-repair loop

**Bronze** is deterministic. Templates (`corpus/bronze/renderer.py`) write a four-part SAR: subject and scope, activity observed, pattern and typology, basis and action. Each number is formatted inside the checker's tolerance and tagged with its source field. Claims are parsed back from the rendered text, not copied from the record: `format_money` writes `482,300 US Dollar`, and `parse_money` reads back `(482300.0, "US Dollar")`. A formatter that dropped a factor of 1,000 would yield a CONTRADICTED claim (`corpus/bronze/format.py`). Bronze is faithful by construction, so its weakness is omission (§5, H9).

**Silver** is verified rewriting of Bronze. A *teacher* is the LLM that rewrites the text. Two teachers, a frontier API model and an open-weights model, are assigned deterministically and balanced across typology and split. The rewriter sees the fact record and Bronze text, never the raw graph (`corpus/silver/prompts.py`). The loop is in `corpus/silver/generate.py`:

```mermaid
flowchart LR
  A["Bronze text + fact record"] --> B["Teacher rewrite"]
  B --> C["Canonicalise"]
  C --> D["Extract claims"]
  D --> E{"0 contradicted, unverifiable <= 0.05?"}
  E -- yes --> F["Quality filter"] --> G["Silver record"]
  E -- "no, attempt < 2" --> H["Targeted repair"] --> D
  E -- "no, attempts used" --> I["Discard + log reasons"]
```

Claim extraction is exact. A leftover quantity that matches no Bronze slot becomes a claim naming no field, so it is UNVERIFIABLE; silence would let an invented figure raise the supported rate (`silver/claim_extraction.py`). A quality filter (`silver/quality.py`) drops degenerate text and near-verbatim copies of Bronze, which are faithful yet add nothing. The 0.05 unverifiable budget is fixed, not tuned to cut discards. The discard log is a deliverable: it records violations that repair cannot fix.

| Tier | Status (AGENTS.md §9; paper §3.4) |
|---|---|
| Bronze | Built: 15,707 narratives |
| Silver | Pipeline built; full run blocked on API credentials; a 300-case substitute-teacher pilot discarded 94% |
| Gold (human references) | Sample reserved; no narrative written; no annotator recruited |

### 3. The graph encoder and model_signal

The encoder turns each case subgraph into node vectors and `k` pooled tokens. Six arms (`models/encoder/arms.py`) share the input projection, edge encoder, attention pooling and heads. They differ only in **message passing**, where each node updates its vector from its neighbours. `gatv2` is primary. `gin` (paper §3.5 calls it GINE), `sage`, `gcn` and `graph_transformer` are comparators. `mlp` has no message passing at all. It is the key control: if it matches the GAT, topology adds nothing beyond node-local summaries.

Checkpoints are selected on validation AUC-PR (area under the precision–recall curve), because ROC-AUC flatters heavily imbalanced data. Validation is used only for selection; it has no fan-in, gather-scatter or scatter-gather cases, so per-typology numbers come from test. Intervals are bootstrap over cases, with the same resample for every arm (`encoder/train.py`, `metrics.py`). Node features come from each case's own edges, and no label-derived column is read (`encoder/features.py`). Standard message passing cannot tell a 6-cycle from two 3-cycles, so positional encodings are added (`positional.py`).

**model_signal write-back.** The encoder's risk score is written into the fact record's `model_signal` field by `scripts/07b_score_cases.py` (`encoder/__init__.py`). The encoder trains first on a supervised objective, so a null fusion result cannot be blamed on a weak encoder.

### 4. Fusion, the generator and the controls

A **soft token** is a vector placed where a word would go in the model's input, but it is not a word. The **projector** is a small learned map from graph vectors into the language model's embedding space.

```mermaid
flowchart LR
  G["Case subgraph"] --> E["GATv2 encoder: k pooled tokens"]
  E --> P["Projector (fp32) + gate"]
  P --> T["Soft tokens"]
  F["Serialised facts + instruction"] --> L["Llama-3.1-8B: 4-bit base + LoRA"]
  T --> L
  L --> N["Narrative"] --> K["Checker"]
```

- **F1** projects and splices with no gate: the G-Retriever-style baseline (B8).
- **F2** adds a learned sigmoid gate per token, bounded to (0, 1). It is the primary arm (S1, S2).
- **A1** is S1 with each narrative paired against another case's graph tokens (`fusion/control.py`).

The projector stays in 32-bit precision (fp32), because quantised it trains for hours and emits noise. Its output is scaled to the base model's embedding magnitude (`fusion/base.py`).

The generator is Llama-3.1-8B, with base weights frozen in 4-bit (nf4) and small trainable **LoRA** adapters on top (`generator/model.py`). vLLM is not used, because its fast paths key on token ids and cannot splice embeddings mid-prompt (`generator/inference.py`). Loss covers the completion only (`generator/prompts.py`).

**Three learning rates** (D-070): LoRA 2×10⁻⁴, projector 10⁻³, encoder 10⁻⁵ if unfrozen. The projector starts random and must travel into the embedding distribution. At the adapters' rate, they converge while the projector is still in transit, and the model learns from text alone: a healthy loss curve and S1 ≈ A1 (`generator/train.py`). A 20-example, 100-step overfit check gates full runs.

**The A1 derangement.** A random permutation can leave a case with its own graph; at batch size 2 it returns the identity half the time. A derangement has no fixed points. Two controls exist (`generator/callbacks.py`): a within-run shuffle, which is an early warning, and A1, a separately trained model on deranged pairs.

**Gate 8**, the go/no-go test for fusion, asks whether the correct graph changes a faithful narrative. It compares the S1–A1 gap in the probe's supported rate (ten fixed cases) at aligned steps, against a 0.02 indistinguishability tolerance, read alongside the gate value, soft-token attention relative to uniform, and a foreign-graph test (paper §3.6; D-114). The seed-42 pilot was indistinguishable: gate 0.62, soft tokens about 1/20 of uniform attention (AGENTS.md §9). It is one seed, and a flipped sign is a finding, not noise (D-100).

The **guard** is a separate deployed system: four candidates at temperature 0.6, scored on contradiction, coverage and unverifiable rate, one constrained repair, then a warning block if still contradicted (`generator/guard.py`). Its numbers never stand in for the raw model's.

### 5. Evaluation: three layers, two extractors

**Layer 2 (faithfulness) leads.** The headline is the **Zero-Hallucination Rate (ZHR)**: the share of narratives with no contradicted claim, scored per narrative because one fabricated fact makes a SAR unfileable. Unverifiable claims do not fail it, and a narrative with no claims scores perfect, so claimless narratives are reported beside ZHR (paper §3.7; D-077). **Coverage** is the share of required salient fields stated correctly; a contradicted mention earns nothing (`eval/layer2_faithfulness.py`). The taxonomy (`facts/taxonomy.py`) runs H1 (entity fabrication) to H9 (omission). H4, H6 and H7 are Critical and reported as their own rate.

**H9** has no claim to point at, so it is detected by absence: `omissions()` fires only when the record holds a listed exculpatory fact and the narrative is silent (`eval/taxonomy_scorer.py`). Bronze never states the licit counterparty count, so 92% of its narratives omit an exculpatory fact (AGENTS.md §9 note 24). ZHR cannot show a trained system beating the template here, since the template is faithful by construction.

**Layer 1** (surface overlap) is secondary and scored against Gold only. It also scores Bronze, and flags a competitive template score as a sign the metrics cannot tell template from system (`eval/layer1_automatic.py`). **Layer 3** (human validation) is built but has not run. It correlates each metric with human ratings, Spearman first, and was written before any rating existed (`eval/metric_validation.py`). No rater has been recruited (paper §3.8).

**Two extractors** turn narratives into claims:

- **Method A** (`eval/claim_extraction/deterministic.py`) reuses Silver's slot alignment, adds cue rules and calls the shared checker. It is fast enough to run at every checkpoint. Cues can sharpen a verdict but never soften one (D-076).
- **Method B** (`eval/claim_extraction/llm_based.py`) has an LLM split the narrative into atomic claims without seeing the record, then judges them against the serialised record. It never calls `check_claim`, and it runs on a sample.

**Why κ is the validation.** Two extractors sharing machinery would agree by construction, so their agreement would measure nothing. As the module puts it, a metric validated against nothing "is a number with a method section." Cohen's κ (agreement corrected for chance) runs on a 300-case sample (`claim_extraction/agreement.py`) in three forms:

| κ | Compares | Blind spot |
|---|---|---|
| Verdict | Labels on claims both methods found | Claims only one method found |
| Boundary | Words each marks as claim text | Agreement on what both see, while looking at different things |
| Decision | Whether a narrative holds any contradiction | Disagreements that do not flip the decision |

κ does not certify the checker, which Method A still calls; the oracle and golden-file tests calibrate it. And κ is **not yet measured**, because Method B needs API credentials (AGENTS.md §9). A substitute-judge κ was reported, but segmentation mismatch means it cannot count as validation (paper §3.7). Method A also misses some negated errors; a supplementary ZHR column gives a lower bound (D-123).

### 6. Common traps (from AGENTS.md)

1. **Degree.** Count distinct in-case counterparties. The node table's `in_degree` and `out_degree` total the whole 515,088-account graph (§9 note 8).
2. **Round trips.** A probe that reads its claims from the record verifies itself. Calibrate against the oracle (§9 note 7).
3. **Currencies.** Never sum across them. HI-Small has 15 currencies and 72,170 cross-currency transactions, with no exchange rates (§9 note 9).
4. **Timestamps.** `datetime.timestamp()` reads naive UTC as local time and silently shifts windows. Use `case_extraction.to_micros` (§9 note 3).
5. **Regenerating Bronze.** Once `model_signal` is populated, regeneration pushes the encoder's own score into the B7 baseline, and nothing fails (§9 note 20).
6. **Sampling parameters.** Current frontier Claude models reject `temperature` and `top_p` with HTTP 400, so omit them for those teachers (§9 note 13; D-045).

## Part 3: What we found (results)

### The headline

The project asked whether a graph helps a language model write faithful Suspicious Activity Reports (SARs), the narratives banks file with regulators. At the pre-registered test it does not: the verdict is "indistinguishable". The project log says: "There is no architecture contribution. The paper pivots to the dataset and evaluation framework" (PROGRESS.md, 2026-10-15; RESULTS §6 item 14). The contribution is the **corpus** and the **evaluation framework**.

At full training the model is faithful: its Zero-Hallucination Rate (ZHR), the share of narratives with no claim contradicted by the record, is 0.979. But a model given no graph does about as well, and the template that generated its training narratives scores 1.000 (RESULTS §6 items 14–15).

### The encoder: what graph structure buys

The encoder is a graph attention network (GATv2) that scores each case as suspicious or not. Quality is AUC-PR, the area under the precision-recall curve. A random ranker scores about the positive share: 15.9% on this test split, against a realistic 7.3% stream that has never been measured (review E4).

| AUC-PR | Phase 7, 3 seeds | Replication, 2026-10-05 | Reading |
|---|---:|---:|---|
| GATv2 (primary) | 0.872 ± 0.014 | 0.857 | every generator uses it |
| MLP, no message passing | 0.802 ± 0.041 | 0.797 | no graph at all |
| GATv2 minus MLP | +0.070 | +0.0605 | gate passed both times |
| Graph transformer | 0.888 ± 0.019 | 0.896 | replication: +0.038 over GATv2, significant at every seed |
| GIN | 0.880 ± 0.006 | 0.861 | out-scores GATv2, not significantly (Phase 7) |
| Remove edge features | −0.114 | −0.092 | significant; features kept |
| Positional encodings | +0.002 | −0.005 | null; kept (D-066; §4.6) |
| Focal minus weighted BCE | −0.006 | −0.017 | null; focal kept (D-065) |

- **The MLP is the real bar.** Review §1 shows the "+0.07 from graph structure" really measures edge attributes: zero them and GATv2 falls to 0.758, below the MLP's 0.802.
- **One conclusion changed.** The replication puts the graph transformer ahead of GATv2 at every seed (D-113); RESULTS §4.5 still says "not significant". GATv2 stays primary (D-064), though review E5 says the replication triggers D-064's own rule.

### Bronze: the template corpus

Bronze renders each case as a fact record, then a template turns the record into a narrative. Of 16,156 split cases, 448 have fewer than two nodes and are excluded, and one near-duplicate is dropped. That leaves 15,707 narratives: 10,488 train, 2,027 validation, 3,192 test (RESULTS §4.11). All 296,196 claims score SUPPORTED (§4.1). That tests the scorer, not a model: Bronze is faithful by construction.

The finding that matters is H9, omission of exculpatory facts (facts that clear the subject). The templates never state the licit counterparty count or whether the focal account is illicit, and they mention a burst only when one is detected. So a narrative about a clean subject never says the subject is clean. Result: 92% of Bronze narratives omit at least one such fact (H9 = 0.918; 0.903 on test). The harness found this, not inspection (§4.2). Every trained arm inherits it: B1, B2, S1 and A1 all score 0.903 on the same 2,882 cases (§6 item 16).

### Gate 8: does the graph change the answer?

Gate 8 is the pre-registered test. S1 receives the real graph as 16 **soft tokens**, learned vectors that carry the graph into the language model. A1 receives another case's graph, a "deranged" control. Both get the same facts. The **probe** is the share of probe claims the checker marks SUPPORTED, read at six aligned training steps. A gap under 0.02 is "indistinguishable": the real graph cannot be told from a wrong one at that resolution. That is not proof that graphs are useless.

```mermaid
flowchart LR
    F[Same serialised facts] --> S1[S1: real graph tokens]
    F --> A1[A1: another case's graph tokens]
    S1 --> P[Probe: share of claims SUPPORTED, six steps]
    A1 --> P
    P --> V[Gap under 0.02: indistinguishable]
```

Seed 42 only (†), 3,192 test cases:

| Measure | B1 template | S1, real graph | A1, wrong graph |
|---|---:|---:|---:|
| Probe supported rate | — | 0.99487 | 0.99490 |
| ZHR, 95% CI | 1.000 | 0.979 [0.974, 0.984] | 0.9715 [0.9655, 0.9771] |
| Coverage (recall: share of salient facts stated) | 0.853 | 0.766 | 0.778 |
| Fact F1 (precision and coverage combined) | 0.920 | 0.859 | 0.867 |
| H9, omitted exculpatory fact | 0.903 | 0.903 | 0.903 |

- **Attention is small.** Soft tokens get 0.0006–0.0010 of attention, against 0.017–0.019 if spread evenly: about one twentieth. The fusion gate, the graph's share of the signal, goes from 0.62 to 0.619 (§4.9).
- **Wrong graph.** A1 minus S1 on the same cases is ZHR −0.0075 [−0.0138, −0.0016] and coverage +0.0114: tiny but real. The wrong graph is slightly less faithful and slightly more complete.
- **No graph.** B7, fine-tuned on the same facts with no graph, is level with S1 at seed 42 (ZHR −0.0025, interval spanning zero) and 0.0194 ahead at seed 1337 (§4.10). Untuned Llama (B6†) reaches ZHR 0.650 with a 12% critical-error rate; fine-tuned B7 reaches 0.9765. Fine-tuning on facts does the work; the graph adds nothing measurable.
- **Ceiling.** Under the frozen v1 instrument, coverage cannot exceed about 0.855: the focal entity's ID is required but never scored (review, first finding).
- **Incomplete.** Seed 2024 also reads indistinguishable (probe difference −0.00524). Seed 1337 was not run: A1 failed its overfit check (D-119). The pilot's JSON is missing from the local tree (review P0).

**The 15% sprint** retrained the arms on 1,573 of 10,488 train records and scored 100 test cases (§4.11). Three-seed Method A ZHR, mean (sd): S1 0.897 (0.015), A1 0.850 (0.020), B7 0.887 (0.031). Probes read indistinguishable at all three seeds, but each rests on one logged step and 10 validation cases: weak evidence. With the negation sweep (D-123), S1 is 0.850 and B7 0.857: level.

### Efficiency: three numbers to carry forward

Measured on a 4 GB RTX 2050 laptop (Intel i5-12450H, 7 GB RAM): two of 17 systems, B1 (template) and B2 (GATv2 plus template), 100 runs each (§4.8). The 8B arms trained on a 16 GB RTX A4000 (D-105); their weights (4.5–5.6 GB at 4-bit) exceed the 4 GB laptop card, and their latency was never measured. Run-to-run spread reaches 2x, so read orders of magnitude.

1. **Case extraction dominates.** B1's mean latency is 8.1 ms (p50 5.4 ms). Extracting the case from the graph is 5.82 ms of that (72%); rendering the narrative is 18%. Every row pays it (RESULTS §6 item 12).
2. **Guard verification costs 1.90 ms** for four candidates, a model-independent stage mean. The four generations the guard requests are excluded. Do not subtract the guard-on and guard-off columns: run noise is larger than the difference (deployability.md §4).
3. **About 2,300 narratives a month breaks even.** Against the frontier API at USD 22.65 per 1,000 narratives, a USD 2,500 CPU box amortised over four years pays for itself at roughly that volume. The API figure is an estimate from list prices and measured token counts. This compares cost, not quality. Measured local costs are USD 0.00038 (B1) and 0.00080 (B2) per 1,000.

### What failed or is blocked

- **Silver pilot: 94% discarded.** On 300 pilot cases, Silver (the LLM-rewritten tier) discarded 0.973 of Haiku's drafts and 0.907 of Terra's, against a 0.15 ceiling (§4.12). 282 discards failed the salience gate (state 95% of the salient facts), 103 on salience alone. Repairs recovered 13 of 295 attempts; 2 of the 18 kept fail the harness. The full-size run was not made.
- **Method A/B κ = 0.079 ("slight").** Method B is Haiku splitting narratives into claims and judging each; Method A is the deterministic checker. κ (Cohen's kappa) measures agreement beyond chance: 0.079 over 886 matched claims. Raw agreement is 0.771 against 0.751 by chance, because 868 of 886 claims are labelled supported (the prevalence paradox). Haiku is also the Silver teacher (review). This is not a validation.
- **Method A cue defects (D-122).** In an audit of B3h's first 30 cases, 72 of 97 contradictions are checker artifacts: 63 from typology names inside negated lists, 6 from a currency cue. None are independently identified model errors. Counting only the 25 H6 findings, B3h's ZHR on those 30 cases would be about 0.20 [INFERENCE]. Reported, not fixed.
- **Negation blind spot.** S1 writes "assigns no laundering typology" on 9 cases that have one, and "no flagged transaction" on 5 cases with an illicit transaction. Bronze never does either. Counting these, the sprint's ZHR falls from 0.91 to 0.79 for S1 and from 0.92 to 0.88 for B7 (seed 42; §4.11). Every trained-arm Method A ZHR is therefore an upper bound (§4.12.1).
- **S2, graph only: ZHR 0.000,** with H1 (fabrication) at 1.000. The review calls the task impossible as specified, so it says nothing about graph tokens.
- **Substitute API rows.** B3h, B4h and B5h stand in for frontier baselines B3–B5, which need credentials. On Haiku 5.5 they score ZHR 0.000, 0.180 and 0.170 on 100 cases.
- **Failed runs.** Seven runs failed when the user stopped the matrix on 2026-11-17: six overfit checks (a small-set memorisation test) and one out-of-memory decode. Fixes are stub-tested, not run (D-119). A6 (Qwen3-8B) cannot load under the pinned transformers 4.45.2; a substitute awaits your decision (D-115).
- **Not built.** Gold has 0 narratives, so BLEU, ROUGE, METEOR and BERTScore are NOT MEASURED (§5). The Phase 12 human study is built but not run, and ethics approval has not been applied for (4–8 weeks). Elliptic2 access has not been requested.

### Where things stand

| Status | What |
|---|---|
| **Established** (measured, stated regime) | Bronze and H9; encoder ranking and edge-feature effect; Gate 8 indistinguishable at both regimes; soft tokens at about 1/20 of uniform attention; no-graph model level with graph model; Method A blind spots; Phase 13 for B1 and B2 |
| **Pending** (declared or fixed, not run) | A1 full-regime seed 1337 and the other failed runs (D-119); the missing Gate 8 pilot artifact; P0 document corrections, including the structural probe 0.33 → 0.31 |
| **Blocked** (money, people or access) | API arms B3–B5 and API-scale Silver (credentials and spend); Gold (annotators); Phase 12 (ethics approval); Elliptic2 (access request); A6 (substitute awaiting your decision); GPU time (~4 h overfit check, ~20 h training, ~13 h decode per 8B arm-seed) |

Next steps, following the review's roadmap (review §5):

1. **P0, CPU only, about 1–2 days.** Correct the documents. Fix five bugs: the schedule horizon, the causal attention baseline, shuffle statistics, `modules_to_save`, and `compare_arms` reading only final rows. Add instrument v1.1 as a parallel report; frozen v1 stays the headline.
2. **P1, a little GPU, about 1–2 days.** Bronze-v2 with a disclosure template (B1′); token-collapse and graph-swap diagnostics; a fairer encoder search on the realistic 7.3% stream.
3. **P2, GPU, about 3–5 days.** G1 (S3, B7′, A1′) with two-stage training (G2), testing whether graph tokens can carry structure the text lacks; a delexicalised arm (N1); a guarded A5; a repaired graph-only arm (S2′).
4. **P3, people and access.** Rebuild Silver with the fixed verifier, recruit Gold annotators, run the human study, request Elliptic2.

Decisions for you: approve instrument v1.1 as a parallel report; approve Bronze-v2, which needs a DECISIONS entry (review invariant 20); set the P2 GPU budget.
