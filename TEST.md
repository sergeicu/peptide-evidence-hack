# How to test access to each dataset

Two commands cover almost everything:

```bash
make smoke   # goes online and hits every API once (scripts/smoke_test.py)
make test    # offline tests on saved sample data (tests/)
```

If `make smoke` prints `10/10 passed`, you can reach every online dataset
except PepBenchmark and MegaScale.

| # | Dataset | Online access test (`make smoke`) | Offline test (`make test`) |
|---|---|---|---|
| 1 | Compound list | - | `tests/test_clients_offline.py`: `test_registry_has_controls`, `test_registry_lookup_by_alias` |
| 2 | Community wiki compounds | - | none |
| 3 | Community wiki sources | - | none |
| 4 | Gold claims | - | `tests/test_scoring.py`: `test_gold_set_is_wellformed` |
| 5 | PubMed | `scripts/smoke_test.py`: "PubMed esearch", "PubMed efetch + MeSH classification", "PubMed species breakdown" | `tests/test_clients_offline.py`: `test_mesh_classification`, `test_paper_fields_parsed` |
| 6 | Europe PMC | `scripts/smoke_test.py`: "Europe PMC search", "Europe PMC citations" | `tests/test_clients_offline.py`: `test_europepmc_fixtures` |
| 7 | ClinicalTrials.gov | `scripts/smoke_test.py`: "ClinicalTrials.gov v2 search" | `tests/test_clients_offline.py`: `test_ctgov_summary_counts_results_not_registrations` |
| 8 | openFDA | `scripts/smoke_test.py`: "openFDA FAERS", "openFDA label" | `tests/test_clients_offline.py`: `test_openfda_summary_carries_caveats` |
| 9 | Open Targets | `scripts/smoke_test.py`: "Open Targets GraphQL" | `tests/test_clients_offline.py`: `test_opentargets_splits_evidence_by_datatype` |
| 10 | PepBenchmark | none - use the quick check below | none |
| 11 | MegaScale | none - use the quick check below | `tests/test_scoring.py`: `test_megascale_split_never_leaks_a_domain` (tests the split only, not the download) |

Run a single offline test like this:

```bash
python -m pytest tests/test_clients_offline.py::test_mesh_classification -q
```

## Quick checks for the datasets with no test

These are one-liners, not proper tests. If they print a number, you have access.

**2 and 3. Community wiki files**

```bash
python -c "import csv; print(len(list(csv.DictReader(open('data/community/compounds.csv')))), 'compounds')"
python -c "import csv; print(len(list(csv.DictReader(open('data/community/sources.csv')))), 'sources')"
```

Expected: `48 compounds` and `43 sources`.

**10. PepBenchmark** (after `pip install pepbenchmark`)

```bash
python -c "from pephack.datasets import pepbenchmark as p; s,y = p.load('hemolytic','train'); print(len(s), 'train peptides')"
```

**11. MegaScale** (after `pip install datasets`; downloads a large file the first time)

```bash
python -c "from pephack.datasets import megascale; print(len(megascale.load('train')), 'rows')"
```

The PepBenchmark and MegaScale checks have not been run yet. If one fails,
the fix is probably in `pephack/datasets/`.
