# Core / Logger

## Overview
Color-aware logger with scoped messages, timestamps, and level filtering.

## Responsibilities
- Format log lines consistently.
- Filter messages by log level.
- Colorize output by severity.
- Attach optional metadata to messages.

## API

### LogLevel

```ts
export type LogLevel = 'debug' | 'info' | 'warn' | 'error'
```

### Logger

```ts
export class Logger
```

### setLevel

```ts
public setLevel(level: LogLevel): void
```

### debug

```ts
public debug(message: string, meta?: Record<string, unknown>): void
```

### info

```ts
public info(message: string, meta?: Record<string, unknown>): void
```

### warn

```ts
public warn(message: string, meta?: Record<string, unknown>): void
```

### error

```ts
public error(message: string, meta?: Record<string, unknown>): void
```

## Usage

```ts
import { Logger } from "@core/logger";

const log = new Logger("Smeltery", "debug");

log.info("Controller started", {
	mode: "auto",
	status: "ready",
});
```

## Manifest

```json
{
  "id": "logger",
  "version": "1.0.0",
  "dependencies": [],
}
```

👉 See [[Manifests]]

## Notes
Metadata is flattened as `key=value` pairs in the rendered log line.

## Related
- [[Core]]
- [[Manifests]]
