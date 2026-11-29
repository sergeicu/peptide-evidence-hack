# Peptides: Claims vs Evidence

## The task

People online make a lot of claims about peptides (short chains of amino acids,
sold as supplements or "research chemicals" for healing, weight loss, ageing and
so on). Most of these claims are never checked against real studies.

**Your job: build something that checks a peptide claim against public data and
says how good the evidence really is.** Pick one of four tracks:

| Track | What you build | Starter code |
|---|---|---|
| 1. Evidence graph | Given a compound (e.g. BPC-157), find every paper about it. How many were in humans vs animals? How many different labs wrote them? | `tracks/1_evidence_graph/` |
| 2. Claim to source | Given a claim as written online (e.g. "BPC-157 heals tendons"), find the original study behind it - or show there isn't one. | `tracks/2_claim_to_source/` |
| 3. Safety record | Given a compound, find what side effects have actually been reported, and say clearly when there is simply no data. | `tracks/3_safety_record/` |
| 4. Prediction checks | Train a model that predicts a property of a peptide from its sequence (e.g. "does it damage red blood cells?") and check whether the model is really learning or just cheating. | `tracks/4_prediction_checks/` |

Each track folder has `run.py` (a simple working baseline - run it first, then
try to beat it) and `solution.py` (an empty template for your code).

## Setup

You need Python 3.10 or newer.

```bash
git clone https://github.com/sergeicu/peptide-evidence-hack
cd peptide-evidence-hack
python -m pip install -e ".[dev]"
make smoke    # checks you can reach every online dataset
make test     # checks the code works, no internet needed
```

GPUs/CPUs for training: [app.autolab.ai](https://app.autolab.ai) (needs a
GitHub account and [this CLI tool](https://docs.autolab.ai/guides/coding-agents/)).

## Datasets

All data is public and free. "Local" means the file is already in this repo.
"Online" means you fetch it from a public website through its API.

| # | Dataset | What it is | Size | Where | Tracks | Link |
|---|---|---|---|---|---|---|
| 1 | Compound list | Our list of peptides to study. Includes approved drugs (as a sanity check), one that failed trials, and many unapproved ones sold online. Each row has the common claim and a search query. | 24 compounds | Local: `data/compounds.csv` | 1, 2, 3 | - |
| 2 | Community wiki compounds | 48 peptides from the California Peptide Club wiki, with the wiki's own ratings, including its 1-10 guess of how much human research exists. | 48 compounds | Local: `data/community/compounds.csv` | 1, 2 | [wiki](https://californiapeptide.club/wiki) |
| 3 | Community wiki sources | Every source the wiki cites, grouped by type. Almost all are YouTube videos or tweets - only 2 of 209 citations point to a real study. | 43 sources | Local: `data/community/sources.csv` | 2 | - |
| 4 | Gold claims | Example claims with the "correct" verdict, used to score Track 2. Not yet checked by a human - checking them is part of the task. | 12 claims | Local: `data/gold/claims.jsonl` | 2 | - |
| 5 | PubMed | The main database of medical research papers (titles, abstracts, authors). Each paper is tagged with whether it studied humans or animals and what kind of study it was. | ~37M papers | Online | 1, 2, 3 | [pubmed.ncbi.nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/) |
| 6 | Europe PMC | Similar to PubMed, but also tells you which papers cite which - useful to spot one lab citing itself over and over. Some full texts. | ~45M records | Online | 1, 2 | [europepmc.org](https://europepmc.org/) |
| 7 | ClinicalTrials.gov | Registry of human clinical trials: who ran them, how many people, and whether results were ever posted. A registered trial is not the same as a result. | ~500k trials | Online | 1, 2 | [clinicaltrials.gov](https://clinicaltrials.gov/) |
| 8 | openFDA (FAERS + drug labels) | US side-effect reports sent to the FDA, plus official drug labels. Note: a report does not prove the drug caused the problem, and "no reports" does not mean "safe". | ~20M reports | Online | 1, 3 | [open.fda.gov](https://open.fda.gov/) |
| 9 | Open Targets | Links genes/proteins (the things a peptide is claimed to act on) to diseases, and says what kind of evidence supports each link. | ~60k targets | Online | 1 | [platform.opentargets.org](https://platform.opentargets.org/) |
| 10 | PepBenchmark | 35 ready-made peptide datasets for machine learning (e.g. hemolysis, cell penetration, antimicrobial), each with a fixed train/test split. Use their splits. | 35 datasets, 665 to 53k peptides each | Online (pip package) | 4 | [GitHub](https://github.com/ZGCI-AI4S-Pep/PepBenchmark) |
| 11 | MegaScale | Measured stability (how well it holds its shape) for mutated versions of 479 small proteins. The only dataset here big enough to train a serious model on. Split by protein, not by row. | 776k measurements | Online (Hugging Face) | 4 | [Hugging Face](https://huggingface.co/datasets/RosettaCommons/MegaScale) |

- **How to download each dataset:** [FETCH.md](FETCH.md)
- **How to check you can access each dataset:** [TEST.md](TEST.md)

## Verdicts for Track 2

Every claim gets exactly one of these:

| Verdict | Meaning |
|---|---|
| `rct_supported` | At least one randomised controlled trial in humans supports it. |
| `human_uncontrolled` | Human data exists, but no control group (case reports, open-label studies). |
| `animal_only` | Only animal or lab-dish studies. |
| `contradicted` | Human studies exist and do not support the claim. |
| `no_evidence_found` | Nothing found. |
| `not_a_factual_claim` | Too vague to check, e.g. "supports recovery". |

## Licence

MIT. Each dataset has its own terms: MegaScale is CC-BY-4.0, PepBenchmark has its
own licence, and openFDA data must not be used to make medical decisions.
