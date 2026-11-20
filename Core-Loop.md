# Core / Loop

## Overview
Looping and retry helpers for repeated tasks, waits, and resilient execution flows.

## Responsibilities
- Sleep with runtime validation.
- Run tasks forever or at fixed intervals.
- Repeat until a condition becomes true.
- Retry result-based tasks with delay and logging.
- Keep long tasks from hitting "Too long without yielding".

## API

### Loop.sleep

```ts
public static sleep(seconds: number): void
```

### Loop.forever

```ts
public static forever(task: LoopTask, intervalSeconds = 0): never
```

### Loop.every

```ts
public static every(intervalSeconds: number, task: LoopTask): never
```

### Loop.until

```ts
public static until(condition: LoopCondition, task: LoopTask, intervalSeconds = 0): void
```

### Loop.retry

```ts
public static retry<T>(task: LoopResultTask<T>, options: RetryOptions): Result<T, EmberError>
```

### Loop.yieldIfBusy

```ts
public static yieldIfBusy(): void
```

Yields without waiting a tick (it queues an event and waits for it) when nothing yielded for a while, so a
long task never hits "Too long without yielding". `Loop.forever` with no interval calls it on every turn.
Other events arriving at that instant are not seen by this coroutine.

## Usage

```ts
import { Loop } from "@core/loop";
import { Results } from "@core/result";

const result = Loop.retry(
	() => Results.ok("connected"),
	{ attempts: 3, delaySeconds: 1, label: "network_boot" },
);

if (result.ok) {
	print(result.value);
}
```

## Manifest

```json
{
  "id": "loop",
  "version": "1.0.0",
  "dependencies": ['logger', 'errors', 'result'],
}
```

👉 See [[Manifests]]

## Notes
Negative delays and invalid retry counts are guarded with `RuntimeError` results or exceptions.

## Related
- [[Core]]
- [[Manifests]]
- [[Core/Logger]]
- [[Core/Errors]]
- [[Core/Result]]
