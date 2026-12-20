# Decision calibration rows

`scripts/make_decision_rows.py` builds representative Nemotron Decision calibration rows for `rexl3-quant`.
That is a separate purpose from the parity harness in `README.md`.

This script is **not** standard-library only. It imports the third-party `tokenizers` package to read the
checkpoint `tokenizer.json`. The model directory is a required `--model` argument; there is no default path.

```bash
python3 tools/swarm_decision/scripts/make_decision_rows.py \
  --model /path/to/nemotron-3.5-decision-8b-nvfp4 \
  --output artifacts/decision_calibration_rows.safetensors
```

The prompt frames `SYSTEM_OPEN` and `ASSISTANT_CLOSE` are the fixed strings rendered by the checkpoint
`decision_template.jinja`. The state and question JSON follow the documented `decision_utils.py` preparation
rules already re-expressed in the engine prompt code.
