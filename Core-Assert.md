# Core / Assert

## Overview
Assertion helpers for validating values and failing fast with clear runtime errors.

## Responsibilities
- Validate generic conditions.
- Guard against nil values.
- Assert primitive and table types.
- Check peripheral presence before use.

## API

### assert

```ts
export function assert(condition: unknown, message = 'Assertion failed'): asserts condition
```

### assertNotNil

```ts
export function assertNotNil<T>(value: T | undefined | null, message: string): T
```

### assertString

```ts
export function assertString(value: unknown, name: string): asserts value is string
```

### assertNumber

```ts
export function assertNumber(value: unknown, name: string): asserts value is number
```

### assertBoolean

```ts
export function assertBoolean(value: unknown, name: string): asserts value is boolean
```

### assertTable

```ts
export function assertTable(value: unknown, name: string): asserts value is Record<string, unknown>
```

### assertPeripheral

```ts
export function assertPeripheral(value: unknown, side: string): asserts value
```

## Usage

```ts
import { assertNotNil, assertString } from "@core/assert";

const configValue: unknown = "left";
assertString(configValue, "monitorSide");

const monitorSide = assertNotNil(configValue, "monitorSide is required");
print(`Using side: ${monitorSide}`);
```

## Manifest

```json
{
  "id": "assert",
  "version": "major.minor.patch",
  "dependencies": [],
}
```

👉 See [[Manifests]]

## Notes
Useful at module boundaries to keep failures explicit and close to the source of invalid data.

## Related
- [[Core]]
- [[Manifests]]
