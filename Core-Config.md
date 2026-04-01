# Core / Config

## Overview
Loads, saves, and merges serialized configuration files with default values.

## Responsibilities
- Create a config file from defaults when missing.
- Read serialized config data from disk.
- Fallback to defaults when the file is empty or invalid.
- Merge loaded values with default settings.

## API

### Config.load

```ts
public static load<T extends object>(path: string, defaults: T): T
```

### Config.save

```ts
public static save<T extends object>(path: string, data: T): void
```

## Usage

```ts
import { Config } from "@core/config";

interface AppConfig {
	monitor: string;
	refreshInterval: number;
}

const config = Config.load<AppConfig>("settings.cfg", {
	monitor: "top",
	refreshInterval: 1,
});

print(config.monitor);
```

## Manifest

```json
{
  "id": "config",
  "version": "1.0.0",
  "dependencies": ['logger', 'errors'],
}
```

👉 See [[Manifests]]

## Notes
Only keys present in the defaults object are merged back into the final result.

## Related
- [[Core]]
- [[Manifests]]
- [[Core/Logger]]
- [[Core/Errors]]
