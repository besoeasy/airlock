<p align="center">
  <img width="800" alt="Airlock terminal demo" src="https://github.com/user-attachments/assets/37de4ead-a3a0-41dd-8af5-46d3e848f184" />
</p>

<h1 align="center">Airlock</h1>

<p align="center">
  <strong>Instant, disposable development environments and sandboxes.</strong><br>
  Run, build, scan, and test code without cluttering or putting your host machine at risk.
</p>

<p align="center">
  <a href="https://github.com/besoeasy/airlock/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/besoeasy/airlock"></a>
  <a href="https://github.com/besoeasy/airlock/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/besoeasy/airlock"></a>
  <a href="https://github.com/besoeasy/airlock/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/besoeasy/airlock"></a>
  <a href="https://www.star-history.com/besoeasy/airlock"><img alt="Star History Rank" src="https://api.star-history.com/badge?repo=besoeasy/airlock&type=rank"></a>
</p>

## Introduction

Airlock puts your project inside a preconfigured [rootless Podman](https://podman.io/) container. Your working directory stays available at `/workspace`, while toolchains, packages, and other changes outside the workspace disappear with the container.

Use a throwaway sandbox for one-off builds and scans, or create a persistent devbox when you want to keep your environment between sessions. Airlock supports Linux, macOS, and WSL2.

## Install

Install Airlock and its container engine with one command:

```bash
curl -fsSL https://cdn.jsdelivr.net/gh/besoeasy/airlock@main/install.sh | bash
```

The installer adds `airlock` to your `PATH` and installs Podman when needed. Re-run the same command whenever you want to update Airlock.

## Usage

Launch an environment for your project:

```bash
cd my-project
airlock
```

With no `.airlock` file, running `airlock` opens an interactive menu where you can choose a runtime instead.

## Why We Built Airlock

Installing every SDK, scanner, and test tool on your host machine is slow, difficult to reproduce, and easy to pollute. Running unfamiliar project scripts with your normal user account is also risky.

Airlock gives you a clean environment on demand: launch the tools you need, keep your source mounted in place, and throw the rest away when you are done. When a longer-lived setup is useful, a persistent devbox provides the same isolation without the cleanup.

## Features

- **26 preconfigured runtimes** across programming languages, Linux distributions, security tools, and AI coding agents.
- **Disposable by default** — containers are removed automatically when you exit.
- **Live workspace mounting** — edit the same files from the host and container in real time.
- **Project configuration** — define runtimes, ports, environment variables, and setup commands in `.airlock`.
- **Persistent devboxes** — keep packages and configuration across multiple sessions.
- **Rootless and security-conscious** — uses rootless Podman, automatic SELinux relabeling, and process limits.
- **Dependency-free CLI** — one Bash script with no framework or third-party runtime required.

## Contents

- [CLI Reference](#cli-reference)
- [Supported Runtimes](#supported-runtimes)
- [Project Configuration (`.airlock`)](#project-configuration-airlock)
- [Persistent Devboxes](#persistent-devboxes)
- [Platforms & Security](#platforms--security)
- [Airlock vs Toolbox](#airlock-vs-toolbox)

---

## CLI Reference

Complete command-line interface documentation for **Airlock** (`airlock`).

### Synopsis

```text
airlock [options]
airlock [runtime]
airlock <command> [arguments...]
```

### Command & Option Reference Table

| Command / Option | Arguments | Aliases | Description |
|---|---|---|---|
| *(no arguments)* | — | — | Launches `.airlock` in current directory if present; otherwise opens interactive menu |
| `<runtime>` | `<name>` | `cpp`, `gcc`, `arch`, `kalilinux` | Launch a disposable container sandbox with `/workspace` mounted |
| `enter` | `<name>` | — | Enter an existing devbox, or create a new persistent devbox (prompts for distro) |
| `list` | — | `ls` *(menu)* | List all persistent devbox containers (`airlock-*`) and their runtime status |
| `delete` | `<name>` | `rm`, `remove` | Permanently stop and delete a persistent devbox container and its state |
| `completion` | `<bash\|zsh\|fish>` | — | Output shell autocompletion script to stdout |
| `-h`, `--help` | — | — | Display help message, available commands, runtimes, and config keys |
| `-v`, `--version` | — | — | Display version, container engine, SELinux status, active config, and check for updates |

### Commands & Arguments in Detail

#### 1. Interactive Menu & Auto-Configuration (No Arguments)

```bash
airlock
```

- **If `.airlock` is present in the current directory**:
  Airlock automatically loads the configuration, binds configured ports, sets environment variables, applies user/SELinux overrides, executes the `setup=` lifecycle hook, and drops into the container shell. Bypasses all menus and prompts.
- **If no `.airlock` exists**:
  Opens an interactive terminal menu allowing you to browse categories:
  1. Programming Languages
  2. Linux Distributions
  3. Tools & Utilities
  4. Development Boxes

#### 2. Disposable Runtime Sandboxes: `airlock <runtime>`

```bash
airlock <runtime>
```

Launches an instant, throwaway sandbox with your current working directory mounted at `/workspace`. Changes made to your project files in `/workspace` are preserved in real-time on your host machine. Any files installed outside `/workspace` or container system modifications are discarded upon exit (`--rm`).

- **Arguments:**
  - `<runtime>`: *(Required)* Name of any supported runtime or alias (e.g. `node`, `python`, `rust`, `go`, `alpine`, `ubuntu`, `gitleaks`, `semgrep`). See [Supported Runtimes](#supported-runtimes) for the complete list.
- **Supported Aliases:**
  - `c`, `cpp`, `gcc` &rarr; `docker.io/library/gcc:latest`
  - `arch`, `archlinux` &rarr; `docker.io/library/archlinux:latest`
  - `kali`, `kalilinux` &rarr; `docker.io/kalilinux/kali-rolling:latest`
- **Default Flags Applied by Airlock:**
  - `--rm`: Auto-removes container on exit.
  - `-v "$PWD:/workspace:z"`: Live workspace mount with SELinux `:z` label when applicable.
  - `-w /workspace`: Starts shell in workspace directory.
  - `--network host`: Direct access to host ports (or bridge if configured).
  - `--pids-limit 1024`: Prevents runaway fork bombs.
- **Examples:**
  ```bash
  airlock python      # Launch Python 3 sandbox with /workspace mounted
  airlock rust        # Launch Rust sandbox with cargo toolchain
  airlock cpp         # Launch GCC C/C++ compiler sandbox
  airlock gitleaks    # Scan current repository for hardcoded secrets
  airlock trivy       # Scan current repository for vulnerabilities
  ```

#### 3. Persistent Devboxes: `airlock enter <name>`

```bash
airlock enter <name>
```

Enters a long-lived, persistent development container running in the background with host networking. State, installed packages, and custom configurations persist across exits and host reboots.

- **Arguments:**
  - `<name>`: *(Required)* Name of the devbox. Must contain only alphanumeric characters, dots (`.`), underscores (`_`), or hyphens (`-`). The underlying container is named `airlock-<name>`.
- **First-Time Creation:**
  If `<name>` does not exist, Airlock prompts you to select a base operating system:
  1. Debian (`docker.io/library/debian:stable` - default)
  2. Alpine (`docker.io/library/alpine:latest`)
  3. Fedora (`docker.io/library/fedora:latest`)
  4. Ubuntu (`docker.io/library/ubuntu:latest`)
  5. Arch Linux (`docker.io/library/archlinux:latest`)
- **Resuming:**
  If the devbox already exists but is stopped, Airlock restarts it automatically before attaching an interactive shell.
- **Examples:**
  ```bash
  airlock enter mybox         # Enter or create devbox 'mybox'
  airlock enter test-env      # Enter or create devbox 'test-env'
  ```

See [Persistent Devboxes](#persistent-devboxes) for full documentation.

#### 4. List Devboxes: `airlock list`

```bash
airlock list
```

Displays a tabular list of all existing persistent development boxes (`airlock-*`), including container names, container images, and current running status.

- **Arguments:** None. (Takes no parameters; suggests `airlock enter <name>` if an argument is passed).
- **Example:**
  ```bash
  airlock list
  # NAMES              IMAGE                             STATUS
  # airlock-mybox      docker.io/library/debian:stable   Up 2 hours
  # airlock-test-env   docker.io/library/alpine:latest   Exited (0) 5 minutes ago
  ```

#### 5. Delete Devboxes: `airlock delete <name>`

```bash
airlock delete <name>
airlock rm <name>
airlock remove <name>
```

Permanently stops and removes a persistent devbox container and deletes its internal storage/state (`podman rm -f airlock-<name>`).

- **Arguments:**
  - `<name>`: *(Required)* Name of the devbox to delete.
- **Aliases:** `delete`, `rm`, `remove`
- **Examples:**
  ```bash
  airlock delete mybox
  airlock rm test-env
  ```

#### 6. Shell Autocompletion: `airlock completion <shell>`

```bash
airlock completion <bash|zsh|fish>
```

Generates ready-to-use shell completion scripts to standard output, enabling tab-completion for all commands, subcommands, and runtimes.

- **Arguments:**
  - `<shell>`: Shell type (`bash`, `zsh`, or `fish`).
  - `-h`, `--help`: Display completion usage instructions.
- **Installation Examples:**
  ```bash
  # Bash (append to ~/.bashrc or ~/.bash_profile)
  airlock completion bash >> ~/.bashrc

  # Zsh (save to your zsh completions directory)
  airlock completion zsh > ~/.zfunc/_airlock

  # Fish (save to fish completions directory)
  airlock completion fish > ~/.config/fish/completions/airlock.fish
  ```

#### 7. Global Flags

##### Help: `airlock -h` / `airlock --help`

Displays the command synopsis, available runtime categories, persistent box commands, configuration keys, and environment variables.

##### Version: `airlock -v` / `airlock --version`

Displays comprehensive runtime and environment diagnostic information:
- Installed Airlock version
- Container engine detection (`podman`)
- SELinux status and `:z` volume relabeling state
- Active container user override (if set via `AIRLOCK_USER` or `.airlock`)
- Detected `.airlock` configuration and startup setup hook (if present in the current directory)
- Upstream release check with update notification if a newer version is available on GitHub

---

## Supported Runtimes

Airlock supports **26 disposable runtimes** organized into 3 distinct categories.

Run any runtime directly using:
```bash
airlock <runtime>
```

When started, your current directory is mounted at `/workspace`. Changes to your files are synced live to your host machine. Any files written outside `/workspace` or packages installed inside the container are discarded immediately when you exit (`--rm`).

### 1. Programming Languages (10 Runtimes)

Pre-configured development toolchains for building, running, and testing code without installing compilers or language SDKs on your host.

| Runtime | Container Image | Aliases / Shell | Description |
|---|---|---|---|
| `bun` | `docker.io/oven/bun:latest` | `bash` | All-in-one JavaScript & TypeScript runtime, bundler, and package manager |
| `c` | `docker.io/library/gcc:latest` | `cpp`, `gcc` — `bash` | GCC GNU Compiler Collection for C and C++ |
| `deno` | `docker.io/denoland/deno:latest` | `bash` via `--entrypoint /bin/bash` | Modern, secure JavaScript and TypeScript runtime |
| `go` | `docker.io/library/golang:latest` | `bash` | Go programming language toolchain and compiler |
| `node` | `docker.io/library/node:lts` | `bash` | Node.js Long Term Support (LTS) with `npm` and `corepack` |
| `php` | `docker.io/library/php:cli` | `bash` | PHP Command Line Interface (CLI) |
| `python` | `docker.io/library/python:3` | `bash` | Python 3 with `pip` |
| `ruby` | `docker.io/library/ruby:latest` | `bash` | Ruby with `gem` and `bundler` |
| `rust` | `docker.io/library/rust:latest` | `bash` | Rust toolchain with `rustc` and `cargo` |
| `zig` | `docker.io/euantorano/zig:latest` | `sh` via `--entrypoint /bin/sh` | Zig compiler and build system |

### 2. Linux Distributions (7 Runtimes)

Clean, minimal operating system environments for cross-distribution testing, shell scripting, package validation, and debugging.

| Runtime | Container Image | Aliases / Shell | Description |
|---|---|---|---|
| `alpine` | `docker.io/library/alpine:latest` | `sh` | Ultra-lightweight security-oriented distribution based on musl and BusyBox |
| `archlinux` | `docker.io/library/archlinux:latest` | `arch` — `bash` | Bleeding-edge rolling release with `pacman` |
| `busybox` | `docker.io/library/busybox:latest` | `sh` | Tiny single-binary Unix toolkit for minimal shell testing |
| `debian` | `docker.io/library/debian:stable` | `bash` | Rock-solid stable distribution with `apt` (default Devbox OS) |
| `fedora` | `docker.io/library/fedora:latest` | `bash` | Upstream Linux distribution featuring `dnf` |
| `nix` | `docker.io/nixos/nix:latest` | `sh` | Purely functional package manager and reproducible environment |
| `ubuntu` | `docker.io/library/ubuntu:latest` | `bash` | Canonical Ubuntu LTS environment with `apt` |

### 3. Tools & Utilities (9 Runtimes)

Specialized developer tools, code linters, security auditors, network scanners, and AI coding agents.

| Subcategory | Runtime | Container Image | Execution / Shell | Description |
|---|---|---|---|---|
| **Linters & Quality** | `hadolint` | `docker.io/hadolint/hadolint:latest-alpine` | `sh` | Smarter Dockerfile linter validating against Docker best practices |
| **Linters & Quality** | `semgrep` | `docker.io/semgrep/semgrep:latest` | `semgrep scan` | Fast static analysis tool (SAST) for finding bugs and enforcing standards |
| **Linters & Quality** | `shellcheck` | `docker.io/koalaman/shellcheck-alpine:latest` | `sh` | Static analysis and linting tool for `sh`/`bash` scripts |
| **Security & Secrets** | `gitleaks` | `docker.io/zricethezav/gitleaks:latest` | `detect --source /workspace -v` | Scans git repos and workspace files for hardcoded secrets and API keys |
| **Security & Secrets** | `grype` | `docker.io/anchore/grype:latest` | `grype /workspace` | Fast vulnerability scanner for container images and filesystem directories |
| **Security & Secrets** | `kali` | `docker.io/kalilinux/kali-rolling:latest` | `kalilinux` — `bash` | Kali Linux rolling security, penetration testing, and forensic toolkit |
| **Security & Secrets** | `nmap` | `docker.io/instrumentisto/nmap:latest` | `sh` via `--entrypoint /bin/sh` | Network discovery and security auditing tool |
| **Security & Secrets** | `trivy` | `docker.io/aquasec/trivy:latest` | `trivy fs /workspace` | Comprehensive security scanner for CVEs, IaC misconfigs, and SBOMs |
| **AI Coding Agents** | `opencode` | `ghcr.io/anomalyco/opencode` | Entrypoint | Autonomous terminal AI coding agent running safely inside an airlocked sandbox |

### Running Scanners Non-Interactively

Several tools execute scans automatically when launched:
```bash
# Scan current repository for hardcoded secrets
airlock gitleaks

# Scan dependencies and filesystem for known vulnerabilities (CVEs)
airlock grype

# Run static application security testing (SAST)
airlock semgrep

# Scan directory for vulnerabilities, secrets, and misconfigurations
airlock trivy
```

For interactive tools (like `kali`, `shellcheck`, `hadolint`, or `nmap`), Airlock drops you into the container shell with `/workspace` mounted so you can run commands directly.

---

## Project Configuration (`.airlock`)

Airlock supports repository-level configuration via a `.airlock` file.

When a `.airlock` file is present in your current directory, running `airlock` automatically launches the container using your pre-configured settings and **bypasses all menus and prompts**.

### Creating a Configuration

Create a `.airlock` file in the root of your project. Only the runtime is required:

```ini
# .airlock
runtime=node

# Optional settings
# ports=3000 8080
# network=host
# env=NODE_ENV=development
# setup=npm install
# shell=bash
```

Airlock reads the file whenever you run `airlock` from that directory. The supported keys are listed below.

### Supported Configuration Keys

A `.airlock` file uses key-value syntax (`key=value`). Blank lines and comments starting with `#` are ignored.

| Key | Description | Example | Default |
|---|---|---|---|
| `runtime` | Target container runtime | `runtime=node` | Prompt / None |
| `ports` | Space-separated ports exposed on the same host and container port (e.g. `3000` maps `3000:3000`; values must be 1-65535) | `ports=3000 8080` | None |
| `network` | Container network mode (`host`, `bridge`, `none`) | `network=host` | `host` |
| `user` | Container user & group override (`UID:GID` or `username`) | `user=1000:1000` | Container default |
| `env` | Environment variable (*repeatable*) | `env=NODE_ENV=development` | None |
| `selinux` | SELinux `:z` volume relabeling flag override (`1` or `0`) | `selinux=1` | Auto-detected |
| `setup` | Lifecycle command to execute on start before shell | `setup=npm install` | None |
| `shell` | Shell override (`bash`, `sh`; auto-detected by default) | `shell=bash` | Auto-detected |

### Project Lifecycle Hooks (`setup=`)

The `setup=` key allows you to define a command or script that automatically executes inside the container whenever you launch the environment, right before dropping into the interactive shell.

```ini
runtime=node
setup=npm install
```

#### How Shell Compatibility Works

Containers differ in the shells they provide (e.g. Alpine, Zig, and Nix only have `/bin/sh`, whereas Ubuntu, Debian, Python, and Node have `/bin/bash`).

1. **Universal POSIX Bootstrap**:
   By default, Airlock executes your setup command with `/bin/sh` (guaranteed across 100% of POSIX container images) and then promotes to `/bin/bash` if available:
   ```bash
   sh -c "$CFG_SETUP && { command -v bash >/dev/null 2>&1 && exec bash || exec sh; }"
   ```
2. **Error Guard**:
   If the setup command fails (returns a non-zero exit code), Airlock halts immediately with an error instead of dropping into a broken session.
3. **Explicit Shell Override (`shell=`)**:
   If your setup script relies on specific shell features, specify the shell explicitly:
   ```ini
   runtime=alpine
   setup=apk add --no-cache bash curl && echo "Ready!"
   shell=bash
   ```

### Single-Token `.airlock` Files

Similar to `.nvmrc` or `.python-version`, Airlock supports single-token configuration files:

```text
python
```

When `.airlock` consists of only a runtime name, Airlock detects it immediately and launches that runtime with default settings.

### Example Configurations

#### Node.js Full-Stack Application
```ini
# .airlock
runtime=node
ports=3000 9229
env=PORT=3000
env=NODE_ENV=development
setup=npm install
```

#### Python FastAPI Application
```ini
# .airlock
runtime=python
ports=8000
env=PYTHONUNBUFFERED=1
setup=pip install -r requirements.txt
```

#### Rust Development
```ini
# .airlock
runtime=rust
ports=8080
env=RUST_BACKTRACE=1
setup=cargo build
```

#### Alpine Linux with Custom Packages
```ini
# .airlock
runtime=alpine
setup=apk add --no-cache bash git curl jq
shell=bash
```

---

## Persistent Devboxes

While Airlock's primary model is **disposable-first**, it also provides built-in support for **persistent development boxes** (`devboxes`).

A devbox is a long-lived container that maintains its filesystem state, installed packages, user modifications, and services across sessions and host reboots.

### Disposable Runtimes vs Devboxes

| Feature | Disposable Runtime (`airlock <runtime>`) | Persistent Devbox (`airlock enter <name>`) |
|---|---|---|
| **Lifecycle** | Destroyed on exit (`--rm`) | Persists until explicitly deleted |
| **Workspace** | Mounts current directory at `/workspace` | Independent isolated filesystem |
| **Userland** | User-mapped (rootless) | Root inside container (isolated by Podman) |
| **Package Installs** | Lost on container exit | Persisted across sessions |
| **Best For** | Testing repos, building code, security audits | Long-running services, complex local dev stacks |

### Managing Devboxes

#### 1. Enter or Create: `airlock enter <name>`

```bash
airlock enter mybox
```

- **Naming Rules:**
  Names must begin with an alphanumeric character and may contain letters, numbers, dots (`.`), underscores (`_`), and hyphens (`-`). The actual container on your system is prefixed as `airlock-<name>`.
- **First-Time Creation:**
  When entering a box name for the first time, Airlock detects that the container does not exist and prompts you to select an operating system:
  1. **Debian** (`docker.io/library/debian:stable` - default)
  2. **Alpine** (`docker.io/library/alpine:latest`)
  3. **Fedora** (`docker.io/library/fedora:latest`)
  4. **Ubuntu** (`docker.io/library/ubuntu:latest`)
  5. **Arch Linux** (`docker.io/library/archlinux:latest`)
- **Background Execution:**
  Airlock initializes the container with `sleep infinity` running under Podman with `--network host`.
- **Automatic Resume:**
  If a devbox was stopped (e.g. after host reboot), running `airlock enter <name>` automatically restarts the container before opening the interactive shell.

#### 2. List Boxes: `airlock list`

```bash
airlock list
```

Lists all persistent Airlock containers on your host with their container name, underlying image, and current status:

```text
NAMES              IMAGE                             STATUS
airlock-mybox      docker.io/library/debian:stable   Up 3 hours
airlock-fedora-db  docker.io/library/fedora:latest   Exited (0) 2 days ago
```

#### 3. Delete a Box: `airlock delete <name>`

```bash
airlock delete mybox
# Aliases:
airlock rm mybox
airlock remove mybox
```

Forcefully stops and deletes the container and permanently removes its internal storage (`podman rm -f airlock-<name>`).

### Inside a Devbox: Root Access & Safety

Because Airlock utilizes rootless Podman:
- You have `root` privileges **inside** the container, allowing you to run `apt install`, `dnf install`, or `pacman -S` freely without needing host sudo.
- Even as `root` inside the container, your privileges on the host are mapped to your unprivileged user account via user namespaces (`subuid`/`subgid`).
- Your host system remains completely protected against accidental corruption or rogue scripts.

---

## Platforms & Security

Airlock is designed from the ground up to run securely and reliably across modern Linux distributions, macOS, and Windows (via WSL2).

### Supported Host Operating Systems

Airlock requires **Podman** as its container runtime engine. The installer sets up Podman automatically on supported distros.

| Host OS | Manual Podman Command | Security Mechanism | Status |
|---|---|---|:---:|
| **Fedora** | `sudo dnf install podman` | SELinux (Enforcing, automatic `:z` relabeling) | Verified |
| **Red Hat Enterprise Linux (RHEL)** | `sudo dnf install podman` | SELinux (Enforcing, automatic `:z` relabeling) | Verified |
| **CentOS Stream / Rocky / AlmaLinux** | `sudo dnf install podman` | SELinux (Enforcing, automatic `:z` relabeling) | Verified |
| **Ubuntu** | `sudo apt install podman` | AppArmor | Verified |
| **Debian** | `sudo apt install podman` | AppArmor | Verified |
| **Arch Linux / Manjaro** | `sudo pacman -S podman` | Standard Linux Namespaces | Verified |
| **openSUSE** (Leap / Tumbleweed) | `sudo zypper install podman` | AppArmor / SELinux | Verified |
| **Alpine Linux** | `sudo apk add podman` | Standard Linux Namespaces | Verified |
| **macOS** | `brew install podman` | Hypervisor VM Isolation | Verified |
| **Windows (via WSL2)** | Install in WSL2 distro (e.g. `apt install podman`) | WSL2 Linux Subsystem | Verified |

### Platform Setup Details

#### macOS
Podman on macOS runs inside a lightweight, Apple Hypervisor-backed virtual machine.
Initialize and start the virtual machine once before using Airlock:
```bash
brew install podman
podman machine init
podman machine start
```

#### Windows (WSL2)
1. Ensure WSL2 is enabled: `wsl --install -d Ubuntu`
2. Open your WSL2 terminal and install Podman: `sudo apt update && sudo apt install podman`
3. Run `curl -fsSL https://cdn.jsdelivr.net/gh/besoeasy/airlock@main/install.sh | bash` inside WSL2.

### Security Architecture

#### 1. Rootless by Design
Airlock relies strictly on rootless Podman. Rootless containers run entirely within user namespaces without requiring a background daemon with root privileges.
- Files modified in `/workspace` retain your host user ID and ownership. You will never see `root:root` locked files created on your host filesystem.
- Processes running as `root` inside the container remain unprivileged on the host. Even in the event of a container escape, privileges cannot exceed those of your unprivileged user account.

#### 2. SELinux Automatic Relabeling (`:z`)
On SELinux-enforcing distributions (such as **Fedora**, **RHEL**, and **CentOS Stream**), standard volume mounts fail with `Permission denied` errors because container processes run with isolated SELinux categories.

Airlock automatically detects whether SELinux is enforcing (`selinuxenabled` or `/sys/fs/selinux/enforce`). When active, Airlock appends the `:z` flag to the workspace mount:
```bash
-v "$PWD:/workspace:z"
```
This tells SELinux to safely share the volume label with container processes without modifying host permissions or disabling security protections.

You can manually control or override this behavior:
```bash
# Force enable SELinux :z flag
AIRLOCK_SELINUX=1 airlock python

# Force disable SELinux :z flag
AIRLOCK_SELINUX=0 airlock python
```

#### 3. Fork Bomb & Process Exhaustion Protection
Untrusted dependencies or rogue recursive scripts can exhaust host PID limits. Airlock mitigates this by enforcing a hard limit on processes for all disposable containers:
```bash
--pids-limit 1024
```

### Environment Variables

| Variable | Description | Default |
|---|---|---|
| `AIRLOCK_USER` | Override container user and group inside the container (e.g. `1000:1000`, `root`) | Container default |
| `AIRLOCK_SELINUX` | Force enable (`1`) or disable (`0`) SELinux `:z` volume relabeling | Auto-detected |

---

## Airlock vs Toolbox

A technical and architectural comparison between **Airlock** and [**Toolbox** (Toolbx)](https://containertoolbx.org/).

### Architectural Comparison

| Dimension | Toolbox (Toolbx) | Airlock |
|---|---|---|
| **Primary Philosophy** | "Pet" container for immutable host OS | Instant, disposable sandboxes per project/runtime |
| **Startup** | `toolbox create` with host OS image | `airlock <runtime>` — 26 ready-to-run environments |
| **Workspace Scope** | Mounts entire `$HOME` directory | Mounts strictly current directory at `/workspace` |
| **Host Isolation** | Low isolation (shares host home, config, dotfiles) | High isolation (isolated filesystem, disposable container) |
| **Runtimes** | Single distro userland | 10 languages, 6 Linux distros, 9 developer tools |
| **Per-Project Config** | None (manual tool configuration) | Declarative `.airlock` file |
| **Cleanup** | Manual state accumulation | Automatic disposal on exit (`--rm`) |
| **Long-Lived State** | Always persistent | Opt-in via `airlock enter <name>` devboxes |
| **Engine & Platforms** | Podman, Linux-centric | Podman everywhere; verified on Linux, macOS, WSL2 |
| **Shell Completions** | No | Native completions for Bash, Zsh, and Fish |

### When to Use Which?

#### Use Toolbox when:
- You are running an immutable desktop OS (such as Fedora Silverblue, Kinoite, or openSUSE MicroOS) and need a continuous terminal workspace with persistent command-line tools installed via the system package manager.
- You want your container to share all host config files, dotfiles, and home directory data.

#### Use Airlock when:
- You want **zero toolchain clutter** on your host machine.
- You need to test, build, or debug code across **multiple languages or distros** (Python, Node, Rust, Go, Zig, Alpine, Arch, etc.) without managing version managers like nvm, pyenv, or rustup.
- You need to run **security audits, secret scanners, or linters** (Gitleaks, Grype, Trivy, Semgrep, ShellCheck, Hadolint) without installing them globally.
- You want to run **AI coding agents** (like OpenCode) in a sandbox with restricted execution scope.
- You collaborate on repositories and want a shared, declarative `.airlock` configuration that teammates can launch in one keystroke.

## Star History

<a href="https://www.star-history.com/?repos=besoeasy%2Fairlock&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=besoeasy/airlock&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=besoeasy/airlock&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=besoeasy/airlock&type=date&legend=top-left" />
 </picture>
</a>
