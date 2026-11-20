# Modules / Fluids

## Overview
A pool of external fluid reservoirs (drums, tanks), used without ever mixing two fluids:

- a reservoir that holds a fluid only takes more of the same fluid;
- an empty reservoir is free for any fluid, unless the configuration reserves it for one;
- every transfer checks the target again right before moving, and names the fluid it moves.

Reservoirs do not report their capacity. The pool learns it the first time a reservoir takes less than it
was offered.

## Responsibilities
- Read every reservoir at once (one game tick, not one per reservoir).
- Store a fluid into the right reservoirs and take it back, smallest stocks first.
- Reserve reservoirs for a fluid, and set capacities by hand.
- Learn capacities and give them back so the next run keeps them.

## API

### ReservoirPool

```ts
public constructor(names: string[], options: ReservoirPoolOptions = {})
public refresh(): void
public views(): ReservoirView[]
public has(name: string): boolean
public assign(name: string, fluid: string | undefined): void
public setCapacity(name: string, capacity: number | undefined): void
public capacities(): Record<string, number>
public stored(fluid: string): number
public canStore(fluid: string): boolean
public store(source: Tank, fluid: string, amount: number): number
public take(target: Tank, fluid: string, amount: number): number
```

- `refresh` reads every reservoir in parallel. `views`, `stored` and `canStore` answer from that reading.
- `store` fills the reservoirs that already hold the fluid first, then the empty ones (reserved ones before
  free ones). It returns the mB stored, which is less when the pool is full for that fluid. Never offer more
  than the source holds: a reservoir that takes less than it was offered is then known to be full, and its
  capacity is learnt.
- `take` empties the smallest stocks first and returns the mB moved.
- `assign(name, fluid)` reserves a reservoir from now on (`undefined` frees it). A reservoir that holds
  another fluid keeps it and can still give it back, but takes no more of it. Once emptied, it changes
  fluid.
- `setCapacity(name, capacity)` sets a capacity by hand (`undefined` goes back to the learnt or type one).
  The learnt value is forgotten, because the hand-set value is newer.
- `capacities()` returns only the learnt capacities. Save them and pass them back on the next run.

### ReservoirPoolOptions

```ts
export interface ReservoirPoolOptions {
	capacities?: Record<string, number>;      // learnt during an earlier run
	setCapacities?: Record<string, number>;   // set by hand, used when none was learnt
	typeCapacities?: Record<string, number>;  // given by the reservoir's type: the last resort
	assignments?: Record<string, string>;     // reservoir → the only fluid it takes
}
```

The capacity used is the learnt one first (what the reservoir really did), then the hand-set one, then the
type one.

### ReservoirView

```ts
export interface ReservoirView {
	name: string;
	fluid?: string;                  // undefined when empty
	amount: number;
	capacity?: number;               // undefined while unknown
	capacitySource?: CapacitySource; // 'learnt' | 'set' | 'type'
	assigned?: string;               // reserved fluid, even when empty
}
```

## Usage

```ts
import { Tank } from "@core/tank";
import { ReservoirPool } from "@modules/fluids";

const pool  = new ReservoirPool(["miniutilities:drum_0", "miniutilities:drum_1"], {
	assignments: { "miniutilities:drum_0": "tconstruct:molten_iron" },
});
const drain = Tank.fromName("tconstruct:drain_0");

pool.refresh();
const iron = drain.getAmount("tconstruct:molten_iron");
if (pool.canStore("tconstruct:molten_iron")) pool.store(drain, "tconstruct:molten_iron", iron);
```

## Manifest

```json
{
  "id": "modules/fluids",
  "dependencies": ["core/parallel", "core/tank"]
}
```

👉 See [[Manifests]]

## Notes
- Tested with generic `fluid_storage` blocks: `miniutilities:drum`, `mob_grinding_utils:tank`. Mekanism tanks
  take 0 mB from `pushFluid` without any error, so CC:Tweaked cannot use them.
- None of these reservoirs locks its fluid: the pool is what keeps fluids apart.

## Related
- [[Modules]]
- [[Core/Tank]]
- [[Core/Parallel]]
- [[Modules/Tinkers]]
- [[Projects/Smeltery]]
