# Available development tools

Lists the language toolchains installed on this host and what (if anything) must be done to make each reachable. Written for the orchestrator and any sub-agent that compiles, runs, packages, or tests code.

The harness launching a build (Codex, Gemini-CLI, Claude Code, or any other CLI agent) may start the orchestrator inside a sandboxed shell that does **not** source `~/.profile`, `~/.bashrc`, or any other init file. Tools depending on that sourcing are invisible unless explicitly activated. This file is the authoritative inventory: if a tool is named here, the build can rely on it; if it is not named here, do not assume it.

This file describes the **host environment**, not the application. Stack choices are governed by `OVERVIEW.md` ("Stack") and the files it points to.

## No desktop or display

The host is headless. No display server (no `DISPLAY`, no Wayland), no window system, no GUI, no interactive browser. Anything assuming a screen — desktop apps, GUI test runners, "open this URL in the user's browser" flows — will not work.

Headless browser tooling driven as a normal subprocess is fine: install Playwright (or similar) as a project-local npm dependency and run it in headless mode. Do not assume any browser, driver, or display utility is preinstalled — slices bring them in through the project's dependency manifest like any other library.

## What works without activation

In a fresh shell with the system-default `PATH` (`/usr/local/bin:/usr/bin:/bin:/usr/local/sbin:/usr/sbin:/sbin` or any superset) and **no profile/rc sourced**, every binary listed below resolves by name:

```
cc gcc g++ clang clang++ make cmake pkg-config
go gofmt
node npm npx corepack
deno
rustc cargo rustup rustfmt rust-analyzer clippy-driver cargo-clippy cargo-fmt
python python3 pip pip3 uv uvx
java javac jar jshell jwebserver mvn
dotnet
```

If a sandbox restricts `PATH`, ensure at minimum that `/usr/local/bin` and `/usr/bin` are present.

## What requires activation

### Ruby

Ruby is provided by RVM and is **not** on the default `PATH`. Before invoking `ruby`, `gem`, `bundle`, or `irb`, source RVM in the current shell:

```
source ~/.rvm/scripts/rvm
```

The absolute path is `/home/ai4mgreenly/.rvm/scripts/rvm`. After sourcing, those four commands resolve to the RVM default toolchain (Ruby 4.0.3). Activation must be repeated in any new shell — sub-shells without re-sourcing will not see Ruby.

## Per-language details

Versions and locations reflect what was installed and verified on this host. Smoke commands are one-liners exercising the toolchain end-to-end; run them as-is to confirm the environment.

### C and C++

- `gcc` 14.2.0, `g++` 14.2.0 at `/usr/bin/gcc`, `/usr/bin/g++`
- `clang` 19.1.7, `clang++` 19.1.7 at `/usr/bin/clang`, `/usr/bin/clang++`
- `make` 4.4.1, `cmake` 3.31.6, `pkg-config` 1.8.1
- `cc` resolves to `gcc` via Debian alternatives

Smoke:
```
echo 'int main(){return 0;}' | cc -x c -o /tmp/_cc - && /tmp/_cc; rm -f /tmp/_cc
```

### Go

- Go 1.26.2 at `/usr/local/go/bin/go`, symlinked to `/usr/local/bin/go`
- `gofmt` 1.26.2 (same arrangement)
- `GOTOOLCHAIN=auto` — a `go.mod` that pins a newer minor version will auto-fetch the matching toolchain at build time
- `GOPATH` defaults to `~/go`; module cache at `~/go/pkg/mod`

Smoke:
```
d=$(mktemp -d) && cd "$d" && go mod init s >/dev/null && \
  printf 'package main\nfunc main(){println("ok")}\n' > m.go && go run .
```

### Node.js

- Node 24.15.0 (current LTS) at `/usr/local/bin/node`
- `npm` 11.12.1, `npx` 11.12.1, `corepack` 0.34.6 — all in `/usr/local/bin`
- `corepack` is enabled and can install/manage `yarn` or `pnpm` per project

Smoke:
```
node -e 'console.log("ok")' && npm --version
```

### Deno

- Deno 2.7.13 at `~/.deno/bin/deno` (real binary), symlinked to `/usr/local/bin/deno`
- `deno upgrade` rewrites the binary in place at its user-local location; the `/usr/local/bin/deno` symlink survives upgrades

Smoke:
```
deno eval 'console.log("ok")'
```

### Ruby (requires activation — see above)

- Ruby 4.0.3 at `~/.rvm/rubies/ruby-4.0.3/bin/ruby` (after activation)
- Bundler 4.0.6, RubyGems 4.0.6
- Native gem extensions compile against system headers (gcc, make, etc.)

Smoke (activation included):
```
bash -c 'source ~/.rvm/scripts/rvm && \
  ruby -e "puts :ok" && gem --version && bundle --version'
```

When invoking Ruby from a script, sub-process, or `Makefile`, either source RVM at the top of the script or invoke the absolute path `/home/ai4mgreenly/.rvm/rubies/ruby-4.0.3/bin/ruby` directly. Do not assume an outer shell sourced it.

### Rust

- `rustc` 1.95.0 stable, `cargo` 1.95.0, `rustup` 1.29.0
- Real binaries at `~/.cargo/bin/`; symlinks at `/usr/local/bin/` for: `rustc`, `cargo`, `rustup`, `rustfmt`, `clippy-driver`, `cargo-clippy`, `cargo-fmt`, `cargo-miri`, `rust-analyzer`, `rls`, `rustdoc`, `rust-gdb`, `rust-gdbgui`, `rust-lldb`
- `rustup update` rewrites the toolchain in place at `~/.rustup/`; the symlinks survive because they target the rustup proxy binaries, not toolchain-versioned paths

Smoke:
```
d=$(mktemp -d) && cd "$d" && cargo new --quiet s && cd s && \
  cargo build --quiet && ./target/debug/s
```

### Python

- `python3` 3.13.5 at `/usr/bin/python3`
- `python` resolves to `python3` (provided by the `python-is-python3` Debian package)
- `pip3` 25.1.1; `venv` is in the standard library
- `uv` 0.11.8 and `uvx` 0.11.8 at `/usr/local/bin/uv`, `/usr/local/bin/uvx`

System-level `pip install` is blocked by PEP 668 ("externally-managed-environment") — intentional Debian behavior. Project-local installs are the supported path; pick whichever fits:

- Standard library: `python3 -m venv .venv && . .venv/bin/activate && pip install ...`
- `uv` for full project management: `uv init`, `uv add <pkg>`, `uv run ...`
- `uv pip install ...` for a venv-equivalent flow without project metadata
- `uv tool install <pkg>` for standalone CLI apps (replaces `pipx`)
- `uv python install <version>` to fetch and manage additional CPython interpreters under `~/.local/share/uv/python/` (e.g. for projects pinned to 3.14)

Smoke:
```
python3 -c 'print("ok")' && uv --version
```

### Java

- OpenJDK 25 (current LTS) under `/usr/lib/jvm/java-25-openjdk-amd64/`, exposed via Debian alternatives at `/usr/bin/java`, `/usr/bin/javac`, `/usr/bin/jar`, `/usr/bin/jshell`, `/usr/bin/jwebserver`, etc.
- Maven 3.9.9 at `/usr/bin/mvn`
- Gradle is **not** installed system-wide; if a project needs it, use the Gradle wrapper (`./gradlew`) which self-bootstraps a project-pinned version

Smoke:
```
d=$(mktemp -d) && cd "$d" && \
  printf 'class H{public static void main(String[]a){System.out.println("ok");}}\n' > H.java && \
  javac H.java && java H
```

### .NET

- .NET SDK 10.0.203 (current LTS) at `/usr/local/dotnet/`, with `/usr/local/bin/dotnet` symlinked to `/usr/local/dotnet/dotnet`
- Includes runtime, ASP.NET Core, MSBuild, NuGet
- `dotnet new`, `dotnet restore`, `dotnet build`, `dotnet run`, `dotnet test`, `dotnet add package`, `dotnet publish` all work
- Templates ship with the SDK; no extra installs required for `console`, `web`, `webapi`, `mvc`, `classlib`, `xunit`, etc.

Smoke:
```
d=$(mktemp -d) && cd "$d" && dotnet new console && dotnet run
```

## Sandbox prerequisites

The sandbox does **not** inherit the launching user's interactive shell environment. No `~/.bashrc`, `~/.profile`, `~/.bash_profile`, `direnv` hook, `nvm`/`rvm`/`pyenv` shim — none of that runs. Only what is named in this file is reliably available, on the conditions stated.

For this file to be true, the sandbox must satisfy at minimum:

- `PATH` contains `/usr/local/bin` and `/usr/bin` (any superset is fine).
- `HOME` is `/home/ai4mgreenly` and is **readable**. Activation paths (e.g. `~/.rvm/scripts/rvm`) and the real binaries behind some `/usr/local/bin` symlinks (e.g. `~/.deno/bin/deno`, `~/.cargo/bin/rustc`) live there.
- `HOME` — or, at minimum, the per-tool state directories under "If the sandbox restricts HOME writability" below — is **writable**. Every package manager here caches downloads or writes credentials under `$HOME` by default; a read-only `$HOME` surfaces as `EPERM` / `Operation not permitted` from `cargo build`, `npm install`, `mvn`, `dotnet restore`, `gem install`, `pip install`, `uv add`, and similar.
- The build runs as the user that owns that home directory.
- Outbound HTTPS to public package registries is permitted (see "Network access" below).

If the sandbox cannot grant writability to `$HOME`, use the per-tool overrides in the next section before invoking any package-manager command. Do not work around the sandbox from inside the build by vendoring dependencies by hand or rebuilding a tool that already exists.

## Do not modify the toolchain

The host's installed versions are fixed for the build's duration. The orchestrator and every sub-agent must not change them. Specifically, do not run any of:

- `rustup update`, `rustup install <version>`, `rustup self update`, `rustup default <other>`, `rustup component add` for components beyond what is already installed
- `deno upgrade`
- `gem update --system`, or any system-level `gem install` outside of `bundle install`
- `npm install -g`, `pnpm add -g`, `yarn global add`, or `corepack prepare` for a package manager not already provided by `corepack`
- `pip install` outside a project venv (PEP 668 will reject it anyway)
- `uv self update`, `uv tool install`, or `uv python install <version>` for an interpreter different from the one this file documents
- `apt install`, `apt update`, or anything else requiring root
- `dotnet workload install`, `dotnet workload update`
- any other command whose effect is to upgrade, downgrade, replace, or extend a toolchain listed here

If a slice appears to need a toolchain change, the slice is wrong. Re-scope to use the documented versions, or surface the gap and stop — do not modify the host out from under subsequent slices.

## Project-local dependency installs

These operations are explicitly allowed and expected:

- Cargo: `cargo add`, `cargo build`, `cargo fetch`, `cargo test`
- Node: `npm install` / `npm ci` / `pnpm install` / `yarn install` (project-scoped, writes `node_modules` in the project tree)
- Deno: implicit on `deno run` and explicit on `deno cache`
- Ruby: `bundle install --path vendor/bundle` (project-local; preferred), or plain `bundle install` if `~/.rvm` is writable
- Python: `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt`, or `uv add` / `uv sync`
- Go: `go mod download`, `go build`, `go test`
- Maven: `mvn install`, `mvn dependency:resolve`, `mvn package`, `mvn test`
- .NET: `dotnet restore`, `dotnet add package`, `dotnet build`, `dotnet test`

Each reads or writes a per-tool cache directory under `$HOME` by default. The orchestrator must ensure those directories are writable; if the sandbox cannot grant write access to `$HOME`, redirect each cache via env var per the table below.

## If the sandbox restricts HOME writability

Some sandboxes (notably bubblewrap-based ones — Codex's is one) bind-mount `$HOME` read-only. Binaries still resolve and start, but dependency installs fail with `Operation not permitted` because their cache directories live under `$HOME`. Either grant `$HOME` write access, or set the env vars below to a writable path (a project-local `.cache/<tool>` directory or `/tmp` subdirectory both work):

| Tool | Default cache directory | Env var override |
| --- | --- | --- |
| Cargo | `~/.cargo` | `CARGO_HOME` |
| npm (download cache) | `~/.npm` | `npm_config_cache` |
| Deno | `~/.cache/deno` | `DENO_DIR` |
| Go | `~/go`, `~/.cache/go-build` | `GOPATH`, `GOMODCACHE`, `GOCACHE` |
| pip | `~/.cache/pip` | `PIP_CACHE_DIR` |
| uv | `~/.cache/uv` | `UV_CACHE_DIR` |
| Maven | `~/.m2/repository` | `MAVEN_OPTS="-Dmaven.repo.local=<path>"` |
| dotnet (CLI state) | `~/.dotnet` | `DOTNET_CLI_HOME` |
| NuGet (package cache) | `~/.nuget/packages` | `NUGET_PACKAGES` |
| Bundler / RubyGems | `~/.rvm/gems/ruby-4.0.3` | `bundle install --path vendor/bundle` (preferred), or set `BUNDLE_PATH` and `GEM_HOME` |

The orchestrator must export these in the shell that invokes the tool; package managers read them at process start. Not needed if `$HOME` is writable — defaults work elsewhere.

When two or more sub-agents run in parallel against the same tool (e.g. two `cargo build`s, two `mvn package`s) with the cache redirected to a fixed shared directory, the package manager's per-cache lock serializes them or emits lock-contention warnings. Give each concurrent invocation a **unique** writable cache directory — typically by suffixing with a per-slice identifier (`CARGO_HOME=$(mktemp -d)` works). The default per-user cache locations under `$HOME` work for parallel invocations because the underlying tools handle single-user concurrency, but redirected paths are not automatically unique.

`RUSTUP_HOME` and similar "tool's own state" env vars are deliberately omitted: tool-update commands are forbidden above, so writes to `~/.rustup` should not occur. Caveat — `rustup --version` writes a self-update timestamp to `~/.rustup/` on every invocation and panics with `Operation not permitted` (exit 134) when that directory is read-only. Use `rustc --version` and `cargo --version` for Rust healthchecks; both are read-only.

RVM activation itself (`source ~/.rvm/scripts/rvm`) only reads `~/.rvm/`, so a read-only `~/.rvm` is fine for activation — the `bundle install --path vendor/bundle` form keeps gem writes inside the project tree.

## Verifying the sandbox before starting work

Confirm every default-PATH tool is reachable:

```
command -v cc gcc make cmake go node npm deno rustc cargo python python3 uv java javac mvn dotnet
```

Confirm Ruby is activatable:

```
bash -c 'source ~/.rvm/scripts/rvm && command -v ruby gem bundle'
```

If either reports a missing binary, the sandbox is restricting `PATH` (often by omitting `/usr/local/bin` or `/usr/bin`), or — for Ruby — the home directory is not visible. Fix the sandbox; do not work around it by reaching for a different language than the slice calls for.

## Network access

All package managers above (`npm`, `cargo`, `gem`, `pip`, `uv`, `mvn`, `nuget` via `dotnet`, `go mod`, `deno`; `apt` is not used by builds) require outbound network access to their public registries during initial install or fetch. The host has unrestricted outbound HTTPS. If a sandbox revokes network access mid-build, dependency resolution will fail; mitigation is to fetch all dependencies before going offline, not to vendor by hand.
