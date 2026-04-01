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

* dependency resolver
* auto installer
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
