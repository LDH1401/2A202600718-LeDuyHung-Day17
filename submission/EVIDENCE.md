# Day 17 Evidence

## Core Verify

Command:

```bash
.venv/bin/python verify.py
```

Result:

```text
RESULT: 16/16 checks — ALL PASS
```

Key generated outputs:

```text
duplicates dropped  : 5
records quarantined : 3
gold daily rows     : 5
```

## Pytest

Command:

```bash
.venv/bin/python -m pytest -q
```

Result:

```text
18 passed
```

## Flywheel Artifacts

Command:

```bash
.venv/bin/python flywheel.py
```

Result:

```text
spans landed in Bronze   : 21 (from 8 traces)
eval golden rows         : 2  -> eval_golden.jsonl
preference pairs (raw)   : 3
preference pairs (clean) : 1  -> preference_pairs.jsonl
rows where the naive join LEAKED a future value: 2
```

Generated files:

```text
datasets/eval_golden.jsonl
datasets/preference_pairs.jsonl
```

## Knowledge Graph Bonus Demo

Command:

```bash
.venv/bin/python kg_demo.py
```

Result:

```text
widget -> accessory -> hanoi fulfillment center (2 hops)
one chunk that answers it (has BOTH): False
multi-node 'what is returnable?': ['widget']
```

## dbt Track

Command:

```bash
cd dbt_project
DBT_PROFILES_DIR=. ../.venv-dbt/bin/dbt build
```

Result:

```text
Found 2 models, 1 seed, 7 data tests, 485 macros, 1 unit test
Completed successfully
Done. PASS=11 WARN=0 ERROR=0 SKIP=0 NO-OP=0 TOTAL=11
```
