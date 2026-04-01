# Core / Energy

## Overview
Small wrapper around an energy storage peripheral to expose common energy queries.

## Responsibilities
- Wrap an energy peripheral by name.
- Read stored energy and total capacity.
- Compute free space and fill percentage.
- Expose simple empty/full state helpers.

## API

### Energy.fromName

```ts
public static fromName(name: string): Energy
```

### getStored

```ts
public getStored(): number
```

### getCapacity

```ts
public getCapacity(): number
```

### getFreeSpace

```ts
public getFreeSpace(): number
```

### getPercent

```ts
public getPercent(): number
```

### isEmpty

```ts
public isEmpty(): boolean
```

### isFull

```ts
public isFull(): boolean
```

## Usage

```ts
import { Energy } from "@core/energy";

const battery = Energy.fromName("back");

print(`Stored: ${battery.getStored()}`);
print(`Percent: ${battery.getPercent()}`);
```

## Manifest

```json
{
  "id": "energy",
  "version": "1.0.0",
  "dependencies": ['peripheral'],
}
```

👉 See [[Manifests]]

## Notes
This core focuses on read-oriented convenience methods rather than transfer operations.

## Related
- [[Core]]
- [[Manifests]]
- [[Core/Peripheral]]
