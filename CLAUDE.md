# CLAUDE.md

OmniSuite: a local voice synthesis and cloning server (FastAPI + PyTorch, Apple Metal or NVIDIA CUDA),
built on k2-fsa/OmniVoice. Adds read-aloud voice enrolment (Whisper), C2PA + AudioSeal receipts on every
generated file, and optional passkey voice mandates via a stem server and a receipt registry. See README.md.

## Stack

- Python 3.11-3.14 (CI matrix; Homebrew formula uses python@3.14). Dependencies are pinned in
  `requirements.txt`; dev/test extras in `requirements-dev.txt`.
- FastAPI + uvicorn backend, single static frontend page `static/index.html`. No JS build step, so Node
  is not involved here.

## Layout (flat modules at the repo root)

- `app.py`: FastAPI app, `/api/*` routes (status, voices, generate, clone, enrol, mandate), Host/origin guard.
- `enrolment.py`: read-aloud enrolment, Whisper check. `receipts.py`: C2PA/AudioSeal receipts and the
  `verify` CLI (`python receipts.py verify <file>`). `mandate.py`: stem/registry voice mandates and outbox.
- `runtime_config.py`: picks cuda, mps or cpu and dtype. `test_engine.py`: manual engine script (not pytest).
- `tests/`: pytest suite (`pytest.ini`: `testpaths = tests`, `pythonpath = .`).
- `Formula/omnisuite.rb`: Homebrew formula. `install.sh`: curl installer. `start.sh` / `start.bat`: dev launch.

## Commands

```bash
pip install -r requirements-dev.txt
python -m pytest                       # OMNISUITE_TEST_AUDIOSEAL=1 adds the weight-downloading tests
./start.sh                             # uvicorn app:app on 127.0.0.1:8000 with --reload
python receipts.py verify clip.wav     # --json, --trust <root.pem>
```

Release: pushing a tag `v*` runs `build.yml` / `release.yml`, which zip an explicit file list
(see the workflows) into the GitHub release.

## Conventions

- English, Conventional Commits, squash merge PRs.
- Configuration is by environment: `OMNISUITE_DATA_DIR`, `OMNISUITE_ALLOWED_HOSTS`, `OMNISUITE_STEM_URL`,
  `OMNISUITE_REGISTRY_URL`, `PYTORCH_ENABLE_MPS_FALLBACK` (defaults to 1).
- Keep mandate/registry features optional: with the two URLs unset nothing may leave the machine.

## Gotchas

- New root-level modules must be added to the file lists in `.github/workflows/build.yml` and
  `release.yml` (and the `py_compile` step in `ci.yml`), or they are missing from the release zip.
- The server only answers localhost/127.0.0.1/[::1] hosts and same-page origins; other names need
  `OMNISUITE_ALLOWED_HOSTS`.
- User data (voices, keys in `data/keys`, receipts, outbox) lives outside the app dir for installed
  copies; never commit `data/`. `signer.key` and `mandate.json` are secrets.
- `Formula/omnisuite.rb` pins a release zip URL and sha256; update both together when cutting a release.
- Pinned torch/torchaudio versions matter on Windows/CUDA: another version makes pip replace it with the CPU build.
