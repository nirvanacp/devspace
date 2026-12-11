# devspace

A Hacklet workspace: the runtime, the framework and the public applets, pinned together as git submodules.

```sh
git clone --recurse-submodules https://github.com/nirvanacp/devspace.git
cd devspace
```

| Path | Repository |
| --- | --- |
| `runtime/` | [nirvanacp/runtime](https://github.com/nirvanacp/runtime) |
| `hacklet/` | [nirvanacp/hacklet](https://github.com/nirvanacp/hacklet) |
| `applets/hacker-news/` | [nirvana-applets/hacker-news](https://github.com/nirvana-applets/hacker-news) |
| `applets/xlet/` | [nirvana-applets/xlet](https://github.com/nirvana-applets/xlet) |
| `applets/servelets/` | [nirvana-applets/bookmark-servelet](https://github.com/nirvana-applets/bookmark-servelet), the shared `bookmarks` servelet the two applets bundle |

Each submodule tracks its repository's `develop` branch. To move every submodule to the latest `develop`:

```sh
git submodule update --remote
```

Work happens inside each submodule, which is a full repository with its own history; commit and push there, then commit the new submodule pointers here. The runtime finds the framework and the applets through `runtime/hacklet.workspace.json`, which defaults to this layout. Read [AGENTS.md](AGENTS.md) before working in the workspace.
