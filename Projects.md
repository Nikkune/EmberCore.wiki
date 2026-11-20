# 🚀 Projects

> *Final programs built with EmberCore.*

---

## ✨ Overview

The **Projects** layer contains runnable programs.

A project is where everything comes together:

* Core systems
* Modules
* Configuration
* Runtime logic

👉 This is what you actually run in ComputerCraft.

---

## 📦 Available Projects

* 🔥 [[Projects/Smeltery]] → a Tinkers' Construct Smeltery that runs itself, controlled from a touch monitor
  (`embercore install smeltery-controller` / `smeltery-display`)

---

## 🧱 Structure

A typical project looks like:

```text id="j9s2ld"
src/projects/my-project/
  main.ts
  my-project.manifest.json
```

* `main.ts` → entrypoint
* `my-project.manifest.json` → 👉 See [🚀 Creating a New Project](#-creating-a-new-project)
* additional files → optional (logic, config, helpers)

---

## ▶️ Running a Project

After building:

```bash id="wq0x2k"
npm run build
```

Run in ComputerCraft:

```lua id="9l2k3m"
main
```

---

## 📦 What a Project Does

Projects are responsible for:

* orchestrating systems
* connecting modules together
* handling runtime logic
* managing configuration

---

## 📏 Rules

* Keep projects **thin**
* Avoid duplicating logic from Core or Modules
* Use Modules whenever possible
* Focus on composition, not implementation

---

## 🧪 Example

```ts id="8k2d1f"
import { Inventory } from "@core/inventory"

const chest = Inventory.fromName("minecraft:chest_0")

print(chest.countAllItems())
```

---

## 🚀 Creating a New Project

1. Create a folder:

```text
src/projects/my-project/
```

2. Add the main file:

```text
src/projects/my-project/main.ts
```

3. Add the matching manifest:

```text
src/projects/my-project/my-project.manifest.json
```

Example:

```json
{
  "name": "my-project",
  "version": "major.minor.patch",
  "dependencies": [],
  "install": {
    "root": "/apps/my-project",
  }
}
```

👉 See [[Manifests]]

4. Build:

```bash
npm run build
```

4. Run in-game

---

## 🔗 Next

* Split a project into roles → [[Advanced Manifests]]
* Learn Core → [[Core]]
* Explore Modules → [[Modules]]
