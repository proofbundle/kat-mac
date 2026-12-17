# kat-mac

Ground-truth folders for 33 mac algorithms, files dated 24 September 2026 (every file in the folders carries that date; each json file has its OpenTimestamps proof beside it). The folders do not record which script wrote them. `generator/` holds both scripts that were saved beside them: `generate_ground_truths.py` (modified 11:33:26 -0700) and `generate_ground_truths_v2.py` (modified 11:40:26 -0700). The ground-truth files were modified from 11:40:30 to 11:41:15, so v2 is the later script and the one saved immediately before them; the timestamps support that and nothing further. One machine path in each script is replaced with `<host path>`; the folders and their OpenTimestamps proofs are byte-identical to the originals.

## What is in the folders

13 folders have a Python-computed output in `ground-truths/ground_truth.json`; 20 hold `NOT_IMPLEMENTED`. 12 of the 13 computed outputs reproduce under the OpenSSL 3.0.13 command line from the constants listed here; 0 differ; 1 were not rechecked (hmac-blake2b256). The per-folder result is `records/2026-12-17_kat-recheck.tsv`; rerun it with `python3 -I records/2026-12-17_kat-recheck.py <this repository> <out.tsv>`. How the computed outputs were produced: input as above; HMAC key is 20 bytes of 0x0b; output from Python hmac and hashlib.

The JavaScript and Rust entries in the ground-truth files name a library; no JavaScript or Rust output was computed.

`vectors/standard/test_vectors.json` exists in 0 folders and holds 0 vectors in total; 0 of them have every hex field made of one repeated byte value (for example key `1414...14`, expected output `5a5a...5a`).

`INDEX.tsv` lists every folder with its counts; each folder has `STATUS.json` and `README.md`.

## Verify

`MANIFEST.tsv` lists SHA-256, SHA3-384 and BLAKE3 for every file, and `signatures/` holds the signatures and the commands in `signatures/README.md`.

ProofBundle
