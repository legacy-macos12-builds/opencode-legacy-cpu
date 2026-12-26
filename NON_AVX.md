# OpenCode 2.6.7 for older Intel Macs

This fork starts at upstream tag `v2.6.7` (`e78283a221`). It keeps the upstream
application and adds a build recipe for Intel Macs without AVX, including the
Xeon X5690 and Core 2 Duo T9900 running macOS 12.

The runtime matters more than the target name. A binary built with a runtime
that works on Westmere can still hang on Penryn, even on `--version`.
The recipe uses the separately built Penryn-compatible Bun `1.4.4-canary.1+6c1eb067e` runtime with
SHA-256:

```text
b88430d95e893b42b46a00f1087ed9886947dcb00febf4236d62212969d65ab3
```

That runtime is an external build prerequisite, not included in this source
repository. The original local Bun/JSC build tree is no longer available, so
this repository does not yet contain the patches needed to reproduce that
runtime. The checksum identifies the runtime used for the published executable;
stock Bun and the earlier Nehalem build are not substitutes for the T9900.
The runtime source and its build instructions need to be recovered before
publishing a separately reproducible runtime release. Upstream runtime notices
are preserved in [licenses/Bun-LICENSE.md](licenses/Bun-LICENSE.md), from
[Bun revision 6c1eb067e](https://github.com/oven-sh/bun/blob/6c1eb067e/LICENSE.md).

## Build

Supply the absolute path to the runtime, then install the pinned dependencies:

```sh
export BUN_BIN=/absolute/path/to/penryn-compatible/bun
BUN_JSC_useJIT=0 "$BUN_BIN" install --frozen-lockfile --ignore-scripts
sh script/build-non-avx.sh
```

OpenCode 2.6.7 also embeds FFF 0.10.5. Its npm macOS binary requires macOS 13.
Before compiling, build `fff-c` from `dmtrKovalenko/fff` commit
`459ebcdbdba094843fe5339a1a7f7dae4ced2d82` using Rust and Zig 0.16.0:

```sh
export MACOSX_DEPLOYMENT_TARGET=12.0
export RUSTFLAGS="-C target-cpu=penryn"
export CFLAGS="-mmacosx-version-min=12.0 -march=core2"
export CXXFLAGS="$CFLAGS"
export ZLOB_ZIG_CPU=core2
cargo build --locked --profile ci -p fff-c --no-default-features --features zlob
```

Keep `zig` on `PATH`. The `zlob` build invokes Zig with `-Dtarget=x86_64-macos`,
whose default minimum is macOS 13. Set `ZIG` to a wrapper that replaces that
argument with `-Dtarget=x86_64-macos.12.0` and forwards every other argument to
the real Zig binary. Clean the `zlob` package before switching wrappers: its
build script does not track the `ZIG` environment variable. Verify the resulting
`libzlob.a` objects with `otool -l`, as well as the final dylib.

Replace the installed
`@ff-labs/fff-bin-darwin-x64/libfff_c.dylib` with `target/ci/libfff_c.dylib`
before running the OpenCode build; replace the file atomically so other Bun
cache hard links are not modified. The wrapper rejects a library requiring
macOS 13 or later. Test an actual file search as well as startup.

The script verifies the runtime checksum, embeds the source package version,
uses isolated build configuration and data, and signs the executable ad hoc.
It does not install the executable. It skips the embedded web UI.
If selecting another runtime, set `BUN_SHA256` to its independently verified
checksum and repeat all hardware checks below. Do not set `BUN_COMPILE_RELEASE`:
that option downloads a different runtime.

Output:

```text
packages/cli/dist-non-avx/cli-darwin-x64/bin/opencode
```

## Verify and install

Run `--version`, `--help`, the TUI, and an authenticated API model-list request
on the actual target Mac before installation. A successful build or code
signature does not establish CPU compatibility. The build wrapper verifies only
version and signature on the build host.

Keep a rollback binary, then install atomically:

```sh
cp "$HOME/.local/bin/opencode" "$HOME/.local/bin/opencode.rollback"
install -m 755 packages/cli/dist-non-avx/cli-darwin-x64/bin/opencode \
  "$HOME/.local/bin/opencode.new"
mv "$HOME/.local/bin/opencode.new" "$HOME/.local/bin/opencode"
export OPENCODE_DISABLE_AUTOUPDATE=true
```

Persist `OPENCODE_DISABLE_AUTOUPDATE=true` in the shell or application launch
environment. An official update can replace this runtime. Restart clients and
managed servers after installation; already running processes retain their old
executable. Do not run v1 against a data directory migrated by v2.

## Compatibility changes

- Bundle the actual Node `ws` package by absolute path so Bun does not replace
  it with its older built-in shim. This preserves WebSocket server exports in 2.6.7.
- Allow Bun resolution errors that are not `Error` instances to reach the
  directory-plugin `index` and GUI entrypoint fallbacks.
- Serve authenticated `GET /api/status` as an alias of `/api/info` for older
  clients, preserving authentication.
- Run lint and `typecheck:tsc` from the pre-push hook because the Penryn Bun
  predates `bun check --no-script`.
Upstream 2.6.7 selects only the baseline target when `--single --baseline` is
requested, so no local build-script patch is needed for that. The former
30-second location-plugin activation workaround is still not applied: upstream
removed that endpoint gate and `Plugin.awaitActivation` in 2.4.5. Do not
reintroduce a wait around the new catalog architecture.


## T3 Code

Use [T3 Code Legacy 0.1.1-2 or newer](https://github.com/amstel8/t3code-legacy/releases)
for the corrected catalog merge behavior. After upgrading OpenCode, refresh its
provider status and model catalog in T3.
A catalog cached before the upgrade may offer reasoning variants the new
model does not support. For example, Big Pickle has no variants, so sending
`variant=medium` produces `Variant unavailable for opencode/big-pickle: medium`.
Clear a previously saved variant in an affected conversation as well.
Do not add fake variants to OpenCode to accommodate stale client state.

The extended activation wait also lets T3 fetch a cold catalog in one request.
It remains bounded: a plugin that never finishes still returns HTTP 503.

Local passwords, endpoints, machine notes, runtime binaries, and build outputs
are not part of this fork's source changes. No release is published by the build
script.

## Processes after a T3 response

T3 0.1.2 retains an idle provider session for up to 30 minutes. An OpenCode 2
session borrows the shared server throughout that lifetime; when its last
borrower leaves, the server owner applies a further 30-second idle deadline.
Native background tasks can extend retention. A living `opencode serve` process
therefore does not by itself mean the model is still generating.

For the 2.6.7 release, X5690 on macOS 12.7.6 passed `--version` and `--help`,
TUI start and exit, authenticated `/api/info`, `/api/status` and
`/api/model` responses, process shutdown, lint, all 33 typecheck tasks, the
plugin host tests (18) and the server process tests (5). It also
completed a real model request that called the glob tool, in an isolated data
directory. The same executable on a Core 2 Duo T9900 (macOS 12.7.6) passed
`--version` and `--help`, TUI start and exit, model listing, background service
start, and a real model request that called the glob and grep tools. A matching version and signature do not establish
that an installed binary is the Penryn-compatible one. None of this establishes
that all long or tool-heavy sessions are free of the reported intermittent high
CPU usage. Capture active-session state and a process sample while that
condition is present before attributing it to the runtime or T3.

Upstream 2.6.6 keeps the 2.3.0 background-subagent default, experimental MCP
events and background shell timeouts. The legacy patches do not replace
the session coordinator or change T3's retention policy.

## Updating this fork

Merge a specific upstream v2 release tag into `main`, then check the compatibility
patches listed above against that tag. Upstream release stamping
can produce version-only conflicts in package manifests and `bun.lock`; retain
the new release versions and its dependency graph. Keep the Penryn runtime pin
unless a replacement has passed real hardware checks.

The pre-push hook runs lint and `typecheck:tsc`. The pinned compatibility
runtime predates the `bun check --no-script` option used by upstream 2.3.0;
lint passes on that runtime, while typechecking uses upstream's existing CI
alternative:

```sh
bun turbo typecheck:tsc --concurrency=3
```

Run focused tests from their package directories, build, and repeat catalog,
terminal, idle and shutdown checks on the MacBook before installing or
publishing. Keep release notes explicit about runtime and verification limits.
