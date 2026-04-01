# Core / Errors

## Overview
Shared error hierarchy for EmberCore runtime, config, peripheral, inventory, and tank failures.

## Responsibilities
- Provide a common base error type.
- Attach stable error codes.
- Carry optional structured context.
- Specialize failures by domain.

## API

### ErrorContext

```ts
export interface ErrorContext { [key: string]: unknown; }
```

### EmberError

```ts
export class EmberError extends Error
```

### ConfigError

```ts
export class ConfigError extends EmberError
```

### PeripheralError

```ts
export class PeripheralError extends EmberError
```

### InventoryError

```ts
export class InventoryError extends EmberError
```

### TankError

```ts
export class TankError extends EmberError
```

### RuntimeError

```ts
export class RuntimeError extends EmberError
```

## Usage

```ts
import { ConfigError } from "@core/errors";

throw new ConfigError("Missing config file", {
	path: "settings.cfg",
	action: "load_config",
});
```

## Manifest

```json
{
  "id": "errors",
  "version": "1.0.0",
  "dependencies": [],
}
```

👉 See [[Manifests]]

## Notes
Use these classes to keep failures machine-readable through the `code` and `context` fields.

## Related
- [[Core]]
- [[Manifests]]
