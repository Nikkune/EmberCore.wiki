# Core / Parallel

## Overview
Convenience wrapper for ComputerCraft parallel execution patterns.

## Responsibilities
- Run multiple tasks until all complete.
- Run multiple tasks until any completes.
- Provide race and service-style helpers.
- Wrap parallel execution in `Result` helpers.

## API

### Task types

```ts
export type ParallelTask = () => void;
export type ParallelResultTask<T> = () => Result<T, EmberError>;
```

### Parallel.all

```ts
public static all(...tasks: ParallelTask[]): void
```

### Parallel.any

```ts
public static any(...tasks: ParallelTask[]): number
```

### Parallel.race

```ts
public static race(...tasks: ParallelTask[]): number
```

### Parallel.tryAll

```ts
public static tryAll(...tasks: ParallelTask[]): Result<void, EmberError>
```

### Parallel.tryAny

```ts
public static tryAny(...tasks: ParallelTask[]): Result<number, EmberError>
```

### Parallel.withHeartbeat

```ts
public static withHeartbeat(task: ParallelTask, heartbeat: ParallelTask): void
```

### Parallel.daemon

```ts
public static daemon(task: ParallelTask): never
```

### Parallel.service

```ts
public static service(mainTask: ParallelTask, ...backgroundTasks: ParallelTask[]): void
```

## Usage

```ts
import { Parallel } from "@core/parallel";

Parallel.withHeartbeat(
	() => {
		print("Main task");
	},
	() => {
		while (true) {
			print("Heartbeat");
			sleep(1);
		}
	},
);
```

## Manifest

```json
{
  "id": "parallel",
  "version": "1.0.0",
  "dependencies": ['logger', 'errors', 'result'],
}
```

👉 See [[Manifests]]

## Notes
Use `tryAll` and `tryAny` when you want a `Result` instead of thrown runtime errors.

## Related
- [[Core]]
- [[Manifests]]
- [[Core/Logger]]
- [[Core/Errors]]
- [[Core/Result]]
