# Changelog

## Task 3 — Saving JSON to a File
Added `save_data_to_file(data, file_path)` which writes JSON with `indent=4`
and logs success via `logging.info`.

## Task 4 — CLI Arguments
Added `parse_arguments()` using `argparse`:
- `--url` (default: https://jsonplaceholder.typicode.com/posts)
- `--out` (required)
