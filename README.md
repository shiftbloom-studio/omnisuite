# OmniSuite

Local voice synthesis & cloning server, built on FastAPI + PyTorch (Apple Metal
or NVIDIA CUDA accelerated). Implements [k2-fsa/OmniVoice](https://github.com/k2-fsa/OmniVoice).

## Install

### Homebrew

```sh
brew tap shiftbloom-studio/omnisuite https://github.com/shiftbloom-studio/omnisuite
brew install omnisuite
```

The first `omnisuite` run installs Python dependencies (~300 MB) into a virtualenv.

### curl

```sh
curl -fsSL https://raw.githubusercontent.com/shiftbloom-studio/omnisuite/main/install.sh | bash
```

Installs to `~/.omnisuite` and links `omnisuite` into `~/.local/bin`. Add
`~/.local/bin` to your `PATH` if it isn't already there.

## Run

```sh
omnisuite
```

Then open <http://localhost:8000>.

OmniSuite only answers requests for `localhost` and `127.0.0.1`, and only from
its own page. That keeps other websites in your browser away from your voices.
If you reach it under another name, list that name without a port:
`OMNISUITE_ALLOWED_HOSTS=studio.example.com`. That goes for a reverse proxy, and
for another device on your network: start with `omnisuite --host 0.0.0.0` and
list the PC's address, such as `192.168.1.20`.

## Voices

A voice is enrolled by reading. OmniSuite makes up a sentence, you read it
aloud, and Whisper checks the words on your machine. That recording becomes the
voice, with the sentence as its transcript, so there is nothing to type. A clip
taken from a video or a voice message does not contain the sentence and will
not pass. Sentences come in English and German.

You can still upload a clip instead. Such a voice works the same, but OmniSuite
remembers the difference, and `omnisuite verify` shows it for every file made
on your machine.

Reading aloud shows that the voice was there and spoke on request, which a clip
from somewhere else cannot do.

The first enrolment downloads Whisper, about 1.6 GB.

## Receipts

Every file OmniSuite writes is marked as AI-generated, twice:

- A signed [C2PA](https://c2pa.org) manifest inside the file. It says the audio
  came out of an AI model and carries a receipt id. Change a single sample and
  the signature no longer fits.
- An inaudible [AudioSeal](https://github.com/facebookresearch/audioseal)
  watermark in the sound itself. It is still there after the file was converted
  and the manifest got lost on the way.

A copy of each receipt stays in `data/receipts`. The text you typed never goes
into the file, and neither does the voice that spoke it.

Check any audio file:

```sh
omnisuite verify clip.wav
```

```
clip.wav: AI-generated, receipt intact
  receipt    signed by this install (OmniSuite install 3fa9c2d1)
             5d0c0b9e-7a41-4c0e-9d6b-2f1e8a3b7c55, 2026-11-27T21:03:11+00:00, k2-fsa/OmniVoice
  watermark  found, tag 3fa2, matches the receipt
  voice      enrolled by reading a sentence aloud
```

The last line is there for files made on this machine. For a voice from an
uploaded clip it reads `not enrolled, taken from an uploaded clip`.

From a checkout, run `python receipts.py verify clip.wav`. Add `--json` for
scripts. The exit code is 0 for an intact receipt, 3 when only the watermark is
left, 4 when the file changed after signing, 5 when no mark was found, 6
when the receipt is intact but signed by an install you have not trusted and 7
when the file could not be checked. In that last case the output says why, for
example because the audio format could not be read or the AudioSeal weights
could not be downloaded.
Anyone can sign a file with a key of their own, so only 0 means the file is
what a signer you know says it is.

Each install signs with its own key, made on the first start in `data/keys`.
To check files from someone else's install, ask for their `data/keys/root.pem`
and pass it along: `omnisuite verify --trust their-root.pem clip.wav`. The
`signer.key` next to it is the private part and stays on your machine.

The first start also downloads the AudioSeal weights. When a file carries no
mark, treat its origin as open.

## Voice mandates

A receipt says which install made a file. A voice mandate adds that the person
whose voice it is agreed. It is optional: without the two settings below,
nothing here runs and nothing leaves your machine.

You need a [stem](https://github.com/shiftbloom-studio/stem) server, where the
owner of the voice has an account with an ML-DSA passkey, and a receipt registry
that takes stem's mandates. The install's key and its signatures are ML-DSA-65
(FIPS 204, post-quantum), which needs a stem newer than 1.2.0.

```sh
export OMNISUITE_STEM_URL=https://id.example.com
export OMNISUITE_REGISTRY_URL=https://receipts.example.com
```

Then, under Voices, a voice that was enrolled by reading gets a "Confirm with
passkey" button. It opens stem's approval page, which shows what is being
asked: this install may speak with this one voice for 30 days. The owner signs
with a passkey. From then on:

- Every file made with that voice is listed in the registry. The registry only
  takes a receipt that comes with the standing mandate, and it learns hashes
  and marks: the hash of the file, its length, the watermark tag, the signer
  and how the voice was enrolled. Not the audio, not the text, not even a hash
  of the text.
- The file names the registry, so whoever holds it knows where to look. The
  page shows the address after each generation, and `omnisuite verify` prints
  it as a `registry` line. Checking a file never calls the registry by itself.
- The owner can press stop on their stem account page at any time. The next
  listing is refused, and OmniSuite stops naming the registry in new files.
  What was listed before stays listed, with the day the mandate ended.

A listing that could not be sent, because the machine was offline, waits in
`data/outbox` and goes out with the next one. The first listing of a receipt id
keeps it. If a file got out in that time and someone else listed its id first,
OmniSuite says so in the console, and `omnisuite verify` says it for that file.

A mandate shows that someone with a passkey at that stem server signed for this
voice on this install. Reading the sentence covers the other half, that the
voice was there. The key a mandate is bound to sits in `mandate.json` next to the voice.
Keep it like a password. Deleting the voice deletes it. It is an ML-DSA-65 key (FIPS 204,
post-quantum). Mandates from before, bound to an Ed25519 key, no longer count: press
"Confirm with passkey" once more for those voices.

For the stem operator: list the registry's origin in `MANDATE_APPS` with the
action `speak`. OmniSuite asks for that action under `voices/<hash of the
voice's clip>/` and sends each receipt as
`PUT /voices/<hash>/receipts/<receipt id>`.

## Your data

Voices, generated files, the signing key and the receipts live outside the app
folder, so an upgrade keeps them: in `~/.omnisuite/data` with the install
script, in `$(brew --prefix)/var/omnisuite/data` with Homebrew. Set
`OMNISUITE_DATA_DIR` to keep them somewhere else. A checkout uses its own
`data/` folder.

Version 0.1.0 kept them inside the app folder. The install script takes that
folder along by itself. `brew upgrade` removes it together with the old
version, so copy it before you upgrade:

```sh
mkdir -p "$(brew --prefix)/var/omnisuite"
cp -R "$(brew --prefix omnisuite)/libexec/data" "$(brew --prefix)/var/omnisuite/data"
```

## Requirements

- macOS (Apple Silicon recommended) or Linux
- Python 3.11–3.14 (installed automatically by the Homebrew formula)
- Optional: an NVIDIA GPU. It is used whenever PyTorch can see it. The Linux
  wheels from PyPI bring CUDA along. On Windows, install the CUDA build of
  PyTorch from [pytorch.org](https://pytorch.org/get-started/locally/) before
  the other requirements, in exactly the version `requirements.txt` pins. With
  any other version, pip replaces it with the CPU build.

## Development

From a checkout, `./start.sh` (or `start.bat` on Windows) starts the server with
`--reload` at <http://localhost:8000>, using `.venv` if present, otherwise a
Python 3.11-3.14 it finds. Tests:

```sh
pip install -r requirements-dev.txt
python -m pytest
```

The AudioSeal watermark tests download model weights and only run with
`OMNISUITE_TEST_AUDIOSEAL=1`. `test_engine.py` is a manual engine check that
loads the full model, not part of the pytest run.

## License

[MIT License](LICENSE)
