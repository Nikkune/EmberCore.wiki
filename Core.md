# 🧩 Core

> *Low-level building blocks of EmberCore.*

---

## ✨ Overview

The **Core** layer provides fundamental systems used across the entire framework.

It wraps ComputerCraft APIs into **safe, reusable, and typed abstractions**.

👉 Everything else in EmberCore is built on top of Core.

---

## 🧱 What Core Provides

* Peripheral access
* Inventory management
* Energy & fluid handling
* Logging system
* Loop & parallel execution
* Error handling
* Utility helpers

---

## 📦 Modules

### 🔹 System

* [[Core/Assert]] → runtime checks & validation
* [[Core/Config]] → configuration loading & saving
* [[Core/Errors]] → structured error system
* [[Core/Logger]] → logging with levels

---

### 🔹 Hardware Abstractions

* [[Core/Peripheral]] → safe peripheral access
* [[Core/Inventory]] → item storage & transfer
* [[Core/Energy]] → energy storage abstraction
* [[Core/Tank]] → fluid storage abstraction

---

### 🔹 Execution

* [[Core/Loop]] → loop helpers & retry logic
* [[Core/Parallel]] → parallel execution utilities

---

### 🔹 Utilities

* [[Core/Result]] → result pattern (ok / error)
* [[Core/Table]] → table helpers
* [[Utils/Helpers]] → optional fields (`exactOptionalPropertyTypes`)

---

## Creating a Core File

```text
src/core/my-system.ts
src/core/my-system.manifest.json
```

```json
{
  "name": "my-system",
  "version": "major.minor.patch",
  "dependencies": []
}
```

👉 See [[Manifests]]

---

## 📏 Design Rules

* No dependency on Modules or Projects
* Small and focused APIs
* Explicit behavior (no hidden logic)
* Strong typing

---

## 🧠 Philosophy

Core is designed to be:

* **predictable** → always know what happens
* **safe** → avoid runtime errors
* **reusable** → usable in any project
* **minimal** → no unnecessary abstraction

---

## 🔗 Next

* Explore Modules → [[Modules]]
* Build a project → [[Projects]]
