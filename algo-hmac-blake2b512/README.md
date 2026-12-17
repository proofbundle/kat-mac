# algo-hmac-blake2b512

Family: MAC. Files dated 24 September 2026; each json file has its OpenTimestamps proof beside it (`.ots`).

The ground-truth file holds one output computed by Python for the input `test message for ground truth` (input as above; HMAC key is 20 bytes of 0x0b; output from Python hmac and hashlib.)

`vectors/standard` holds no test vectors.

The JavaScript and Rust entries in the ground-truth file name a library; no JavaScript or Rust output was computed.

`vectors/hostile` holds 1 file: `hmac-blake2b512_hostile.json` 18 entries. These entries give an input and an expected-behavior label; 0 of 18 entries carry an `expected_output_hex`.

The generator is `generator/generate_ground_truths_v2.py` at the root of this repository.
