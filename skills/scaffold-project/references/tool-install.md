# Installing tools

Always **ask** before installing. Offer the command for the user's platform, run it only after a yes, and then run `doctor.sh` again. Prefer user-level installs (pipx, `~/.local/bin`, rustup, `go install`) over `sudo`.

**Never download a script and run it,** even from a tool's official site. Its content can change at any time, and nothing checks it. Use these sources instead, in this order:

1. The platform's package manager.
2. `pipx`, `go install` or `cargo install`, at a named version. Replace each `<version>` below with a release tag you've looked up, never `latest`.
3. A **release binary**: download a named version from the project's own releases page, check it against the checksum published with that release, and stop if it doesn't match.

If none of these work, give the user the tool's download page and let them install it.

## devenv first

The dev environment comes from devenv, so most tools below don't need a separate install. Check for `devenv` and for `podman` or `docker`. Offer only what's missing:

| Tool | Install |
| --- | --- |
| Nix | The user installs it. See [Nix](#nix) |
| devenv | `nix --extra-experimental-features 'nix-command flakes' profile install nixpkgs#devenv` |
| podman | `brew install podman`, `sudo apt-get install podman` or `sudo dnf install podman` |

### Nix

Nix adds a system service and build users, so don't install it yourself. Give the user the option for their platform, and wait until they say it's done:

- **Debian 13 or later, Ubuntu 24.04 or later, including in WSL2:** `sudo apt-get install nix-setup-systemd`, then add themselves to the `nix-users` group and log in again.
- **Fedora 44 or later:** `sudo dnf install nix`
- **Arch:** `sudo pacman -S nix`, then follow the Arch wiki's Nix page to turn on the daemon.
- **macOS and anything else:** follow the instructions at https://nixos.org/download.

If they don't want Nix, treat it as declining devenv.

### After installing

Once devenv is installed, `devenv shell` provides everything else. Avoid installing `semgrep` through Nix: the nixpkgs build has failed, so `make security-sast` runs it in a container.

If the user declines devenv, use the tables below and write the toolchain into CONTRIBUTING.md's Prerequisites. Keep `devenv.nix` out of the project only if the user asks.

## Without devenv

Detect the platform with `uname -s`. On Linux, check `/etc/os-release` (`ID`, `ID_LIKE`) and which of `brew`, `apt-get`, `dnf`, `pacman` exists.

## Toolchains

| Tool | macOS | Debian/Ubuntu | Fedora | Any |
| --- | --- | --- | --- | --- |
| uv | `brew install uv` | `pipx install uv` | `sudo dnf install uv` | `pipx install uv` |
| node + pnpm | `brew install node pnpm` | `sudo apt-get install nodejs npm` then `corepack enable pnpm` | `sudo dnf install nodejs` then `corepack enable pnpm` | https://nodejs.org, then `corepack enable pnpm` |
| go | `brew install go` | `sudo apt-get install golang` (often old, prefer go.dev tarball) | `sudo dnf install golang` | https://go.dev/dl |
| rust | `brew install rustup` (keg-only, so add its `bin` to `PATH`) | `sudo apt-get install rustup` (Debian 13, Ubuntu 24.04 or later) | `sudo dnf install rustup`, then `rustup-init` | https://rust-lang.org/tools/install, for the user to follow |
| JDK 21 + Gradle | `brew install openjdk@21 gradle` | `sudo apt-get install openjdk-21-jdk` | `sudo dnf install java-21-openjdk-devel` | sdkman: `sdk install java 21-tem && sdk install gradle` |
| .NET SDK | `brew install --cask dotnet-sdk` | Microsoft package feed / `sudo apt-get install dotnet-sdk-8.0` | `sudo dnf install dotnet-sdk-8.0` | https://dotnet.microsoft.com/download |
| cmake, ninja, clang tools | `brew install cmake ninja llvm` | `sudo apt-get install cmake ninja-build clang-format clang-tidy` | `sudo dnf install cmake ninja-build clang-tools-extra` | — |
| Godot | `brew install --cask godot` | — | — | https://godotengine.org/download |
| Unity Editor | — | — | — | Unity Hub, from https://unity.com/download. Set `UNITY_PATH` |
| Unreal Engine | — | — | — | Epic Games Launcher, or a source build from Epic's GitHub repo. Set `UE_ROOT` |

With rustup from brew or apt, run `rustup default stable` once afterwards.

Use the newest LTS or stable version available. Write the version into the project (`.python-version`, `engines`/`.nvmrc`, `go` directive, `rust-toolchain.toml`, toolchain in Gradle, `global.json`, CMake minimum).

## Shared tools

| Tool | macOS | Linux | Also |
| --- | --- | --- | --- |
| make | Xcode CLT (`xcode-select --install`) | `build-essential` / `make` package | — |
| pre-commit | `brew install pre-commit` | `pipx install pre-commit` or `uv tool install pre-commit` | — |
| gitleaks | `brew install gitleaks` | release binary from github.com/gitleaks/gitleaks/releases into `~/.local/bin` | `go install github.com/zricethezav/gitleaks/v8@<version>` |
| semgrep | `brew install semgrep` | `pipx install semgrep` or `uv tool install semgrep` | — |
| trivy | `brew install trivy` | `sudo dnf install trivy` / apt repo from trivy.dev docs / release binary from github.com/aquasecurity/trivy/releases | — |
| doxygen | `brew install doxygen` | `sudo apt-get install doxygen` / `sudo dnf install doxygen` | release binary from doxygen.nl |
| osv-scanner (C/C++) | `brew install osv-scanner` | release binary | `go install github.com/google/osv-scanner/v2/cmd/osv-scanner@<version>` |
| git-lfs (games) | `brew install git-lfs` | `sudo apt-get install git-lfs` / `sudo dnf install git-lfs` | https://git-lfs.com |
| cosign (optional: verifying releases locally) | `brew install cosign` | release binary from github.com/sigstore/cosign/releases | `go install github.com/sigstore/cosign/v2/cmd/cosign@<version>` |

## Language-specific extras

| Tool | Install |
| --- | --- |
| golangci-lint | `brew install golangci-lint`, or a release binary from github.com/golangci/golangci-lint/releases (the docs advise against `go install`) |
| govulncheck | `go install golang.org/x/vuln/cmd/govulncheck@<version>` |
| cargo-deny | `cargo install --locked cargo-deny --version <version>` |
| pip-audit, ruff, mypy, pytest | project dev dependencies via `uv add --dev`, so there's no global install |
| biome, vitest, typescript | project dev dependencies via `pnpm add -D` |
| gdtoolkit | `pipx install "gdtoolkit==4.*"`, matching the Godot major version |
| GUT | copied into the project's `addons/gut`, matching the Godot version |

If the user declines an install, carry on. Write the files by hand where an init command would have made them. The affected make targets will fail with "command not found" until the tool is installed. Say so in the hand-off.
