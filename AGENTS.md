# AGENTS.md

This folder is a Hacklet workspace, checked out from `nirvanacp/devspace`. Devspace only pins the public repositories as git submodules; each folder below is its own repository with its own remote, history and instructions, and every change is committed in the repository that holds the file.

| Folder | Repository | What it is |
| --- | --- | --- |
| `runtime/` | `nirvanacp/runtime` | Everything that runs applets on a device: today the Hacklet Android app, its Rust host and the APK build |
| `hacklet/` | `nirvanacp/hacklet` | The framework applets and servelets are built with: packages, tools, the Go servelet library and the builder guidance |
| `applets/` | none, a plain folder | Applet repositories at any depth, such as `nirvana-applets/hacker-news`; a servelet lives in its applet's repository under `servelets/<id>/`, and a servelet shared by several applets lives in `applets/servelets/<id>/`, such as `bookmarks` from `nirvana-applets/bookmark-servelet` |

Other repositories cloned into the workspace folder or the applets folder stay local: the devspace `.gitignore` tracks only the files it names.

Before any task, read [runtime/AGENTS.md](runtime/AGENTS.md). It holds the rules for every repository of this workspace: layers, branches, commits, worktrees, devices and versions. Then read the instructions of the layer the task belongs to, which it names: `hacklet/factory/applets/AGENTS.md` for applet work and `hacklet/factory/servelets/AGENTS.md` for servelet work. Each repository's own `AGENTS.md` adds to these for its files.
