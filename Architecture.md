# 🧱 Architecture

EmberCore is designed around a simple and scalable structure:

```text
src/
  core/
  modules/
  projects/
```

Each layer has a clear responsibility.

---

## 🔹 Core

The **Core** layer provides low-level building blocks.

It wraps ComputerCraft APIs into safe and reusable abstractions.

### Responsibilities

* Peripheral access
* Inventory management
* Energy & fluid handling
* Logging
* Loop & parallel execution
* Error & result handling

### Examples

* `Inventory` → item manipulation
* `Peripheral` → safe wrapping & validation
* `Loop` → automation patterns
* `Result` → structured error handling

➡️ [[Core]]

---

## 🔹 Modules

The **Modules** layer contains reusable systems built on top of Core.

Modules are:

* Higher-level abstractions
* Reusable across projects
* Focused on a specific domain

### Examples

* UI system
* Automation systems (future)
* Storage / network systems (future)

➡️ [[Modules]]

---

## 🔹 Projects

The **Projects** layer contains final programs.

A project is:

* An entrypoint (`main.ts`)
* A composition of Core + Modules
* A complete runnable system

### Responsibilities

* Orchestration
* Configuration
* Runtime logic

➡️ [[Projects]]

---

## 🔁 Dependency Flow

Dependencies always go in one direction:

```text
Core → Modules → Projects
```

### Rules

* Core does NOT depend on Modules or Projects
* Modules depend only on Core
* Projects can use everything

This keeps the system:

* predictable
* testable
* maintainable

---

## 🧠 Design Principles

### Separation of Concerns

Each layer has a single responsibility.

### Modularity

Everything is reusable and composable.

### Explicit over Magic

No hidden behavior, everything is visible and predictable.

### Automation First

Designed for real in-game systems.

---

## 📦 Build Output

All TypeScript code is compiled into Lua:

```text
dist/
```

* Mirrors the structure of `src/`
* Ready to be deployed in ComputerCraft

---

## 📚 Next

* See: [[Manifests]]
* Dive into Core → [[Core]]
* Explore Modules → [[Modules]]
* Build a project → [[Projects]]
