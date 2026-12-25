<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
    <img src="assets/banner-light.png" width="860" alt="airlock — disposable dev sandboxes · rootless podman · 26 runtimes. instant, disposable development environments and sandboxes.">
  </picture>
</p>

<p align="center">
  <a href="#security"><img alt="platform: linux | wsl2" src="https://img.shields.io/badge/platform-linux%20%7C%20wsl2-e8e8e8?style=flat-square&labelColor=0f0f0f"></a>
  <a href="#quick-start"><img alt="install: curl | bash" src="https://img.shields.io/badge/install-curl%20%7C%20bash-e8e8e8?style=flat-square&labelColor=0f0f0f"></a>
  <a href="#usage"><img alt="runtime: rootless podman" src="https://img.shields.io/badge/runtime-rootless%20podman-e8e8e8?style=flat-square&labelColor=0f0f0f"></a>
  <a href="https://github.com/besoeasy/airlock/releases"><img alt="release: latest GitHub release" src="https://img.shields.io/github/v/release/besoeasy/airlock?style=flat-square&labelColor=0f0f0f&color=e8e8e8"></a>
  <a href="https://github.com/besoeasy/airlock/blob/main/LICENSE"><img alt="license: MIT" src="https://img.shields.io/badge/license-MIT-e8e8e8?style=flat-square&labelColor=0f0f0f"></a>
</p>

<p align="center">
  <a href="#why-airlock">why</a> ·
  <a href="#quick-start">quick start</a> ·
  <a href="#usage">usage</a> ·
  <a href="#how-it-works">how it works</a> ·
  <a href="#security">security</a> ·
  <a href="#troubleshooting">troubleshooting</a> ·
  <a href="#for-maintainers">maintainers</a> ·
  <a href="#development">development</a>
</p>

Installing every SDK, scanner, and test tool on a workstation leaves a long tail of version drift and half-configured shells; running an unfamiliar project's scripts with your normal user account carries the rest of the risk. Airlock runs the project in a throwaway rootless Podman container, mounts only the current directory at `/workspace`, and deletes the container when you exit.

What makes it different is the shape of the tool: one Bash script with 26 ready-to-use runtimes, a small `.airlock` file that captures a project's environment for teammates, and one command (`airlock`) that needs no YAML, daemon, or host-side toolchain. When state must persist, `airlock enter <name>` keeps a devbox around without changing the disposable default.

<p align="center">
  <img src="assets/demo.gif" width="760" alt="Terminal demo: airlock --version, airlock list, then the interactive airlock menu; typing q exits the menu.">
</p>

## quick start

1. **install.** Run the installer as your normal user. It places `airlock` in `~/.local/bin`, adds that directory to your `PATH`, and installs Podman with your package manager if it is missing. This repo publishes no distro package or prebuilt binary; this installer is the supported route. macOS is not supported.

   <details open>
   <summary><strong>linux &amp; wsl2</strong></summary>

   On Windows, run this inside your WSL2 distribution (for example Ubuntu), not in PowerShell.

   ```bash
   curl -fsSL https://cdn.jsdelivr.net/gh/besoeasy/airlock@main/install.sh | bash
   ```

   </details>

   <details>
   <summary><strong>fedora / rhel / centos stream</strong></summary>

   Podman prerequisite if you prefer to install it yourself; the installer can also install Podman for you:

   ```bash
   sudo dnf install podman
   ```

   Then run the installer:

   ```bash
   curl -fsSL https://cdn.jsdelivr.net/gh/besoeasy/airlock@main/install.sh | bash
   ```

   </details>

   <details>
   <summary><strong>debian / ubuntu</strong></summary>

   Podman prerequisite if you prefer to install it yourself; the installer can also install Podman for you:

   ```bash
   sudo apt install podman
   ```

   Then run the installer:

   ```bash
   curl -fsSL https://cdn.jsdelivr.net/gh/besoeasy/airlock@main/install.sh | bash
   ```

   </details>

   <details>
   <summary><strong>arch / manjaro</strong></summary>

   Podman prerequisite if you prefer to install it yourself; the installer can also install Podman for you:

   ```bash
   sudo pacman -S podman
   ```

   Then run the installer:

   ```bash
   curl -fsSL https://cdn.jsdelivr.net/gh/besoeasy/airlock@main/install.sh | bash
   ```

   </details>

   <details>
   <summary><strong>opensuse / alpine</strong></summary>

   Podman prerequisite if you prefer to install it yourself; the installer can also install Podman for you:

   ```bash
   # openSUSE
   sudo zypper install podman
   # Alpine
   sudo apk add podman
   ```

   Then run the installer:

   ```bash
   curl -fsSL https://cdn.jsdelivr.net/gh/besoeasy/airlock@main/install.sh | bash
   ```

   </details>

2. **launch a project.** Create a `.airlock` file in a project directory and run `airlock`; it loads the configuration with no prompts:

   ```bash
   mkdir hello-airlock && cd hello-airlock
   printf 'runtime=python\n' > .airlock
   airlock
   ```

   The first launch pulls `docker.io/library/python:3`, mounts this directory at `/workspace`, and opens the container's Bash shell. Try `python --version`, then `exit`: the container disappears, and files written to `/workspace` remain on the host. To launch without a config file, run `airlock <runtime>` (for example `airlock python`) and press <kbd>Enter</kbd> at the ports prompt for `--network host`, or run plain `airlock` to pick from the menu.

3. **update.** Re-run the same installer. It replaces `~/.local/bin/airlock` atomically and stamps the newest release tag into the installed copy; `airlock --version` reports that tag and checks whether a newer release exists.

## why airlock

| **disposable by default** | **workspace, not your home** | **rootless podman** |
|---|---|---|
| Every `airlock <runtime>` run starts from its image and exits with `--rm`. Packages, caches, and files outside `/workspace` vanish when you leave. | Only the current directory is bind-mounted at `/workspace`, so host edits and container edits see the same files. Your home directory and dotfiles stay out of the container. | Containers run in rootless Podman user namespaces with no root daemon, and `--pids-limit 1024` caps fork-heavy builds. SELinux hosts get `:z` relabelling automatically. |

| **26 runtimes** | **declarative `.airlock`** | **persistent devboxes** |
|---|---|---|
| Ten language toolchains, seven Linux distributions, and nine security, lint, and agent tools are ready by name. Aliases such as `cpp`, `arch`, and `kali` work too. | Commit a tiny `key=value` file and `airlock` launches the same environment with no prompts. Single-token files such as `python` work like `.nvmrc`. | When state must survive, `airlock enter <name>` keeps an `airlock-<name>` container around. Resume it later with the same command, or remove it with `airlock delete <name>`. |

## usage

| command | what it does |
|---|---|
| `airlock` | Launch `.airlock` from the current directory, or open the interactive menu when none exists |
| `airlock <runtime>` | Start a disposable container with `$PWD` mounted; asks for ports when there is no `.airlock` |
| `airlock enter <name>` | Enter a persistent devbox; creates it and asks for a distro if new, restarts it if stopped |
| `airlock list` | List `airlock-*` containers with image and status |
| `airlock delete <name>` | Stop and remove a devbox and its state; aliases `rm` and `remove` |
| `airlock completion <shell>` | Print a completion script for `bash`, `zsh`, or `fish` to stdout |
| `airlock -h`, `airlock --help` | Show commands, runtimes, config keys, and environment variables |
| `airlock -v`, `airlock --version` | Show the version, latest release, and any active SELinux or config state |

### inputs: `.airlock`

A `.airlock` file in `$PWD` holds literal `key=value` lines; blank lines and `#` comments are ignored. A file containing just one runtime name, such as `python`, is shorthand for `runtime=python`.

| key | value | notes |
|---|---|---|
| `runtime` | runtime name | required unless the file is a single runtime token |
| `ports` | space-separated ports, `1`–`65535` | Each port maps `p:p`; takes precedence over `network` |
| `network` | `host`, `bridge`, or `none` | Defaults to `host`; ignored when `ports` is set |
| `user` | container user, e.g. `1000:1000` | Overrides the container user |
| `env` | `KEY=VALUE` | Repeatable; one variable per line |
| `selinux` | `1` or `0` | Force `:z` volume relabelling on or off |
| `shell` | `bash` or `sh` | Overrides the runtime's default shell |

| environment variable | effect |
|---|---|
| `AIRLOCK_SELINUX=1` / `0` | Force `:z` relabelling on or off |
| `AIRLOCK_USER=<uid:gid>` | Override the container user |
| `NO_COLOR=1` | Disable Airlock's terminal colours |

### sources: runtimes

There are 26 canonical runtimes, plus aliases in parentheses.

| group | runtimes |
|---|---|
| languages | `bun`, `c` (`cpp`, `gcc`), `deno`, `go`, `node`, `php`, `python`, `ruby`, `rust`, `zig` |
| distros | `alpine`, `archlinux` (`arch`), `busybox`, `debian`, `fedora`, `nix`, `ubuntu` |
| tools | `gitleaks`, `grype`, `hadolint`, `kali` (`kalilinux`), `nmap`, `opencode`, `semgrep`, `shellcheck`, `trivy` |

Images come from Docker Hub, except `opencode` from GHCR; the first run pulls the image if it is not cached.

### naming and output notes

- Devbox names must start with a letter or digit and may contain letters, digits, `.`, `_`, and `-`. The Podman container is named `airlock-<name>`.
- Airlock itself writes no files into your project. Disposable runtimes use `$PWD` directly at `/workspace` and `--rm` removes the container on exit.
- A devbox's writable state stays inside Podman until `airlock delete <name>` (or `rm` / `remove`) removes the container. `airlock list` shows the `airlock-*` containers.
- If `.airlock` sets both `ports` and `network`, `ports` wins and Airlock prints a warning.

### a real transcript

```console
$ airlock --version
Airlock dev
Latest release: 2026.12.25
$ airlock list
NAMES       IMAGE       STATUS
```

`dev` is what a repository checkout reports; copies installed by `install.sh` are stamped with their release tag (see quick start, step 3). Running `airlock` with no `.airlock` opens the menu shown in the demo above; press <kbd>q</kbd> to quit.

## how it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/flow-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/flow-light.png">
    <img src="assets/flow-light.png" width="1000" alt="Flow diagram: configure, resolve, run, discard, then loop to the next project.">
  </picture>
</p>

1. **configure.** On start, `airlock` looks for `.airlock` in `$PWD`. A `key=value` file loads the runtime and any ports, network, user, environment, SELinux, or shell settings; a single-word file is shorthand for `runtime=<word>`. With no file, `airlock` opens the category menu, while `airlock <runtime>` skips the menu and prompts for ports instead.
2. **resolve.** Airlock requires Podman and has no Docker fallback. On SELinux-enforcing hosts it appends `:z` to the workspace mount unless told otherwise. `ports` becomes one `-p p:p` per entry; otherwise the container gets `network` (default `host`). `env`, `user`, and `shell` overrides are folded into the run flags.
3. **run.** The final call is rootless `podman run -it --rm --pids-limit 1024` with `-v "$PWD:/workspace"` (plus `:z` when needed) and `-w /workspace`, followed by the runtime image and its shell or scan command. The image is pulled if missing; your home directory is not mounted.
4. **discard.** When the shell exits, `--rm` deletes the container and everything outside `/workspace` is gone. `airlock enter <name>` takes the other path: it creates a detached `airlock-<name>` container running `sleep infinity`, then opens a shell with `podman exec`. Exiting that shell leaves the container running; after a reboot, `airlock enter` restarts it before attaching. `airlock delete <name>` removes it and its state.

The `next project` arrow is the disposable loop: because `--rm` keeps nothing between runs, the next project starts from a clean image again.

## security

- **Rootless by design.** `install.sh` refuses to run as root and installs per-user; `airlock` itself never calls `sudo`. Run it as your normal user so containers run in Podman user namespaces.
- **Workspace-only mount.** Disposable runtimes bind-mount only `$PWD` at `/workspace`; devboxes use their own container filesystem. On SELinux-enforcing hosts, `:z` is added automatically.
- **Process cap.** Every sandbox and devbox is created with `--pids-limit 1024` to blunt fork bombs.
- **Clean exit.** Disposable runtimes use `--rm`; persistent devboxes are only removed by `airlock delete <name>`, which runs `podman rm -f`.
- **Config is data.** `.airlock` is parsed as `key=value` text and never sourced as shell code; ports are validated as numbers from `1`–`65535` before use.

> [!IMPORTANT]
> Airlock is a workflow and isolation convenience, not a hardened security boundary. Containers share the host kernel; rootless Podman reduces privilege and blast radius, but it cannot make hostile code safe. The default network mode is `host` (no network isolation) unless `.airlock` sets `ports` or `network`, and the workspace directory is readable and writable from inside the container. Review a project's `.airlock` and scripts before running them. Use `network=none` in `.airlock` when a task does not need networking.

## troubleshooting

| message | what to do |
|---|---|
| `Error: Podman is required but not installed.` | Install Podman with your package manager, or re-run `install.sh`; verify with `podman --version`. |
| `Error: Box name required (e.g. airlock enter mybox).` | Add a devbox name: `airlock enter <name>`. |
| `Error: Box name required (e.g. airlock delete mybox).` | Add a devbox name: `airlock delete <name>`. |
| `Error: Invalid box name: 'bad name'.` | Use a name starting with a letter or digit, containing only letters, digits, `.`, `_`, and `-`. |
| `Error: Devbox 'ghost' not found (airlock-ghost).` | Check `airlock list` for the devbox; the container name is `airlock-<name>`. |
| `Error: Invalid .airlock runtime: 'bogus'.` | Use one of the runtime names from the sources table above, or run `airlock --help`. |
| `Error: Invalid .airlock ports entry: 'abc' (expected a number 1-65535).` | Replace `ports` with space-separated numbers from `1`–`65535`, or remove the line. |
| `Error: Invalid port: 'cat' (expected a number 1-65535).` | At the ports prompt, enter numbers separated by spaces, or press <kbd>Enter</kbd> for `--network host`. |
| `Error: Unknown option: frobnicate.` | Check the command spelling with `airlock --help`; plain names must be runtimes. |

## for maintainers

`airlock` is the whole CLI: one Bash script with the runtime table, config parser, devbox commands, and menu. `install.sh` is a separate installer that downloads or copies `airlock` into `~/.local/bin` and ensures Podman; `.github/workflows/release.yml` handles releases. There is no package registry or binary build step.

### publishing a release

1. Open **Actions → Release → Run workflow**. Leave the tag blank to use the UTC date as `YYYY.MM.DD`, or pass a custom tag; a numeric suffix is appended if the tag already exists.
2. The workflow runs `bash -n airlock && bash -n install.sh`, creates a GitHub release on `origin/main` with commit notes since the previous tag, and prunes all but the newest 60 releases.
3. `install.sh` resolves the newest release tag through the GitHub release redirect, downloads `https://cdn.jsdelivr.net/gh/besoeasy/airlock@<tag>/airlock`, and stamps that tag into the installed copy's `VERSION`. When offline or when no release matches, it falls back to `main`.

The repository itself keeps `VERSION="dev"`; do not bump it by hand.

### extending airlock

- **Runtime:** add the name to `RUNTIMES_ALL`, `is_known_runtime()`, the dispatch `case` near the bottom of `airlock`, and the image/shell mapping in `launch()`. Add it to the relevant menu function if it should appear there. The bash, zsh, and fish completions are generated from `RUNTIMES_ALL`.
- **Config key:** parse it in `load_airlock_config()`, validate it before it reaches Podman (see `get_network_args()` and `launch()`), and document it in `show_help()`.
- **Safety checks:** keep new values inside quoted arrays or validated numbers; the script avoids interpolating `.airlock` values into raw option strings.

## development

```bash
git clone https://github.com/besoeasy/airlock.git
cd airlock
bash -n airlock && bash -n install.sh
./airlock --help
./airlock list
```

To exercise the installer from a checkout as your normal user, run `./install.sh`; it copies the local `airlock` into `~/.local/bin` instead of downloading it, and leaves the version as `dev`. Running the installer as root is rejected by design. Continuous integration only runs the two `bash -n` checks during a release; there is no test suite.

<p align="center">
  <a href="https://github.com/besoeasy/airlock">repo</a> ·
  <a href="https://github.com/besoeasy/airlock/releases">releases</a> ·
  <a href="https://github.com/besoeasy/airlock/issues">issues</a> ·
  <a href="https://github.com/besoeasy/airlock/blob/main/LICENSE">MIT license</a>
</p>

<p align="center">
  <sub>Airlock is an independent project by <a href="https://github.com/besoeasy">besoeasy</a>, not affiliated with other tools that share the name.</sub>
</p>
