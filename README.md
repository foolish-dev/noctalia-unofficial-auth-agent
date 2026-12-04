# bb-auth (fork)

[![Build](https://github.com/foolish-dev/noctalia-unofficial-auth-agent/actions/workflows/nix.yml/badge.svg)](https://github.com/foolish-dev/noctalia-unofficial-auth-agent/actions/workflows/nix.yml)

> [!NOTE]
> This is a fork of
> [anthonyhab/noctalia-unofficial-auth-agent](https://github.com/anthonyhab/noctalia-unofficial-auth-agent)
> (bb-auth). It is not the official project. For installation, configuration, and support, use
> [upstream](https://github.com/anthonyhab/noctalia-unofficial-auth-agent).

![Fallback prompt](assets/screenshot.png)

bb-auth is a Linux authentication daemon for polkit elevation, GNOME Keyring prompts, and GPG pinentry.
A desktop shell can draw its prompts; when none is connected, a fallback Qt window does.

## What this fork changes

Nothing on the default branch. `main` here has the same code as upstream `main`.

The fork exists to carry one pull request:

| Branch | Upstream PR | Change |
| --- | --- | --- |
| [`fix-getpid-missing-unistd-include`](https://github.com/foolish-dev/noctalia-unofficial-auth-agent/tree/fix-getpid-missing-unistd-include) | [anthonyhab/noctalia-unofficial-auth-agent#1](https://github.com/anthonyhab/noctalia-unofficial-auth-agent/pull/1) | Adds `#include <unistd.h>` to `src/modes/pinentry.cpp`. |

`pinentry.cpp` calls `getpid()` but relied on a transitive include for its declaration. GCC 16 no longer
provides it that way, so the build fails with `'getpid' was not declared in this scope`. The one-line
include fixes the build. Other sources in the tree already include `<unistd.h>` directly.

## Building the PR branch

Requires CMake 3.16+, a C++23 compiler, Qt 6.5+ (Core, Network, DBus, Widgets, Test), and the pkg-config
modules `polkit-agent-1`, `polkit-qt6-1`, `gcr-4`, `gio-2.0`, and `json-glib-1.0` (from
[CMakeLists.txt](CMakeLists.txt)).

```bash
git clone -b fix-getpid-missing-unistd-include https://github.com/foolish-dev/noctalia-unofficial-auth-agent.git
cd noctalia-unofficial-auth-agent
./build-dev.sh build                # configures and builds in build-dev/
ctest --test-dir build-dev          # runs bb-auth-tests
```

`./build-dev.sh install` builds and installs to `~/.local`, and `./build-dev.sh enable` starts the
`bb-auth.service` user unit. Run `./build-dev.sh` with no arguments for the full command list.

With Nix, `nix build` builds the flake's default package (`bb-auth`). CI runs the same command
([nix.yml](.github/workflows/nix.yml)).

## Documentation

All features and documentation are upstream's work. See the
[upstream README](https://github.com/anthonyhab/noctalia-unofficial-auth-agent#readme),
[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md), and [docs/PINENTRY_FLOW.md](docs/PINENTRY_FLOW.md).

## License

BSD 3-Clause License, Copyright (c) 2024, Hypr Development, the same as upstream. See [LICENSE](LICENSE).
