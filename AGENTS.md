# AGENTS.md

## Cursor Cloud specific instructions

Pandora is a single Python package (`Pandora-ChatGPT`, source in `src/pandora`) that
acts as a ChatGPT proxy. There are no automated tests and no lint configuration in
the repo, so "lint"/"test" steps are not applicable here. The relevant work is
running the application.

### Environment

- The startup update script provisions a **Python 3.11** virtualenv at `.venv`
  (via `uv`) and installs the package editable with all extras
  (`pip install -e ".[api,cloud]"` plus `setuptools<81`). Use `.venv/bin/...` to run.
- Python 3.11 (not the system 3.12) is required: the optional `api`/turbo mode
  depends on `pandora-tiktoken==0.3.1`, which only ships wheels for cp37–cp311 (no
  cp312 wheel, no sdist). Core (free) and `cloud` modes would work on 3.12, but the
  venv standardizes on 3.11 so all modes are available.
- `setuptools<81` is pinned in the venv because `yoyo-migrations` (api mode) imports
  the `pkg_resources` API, which setuptools 81+ removed.
- The `.venv` created by `uv` does NOT include `pip`; use `uv pip ... --python .venv`
  to manage packages, and run code with `.venv/bin/python` or `.venv/bin/pandora`.

### Running the app

Entry points (installed as console scripts in `.venv/bin`):

- HTTP server (primary web UI / API proxy):
  `.venv/bin/pandora -t <token_file> -s 127.0.0.1:8008` (see `doc/wiki.md` / `pandora --help`).
- Cloud mode (ChatGPT-like web app): `.venv/bin/pandora-cloud -s 127.0.0.1:8018`.
- CLI mode: `.venv/bin/pandora` (interactive; needs a real Access Token to log in).

### Caveats

- Real ChatGPT usage requires a valid OpenAI **Access Token** and outbound network
  access to the upstream API (`https://ai.fakeopen.com` / `https://api.openai.com`),
  which is not available by default in the cloud VM. For local startup/UI checks you
  can pass a token file containing a dummy token beginning with `fk-` — the validator
  in `src/pandora/exts/token.py` accepts any `fk-`-prefixed token as valid, so the
  server starts and serves the web UI / mock endpoints (`/api/auth/session`,
  `/api/accounts/check`) without contacting the upstream API. Actual chat calls will
  still fail without a real token + egress.
- The CLI saves the access token to `~/.config/Pandora-ChatGPT/access_token.dat` and
  reuses it on the next run; delete that file to force re-entry.
