# Guilda Installer

Installs the **Guilda** kit (Arko Labs) at a **pinned version**, checking the package's **SHA-256** before unpacking it.
This repository only contains the installer, no kit code.

**Latest version: 2.9.6.** Always use the latest unless your team has pinned another one.

*Versão em português: [README.md](README.md).*

**Kit license:** Copyright (c) 2026 Arko Labs. All rights reserved. Use is allowed under the Guilda subscription terms. The full text is in the package's `LICENSE`.

## First: access to the kit

**The kit package requires access to the `camilooscargbaptista/guilda` repository** (private). The installer downloads
each version's package from that repository's releases through the **GitHub CLI (`gh`)**, using your login:

```bash
gh auth login          # with an account that has access to camilooscargbaptista/guilda
gh auth status         # check the account before installing
```

Without that access, the installer stops with a clear error and installs nothing.

## Mac, Linux and Git Bash (Windows)

```bash
curl -fsSLO https://install.arkolabs.ia.br/instalar.sh     # or download it from this repository's release
curl -fsSLO https://install.arkolabs.ia.br/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing                   # on a Mac: shasum -a 256 -c SHA256SUMS --ignore-missing
bash instalar.sh --versao 2.9.6
```

## Windows (PowerShell)

```powershell
Invoke-WebRequest https://install.arkolabs.ia.br/windows -OutFile instalar.ps1
Invoke-WebRequest https://install.arkolabs.ia.br/SHA256SUMS -OutFile SHA256SUMS
(Get-FileHash instalar.ps1 -Algorithm SHA256).Hash          # compare with the instalar.ps1 line in SHA256SUMS
powershell -ExecutionPolicy Bypass -File instalar.ps1 -Versao 2.9.6
```

## What the installer does

1. Reads the expected hash of the requested version's package (`guilda-<version>.tar.gz`) from `SHA256SUMS`. A version
   that is not listed **stops** with a clear error (exit 4).
2. Downloads the package from that version's release in the kit repository, using your `gh`.
3. Checks the SHA-256. **If it does not match, it stops and installs nothing** (exit 3).
4. Unpacks the package into `~/.guilda/kits/<version>` (or `--destino`), without overwriting anything that exists.

Never use `curl … | bash`: download, check the hash, and only then run it.

All published versions are listed in [README.md](README.md#versões); their hashes are in `SHA256SUMS`, which also
covers `instalar.sh` and `instalar.ps1`.

## From zero to a real task

After installing the kit (above), this is the path to the first PR. `<KIT>` is the kit folder
(`~/.guilda/kits/<version>`, or your clone); `<PROJECT_FOLDER>` is an absolute path; `<REPO>` is the project's
repository URL.

**What has been tested and what has not.** On Windows the whole path runs: the full proof, the real loop and the
service. On a Mac, the proof covered installation, the guard, `--atualizar` and the doctor (E0 to E8). **Not yet tested
on a real Mac:** the loop with tabs and dispatcher rounds, and the service (`guilda religar`). On a Mac, use the tabs
and write down every error.

### 1. Prerequisites
| | Mac (zsh) | Windows (Git Bash) |
|---|---|---|
| python 3.9+ | `python3 --version` | `python --version` |
| libraries | `python3 -m pip install --user markdown pyyaml` | `python -m pip install --user markdown pyyaml` |
| GitHub | `gh auth status` | `gh auth status` |
| Claude Code, logged in | `claude -p "reply only OK" --model haiku --max-turns 1` → `OK` | same |

If you are not logged in (`Failed to authenticate`, `OAuth`, `/login`), run `claude`, do `/login` and try again.

### 2. Installing into the project (one command)
```bash
python3 <KIT>/laco/guilda.py novo <REPO> --raiz <PROJECT_FOLDER> --dono "Your Name" ; echo EXIT=$?
```
It clones the repo, creates the tabs (dev and qa), the ritual, the guard and the board, and ends with the **next steps
for your system**. The service starts switched off. On Windows the command is `python` instead of `python3`.

### 3. Starting the loop
1. **Check:** `python3 <KIT>/laco/guilda.py doctor <PROJECT_FOLDER>`. Nothing may be in "bloqueia" (blocking).
2. **The machine must not sleep:**
   - on a Mac, `caffeinate -dims` in its own tab;
   - on Windows, Settings → Power → Sleep: Never.
3. **The tabs:** follow `<PROJECT_FOLDER>/oraculo/laco/ABRIR-ABAS.md`, in your system's column and in order (the oracle
   first). On a Mac, Cmd+T opens a new tab.
4. **The service**, optional: on Windows, `python <KIT>/laco/guilda.py religar <PROJECT_FOLDER>` runs the dispatcher every
   5 minutes. On a Mac it has never been tested.

### 4. The task
Ask the oracle in its tab, or create the card with
`python3 <PROJECT_FOLDER>/oraculo/board/novo_card.py --help`. Follow it with
`python3 <KIT>/laco/guilda.py board <PROJECT_FOLDER> --vivo`. Anything waiting on you shows up under ⏱.

### 5. The end
The loop takes the task to the PR through the gates: the contract, red, implementation, verification, review and the
PR. **The merge is always yours:** review the PR on GitHub and merge it. After that, the card moves to done.

### What can go wrong
| symptom | what to do |
|---|---|
| `claude` not logged in | `claude`, then `/login` |
| the loop stopped overnight | the machine went to sleep: see item 2 of step 3 |
| a `/var/…` × `/private/var/…` path blocked (Mac) | copy the line from `oraculo/_log/guarda/<date>.jsonl`: it is a BUG |
| `python3`, `gh` or `claude` not found in a tab | open the tab from the terminal, not from Finder or Explorer; check with `which` |
| the doctor says "bloqueia" | run the command it shows on the same line |
| the service does not run on a Mac | it has never been tested there: use the tabs and write down the error |
