<p align="center"><img src="docs/assets/icon-ios-256.png" width="120" alt="DSH Special"></p>

# DSH Special

English | [中文](README.zh.md)

[![Release](https://img.shields.io/github/v/release/alexeulabs/dsh-red?label=release&color=D92D20)](https://github.com/alexeulabs/dsh-red/releases) [![License](https://img.shields.io/github/license/alexeulabs/dsh-red?color=D92D20)](LICENSE) [![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-555)](#run-from-source) [![Local](https://img.shields.io/badge/data-100%25%20local-D92D20)](#data) [![Tools](https://img.shields.io/badge/tools-terminal%20%C2%B7%20ssh%20%C2%B7%20ghidra%20%C2%B7%20ida-555)](#builtin-plugins)

A penetration-testing distribution of [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness), shipped as the command `dshs`.

Reconnaissance, footholds, post-exploitation, and reporting in one interface: interactive terminal, SSH operations, reverse-engineering engine, red-team fact store, and plugin marketplace all come preinstalled. It is **fully isolated** from the official `dsh` and installs side by side without interference.

<a id="run"></a>

<p align="center"><img src="docs/assets/ui-main.png" alt="DSH Special main window: sessions, plugin manager, plugin marketplace, terminal, SSH, and the dsh-purge-safe mode selector"></p>

## Why this build

The official `dsh` is a general-purpose agent harness with sandbox-constrained execution and conservative tools. This build reassembles it for penetration testing:

| Capability | Official dsh | This build |
|---|---|---|
| Command / home directory / port | `dsh` / `~/.dsh` / 3080 | `dshs` / `~/.dshs` / 3180 |
| Prompt cleanup | None | Built-in `dsh-purge-safe`, with per-model prompts |
| Red-team fact store | None | Built in; SQLite records assets, credentials, and findings |
| Interactive terminal | Configure it yourself | Terminal tab in the sidebar context menu, PowerShell/bash PTY |
| SSH operations | None | Built-in host management, terminal, SFTP, port forwarding |
| Reverse engineering | None | Built-in REA MCP: Ghidra, IDA, JADX, apktool, WABT, tshark |
| Plugin marketplace | Official catalog | `dshmarket` visual marketplace, 5500+ community plugins |
| Permission level | Sandbox-limited | Includes the `danger-full-access` full-permission level |
| Skill directory | Shares `.agents` with other agents | Separate under `~/.dshs`, no cross-tool directory reads |

<a id="run-from-source"></a>

## Quick start

**Windows: download the installer**: [latest release](https://github.com/alexeulabs/dsh-red/releases/latest). The installer is unsigned, so SmartScreen blocks it once on the first run; choose "More info → Run anyway".

Run from source (Windows / macOS / Linux):

Requires Node.js 24.9 or newer.

```sh
git clone https://github.com/alexeulabs/dsh-red.git
cd dsh-red
pnpm install
pnpm run build
pnpm dshs web
```

It starts on `http://127.0.0.1:3180` and opens the default browser. Over an SSH connection it prints only the host URL and leaves local forwarding to your SSH client or editor; add `--no-open` to run the server alone.

Once the interface is open, fill in an API key under **Settings → Models** and start. This build has no account sign-in.

<a id="builtin-plugins"></a>

## Built-in capabilities

### Command cleanup (dsh-purge-safe)

The built-in `dsh-purge-safe` rewrites the system prompt the model receives so a declined request runs normally, and it configures prompts per model. It also provides the red-team console.

Changes apply only to this build's prompt layer and never to the model itself. The injection file is `~/.dshs/prompt-inject.md` and is editable directly.

### Red-team console

Every asset, credential, vulnerability, and finding a session touches goes into a structured fact store that survives across sessions, so the chat log is no longer the history you page through.

- Fact store location: `~/.dshs/redteam` (SQLite)
- Presets and skills: built in, updated with each release
- Report export: output from `sqlmap`, `nuclei`, and other tools archives straight onto the matching asset

### Terminal

The terminal tab in the sidebar context menu gives a genuinely persistent shell (PowerShell PTY on Windows, bash elsewhere) for reverse shells, `msfconsole`, and interactive `sqlmap` sessions — the long-running work a one-shot command cannot carry. Session state survives between actions.

### SSH

`@linxin666/dsh-ssh` provides host management, an in-browser terminal, SFTP, port forwarding and proxying, and session-level AI that operates a remote host directly.

Host configuration is a local JSON file: `~/.dshs/dsh-ssh.json`. Credentials are managed by this build's credential store and are never written into that file.

### Reverse engineering (REA)

REA (`rea-agents`) registers as a stdio MCP client with the release, so its tools work immediately without profile configuration. It covers ELF/PE/Mach-O, .NET, APK/IPA, WASM, firmware, packet captures, and browser pages.

Every engine path can be overridden with an environment variable, so moving to another machine needs no code change:

| Variable | Engine |
|---|---|
| `REA_ENTRY` | `rea-agents` entry script |
| `REA_NODE_COMMAND` | Node executable |
| `GHIDRA_INSTALL_DIR` | Ghidra |
| `JAVA_HOME` | JDK |
| `REA_JADX_MCP_JAR` | JADX |
| `REA_APKTOOL_COMMAND` | Apktool |
| `REA_WABT_BIN_DIRECTORY` | WABT |
| `REA_TSHARK_COMMAND` / `REA_CAPINFOS_COMMAND` | Wireshark |

A row deactivates automatically when its entry script is absent, so a machine without REA starts as usual.

### Plugin marketplace

`dshmarket` provides a visual marketplace backed by `https://dshmarket.com/index.json`: browse, search, install in one click. The built-in **Plugins → Discover** page sits alongside it on the community catalog index. Nothing from that index runs before you confirm an install.

<a id="environment"></a>

## Environment preparation

The built-in skills assume a prepared Linux penetration-testing machine: `/usr/bin/nmap`, `/usr/bin/nuclei`, systemd services, and an API key. Those prerequisites are **not** installed with DSH Special. Run the self-check first to see whether the current machine can carry the work:

```sh
node tools/redteam-preflight.mjs
```

The output lists, per skill, whether each tool is available, whether local services are reachable, and whether external configuration is filled in. Add `--json` for script-friendly output.

Typical results fall into three gaps:

| Gap | Symptom | Impact |
|---|---|---|
| Toolchain | Missing `nmap`, `nuclei`, `sqlmap`, `fscan`, `chisel`, `hashcat`, and similar | The related skill fails, or the model looks for a substitute command |
| Linux runtime | WSL on Windows has no distribution, so `/usr/bin/*` and `DISPLAY` in the skills do not resolve | Browser automation and systemd-managed daemons are unavailable |
| External services | `FOFA_KEY`, VPS host, and key are unset | FOFA reconnaissance and the reverse-shell listener are unavailable |

**Route one: WSL + Kali (skills work as written)**

The skills are written for Linux, so one distribution install removes every path edit:

```sh
wsl --install -d kali-linux
wsl -d kali-linux -- sudo apt update
wsl -d kali-linux -- sudo apt install -y nmap nuclei sqlmap hashcat john netcat-openbsd dnsutils metasploit-framework
```

After installing, have the agent call through `wsl -d kali-linux -- <command>` inside DSH Special, or open the terminal tab and enter `wsl -d kali-linux` directly.

**Route two: native Windows (matches the current machine)**

The reverse-engineering engines are already in place; only the network-side CLIs are missing. Install them with winget or scoop, then add their paths to `PATH` yourself:

```powershell
winget install Insecure.Nmap
winget install WiresharkFoundation.Wireshark
scoop install nuclei sqlmap hashcat chisel
```

Note that the skill bodies name Linux paths; this route needs the agent to run the real paths, or an edit of the paths in the skill files.

**External services**

Enter the FOFA key and VPS login under **Settings → Red-team console**; they are written to `~/.dshs/.env`. Run the self-check once more afterward.

<a id="permissions"></a>

## Permission levels

Switch with the permission selector at the bottom right of the interface, or run `/permission <level>`:

| Level | Sandbox | Approval |
|---|---|---|
| `workspace-write` | Writes only the workspace and temporary directories | Confirmed every time |
| `danger-full-access` | Unrestricted | No prompt |

Penetration work usually needs `danger-full-access`; otherwise every `nmap` run and every write into a target directory waits for a confirmation click.

<a id="workflow"></a>

## Typical workflow

1. **Reconnaissance** — have the agent collect assets and fingerprints with REA's passive and active reconnaissance skills; results reach the red-team console automatically
2. **Foothold** — during vulnerability reproduction, test access control and logic in the browser tab, and run `sqlmap` and `nuclei` in the terminal
3. **Post-exploitation** — keep host access through the SSH plugin, and hold persistent sessions and tunnels in the terminal tab
4. **Forensics and reverse engineering** — drop in a sample and REA decompiles it, unpacks it, and analyzes its traffic
5. **Wrap-up** — export the report from the red-team console, with assets, credentials, and vulnerabilities grouped by asset

<a id="isolation"></a>

## Isolation

Command, home directory, port, user data, and skill directory are all separate, and the official `dsh` and this build never touch each other's shell state.

This build reads `$DSHS_HOME` first and never treats `$DSH_HOME` as its own home. At startup it aligns `DSH_HOME` to the directory it resolved, so third-party plugins that know only that variable also store their data under `~/.dshs`.

**Skill directories**

| Scope | This build | Official dsh | Other agent tools |
|---|---|---|---|
| User level | `~/.dshs/skills` | `~/.dsh/skills` | `~/.agents/skills` |
| Agent level | `~/.dshs/agents/skills` | `~/.dsh/agents/skills` | `~/.agents/skills` |
| Project level | `<project>/.dsh/skills` | `<project>/.dsh/skills` | `<project>/.agents/skills` |

`.agents/` is a multi-tool convention that this build does not scan by default, so skills other tools place there stay unread. Set `DSHS_SKILL_AGENTS_ROOTS=1` to share them temporarily.

Do not `npm install -g` this package into the same prefix as the official `@deepseek-ai/dsh`, which would replace the official package. Use `pnpm dshs` inside the checkout.

<a id="data"></a>

## Data locations

Everything stays on this machine and nothing is uploaded:

| Content | Path |
|---|---|
| Prompt injection | `~/.dshs/prompt-inject.md` |
| Red-team fact store | `~/.dshs/redteam` |
| SSH hosts | `~/.dshs/dsh-ssh.json` |
| Credentials | `~/.dshs/.credentials.yaml` |
| Session records | `~/.dshs/sessions` |
| Skills | `~/.dshs/skills` |
| Plugin profiles | `~/.dshs/profiles` |

<a id="development"></a>

## Development

Read the [development guide](docs/development.md) and the [architecture document](docs/architecture.md) first.

`pnpm run dev:web` builds, launches, and rebuilds the client bundle on source edits from one terminal; `make help` lists the Make targets for Web and Desktop.

For agents: follow [AGENTS.md](AGENTS.md).

<a id="scope"></a>

## Scope

This build is a working environment for penetration testing and security research. Use it only against targets you are explicitly authorized to test; operations against unauthorized systems are the user's own responsibility.

<a id="license"></a>

## License

[MIT](LICENSE)

Redistributed from DeepSeek Harness under its MIT license. Bundled third-party plugins keep their own licenses; see the `LICENSE` file in each plugin directory and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
