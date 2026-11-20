# ⚙️ Advanced Manifests

> *Building a real dependency and deployment system.*

---

## 🔗 Dependency Graph

Manifests form a graph:

```text
peripheral → inventory → project
```

👉 Enables automatic ordering and loading.

---

## 🧠 Resolution

Future system:

1. Resolve dependencies
2. Sort graph
3. Load/install

---

## 📦 Install Strategies

Projects can define installation behavior:

```json
{
  "install": {
    "root": "/apps/project",
    "startup": true,
    "preserve": ["config.lua"]
  }
}
```

> ⚠️ The installer applies `startup` and `preserve`. `root` is not applied yet: files always go to the root
> of the computer.

---

## 🎭 Roles

A project whose computers do different jobs declares **roles**. Each role maps to the module that runs it,
relative to the project and without `.lua`:

```json
{
  "name": "Smeltery",
  "version": "0.1.2",
  "dependencies": [],
  "roles": {
    "controller": "controller/controller",
    "display": "display/display"
  },
  "install": { "startup": true }
}
```

Instead of one `projects/<name>` manifest, the generator then writes one project per role:

* `projects/<name>-<role>` (`projects/smeltery-controller`, `projects/smeltery-display`);
* its files are `main.lua` and only the project files the role module loads, followed `require` by
  `require`;
* its dependencies are the components those files require.

`main.lua` must load each role **at run time**, never with a top-level `import`. Otherwise one role's install
would need the other role's files. `main` can tell which role is installed from the files on the
computer:

```ts
declare function require(this: void, module: string): unknown;

if (fs.exists("/projects/smeltery/controller/controller.lua")) {
	(require("projects.smeltery.controller.controller") as {runController: (this: void) => void}).runController();
}
```

👉 Use roles when the whole project would not fit on one computer (1 MB by default), or when each computer
only needs part of it. See [[Deployment & Installer]].

---

## 🌐 Remote Index

Index manifest enables:

* GitHub-based installs
* version lookup
* module discovery

---

## 🏷️ Metadata (Optional)

```json
{
  "name": "Inventory",
  "version": "1.2.0"
}
```

Used for UI / tooling.

---

## 🚀 Future Features

* module registry
* version locking

---

## 📏 Guidelines

* Keep manifests simple
* Avoid deep dependency chains
* Prefer explicit dependencies

---

## 🔗 Related

* [[Manifests]]
* [[Deployment & Installer]]
