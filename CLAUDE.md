# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
pip install -e ".[dev]"                 # package + pytest; installs the `excelflow` CLI
python -m pytest -q                     # full suite (~2 s)
python -m pytest tests/test_validator.py::test_name -q   # single test
excelflow run                           # end-to-end on sample_data/raw -> output/, logs/
excelflow generate-sample               # regenerate synthetic messy files + ground_truth.csv
excelflow benchmark                     # speed + precision/recall (see docs/BENCHMARK.md)
```

CI (`.github/workflows/tests.yml`) runs pytest on Python 3.10, 3.12 and 3.13, then smoke-tests
`excelflow --version` and `excelflow run`, asserting `output/consolidated_report.xlsx` and
`output/consolidated_report_issues.csv` exist. No linter is configured.

## Architecture

`pipeline.Pipeline.run()` is the single orchestrator: **Loader -> Cleaner -> Validator -> ReportWriter**.

- `schema.py` defines the canonical fields (`FIELDS`, `REQUIRED_FIELDS`) and `ALIASES`: normalised
  header spellings in EN/FR/PT/ES. Header matching is exact alias first, then fuzzy
  (`difflib`, cutoff from `Config.fuzzy_cutoff`). Supporting a new header spelling means adding a
  normalised alias here (lower case, no accents/punctuation).
- `loader.py` scans the first `Config.header_scan_rows` rows of each sheet for the row with at least
  `Config.min_header_matches` recognised fields, builds a `LoadedTable` per sheet, and records the
  mapping (shown in the report's Mapping sheet). Every row carries `source_file` and `source_row`
  (the original Excel row) for traceability.
- `cleaner.py` normalises dates (day-first), localised numbers, text and product codes, and returns
  parse failures as `invalid_format` issues.
- `validator.py` applies the business rules. Rule names are constants in `models.py` (`ALL_RULES`).
  It skips `missing_value` for fields already flagged during cleaning, and only checks
  `duplicate_row` on rows with no other issue (first occurrence wins).
- `pipeline.py` drops every `(source_file, source_row)` that has any issue from the valid data.
- `report.py` writes the workbook with sheets `Summary`, `Data`, `Issues`, `Mapping` (order is
  asserted in tests). Summary figures and `Total (EUR)` are **live Excel formulas** (`SUMIFS`,
  `COUNTIF`, `=Quantity*Price`), not precomputed values; keep it that way.
- `Config` (frozen dataclass) holds the reporting period and header-detection thresholds and is
  passed to every stage.

### Measurability via ground truth

`sample_data.SampleDataGenerator` produces five deliberately messy supplier files plus
`ground_truth.csv` listing every injected error `(file, row, rule)`. `benchmark.evaluate()` compares
detected issues against it, and `tests/test_pipeline.py` asserts **precision and recall of 1.0**
end to end. Changing a rule, the cleaner or the generator usually requires updating the other side
so the ground truth stays exact. The bundled `sample_data/` and `examples/` are generated outputs;
regenerate them with the CLI rather than editing by hand.

### CLI behaviour

`cli.py` exit codes are part of the contract: `0` success, `1` finished but some files could not be
read, `2` invalid input. Without `--reference`, the `unknown_product` rule is disabled for custom
input folders (the bundled reference is used only for the default sample input).
