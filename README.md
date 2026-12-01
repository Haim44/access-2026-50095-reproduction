# Access-2026-50095 Reproduction

This repository contains the exact 1,000-record raw question subsets used for 2WikiMultiHopQA, MuSiQue, and HotpotQA, plus their source corpora, split manifests, method settings, and the frozen evidence used to replay the reported statistics.

## Replaying the frozen tables

Check out the published Release tag in a clean Git checkout. With Python 3.12, run `python -m pip install -r requirements.txt`, then `python replay.py`. The replay verifies the public tag against the checkout, checks the hashes of repository inputs and any required Release assets, and writes `clean_replay_verification.json`.

`release_assets.json` records the fixed tag and the SHA-256 of each optional download. When an asset is listed, `python replay.py` automatically downloads it from `https://github.com/<owner>/<repository>/releases/download/<tag>/<asset>` and verifies the archive and its members before replay. This snapshot places each file under the 50 MB threshold in the repository.

The replay uses per-question metrics and SHA-256 identifiers of ranked source-document keys. Those keys retain document identity and order for the retrieval metrics. The evidence directories identify the frozen candidate lists, trajectory outputs, historical Qwen prompt inputs and answers, Mistral requests and cached answers, consistency checks, and unrun supplemental prompts. Frozen prompts may contain their actual evidence passages. The full intermediate extraction corpus, vector stores, graph snapshots, and provider request logs remain on the experiment machine.

## Rebuilding extraction from raw data

The pinned upstream address, commit, exact source-file hashes, and split seeds are recorded in `reference/rebuild_input_manifest.json`. Obtain that SAG revision and review the overlay files listed in `reference/sag_revision_manifest.json` before reproducing the local variants. The extraction prompts and the upstream upload entry point are in `upstream_rebuild_reference/`. Place the matching files from `data/raw/` under the upstream `pipeline/evaluation/dataset/` directory, configure the model and storage locally, and follow the upstream setup. Its standard extraction entry point is `uv run python scripts/run_upload.py --dataset <dataset>` for each dataset.

Re-extraction uses a language model. It can produce different events and downstream results. The released MuSiQue raw corpus contains 11,656 documents, while the historical index contained 11,658. The historical HotpotQA build also included local extraction repairs. The exact table replay and a fresh rebuild are separate checks.

## Restoring segmented files

Some larger raw data files and the Mistral cache are stored losslessly as gzip segments under `packed/`. The manifest identifies the original path, exact size, and SHA-256. The replay restores and verifies these files automatically. Run `python replay.py --restore-data restored` to retain a complete decoded copy of the data in a new directory.

## Frozen historical requests and evidence

The artifact paths and counts for the planned Qwen Reader and reranker requests, saved answers, candidate pools, and three retrieval routes are listed in `reference/terminal_instruction_inventory.json`. Reconstructed prompts use the versioned templates and retained inputs. Logs of credentials, provider transport details, and unrecorded retry payloads are outside this release.

Logically oversized candidate files are attached to this tag. `python replay.py --restore-data restored` restores and verifies the released data files and their repository segments.
