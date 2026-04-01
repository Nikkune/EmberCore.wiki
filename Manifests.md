# 📦 Manifests

> *The invisible glue that makes EmberCore modular.*

---

## ✨ Overview

In EmberCore, **manifests describe what exists** in your system.

Instead of hardcoding everything, the framework relies on simple `.manifest.json` files to:

* discover systems automatically
* organize the project
* prepare automation (build, deploy, updates)

👉 No magic. Just structured metadata.

---

## 🔥 Why It Matters

Manifests are what make EmberCore **scalable**.

Without them:

* every module would need manual wiring
* adding new features would be painful

With them:

* everything is **auto-discovered**
* your project stays **clean and modular**

---

## 📁 Where They Live

Manifests always live next to their source file:

```text id="r2n6ph"
src/core/inventory.ts
src/core/inventory.manifest.json
```

👉 Code + metadata = always in sync

---

## 🧱 Basic Structure

A manifest is intentionally simple:

```json id="z0z8tw"
{
  "name": "inventory",
  "type": "core",
  "entry": "./inventory.ts"
}
```

### Fields

* `name` → unique identifier
* `type` → `core`, `module`, or `project`
* `entry` → entry file

---

## 🧩 Types of Manifests

### 🔹 Core

Low-level building blocks.

```json id="n7a2du"
{
  "type": "core"
}
```

---

### 🔹 Module

Reusable systems built on top of Core.

```json id="6q6w0o"
{
  "type": "module"
}
```

---

### 🔹 Project

Final runnable programs.

```json id="5q0n3y"
{
  "type": "project"
}
```

---

## ⚙️ How It Works

Behind the scenes, EmberCore:

1. Scans the project for all manifests
2. Validates them
3. Builds a registry

```text id="0d4q0k"
*.manifest.json
```

This is handled by:

```text id="c6yo0v"
scripts/manifest/
```

👉 This is what enables automation later.

---

## 📏 Rules

Keep it simple:

* One manifest per main file
* Same name as the source file
* No logic — data only
* Keep it minimal

---

## 🚀 Why This Is Powerful

Manifests unlock future features:

* automatic module loading
* dependency resolution
* project installers
* GitHub deployment
* in-game updates

👉 This is the foundation for everything advanced.

---

## 🧪 Example

```text id="1c6l7v"
inventory.ts
inventory.manifest.json
```

```json id="b5j3xk"
{
  "name": "inventory",
  "type": "core",
  "entry": "./inventory.ts"
}
```

---

## 🔗 Related

* [[Advanced Manifests]]
* [[Architecture]]
* [[Conventions]]
* scripts/manifest
