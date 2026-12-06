# Method

MecCog Step 1 submission.

- **Team:** Groovy
- **Hypothesis:** H5, APOE4 lipid disruption and late endosome/lysosome function. "In some types of non-Alzheimer's, non-aged human brain cells, APOE4 disruption of lipid metabolism, compared with APOE3, results in impaired late endosome/lysosome function."
- **Starting reference:** Lee et al., Cell Reports 2023 (PMID 37777962)
- **Built:** 2026-12-06

---

## 1. Who did the work

A person and agents (`both`). One human team leader set the task, the scope and the rules. They hold every decision that changes a value, and the final hand-check.

One orchestrating agent did the following:
- ran the searches and the title/abstract screen;
- fetched full text and set the directness rules;
- checked every row mechanically and assembled the workbook.

Sub-agents did two jobs:
- **Screening and extraction.** Two sub-agents screened abstracts. Nine extraction sub-agents each took a batch of papers and wrote the rows, working from the stored full text and the figure images.
- **Blind review.** Three referee sub-agents re-coded all 178 findings without seeing the extractors' values (section 5).

## 2. Model and version

Method sheet value: `claude-opus-5-5; claude-opus-5`.

These were measured from the stored transcripts (`jq '.message.model'` over the session file and every sub-agent file), not recalled:

- **Orchestrator:** `claude-opus-5-5` (Anthropic) for every assistant message, from 2026-12-06 20:06 UTC to the end of the build.
- **Sub-agents** (screening, extraction, referees): these ran on **both** `claude-opus-5-5` and `claude-opus-5`. In most sub-agent transcripts the two models appear in the same run. `claude-opus-5` messages appear between 20:15 and 21:08 UTC, and `claude-opus-5-5` messages run through the whole window.
  - Five of the 14 sub-agents were entirely `claude-opus-5-5`.
  - The others were mixed, with up to ~81% of their messages on `claude-opus-5`.
  - The three blind-review referees started at 20:52 UTC. One was entirely `claude-opus-5-5`; the other two were mostly `claude-opus-5-5`, with a minority of messages on `claude-opus-5`.
  - One sub-agent transcript also holds a single `<synthetic>` entry, which the harness writes itself; it is not a model, so it is not listed.

  Sub-agents were spawned without a model override, so they would inherit the session's model. The transcripts show that inheritance did not hold for every message, which is why both models are listed. Message counts are not quoted, because they change if the session continues; the time window is the fixed fact.

Everything ran in Claude Code (the desktop app). The scripts (`assemble.py`, `check_rows.py`, `state.py`, `hand_check_sample.py`, `pm.py`, `epmc.py`, `totext.py`, `citers.py`) were written for this team's H1–H4 submissions and re-pointed at H5. `lipfilter.py` and `fetch_ft.py` were written for this submission.

## 3. How papers were found

All searching ran on 2026-12-06. Every screened record is logged with a decision and a reason in `state/ledger.jsonl` in the work folder: **4,476 unique records, each with a decision**.

**Sources:**

- **PubMed (NCBI E-utilities)**, 5 boolean queries returning 105 / 240 / 175 / 72 / 34 records, with retmax 2000 (no query reached it). Each query pairs an APOE4 or apoE-isoform term with lipid terms (cholesterol, lipid droplets, BMP, lipidome, NPC1) and/or late endosome, lysosome or autophagy terms.
- **Europe PMC full-text search**, 2 queries (3,824 and 1,211 hits), run uncapped. The first run capped at 3,000; it was re-run with a higher limit and the full count used.
- **Forward citations and backward references of the starting reference** (Lee 2023) through Europe PMC: 92 citing and 44 cited records.

**Screening.** Titles and abstracts were fetched for every record: 4,287 from PubMed and 189 preprint or PMC-only records from Europe PMC. They were run through `scripts/lipfilter.py`, a regex filter that asks three separate questions:
- does the text name an APOE4 isoform or genotype?
- does it discuss lipid metabolism?
- does it discuss late endosome, lysosome or autophagy?

A record passes when it names an isoform and at least one of the other two. The filter has a `--selftest` with 5 positive controls (including the starting reference's own title) and 3 negative controls, one of which is "the E4 ubiquitin ligase UBE4B", so it can return "no".

- 442 primary-research records passed (153 reviews passed and were set aside).
- Their titles were read, and 114 abstracts were read in full by two screening sub-agents.
- 86 were kept for full text. After triage, 47 went to full-text screen and 44 were kept.

The largest exclusion classes were amyloid-beta or tau load with no lipid or lysosome readout, plasma-lipid epidemiology, and reviews.

## 4. How full text was obtained

- **Europe PMC `fullTextXML`, then NCBI efetch `db=pmc`** (`fetch_ft.py`; a response under 2 kB or without a `<body>` counts as a failure, not a success): 65 of 71 attempts returned real text. 34 of the 44 kept papers were read this way.
- **Browser (Chrome) or this team's earlier work folders**: 6 papers. These include the **starting reference**, which is Cloudflare-blocked to scripted fetches; doi.org redirects to a challenge page. It was read in Chrome on the publisher's own page. **No CAPTCHA was completed.** For browser-read papers only the quoted lines were stored locally, so the verbatim check covers those lines, not the whole paper.
- **Abstract level only**: 4 papers. Three are abstract-only, and their rows carry `full_text_unavailable` (11162242, 26923027, 33403386). For one, only the figure captions could be reached (40571761).
- **41338186** is extracted from its bioRxiv preprint (10.1101/2025.03.05.641722). The published Neuron version is paywalled, and the row carries the preprint DOI, not the published one.

Figure images were downloaded for most extracted papers and used to read stars and bar values. Every value read off a figure carries `~` and `estimated_from_figure`. No P value was estimated.

## 5. What a human checked

- **Agent, mechanical:** `check_rows.py` runs on every row file. It checks that:
  - each quote is a verbatim substring of the stored source text;
  - statistic shapes and provenance codes are legal;
  - `~` appears only with `estimated_from_figure`;
  - no P value is estimated;
  - locations are panel-level.

  It has a `--selftest` that plants 6 defects and confirms all 6 are caught. All 44 row files pass with 0 errors. Every DOI resolves in Crossref; a fabricated control DOI correctly fails.
- **Agent, blind review:** three referees re-coded all 178 findings from the description, quote, system and location only. A leak check confirmed the referee inputs carried none of the hidden fields. A planted effect size confirmed the leak check fires.

  The referees found real problems; they are listed in `reviews/REVIEW_ROUND1.md`. The substantive ones:
  - quotes that support a different contrast (E4 vs E2 rather than E4 vs E3);
  - comparisons with no APOE3 arm filed as genotype contrasts;
  - a post hoc subset whose unselected comparison is null;
  - readouts where APOE4 is *not* worse (more acidic lysosomes, higher cathepsin B), which should be flagged against.

  The team leader approved them; every change was checked against the paper's own figure or text before it was applied, and the few the source did not confirm (including one where the referee misread a figure) were left unchanged and are listed in the review file. Two findings were added (the unselected null behind a post hoc subset, and a within-genotype observation split out of a baseline row), and two were dropped because the paper has no sentence stating the APOE4-vs-APOE3 result their quote would need.
- **Human, outstanding:** `H5_hand_check.xlsx` holds a seeded random sample of 36 findings: 18 with a figure estimate and 18 without. The 5 abstract-only findings are left out because they cannot be checked against full text. **No person has yet checked the rows.**

## 6. Anything else

**Directness rules for a compound hypothesis.** H5 claims a chain: APOE4 → disrupted lipid metabolism (B1) → impaired late endosome/lysosome function (B2). The classes used here are:

- **Class 1:** B2 function measured by genotype in a system where B1 is also shown.
- **Class 1, strength 1:** reserved for a lipid-correcting rescue that restores B2 in APOE4 cells, with an APOE3 reference in the same experiment. The clearest example is the starting reference: cholesterol depletion (MβCD) and simvastatin normalise lysosomal readouts in APOE4 iPSC astrocytes.
- **Class 2:** a lipid perturbation standing in for genotype.
- **Class 3:** findings that test only B1 or only B2.

Findings that measure only B2 function, with no lipid readout in that paper, are filed as class 3 strength 3 (the team leader's decision). Lipid peroxidation counts as lipid metabolism at reduced strength; amyloid-beta clearance is at most class 3.

**Against findings get the same care.** 37 of 178 findings are `against: true`. Examples: APOE4 lysosomes that are more acidic, higher cathepsin activity in APOE4, and nulls where the paper states no genotype difference in lipid or lysosome readouts.

**Known gaps:**

- **Seven candidate papers were not extracted.** An extraction sub-agent's row-writing was stopped by an automated safety classifier, and the block was not worked around. The papers are PMIDs 33658354, 33406436, 30791549, 29861287, 15485881, 34450034 and 29946028.
- A second extraction sub-agent was stopped by a safeguard partway through. Its six row files were already written; they pass the mechanical checks and are covered by the blind review.
- **Most systems are not what H5 names.** They include iPSC-derived human astrocytes and microglia, but also mouse knock-in and targeted-replacement brain, mouse primary cells, cell lines (HEK293, N2a, U373), and AD autopsy tissue. Each row's system column states the model, and relevance carries the discount.
- **n is inconsistent across rows.** Some rows give biological replicates and some give cells or puncta. Where the legend gives both, biological replicates are now used; elsewhere the extractor's n stands.
