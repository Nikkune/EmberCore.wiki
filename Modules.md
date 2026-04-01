# 🧩 Modules

> *Reusable systems built on top of Core.*

---

## ✨ Overview

The **Modules** layer contains higher-level systems built using Core.

Modules are designed to be:

* reusable across projects
* focused on a specific domain
* easy to compose

👉 They add real features on top of low-level building blocks.

---

## 📦 Available Modules

### 🖥️ UI

* [[Modules/UI]] → terminal & monitor rendering system

---

## Creating a Module

```text
src/modules/my-module/
  index.ts
  my-module.manifest.json
```

```json
{
  "name": "my-module",
  "version": "major.minor.patch",
  "dependencies": []
}
```

👉 See [[Manifests]]

---

## 🧱 What Modules Are For

Modules are used to:

* build user interfaces
* automate systems
* encapsulate complex logic
* provide reusable features

---

## 📏 Rules

* Must depend only on Core
* Must not depend on Projects
* Should expose a clean and simple API
* Should stay focused (one responsibility)

---

## 🚀 Future Modules

Planned additions:

* storage systems
* network / messaging
* automation controllers
* monitoring systems

---

## 🔗 Next

* Explore UI → [[Modules/UI]]
* Build a project → [[Projects]]
