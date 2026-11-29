# Peptides: Claims vs Evidence: starter pack

Everything here is public data and public APIs. 
Use app.autolab.ai to claim GPUs/CPUs for training. 
To train on app.autolab.ai - you will need a GitHub account and an open source CLI tool (get it here - https://docs.autolab.ai/guides/coding-agents/). 

## What's here

```
pephack/
  pubmed.py         E-utilities. classify() gets species and study design from
                    MeSH instead of guessing with an LLM. Start here.
  europepmc.py      full text, citations and references (the citation graph)
  ctgov.py          ClinicalTrials.gov v2. Registration is not evidence.
  openfda.py        FAERS, labels. Read the caveats, they are load-bearing.
  opentargets.py    is there human genetic support for a claimed target
  concentration.py  how concentrated is a literature. The BPC-157 number.
  evidence_card.py  assembles the no-LLM baseline card
  scoring/claims.py      scores claim-to-source submissions
  scoring/prediction.py  scores sequence-property models, with a shortcut probe
  datasets/              PepBenchmark and MegaScale loaders
data/
  compounds.csv     24 compounds, with controls (see below)
  gold/claims.jsonl 12 seed claims. You write the other 38.
  fixtures/         offline fixtures so tests and dev need no network
tracks/             one folder per track:
  N_*/BRIEF.md        what to build, how you are scored  <- hand this to teams
  N_*/README.md       detail, traps, and what the baseline cannot do
  N_*/run.py          the baseline to beat
  N_*/solution.py     stub to fill in
```

## Pick a track

| Track | Brief | Baseline |
|---|---|---|
| 1. Evidence graph | [tracks/1_evidence_graph/BRIEF.md](tracks/1_evidence_graph/BRIEF.md) | `python tracks/1_evidence_graph/run.py --compound BPC-157` |
| 2. Claim to source | [tracks/2_claim_to_source/BRIEF.md](tracks/2_claim_to_source/BRIEF.md) | `python tracks/2_claim_to_source/run.py --out out/baseline.jsonl` |
| 3. Safety record | [tracks/3_safety_record/BRIEF.md](tracks/3_safety_record/BRIEF.md) | `python tracks/3_safety_record/run.py --out out/safety.json` |
| 4. Prediction checks | [tracks/4_prediction_checks/BRIEF.md](tracks/4_prediction_checks/BRIEF.md) | `python tracks/4_prediction_checks/run.py --dataset hemolytic` |

Every track has a baseline that works and that you have to beat. Run it before
you write anything.

## Smoke test (run this first) 

```bash
git clone https://github.com/sergeicu/peptide-evidence-hack
cd peptide-evidence-hack
python -m pip install -e ".[dev]"

make smoke            # hit every API once. DO THIS FIRST.
make test             # 26 offline tests, no network needed

python tracks/1_evidence_graph/run.py --compound BPC-157
```

That last command builds an evidence card with no LLM involved. It is the
baseline you have to beat.

> **Read this before you trust anything in here.** The API clients were written
> against the documented request and response shapes but could not be executed
> on the machine that built them, because outbound access to these hosts was
> blocked there. `make smoke` is therefore the real integration test. If a check
> fails, it is a bug in this repo — fix it and open a PR, because everyone else
> in the room is about to hit the same thing.


## Rate limits and API keys

The HTTP layer caches every response to `cache/` — leave that on.

```bash
export NCBI_API_KEY=...     # free, raises PubMed from 3 to 10 req/s
export OPENFDA_API_KEY=...  # free, raises openFDA from 1k to 120k req/day
export PEPHACK_OFFLINE=1    # serve everything from data/fixtures/ instead
```

## Licence

MIT. The data behind the APIs has its own terms: MegaScale is CC-BY-4.0,
PepBenchmark has its own licence, and openFDA data carries the FDA's disclaimer
that it must not be used to make medical decisions.
