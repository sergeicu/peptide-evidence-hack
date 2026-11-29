# How to fetch each dataset

Run `python -m pip install -e ".[dev]"` first. Then every snippet below works
from the repo root in a Python shell.

All online fetches are saved to `cache/`, so asking twice costs nothing.

| # | Dataset | Code that fetches it |
|---|---|---|
| 1 | Compound list | `pephack/compounds.py` |
| 2 | Community wiki compounds | plain CSV, read with `csv` or pandas |
| 3 | Community wiki sources | plain CSV, read with `csv` or pandas |
| 4 | Gold claims | `pephack/scoring/claims.py` (`load_jsonl`) |
| 5 | PubMed | `pephack/pubmed.py` |
| 6 | Europe PMC | `pephack/europepmc.py` |
| 7 | ClinicalTrials.gov | `pephack/ctgov.py` |
| 8 | openFDA | `pephack/openfda.py` |
| 9 | Open Targets | `pephack/opentargets.py` |
| 10 | PepBenchmark | `pephack/datasets/pepbenchmark.py` |
| 11 | MegaScale | `pephack/datasets/megascale.py` |

## 1. Compound list

```python
from pephack import compounds
for c in compounds.load():
    print(c.name, c.status_hypothesis, c.common_claim)

bpc = compounds.by_name("BPC-157")   # aliases work too
print(bpc.pubmed_query)
```

## 2 and 3. Community wiki compounds and sources

```python
import csv
wiki = list(csv.DictReader(open("data/community/compounds.csv")))
sources = list(csv.DictReader(open("data/community/sources.csv")))
print(wiki[0])      # id, name, tier, is_peptide, human_research_score, ...
print(sources[0])   # url, kind (video/social/...), times_cited, label
```

## 4. Gold claims

```python
from pephack.scoring.claims import load_jsonl
claims = load_jsonl("data/gold/claims.jsonl")
print(claims[0]["claim"], "->", claims[0]["verdict"])
```

## 5. PubMed

```python
from pephack import pubmed
pubmed.count("BPC-157")                    # number of papers
pubmed.species_breakdown("BPC-157")        # human / animal / trials / case reports
ids = pubmed.search("BPC-157", retmax=20)  # list of PubMed IDs
papers = pubmed.fetch(ids)                 # title, abstract, authors, MeSH tags
papers[0].classify()                       # {"species": "animal", "design": ...}
```

Optional: a free [NCBI API key](https://www.ncbi.nlm.nih.gov/account/) makes it
faster. `export NCBI_API_KEY=...`

## 6. Europe PMC

```python
from pephack import europepmc
europepmc.hit_count("BPC-157")
records = europepmc.search("BPC-157", max_results=50)
europepmc.citations("22300085")    # papers that cite this PubMed ID
europepmc.references("22300085")   # papers this one cites
```

## 7. ClinicalTrials.gov

```python
from pephack import ctgov
studies = ctgov.search("semaglutide", max_results=50)
ctgov.summarise(studies)   # registered vs completed vs results posted
ctgov.study("NCT03548935") # one trial in full
```

## 8. openFDA (side-effect reports and drug labels)

```python
from pephack import openfda
openfda.total_reports("SEMAGLUTIDE")   # number of side-effect reports
openfda.event_count("SEMAGLUTIDE")     # most common reported reactions
openfda.labels("semaglutide")          # official drug labels
openfda.summarise("SEMAGLUTIDE")       # all of the above, with caveats attached
```

Optional: a free [openFDA API key](https://open.fda.gov/apis/authentication/)
raises the daily limit. `export OPENFDA_API_KEY=...`

## 9. Open Targets

```python
from pephack import opentargets
opentargets.find_target("GLP1R")              # gene symbol -> Ensembl ID
opentargets.human_genetic_support("GLP1R")    # is there human genetic evidence?
```

## 10. PepBenchmark

Needs an extra install: `pip install pepbenchmark`

```python
from pephack.datasets import pepbenchmark
print(pepbenchmark.describe("hemolytic"))    # size and known problems
train_seqs, train_y = pepbenchmark.load("hemolytic", "train")
test_seqs, test_y = pepbenchmark.load("hemolytic", "test")
```

Other dataset names to try: `hemolytic_hc50`, `toxicity`, `cpp`, `bbp`,
`antimicrobial`. Note `toxicity` means "looks like a venom toxin", not "unsafe
for humans".

## 11. MegaScale

Needs an extra install: `pip install datasets`

```python
from pephack.datasets import megascale
ds = megascale.load("train")
rows = list(ds)
train_idx, test_idx = megascale.split_by_domain(rows)   # never split by row
```

## Working offline

`export PEPHACK_OFFLINE=1` makes datasets 5-9 return small saved samples from
`data/fixtures/` instead of going online. Handy on bad wifi, but it is sample
data only.
