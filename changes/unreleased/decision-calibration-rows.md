## New features and improvements

- Added `tools/swarm_decision/scripts/make_decision_rows.py`, a calibration-row builder for Nemotron 3.5 Decision
  8B. It reads a required `--model` directory, uses the third-party `tokenizers` package, and writes a
  `rexl3-quant` rows safetensors. This is separate from the stdlib-only parity harness (PR #241).
