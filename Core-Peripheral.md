# Core / Peripheral

## Overview
Central helper for listing, wrapping, validating, and resolving ComputerCraft peripherals.

## Responsibilities
- List available peripherals and sides.
- Check presence and peripheral type.
- Wrap peripherals safely or strictly.
- Find peripherals and names by expected type.

## API

### Side

```ts
export type Side = "back" | "bottom" | "front" | "left" | "right" | "top"
```

### PeripheralName

```ts
export type PeripheralName = Side | string
```

### isSide

```ts
export function isSide(value: string): value is Side
```

### getSides

```ts
export function getSides(): Side[]
```

### Peripheral.list

```ts
public static list(): string[]
```

### Peripheral.listSides

```ts
public static listSides(): Side[]
```

### Peripheral.has

```ts
public static has(name: PeripheralName): boolean
```

### Peripheral.hasType

```ts
public static hasType(name: PeripheralName, expectedType: string): boolean
```

True when the peripheral has the given type, secondary types included (a chest is both
`minecraft:chest` and `inventory`). Falls back to the primary type on CC versions without
`peripheral.hasType`.

### Peripheral.getType

```ts
public static getType(name: PeripheralName): string | undefined
```

### Peripheral.wrap

```ts
public static wrap<T>(name: PeripheralName): T | undefined
```

### Peripheral.require

```ts
public static require<T>(name: PeripheralName): T
```

### Peripheral.wrapType

```ts
public static wrapType<T>(name: PeripheralName, expectedType: string): T | undefined
```

### Peripheral.requireType

```ts
public static requireType<T>(name: PeripheralName, expectedType: string): T
```

### Peripheral.findByType

```ts
public static findByType<T>(expectedType: string): T | undefined
```

### Peripheral.requireByType

```ts
public static requireByType<T>(expectedType: string): T
```

### Peripheral.findNameByType

```ts
public static findNameByType(expectedType: string): string | undefined
```

### Peripheral.requireNameByType

```ts
public static requireNameByType(expectedType: string): string
```

## Usage

```ts
import { Peripheral } from "@core/peripheral";

const monitorName = Peripheral.requireNameByType("monitor");
const monitor = Peripheral.requireType<MonitorPeripheral>(monitorName, "monitor");

print(`Using monitor: ${monitorName}`);
```

## Manifest

```json
{
  "id": "peripheral",
  "version": "1.0.0",
  "dependencies": ['logger', 'assert', 'errors'],
}
```

👉 See [[Manifests]]

## Notes
Strict `require*` methods throw `PeripheralError` when the lookup or type check fails.

## Related
- [[Core]]
- [[Manifests]]
- [[Core/Logger]]
- [[Core/Assert]]
- [[Core/Errors]]
