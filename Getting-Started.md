# 🚀 Getting Started

## 1. Requirements

* Node.js
* npm
* ComputerCraft / CC:Tweaked

---

## 2. Install

```bash
npm install
```

---

## 3. Build

```bash
npm run build
```

This compiles TypeScript into Lua inside the `dist/` folder.

---

## 4. Run in ComputerCraft

1. Copy files from `dist/` to your computer
2. Run your program:

```lua
main
```

---

## 5. Your First Program

Create a file:

```text
src/projects/hello/main.ts
```

```ts
print("Hello EmberCore 🔥")
```

Build:

```bash
npm run build
```

Run in-game:

```
Hello EmberCore 🔥
```

---

## 6. Using Core

Example using an inventory:

```ts
import { Inventory } from "@core/inventory"

const chest = Inventory.fromName("minecraft:chest_0")

print(chest.size())
```

---

## 7. Next Steps

* Learn the architecture → [[Architecture]]
* Explore core systems → [[Core]]
* Discover modules → [[Modules]]
* Create your own project → [[Projects]]
