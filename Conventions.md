# 📏 Conventions

This page defines the coding and architectural conventions used in EmberCore.

---

## 🧱 Project Structure

Always respect the main architecture:

```text id="b0p7hd"
core → modules → projects
```

### Rules

* `core/` → low-level, reusable, no dependencies on modules
* `modules/` → built on top of core
* `projects/` → entrypoints and orchestration

Never break this dependency flow.

---

## 📁 File Organization

* One main concept per file
* Keep files focused and small
* Use explicit names (`inventory.ts`, `loop.ts`, etc.)

---

## 🧠 Naming

### Classes

* PascalCase
* Noun-based

```ts id="m0zt1u"
Inventory
Peripheral
Logger
```

### Functions

* camelCase
* Verb-based

```ts id="x6n4lx"
getItem()
moveAllOfItem()
wrapPeripheral()
```

### Variables

* camelCase
* descriptive names

```ts id="b2cx7s"
inventorySize
targetSlot
energyLevel
```

---

## 🔒 Type Safety

* Always type public APIs
* Avoid `any`
* Prefer explicit interfaces

```ts id="4x4lmr"
function getItem(slot: number): ItemDetail | undefined
```

---

## ⚠️ Error Handling

Use **custom errors** instead of generic ones.

```ts id="fw7l5c"
throw new InventoryError("Invalid slot", { slot })
```

### Rules

* Always include context
* Use the appropriate error type
* Do not throw raw strings

---

## ✅ Result Pattern

Prefer `Result` when failure is expected:

```ts id="2kq4o2"
const result = Results.try(() => doSomething())
```

### When to use

* external calls
* retry logic
* recoverable errors

---

## 🔁 Loops & Parallelism

Use helpers instead of raw loops when possible:

```ts id="q0r7t7"
Loop.every(5, task)
```

```ts id="4p9qeq"
Parallel.all(taskA, taskB)
```

---

## 🧩 Modules

* Must be reusable
* Must not depend on projects
* Should expose a clean API

---

## 🚀 Projects

* Keep them thin
* Focus on orchestration
* Avoid business logic duplication

---

## 🧼 Code Style

* Keep code explicit and readable
* Avoid over-abstraction
* Prefer clarity over cleverness

---

## 📚 Next

* Architecture → [[Architecture]]
* Core systems → [[Core]]
* Modules → [[Modules]]
