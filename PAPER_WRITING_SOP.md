# Human-AI Academic Paper Writing SOP

This document defines the standard workflow for writing, revising, and submitting papers in this workspace. It is designed for the current IJNDI manuscript and should be reused for future papers unless a project-specific reason requires modification.

Core rule: every claim must be connected to one of three sources: literature, experiment evidence, or explicit assumption. Unsupported claims are marked instead of polished.

## 1. Workspace Contract

### 1.1 Canonical Folders

- `参考论文/`: reference papers, style notes, method notes, literature matrices.
- `latex论文/`: LaTeX source, BibTeX, figures, compiled PDF, submission files.
- `RESEARCH_MEMORY.md`: long-term research background and collaboration memory.
- `PAPER_WRITING_SOP.md`: this workflow.
- `paper_workflow/`: recommended folder for intermediate writing artifacts.

### 1.2 Recommended Intermediate Files

Create these files as the project progresses:

- `paper_workflow/00_project_brief.md`
- `paper_workflow/01_style_checklist.md`
- `paper_workflow/02_literature_matrix.md`
- `paper_workflow/03_claim_evidence_map.md`
- `paper_workflow/04_research_questions.md`
- `paper_workflow/05_experiment_inventory.md`
- `paper_workflow/06_section_outline.md`
- `paper_workflow/07_revision_log.md`
- `paper_workflow/08_latex_build_log.md`
- `paper_workflow/09_submission_checklist.md`

### 1.3 Skill and Tool Map

Installed or available skills:

- `pdf`: read reference PDFs, inspect generated PDFs, validate final layout.
- `jupyter-notebook`: organize experiments, recompute statistics, generate tables or plots when raw data is available.
- `security-threat-model`: formalize threat model, attacker capability, assets, assumptions, abuse paths, mitigations, and limitations.
- `security-best-practices`: use only when reviewing code security or implementation security practices in supported languages.
- `notion-research-documentation`: optional long-term research knowledge management if Notion MCP is connected.
- `openai-docs`: use only when paper or experiments involve OpenAI products/APIs and official documentation is needed.

Optional external MCP/services to add later:

- Zotero MCP: reference library, paper metadata, citation management.
- arXiv MCP or Semantic Scholar MCP: literature discovery and citation graph exploration.
- Notion MCP: research diary, paper cards, meeting notes, revision plans.
- GitHub connector: versioned manuscript review, issue tracking, CI for LaTeX builds.

## 2. Global Quality Gates

No manuscript section is considered finished until it passes these gates:

1. **Claim gate:** each major claim has a citation, experiment evidence, or explicit assumption label.
2. **Contribution gate:** each contribution appears in the abstract, introduction, method/results, and conclusion consistently.
3. **Evidence gate:** every reported number can be traced to a figure, table, log, notebook, or summary file.
4. **Citation gate:** every citation key resolves in BibTeX, and every key is used for a specific argumentative purpose.
5. **Style gate:** writing follows target venue style, avoids promotional claims, and uses formal academic tone.
6. **LaTeX gate:** the manuscript compiles without unresolved references or citation failures.
7. **PDF gate:** final PDF has readable figures/tables, no obvious layout defects, and correct front/back matter.

## 3. Full Writing Pipeline

### Stage 0. Project Intake and Scope Lock

**Purpose:** Establish the paper's objective, source files, and boundaries before writing.

**Entry condition:**
- The user has provided a target venue or target audience.
- At least one of the following exists: draft, experiment summary, reference papers, method notes, or LaTeX template.

**AI procedure:**
1. Inspect workspace structure.
2. Identify the authoritative manuscript file, usually `latex论文/main.tex`.
3. Identify venue/style files, reference PDFs, experiment summaries, images, and BibTeX.
4. Build an evidence inventory with four labels:
   - `final`: safe to use in paper.
   - `tentative`: usable but must be confirmed.
   - `missing`: required but unavailable.
   - `conflict`: two files disagree.
5. Create or update `paper_workflow/00_project_brief.md`.

**Human review:**
- Confirm target venue.
- Confirm paper type: article, survey, short paper, technical report, or rebuttal.
- Confirm which experiment results are final.

**Output template:**

```markdown
# Project Brief

## Target Venue

## Paper Type

## Working Title

## One-Sentence Core Claim

## Main Contributions

## Authoritative Files

## Evidence Inventory

## Missing Materials

## Immediate Risks
```

**Exit gate:**
- The paper has a one-sentence core claim and a known authoritative LaTeX file.

### Stage 1. Venue and Style Calibration

**Purpose:** Make the paper look and sound like it belongs in the target venue.

**Inputs:**
- `参考论文/style.yaml`
- IJNDI reference PDFs in `参考论文/`
- `latex论文/ijndi_template.tex`
- `latex论文/main.tex`

**Relevant skill:** `pdf`

**AI procedure:**
1. Extract front matter rules: title, author block, abstract, keywords.
2. Extract section order rules.
3. Extract figure/table rules.
4. Extract citation and reference conventions.
5. Compare current `main.tex` against these rules.
6. Create `paper_workflow/01_style_checklist.md`.

**Output template:**

```markdown
# Venue Style Checklist

## Front Matter
- [ ] Title is specific and technical.
- [ ] Abstract is one paragraph and 150-250 words.
- [ ] Keywords are 3-5 terms separated consistently.

## Structure
- [ ] Introduction follows background -> gap -> method -> contributions -> organization.
- [ ] Method defines notation before use.
- [ ] Results discusses each figure/table.

## Figures and Tables
- [ ] Every figure is referenced before or near appearance.
- [ ] Captions are descriptive.
- [ ] Tables use consistent metric names.

## References
- [ ] Numeric citation style is consistent.
- [ ] BibTeX keys resolve.
```

**Exit gate:**
- The target paper structure is approved before large-scale rewriting.

### Stage 2. Literature Corpus Construction

**Purpose:** Convert PDFs and citation files into a usable argument database.

**Inputs:**
- PDFs in `参考论文/`
- `latex论文/references.bib`
- Any user-provided citation lists or notes.

**Relevant skill:** `pdf`

**Optional services:** Zotero, Semantic Scholar, arXiv.

**AI procedure:**
1. For every key reference, create a paper card.
2. Classify each paper by role:
   - `domain background`
   - `target model/task`
   - `backdoor attack`
   - `spatiotemporal forecasting security`
   - `defense/evaluation`
   - `venue style reference`
3. Extract each paper's problem, method, result, limitation, and how it supports our manuscript.
4. Check whether the paper is already in `references.bib`.
5. Create `paper_workflow/02_literature_matrix.md`.

**Paper card template:**

```markdown
## Citation Key

- Title:
- Year:
- Venue:
- Problem:
- Method:
- Key result:
- Limitation:
- How we use it:
- Suggested sentence:
- BibTeX status:
```

**Exit gate:**
- Every paragraph in Introduction and Related Work has planned citation support.

### Stage 3. Claim-Evidence Map

**Purpose:** Prevent overclaiming and make writing auditable.

**Inputs:**
- `参考论文/PAPER_FRAMEWORK.md`
- `参考论文/Paper_Methodology.md`
- experiment summaries
- result figures
- literature matrix

**Relevant skills:** `pdf`, `jupyter-notebook`

**AI procedure:**
1. Extract all intended claims from draft and notes.
2. Assign each claim a type:
   - `literature-backed`
   - `experiment-backed`
   - `method-definition`
   - `interpretation`
   - `speculation`
3. Link every experiment-backed claim to source files.
4. Mark unsupported claims as `needs evidence`.
5. Create `paper_workflow/03_claim_evidence_map.md`.

**Claim map template:**

```markdown
| Claim ID | Claim | Type | Evidence Source | Target Section | Status |
|---|---|---|---|---|---|
| C1 |  | literature-backed |  | Introduction | ready |
| C2 |  | experiment-backed |  | Results | needs verification |
```

**Exit gate:**
- No major contribution remains unsupported.

### Stage 4. Research Question, Threat Model, and Contribution Lock

**Purpose:** Fix the scientific story before prose polishing.

**Inputs:**
- project brief
- claim-evidence map
- method notes

**Relevant skill:** `security-threat-model`

**AI procedure:**
1. Write 2-4 research questions.
2. Define the task, attacker goal, attacker capability, target system, and evaluation setting.
3. Define what is in scope and out of scope.
4. Rewrite contributions so each one is:
   - specific
   - falsifiable
   - supported by evidence
   - not duplicated by another contribution
5. Create `paper_workflow/04_research_questions.md`.

**Threat model checklist:**

- Asset being protected:
- Attacker access:
- Attacker knowledge:
- Attacker constraints:
- Attack surface:
- Success metric:
- Stealth metric:
- Defender assumptions:
- Out-of-scope capabilities:
- Ethical framing:

**Exit gate:**
- The user approves research questions and contribution wording.

### Stage 5. Experiment Evidence Normalization

**Purpose:** Convert experiment outputs into clean manuscript-ready evidence.

**Inputs:**
- experiment summary folder
- raw logs/tables if available
- `latex论文/结果*.png`
- existing result tables in `main.tex`

**Relevant skill:** `jupyter-notebook`

**AI procedure:**
1. Build `paper_workflow/05_experiment_inventory.md`.
2. Identify all metrics and define them before use.
3. Normalize method names, dataset names, baseline names, and metric names.
4. Check whether every table has:
   - dataset
   - model
   - attack method
   - metric
   - average/seed/CI information if claimed
5. Identify missing values or suspicious inconsistencies.
6. If raw data is available, use a notebook to recompute summary statistics.

**Experiment inventory template:**

```markdown
| Result ID | Dataset | Method | Metric | Source File | Used In | Status |
|---|---|---|---|---|---|---|
| R1 | NYC | TPIA-WA | BC-ASR |  | Table 1 | final |
```

**Exit gate:**
- Every planned figure/table has a known source and purpose.

### Stage 6. Figure and Table Plan

**Purpose:** Decide visual evidence before writing Results.

**Inputs:**
- experiment inventory
- existing figures in `latex论文/`
- venue style checklist

**Relevant skills:** `pdf`, `jupyter-notebook`

**AI procedure:**
1. Classify figures/tables into:
   - framework figure
   - method comparison
   - main result table
   - ablation table
   - sensitivity plot
   - stealth/defense evaluation
   - case study
2. Write a one-sentence purpose for each.
3. Draft captions before final placement.
4. Check whether each figure/table is necessary.

**Figure/table plan template:**

```markdown
| ID | Type | File/Source | Purpose | Target Section | Caption Draft | Status |
|---|---|---|---|---|---|---|
```

**Exit gate:**
- Results section has a complete visual evidence plan.

### Stage 7. Section-Level Outline

**Purpose:** Lock paper architecture before writing paragraphs.

**Recommended structure for this paper:**
1. Introduction
2. Related Work
3. Preliminaries and Threat Model
4. Proposed Method
5. Experimental Setup
6. Results and Analysis
7. Discussion and Limitations
8. Conclusions
9. Author Contributions, Funding, Data Availability, Conflicts of Interest
10. References

**AI procedure:**
1. Create `paper_workflow/06_section_outline.md`.
2. For each section, write paragraph slots.
3. For each paragraph, define:
   - role
   - core sentence
   - evidence/citation
   - required figure/table
   - risk of overclaiming
4. Check flow:
   - Introduction sells the problem and gap.
   - Related Work positions the paper.
   - Preliminaries defines notation and threat model.
   - Method explains the proposed mechanism.
   - Experiments explains reproducibility.
   - Results interprets evidence.
   - Discussion states implications and limits.

**Paragraph outline template:**

```markdown
## Section 1: Introduction

### P1
- Role:
- Core sentence:
- Evidence/citation:
- Must avoid:

### P2
- Role:
- Core sentence:
- Evidence/citation:
- Must avoid:
```

**Exit gate:**
- The user approves the outline before large edits to `main.tex`.

### Stage 8. Drafting Protocol

**Purpose:** Write complete LaTeX sections without losing evidence traceability.

**Inputs:**
- approved outline
- style checklist
- claim-evidence map
- literature matrix
- experiment inventory

**AI procedure:**
1. Draft one section at a time.
2. Preserve LaTeX labels and citation keys when possible.
3. Use placeholders only in explicit form:
   - `TODO_CITE`
   - `TODO_RESULT`
   - `TODO_VERIFY`
4. After each section, run a local self-review:
   - Does each paragraph have one job?
   - Does each claim have support?
   - Are terms defined before use?
   - Does the section duplicate another section?
5. Update `paper_workflow/07_revision_log.md`.

**Human review mode:**
- Review meaning and claims first.
- Grammar polishing comes after scientific structure is stable.

**Exit gate:**
- Full manuscript draft exists and all placeholders are visible.

### Stage 9. Section-Specific Writing Checklists

**Purpose:** Apply different standards to different sections.

#### 9.1 Abstract

- 150-250 words unless venue requires otherwise.
- One paragraph.
- Contains: background, gap, proposed method, main evaluation, key conclusion.
- No citations unless venue style allows.
- No unexplained acronyms.
- No exaggerated adjectives.

#### 9.2 Introduction

Paragraph flow:
1. Application background and importance.
2. Recent progress and why current systems matter.
3. Security gap.
4. Specific technical challenge.
5. Proposed solution.
6. Contributions.
7. Paper organization.

Quality gate:
- Contributions must match actual results.
- The problem must be understandable before method details appear.

#### 9.3 Related Work

Recommended groups:
- Spatiotemporal crime prediction.
- Backdoor attacks on graph/neural systems.
- Security of spatiotemporal forecasting.
- Backdoor defenses and evaluation.

Quality gate:
- Every group ends with a gap statement explaining why our paper is needed.
- Avoid simply listing papers.

#### 9.4 Preliminaries and Threat Model

Must include:
- data representation
- prediction task
- target model or target model family
- attacker objective
- attacker capability
- constraints and out-of-scope assumptions
- evaluation metrics

Quality gate:
- The reader can understand what attack success means before seeing experiments.

#### 9.5 Method

Must include:
- overview figure
- notation
- algorithm steps
- design rationale
- complexity or practical implementation details if relevant

Quality gate:
- Each design choice is motivated by a limitation or requirement.

#### 9.6 Experiments

Must include:
- datasets
- baselines
- implementation details
- metrics
- defense settings if used
- reproducibility details: seeds, splits, poison rates, model settings

Quality gate:
- Another researcher can approximately reproduce the experiment from the section.

#### 9.7 Results and Analysis

Must include:
- main comparison
- ablation
- sensitivity analysis
- stealthiness
- defense evaluation
- negative results if scientifically useful

Quality gate:
- The text explains trends and mechanisms, not only rankings.

#### 9.8 Discussion and Limitations

Must include:
- practical implications
- limitations
- ethical considerations
- future work

Quality gate:
- Claims are honest about dataset, model, attacker, and defense limits.

#### 9.9 Conclusion

Must include:
- concise restatement of problem, method, evidence, and implication.
- no new results.
- no new citations unless unavoidable.

### Stage 10. Citation and Reference Audit

**Purpose:** Make literature use precise and defensible.

**AI procedure:**
1. Find all citation keys in `main.tex`.
2. Check each key exists in `references.bib`.
3. Check every BibTeX entry used in the manuscript has enough metadata.
4. Check citation placement:
   - background claims need citations.
   - method claims about our work usually do not.
   - comparison claims need citations or evidence.
5. Create a citation issue list in `paper_workflow/07_revision_log.md`.

**Exit gate:**
- No unresolved citation keys remain.

### Stage 11. Internal Consistency Audit

**Purpose:** Make the manuscript tell one coherent story.

**AI procedure:**
1. Compare title, abstract, contributions, method names, experiment method names, and conclusion.
2. Check term consistency:
   - attack name
   - dataset names
   - target category
   - metric names
   - baseline names
   - poison rate notation
3. Check whether all equations use defined symbols.
4. Check whether all figures/tables are referenced.
5. Check whether every contribution is evaluated.

**Exit gate:**
- No naming conflicts or contribution-result mismatches remain.

### Stage 12. Results Interpretation and Limitation Pass

**Purpose:** Strengthen scientific credibility.

**Relevant skills:** `jupyter-notebook`, `security-threat-model`

**AI procedure:**
1. For every result table, write:
   - what changes
   - why it likely changes
   - what it implies
   - what it does not prove
2. Explicitly discuss surprising or negative results.
3. Add limitations in separate categories:
   - data limitation
   - model limitation
   - attacker assumption limitation
   - defense limitation
   - metric limitation
   - external validity limitation
4. Ensure ethical framing is responsible: the paper should motivate defenses and awareness, not operational misuse.

**Exit gate:**
- Discussion does not overstate generality.

### Stage 13. LaTeX Build and PDF Review

**Purpose:** Ensure the paper compiles and is readable.

**Relevant skill:** `pdf`

**AI procedure:**
1. Compile from `latex论文/`.
2. Run BibTeX if citations are used.
3. Compile enough times to resolve references.
4. Inspect logs for:
   - undefined references
   - undefined citations
   - missing figures
   - overfull boxes
   - font/package errors
5. Render or inspect the PDF.
6. Create `paper_workflow/08_latex_build_log.md`.

**PDF visual checklist:**
- Title and author block look correct.
- Abstract and keywords fit venue style.
- Equations are not clipped.
- Figures are readable in two-column layout.
- Tables are not too wide.
- Captions are close to figures/tables.
- References render correctly.
- Back matter appears before references if venue requires it.

**Exit gate:**
- Latest PDF is acceptable for human review.

### Stage 14. Supervisor/Coauthor Review Cycle

**Purpose:** Turn feedback into controlled revisions.

**AI procedure:**
1. Convert feedback into atomic revision items.
2. Classify each item:
   - scientific claim
   - experiment
   - citation
   - structure
   - language
   - LaTeX/layout
3. Apply high-impact scientific fixes before language polish.
4. Update `paper_workflow/07_revision_log.md`.

**Revision item template:**

```markdown
| ID | Source | Request | Type | Action | Status |
|---|---|---|---|---|---|
```

**Exit gate:**
- All review items are either resolved or explicitly deferred.

### Stage 15. Submission Package

**Purpose:** Prepare files for journal submission.

**AI procedure:**
1. Check author block, affiliations, corresponding author email.
2. Check funding, data availability, conflicts of interest, acknowledgments.
3. Check file names and figure availability.
4. Check whether source files and PDF are consistent.
5. Prepare a cover letter or editor-facing note if needed.
6. Create `paper_workflow/09_submission_checklist.md`.

**Submission checklist:**

- [ ] Manuscript PDF
- [ ] LaTeX source
- [ ] BibTeX file
- [ ] Figure files
- [ ] Supplementary material, if any
- [ ] Cover letter, if needed
- [ ] Author metadata
- [ ] Funding statement
- [ ] Data availability statement
- [ ] Conflict of interest statement

**Exit gate:**
- The paper can be submitted or sent to a supervisor without known blocking issues.

## 4. Human-AI Collaboration Protocol

### 4.1 Default Division of Labor

AI is responsible for:
- reading local materials
- building outlines and checklists
- drafting and revising LaTeX
- checking citations and consistency
- compiling and reviewing PDF output
- flagging unsupported claims

Human researcher is responsible for:
- approving scientific claims
- confirming final experiment numbers
- deciding target venue and ethical framing
- providing missing experimental evidence
- approving final submission

### 4.2 Stop-and-Ask Conditions

The AI must stop and ask before proceeding when:

- two evidence sources contradict each other and no priority rule exists.
- a major experimental number is missing.
- a claim could materially misrepresent prior work.
- the target attack objective, threat model, or contribution wording is scientifically ambiguous.
- author, funding, or conflict-of-interest information is unknown.

### 4.3 Proceed Conditions

The AI may proceed without asking when:

- the task is style cleanup, citation checking, or LaTeX repair.
- the required information is already present in local files.
- the edit is reversible and does not change scientific meaning.
- the step is creating an intermediate workflow artifact.

## 5. Standard Review Rubrics

### 5.1 Scientific Rigor Rubric

Score each item as `pass`, `minor issue`, or `major issue`.

- Problem is important and specific.
- Gap is real and citation-backed.
- Threat model is explicit.
- Method follows from problem.
- Evaluation matches claims.
- Baselines are fair.
- Metrics are defined.
- Results are not cherry-picked.
- Limitations are honest.

### 5.2 Writing Quality Rubric

- Each paragraph has one function.
- Topic sentence is clear.
- Acronyms are defined.
- Equations are introduced before or immediately after.
- Claims are not inflated.
- Transitions explain why the next section exists.
- Figures and tables are discussed, not merely referenced.

### 5.3 IJNDI Style Rubric

- Title is technical and specific.
- Abstract is compact and single paragraph.
- Keywords are 3-5 terms.
- Section numbering is conventional.
- Captions are descriptive.
- Citations are numeric and consistent.
- Back matter is present.

## 6. Current Project Notes

For the current manuscript:

- Target venue: International Journal of Network Dynamics and Intelligence (IJNDI).
- Main workspace: `C:\Users\light\Desktop\IJNDI`.
- Manuscript folder: `C:\Users\light\Desktop\IJNDI\latex论文`.
- Current draft: `latex论文/main.tex`.
- Existing compiled PDF: `latex论文/main.pdf`.
- Style source: `参考论文/style.yaml`.
- Storyline source: `参考论文/PAPER_FRAMEWORK.md`.
- Method source: `参考论文/Paper_Methodology.md`.

Immediate recommended next step:

1. Create `paper_workflow/`.
2. Execute Stage 0 and Stage 1.
3. Produce `00_project_brief.md` and `01_style_checklist.md`.
4. Review with the user before rewriting the manuscript.

## 7. Reuse Rule for Future Papers

For a new paper, do not start by writing prose. Start from:

1. Stage 0 project brief.
2. Stage 1 venue style checklist.
3. Stage 2 literature matrix.
4. Stage 3 claim-evidence map.
5. Stage 7 paragraph outline.

Only after those artifacts exist should the AI begin large-scale LaTeX drafting.
