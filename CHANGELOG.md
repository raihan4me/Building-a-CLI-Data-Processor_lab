# Changelog

## Task 3 — Saving JSON to a File
Added `save_data_to_file(data, file_path)` which writes JSON with `indent=4`
and logs success via `logging.info`.

## Task 4 — CLI Arguments
Added `parse_arguments()` using `argparse`:
- `--url` (default: https://jsonplaceholder.typicode.com/posts)
- `--out` (required)

## Task 5 — Logging Progress
`logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')`
confirmed at the top of the file (verified with `grep -n basicConfig data_processor.py`).

## Task 7 — Validating JSON Data
Two failure paths tested:
1. Unreachable host (`https://invalid.example.invalid/posts`) → exit code 1, no `bad.json` created.
2. Valid JSON but wrong shape (`wrong.json` = `{"not": "a list"}`) → `ValueError: JSON must be a list of objects`, exit code 1, no `bad.json` created.
