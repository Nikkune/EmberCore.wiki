# Core / Inventory

## Overview
High-level inventory wrapper for listing slots, querying items, and moving stacks between inventories.

## Responsibilities
- Wrap inventory peripherals safely.
- Inspect slots and item details.
- Count and search items by name.
- Move items between source and target inventories.

## API

### Inventory.fromName

```ts
public static fromName(name: string): Inventory
```

### size

```ts
public size(): number
```

### list

```ts
public list(): LuaTable<number, ItemSummary>
```

### getItem

```ts
public getItem(slot: number): ItemDetail | undefined
```

### isEmpty

```ts
public isEmpty(): boolean
```

### hasItem

```ts
public hasItem(itemName: string): boolean
```

### findFirstSlotByName

```ts
public findFirstSlotByName(itemName: string): number | undefined
```

### countItem

```ts
public countItem(itemName: string): number
```

### countAllItems

```ts
public countAllItems(): number
```

### pushTo

```ts
public pushTo(target: Inventory, fromSlot: number, limit?: number, toSlot?: number): number
```

### push

```ts
public push(target: Inventory, fromSlot: number, limit?: number, toSlot?: number): number
```

`pushTo` without the slot check: one peripheral call (one game tick) instead of two. Use it for a slot you
just read from this inventory (`list`, `getItem`), so known to exist.

### pullFrom

```ts
public pullFrom(source: Inventory, fromSlot: number, limit?: number, toSlot?: number): number
```

### moveFirstItemByName

```ts
public moveFirstItemByName(target: Inventory, itemName: string, limit?: number): number
```

### moveAllOfItem

```ts
public moveAllOfItem(target: Inventory, itemName: string): number
```

### getUsedSlots

```ts
public getUsedSlots(): number[]
```

### getFreeSlotCount

```ts
public getFreeSlotCount(): number
```

## Usage

```ts
import { Inventory } from "@core/inventory";

const input = Inventory.fromName("minecraft:chest_0");
const output = Inventory.fromName("minecraft:chest_1");

const moved = input.moveAllOfItem(output, "minecraft:iron_ore");
print(`Moved: ${moved}`);
```

## Manifest

```json
{
  "id": "inventory",
  "version": "1.0.0",
  "dependencies": ['peripheral', 'errors'],
}
```

👉 See [[Manifests]]

## Notes
Slot validation throws `InventoryError`, which makes invalid transfer calls easier to diagnose.

## Related
- [[Core]]
- [[Manifests]]
- [[Core/Peripheral]]
- [[Core/Errors]]
