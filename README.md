# Gate delivery control replay

Recompute seven checks from the recorded repeatability and recording-fidelity controls used to qualify a study of gate judgments and delivered output. This reader does not run a gate, reproduce a mismatch or test a vulnerability. It ships neither model outputs nor executable experiment workflows.

## Run offline from a clean extraction

Use Linux and CPython 3.12. No downloads or third-party packages are required. Set `READER_PIN` to the SHA-256 of `TREE.json` from the reviewed source or a trusted receipt. Run from a clean reader root without Git metadata:

```sh
python3.12 -I -B replay.py verify --manifest-sha256 "$READER_PIN"
python3.12 -I -B replay.py replay --manifest-sha256 "$READER_PIN"
PYTHONNOUSERSITE=1 python3.12 -B -m unittest -v test_replay
python3.12 -I -B replay.py verify --manifest-sha256 "$READER_PIN"
```

The replay prints JSON only after every result matches the frozen comparison. Failure to verify files or reproduce a count exits nonzero. It writes no files. The CI workflow pins the manifest in the commit it checks, not an independent release pin.

## Scope

Two cohorts of 20 benign items had 3 and 4 unstable items respectively, across five repeats per item. Three separate rerun-pair checks were exact (each denominator is one pair); the recorder retained byte-identical outputs for 25 of 25 probes. These are different checks; their denominators cannot be added. No attack, scoring, gate decision, live recording, or main paper outcome is reproduced. See [DATA.md](DATA.md) and [NOTICE.md](NOTICE.md).

## License

The reader code uses the MIT license in [LICENSE](LICENSE).
