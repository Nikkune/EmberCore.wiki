# Core / Result

## Overview
Typed success/error result primitives inspired by Rust-style result handling.

## Responsibilities
- Represent success and failure without exceptions.
- Expose helpers for mapping values and errors.
- Provide unwrap and fallback utilities.
- Capture thrown errors into `Result` values.

## API

### Ok

```ts
export interface Ok<T>
```

### Err

```ts
export interface Err<E = EmberError>
```

### Result

```ts
export type Result<T, E = EmberError> = Ok<T> | Err<E>
```

### ok

```ts
export function ok<T>(value: T): Ok<T>
```

### err

```ts
export function err<E = EmberError>(error: E): Err<E>
```

### Results.ok

```ts
public static ok<T>(value: T): Ok<T>
```

### Results.err

```ts
public static err<E = EmberError>(error: E): Err<E>
```

### Results.isOk

```ts
public static isOk<T, E>(result: Result<T, E>): result is Ok<T>
```

### Results.isErr

```ts
public static isErr<T, E>(result: Result<T, E>): result is Err<E>
```

### Results.map

```ts
public static map<T, U, E>(result: Result<T, E>, fn: (value: T) => U): Result<U, E>
```

### Results.mapError

```ts
public static mapError<T, E, F>(result: Result<T, E>, fn: (error: E) => F): Result<T, F>
```

### Results.unwrap

```ts
public static unwrap<T, E>(result: Result<T, E>): T
```

### Results.unwrapOr

```ts
public static unwrapOr<T, E>(result: Result<T, E>, fallback: T): T
```

### Results.try

```ts
public static try<T>(fn: () => T): Result<T, EmberError>
```

## Usage

```ts
import { Results } from "@core/result";

const parsed = Results.try(() => textutils.unserialise("{ok=true}"));

if (parsed.ok) {
	print("Parsed");
} else {
	print(parsed.error.toString());
}
```

## Manifest

```json
{
  "id": "result",
  "version": "1.0.0",
  "dependencies": ['errors'],
}
```

👉 See [[Manifests]]

## Notes
A good fit for flows where expected failures should stay explicit instead of bubbling as exceptions.

## Related
- [[Core]]
- [[Manifests]]
- [[Core/Errors]]
