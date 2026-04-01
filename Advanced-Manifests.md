# ⚙️ Advanced Manifests

> *From simple metadata to a fully automated system.*

---

## ✨ Overview

Advanced manifests extend the basic manifest system with additional capabilities:

* dependencies
* versioning
* optional features
* future automation support

👉 These features are **optional**, but designed to scale EmberCore.

---

## 📦 Extended Structure

Example of an advanced manifest:

```json id="k3x9r2"
{
  "name": "inventory",
  "type": "core",
  "entry": "./inventory.ts",

  "version": "1.0.0",
  "dependencies": [],
  "tags": ["storage", "items"]
}
```

---

## 🔗 Dependencies

Declare dependencies between modules:

```json id="z8p2fm"
{
  "dependencies": ["peripheral", "logger"]
}
```

### Rules

* Must reference other manifest `name`
* Should stay minimal
* Avoid circular dependencies

### Purpose

* future dependency resolver
* automatic loading order
* validation

---

## 🏷️ Tags

Tags describe what a module does:

```json id="q2l8dj"
{
  "tags": ["ui", "rendering", "text"]
}
```

### Use cases

* filtering modules
* discovery
* tooling (CLI, UI)

---

## 🔢 Versioning

```json id="k1v9c0"
{
  "version": "1.0.0"
}
```

### Purpose

* update systems
* compatibility checks
* deployment pipelines

---

## ⚙️ Optional Fields

You can extend manifests with custom metadata:

```json id="x9m2ab"
{
  "internal": true,
  "experimental": true
}
```

### Examples

* `internal` → not exposed publicly
* `experimental` → unstable feature
* `deprecated` → planned removal

---

## 🧠 Resolution Concept (Future)

In the future, EmberCore could:

1. Resolve dependencies
2. Sort modules
3. Load automatically

```text id="p8z3l1"
peripheral → inventory → storage-module → project
```

👉 Fully automated system bootstrapping.

---

## ⚠️ Guidelines

* Keep manifests **lightweight**
* Do not over-engineer early
* Only add fields when needed
* Prefer clarity over completeness

---

## 🚀 Future Possibilities

Advanced manifests unlock:

* auto-installers
* dependency graphs
* module marketplaces
* remote updates
* version locking

---

## 🔗 Related

* [[Manifests]]
* [[Architecture]]
