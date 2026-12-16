# Soon Guard installer

Public authorization bootstrap for Soon Guard. The installer and signed packages
remain in the private `soonlabs/soonsec` repository. No GitHub CLI (`gh`) or
manually copied token is required; your GitHub account must be able to read that
repository.

Use Bash or Zsh, curl, and Python. Current signed kits support **Linux ARM64 / Python 3.11 with venv**, **Linux x86_64 /
Python 3.12 with venv** and **Apple Silicon macOS / Python 3.13**.

On Mac, the bootstrap prefers `python3.13` on PATH over generic `python3` and
prints its actual path/version. Install it with `brew install python@3.13`.
If HTTPS verification fails, repair the certificates for the printed Python:
python.org distributions include `Install Certificates.command` in their
`/Applications/Python 3.x/` directory; Homebrew installations use the
`ca-certificates` and OpenSSL CA files. Do not disable TLS verification or delete
device registration. Existing Guard runtime and registration are preserved.

Production (default Workspace **soon**):

```bash
(set -o pipefail; curl --proto '=https' --tlsv1.2 -fsSL 'https://raw.githubusercontent.com/soonlabs/soon-guard-install/main/install.sh' | bash -s -- install)
```

Nonprod (default Workspace **abjman**):

```bash
(set -o pipefail; curl --proto '=https' --tlsv1.2 -fsSL 'https://raw.githubusercontent.com/soonlabs/soon-guard-install/main/install.sh' | bash -s -- install --environment nonprod)
```

Nonprod `abjman` now uses Guard **0.12.11 / sequence 17**, including fail-closed Claude output review and the reviewed verifier upgrade. Production `soon` uses **0.12.11 / sequence 8** with the same reviewed verifier upgrade. Rerun the same environment, Workspace and prefix to upgrade; valid device registration is retained. After an unavailable Claude tool-output review, start a new session once service recovers; do not resume the stopped session. [Production evidence](https://github.com/soonlabs/soonsec/blob/main/docs/evidence/2026-12-11-production-qa-four.md) · [Nonprod evidence](https://github.com/soonlabs/soonsec/blob/dev/docs/evidence/2026-12-11-nonprod-qa-four.md).

Temporary GitHub polling interruptions retain the current authorization code until expiry (up to five consecutive network failures). Read-only downloads retry up to three times. Certificate, repository permission and checksum failures stop with a specific error; TLS verification is never disabled.

The terminal opens GitHub device authorization and waits for approval before
fetching the private installer pinned by commit and SHA-256. Press Enter to
download the approved Workspace kit. A new device then requires a separate
**SoonSec browser login and installation approval**. GitHub approval alone does
not grant Workspace access. Existing valid registration is reused.

Production uses `https://api-soonsec.soo.network` and the console
`https://soonsec.soo.network`; nonprod uses `https://api-nonprod-soonsec.soo.network`
and `https://soonsec-nonprod.soo.network`. Both default to customer-approved hosted
judgment, not TEE attestation.

Append `--prefix "$HOME/soon-guard-isolated"` for an isolated installation; use a
different prefix for each environment. Use `--help` to show options without
starting authorization. See the private
[production Quick start](https://github.com/soonlabs/soonsec/tree/main#quick-start)
or [nonprod Quick start](https://github.com/soonlabs/soonsec/tree/dev#quick-start)
for doctor, Claude usage and host requirements.

Uninstall using the local shortcut (no network or GitHub login needed):

```bash
"$HOME/.local/share/soonsec-guard-prod-setup/uninstall"
```

For nonprod use `"$HOME/.local/share/soonsec-guard-setup/uninstall"`; for a custom
prefix use `<prefix>/setup/uninstall`. Close the host first. Registration,
pending receipts and trust recovery state are retained. The public command also
accepts `uninstall`, but that path needs GitHub authorization again.

## Download and inspect before running

Download both files; fetching only `install.sh` does not create `SHA256SUMS`:

```bash
curl --proto '=https' --tlsv1.2 -fsSL https://raw.githubusercontent.com/soonlabs/soon-guard-install/main/install.sh -o install.sh
curl --proto '=https' --tlsv1.2 -fsSL https://raw.githubusercontent.com/soonlabs/soon-guard-install/main/SHA256SUMS -o SHA256SUMS
shasum -a 256 -c SHA256SUMS
bash install.sh install
```

To pin this public entry, replace `main` in **both** URLs with the same reviewed
commit SHA. A checksum from this same repository checks consistency, not
independent publisher identity. Only publish the generated public bootstrap and
checksum here, never the private installer, signed kits or credentials.

## Default Claude command

Standard production and nonprod installs configure Bash, Zsh and Fish. Open a new terminal and
run `claude`; it uses the signed Guard launcher. Offline uninstall removes only
the managed shell blocks and restores native startup. Existing device registration
is preserved. Custom `--prefix` installs require `--shell-integration` to opt in;
`--no-shell-integration` keeps explicit startup. Use `--claude-executable /absolute/path/to/claude`
for a custom native CLI. One installation owns the default command at a time.
Production and nonprod use independent fixed private payloads; production defaults to Workspace soon.
[Details and Linux/Mac evidence](https://github.com/soonlabs/soonsec/blob/main/docs/evidence/2026-12-14-production-default-claude.md).
