# Utils / Helpers

## Overview
Small helpers to set optional fields. They work with `exactOptionalPropertyTypes`, which forbids writing
`undefined` into an optional property.

## Responsibilities
- Set a field only when a value is given.
- Build an options object step by step, skipping the values that are `undefined`.

## API

### assignIfDefined

```ts
export function assignIfDefined<T extends object, K extends keyof T>(target: T, key: K, value: T[K] | undefined): void
```

### withDefined

```ts
export function withDefined<T extends object, K extends keyof T>(target: T, key: K, value: T[K] | undefined): T
```

Same as `assignIfDefined`, and returns the target.

### createOptions

```ts
export function createOptions<T extends object>(base: T): {
	with<K extends keyof T>(key: K, value: T[K] | undefined): ...;
	done(): T;
}
```

## Usage

```ts
import { createOptions } from "@utils/helpers";

drawText(context, createOptions<DrawTextOptions>({ rect, text, style })
	.with("clipRect", context.clipRect)   // left out when undefined
	.done());
```

## Manifest

```json
{
  "id": "utils/helpers",
  "dependencies": []
}
```

👉 See [[Manifests]]

## Related
- [[Core]]
- [[Core/Errors]]
