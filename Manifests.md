# 📦 Manifests

> *The system that powers discovery, dependency resolution and deployment.*

---

## ✨ Overview

In EmberCore, manifests are **the source of truth** for everything:

* components (core + modules)
* projects
* dependencies
* files
* installation behavior

👉 Nothing is hardcoded. Everything is declared.

---

## 🧱 Manifest Types

### 🔹 Component

Represents any reusable system:

* core
* modules

```json
{
  "type": "component"
}
```

---

### 🔹 Project

Represents a runnable program:

```json
{
  "type": "project"
}
```

---

## 📦 Base Structure

```json
{
  "id": "inventory",
  "manifestVersion": 1,
  "name": "Inventory",
  "type": "component",
  "version": "1.0.0",
  "dependencies": [],
  "files": ["inventory.lua"]
}
```

---

## 📁 Project Structure

```json
{
  "id": "my-project",
  "manifestVersion": 1,
  "name": "My Project",
  "type": "project",
  "version": "1.0.0",
  "dependencies": ["inventory"],
  "files": ["main.lua"],
  "entry": "main.lua"
}
```

---

## 🔗 Dependencies

Dependencies are defined using manifest IDs:

```json
{
  "dependencies": ["peripheral", "logger"]
}
```

👉 This enables:

* dependency resolution
* load ordering
* future installers

---

## 📂 Files

```json
{
  "files": ["inventory.lua"]
}
```

Defines what should be included in builds or deployments.

---

## 🔢 Versioning

```json
{
  "version": "1.0.0"
}
```

Used for:

* updates
* compatibility
* deployment systems

---

## ⚙️ Install (Projects Only)

```json
{
  "install": {
    "root": "/apps/my-project",
    "startup": true
  }
}
```

Options:

* `root` → installation path
* `startup` → run automatically
* `preserve` → keep existing files

---

## 🧠 How It Works

The system:

1. Scans all manifests
2. Builds an index
3. Resolves dependencies
4. Prepares deployment

---

## 📦 Index Manifest

Generated file:

```json
{
  "repository": "...",
  "branch": "main",
  "components": {},
  "projects": {}
}
```

👉 Used for remote installs and updates.

---

## 📏 Rules

* One manifest per system
* IDs must be unique
* Dependencies must exist
* Keep manifests minimal
* No logic inside

---

## 🔗 Related

* [[Advanced Manifests]]
* [[Architecture]]
