# Core / Table

## Overview
Utility helpers for common object and array-like table operations.

## Responsibilities
- Extract keys and values from tables.
- Measure table size and emptiness.
- Check array membership.
- Copy, merge, and map table values.

## API

### TableUtils.keys

```ts
public static keys<T extends object>(table: T): (keyof T)[]
```

### TableUtils.values

```ts
public static values<T extends object>(table: T): T[keyof T][]
```

### TableUtils.size

```ts
public static size<T extends object>(table: T): number
```

### TableUtils.isEmpty

```ts
public static isEmpty<T extends object>(table: T): boolean
```

### TableUtils.contains

```ts
public static contains<T>(values: T[], value: T): boolean
```

### TableUtils.copyShallow

```ts
public static copyShallow<T extends object>(table: T): T
```

### TableUtils.mergeShallow

```ts
public static mergeShallow<T extends object>(base: T, override: Partial<T>): T
```

### TableUtils.mapValues

```ts
public static mapValues<T extends object, U>(table: T, mapper: (value: T[keyof T], key: keyof T) => U): Record<string, U>
```

## Usage

```ts
import { TableUtils } from "@core/table";

const merged = TableUtils.mergeShallow(
	{ enabled: true, interval: 5 },
	{ interval: 1 },
);

print(merged.interval);
```

## Manifest

```json
{
  "id": "table",
  "version": "1.0.0",
  "dependencies": [],
}
```

👉 See [[Manifests]]

## Notes
These helpers stay intentionally shallow, which keeps them predictable for Lua table data.

## Related
- [[Core]]
- [[Manifests]]
