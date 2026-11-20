# 🚀 Deployment & Installer

> *From TypeScript on your machine to Lua on an in-game computer.*

---

## ✨ Overview

There are two ways to put EmberCore on a computer:

* **The installer** (`embercore`) installs published components and projects from GitHub, with their
  dependencies. It is meant for players.
* **Dev mode** (`embercore-dev`) mirrors your local build onto a computer while you work. It is meant for
  developers.

Both write files **at the root** of the computer, so `require("core.config")` works as is.

---

## 📥 Installer

The installer is [`installer/embercore.lua`](https://github.com/Nikkune/EmberCore/blob/main/installer/embercore.lua),
also on [Pastebin](https://pastebin.com/PKV47STh). Put it on the computer once:

```
pastebin get PKV47STh embercore
```

### Commands

```
embercore install <id>   install a component or project with its dependencies
embercore update         update everything installed to the published versions
embercore remove <id>    remove it, and the dependencies nothing else needs
embercore list           available components and projects (installed ones marked *)
```

An id is either a full id (`modules/ui`, `core/config`, `projects/smeltery-controller`) or its last part
when that part is unique (`ui`, `config`, `smeltery-controller`).

### What it does

* Files come from the `lua` branch through `raw.githubusercontent.com`. The release workflow publishes
  that branch from `main`.
* Each component is downloaded **completely** before anything is written: a failed download writes nothing
  for that component.
* Only files whose content changed are written again.
* A file listed in the project's `install.preserve` is never overwritten once it exists (for example a
  configuration the player edited).
* A project with `install.startup: true` gets a `startup.lua` that runs its entry when the computer boots.
  An existing `startup.lua` is never replaced: the installer prints the command to run instead.
  `remove` deletes `startup.lua` only when it is still the one the installer wrote.
* `update` also removes the dependencies that nothing installed needs any more. A project that is no
  longer published is kept as it is, with a warning.
* What is installed is recorded in `/.embercore/installed`.

### Projects with roles

A project whose computers do different jobs (a controller and a display, for example) is published as **one
project per role**. Each role installs only the files it loads, not the whole project. See
[[Advanced Manifests]].

```
embercore install smeltery-controller   on the computer next to the Smeltery
embercore install smeltery-display      on the computer with the monitor
```

> 💾 A CC:Tweaked computer holds **1 MB** by default (`computer_space_limit` in the server config). Every
> compiled file carries its own copy of the Lua helpers it uses, so a large project fills a computer
> quickly. Roles keep each computer within the limit.

The paste is not updated automatically: when `installer/embercore.lua` changes, update it on Pastebin.

---

## 🔧 Dev Mode (any server)

Work in TypeScript on your machine and see every change on a computer, even on a server you do not own:

```bash
npm run dev
```

It compiles continuously (`tstl --watch`) and serves `luas/` and `scripts/ingame/`. When
[`cloudflared`](https://github.com/cloudflare/cloudflared) is installed, it also opens a public tunnel:
CC:Tweaked refuses local addresses, so the tunnel is needed even in single player. Once the new URL
answers (this can take a minute), it prints the commands to type in game:

```
wget <url>/client embercore-dev
embercore-dev <url> embercore-check ui
```

```
embercore-dev <url> <program> [args...]   first time: dev server URL and program to run
embercore-dev <program> [args...]         same server, another program
embercore-dev                             same server and program as last time
```

* It downloads only the files whose content changed, then restarts the program.
* When the program crashes, it waits for the next change.
* It only deletes files it downloaded itself.
* Ctrl+T quits.
* Its state is kept in `/.embercore/dev`.
* Two environment variables configure `npm run dev`: `DEV_PORT` (default: any free port, which the tunnel
  follows) and `DEV_TUNNEL=0` (no tunnel).

---

## 🧭 How a project finds its modules

In CC:Tweaked, `require` looks next to the running program and in `/rom`, never at the root where `core/`,
`modules/` and `utils/` are installed. The build therefore adds one line at the top of every project entry
(`projects/<name>/main.lua`):

```lua
package.path = "/?.lua;/?/init.lua;" .. package.path
```

---

## 🏗️ Releasing

1. Merge feature branches into `dev` through pull requests.
2. Open a pull request from `dev` to `main`.
3. On every push to `main`, the release workflow:
   * bumps the versions;
   * generates the manifests;
   * runs the tests;
   * publishes the `lua` branch.

Players then get the new versions with `embercore update`.

---

## 🔗 Related

* [[Manifests]]
* [[Advanced Manifests]]
* [[Getting Started]]
* [[Projects/Smeltery]]
