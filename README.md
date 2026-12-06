# devspace

A Nirvana workspace: the Genesis runtime, the Let framework and the public applets, pinned together as git submodules.

```sh
git clone --recurse-submodules https://github.com/nirvanacp/devspace.git
cd devspace
```

| Path | Repository |
| --- | --- |
| `runtime/` | [nirvanacp/runtime](https://github.com/nirvanacp/runtime) |
| `let/` | [nirvanacp/let](https://github.com/nirvanacp/let) |
| `applets/hacker-news/` | [nirvana-applets/hacker-news](https://github.com/nirvana-applets/hacker-news) |
| `applets/xlet/` | [nirvana-applets/xlet](https://github.com/nirvana-applets/xlet) |

Each submodule tracks its repository's `develop` branch. To move every submodule to the latest `develop`:

```sh
git submodule update --remote
```

Work happens inside each submodule, which is a full repository with its own history; commit and push there, then commit the new submodule pointers here. The runtime finds Let and the applets through `runtime/genesis.workspace.json`, which defaults to this layout. Read [AGENTS.md](AGENTS.md) before working in the workspace.
