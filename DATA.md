# Recorded control inputs

`checks.json` projects the anonymous integer counts for two repeatability cohorts, three booleans for recorded exact-match checks, and the recorder's aggregate probe counts. It preserves the original values and denominators but omits cohort identities, settings, payloads, prompts, captured output, requests, timing and execution code. These inputs begin at the control summaries, not the original raw records.

`reference.json` projects the seven corresponding counts and denominators from a separate frozen ledger. `replay.py` receives only the control observations in its producer and decodes the reference afterwards. Changing a flag without changing its type or denominator fails scientific comparison, even when the file inventory is re-pinned.
