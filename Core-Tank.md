# Core / Tank

## Overview
Fluid storage wrapper for inspecting tanks and moving named fluids between peripherals.

## Responsibilities
- Wrap fluid storage peripherals.
- List tanks and inspect tank slots.
- Count available fluids by name.
- Push and pull fluids with validation.

## API

### Tank.fromName

```ts
public static fromName(name: string): Tank
```

### list

```ts
public list(): (FluidTank | undefined)[]
```

### getTank

```ts
public getTank(slot: number): FluidTank | undefined
```

### isEmpty

```ts
public isEmpty(): boolean
```

### getTotalAmount

```ts
public getTotalAmount(): number
```

### getAmount

```ts
public getAmount(fluidName: string): number
```

### hasFluid

```ts
public hasFluid(fluidName: string): boolean
```

### getFluids

```ts
public getFluids(): FluidStack[]
```

### pushTo

```ts
public pushTo(target: Tank, limit: number, fluidName: string): number
```

### pullFrom

```ts
public pullFrom(source: Tank, limit: number, fluidName: string): number
```

## Usage

```ts
import { Tank } from "@core/tank";

const input = Tank.fromName("left");
const output = Tank.fromName("right");

const moved = input.pushTo(output, 1000, "minecraft:lava");
print(`Moved: ${moved}`);
```

## Manifest

```json
{
  "id": "tank",
  "version": "1.0.0",
  "dependencies": ['peripheral', 'errors'],
}
```

👉 See [[Manifests]]

## Notes
Transfer methods validate positive limits and throw `TankError` when given invalid input.

## Related
- [[Core]]
- [[Manifests]]
- [[Core/Peripheral]]
- [[Core/Errors]]
