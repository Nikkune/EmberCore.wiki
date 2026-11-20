# Modules / Tinkers

## Overview
Tinkers' Construct 3 (MC 1.18.2) through CC:Tweaked: the Smeltery, casting tables and basins, the fluid
amounts, what an item melts into, and the alloys a Smeltery would make on its own.

Measured in game (TConstruct 3.7.2): 1 ingot = **90 mB** (not 144 as in older versions), a nugget is 10 mB and
a block is 810 mB.

## Responsibilities
- Read a Smeltery (molten fluids, items melting) and feed it items.
- Pour exactly one casting into a table or basin, then collect the result.
- Know how much fluid a cast format needs, including the exceptions for a given fluid.
- Tell which fluid an item melts into, from its tags.
- Stop an item from going in when it would complete an alloy by accident.

## Peripherals

| Block | Peripheral types | Used for |
|---|---|---|
| Smeltery drain (`tconstruct:drain_N`) | `fluid_storage` | molten fluids, pouring out |
| Smeltery chute (`tconstruct:chute_N`) | `inventory` | items going in, items melting |
| Casting table / basin (`tconstruct:table_N`, `tconstruct:basin_N`) | `fluid_storage`, `inventory` | cast in slot 1, result in slot 2 |

Every drain of a Smeltery shows the same fluids: one is enough. The Smeltery does not report its capacity.

## API

### FluidValues

```ts
export const FluidValues = { nugget: 10, ingot: 90, block: 810 } as const;
```

### CastAmounts

```ts
public constructor(entries: CastAmount[] = DEFAULT_CAST_AMOUNTS)
public get(format: CastFormat | undefined, fluid?: string): number | undefined
```

Fluid needed by one casting: the amount given for this format **and** this fluid, otherwise the format's
own amount (a basin takes 810 mB of a metal but 1000 mB of glass), otherwise `undefined`. A format with no
known amount cannot be cast.

```ts
export interface CastAmount { format: CastFormat; amount: number; fluid?: string; }
```

### Smeltery

```ts
public constructor(drain: Tank, chute: Inventory)
public static fromNames(drainName: string, chuteName: string): Smeltery
public fluids(): FluidStack[]                                       // bottom first
public amountOf(fluidName: string): number
public melting(): ItemSummary[]
public insert(source: Inventory, slot: number, limit?: number): number
public pour(target: Tank, fluidName: string, amount: number): number
```

`insert` returns how many items went in (0 when the Smeltery is full). It does not check the slot again:
pass a slot just read from `source`. `pour` returns the mB moved.

### Caster

```ts
public static fromName(name: string, amounts?: CastAmounts): Caster   // kind from the name: table or basin
public read(): CasterState
public amountFor(format: CastFormat | undefined, fluid?: string): number | undefined
public pour(smeltery: Smeltery, fluidName: string): number
public collect(target: Inventory): number
public pourPlanned(smeltery: Smeltery, fluidName: string, amount: number): number
public collectPlanned(target: Inventory): number
```

```ts
export type CasterStatus = 'idle' | 'busy' | 'blocked';

export interface CasterState {
	status: CasterStatus;   // blocked: the result waits in slot 2
	cast?: string;          // item in slot 1
	format?: CastFormat;    // 'ingot', 'block'...; undefined for a table without a cast
	fluid?: string;
	amount: number;
	output?: ItemSummary;
}
```

- `pour` pours **exactly one casting**, or nothing (returns 0): the caster must be idle, its format known
  and the Smeltery must hold enough. A partial pour would leave the caster stuck half full.
- `pourPlanned` / `collectPlanned` skip the checks, for a caller that read the caster and the Smeltery in
  the same tick: one peripheral call instead of four (pour) or three (collect).
- An empty basin casts a `block`; a table needs a cast.

### formatOfCastTags / formatOfCast

```ts
export function formatOfCastTags(tags: LuaMap<string, boolean> | undefined): CastFormat | undefined
export function formatOfCast(castName: string): CastFormat | undefined
```

A cast's format comes from its tags (`<ns>:casts/multi_use/<format>` or `<ns>:casts/single_use/<format>`,
whatever the mod), or from its name when the tags are not available (TConstruct and Tinkers Reforged names).

### MaterialMap

```ts
public constructor(options: MaterialMapOptions = {})
public fluidOf(item: Pick<ItemDetail, 'name' | 'tags'>): string | undefined
public materialOf(item: Pick<ItemDetail, 'name' | 'tags'>): string | undefined
```

```ts
export interface MaterialMapOptions {
	tagPrefixes?: string[];            // default: forge:ingots/, forge:ores/, forge:raw_materials/...
	fluidPattern?: string;             // default: 'tconstruct:molten_%s'
	overrides?: MaterialOverride[];    // { item, fluid }, checked before the tags
	fluids?: string[];                 // the molten fluids that exist
}
```

`forge:ingots/iron` gives `tconstruct:molten_iron`. The answer is `undefined` when the map cannot tell for sure:
no matching tag, or tags naming two materials. Give `fluids` (the molten fluids of the modpack): a material
then finds its fluid whatever the mod (`tinkers_reforged:molten_duralumin`), and a material with no fluid
gives `undefined`. Without that list, a stick (`forge:rods/wooden`) would count as `tconstruct:molten_wooden`.

### AlloyGuard

```ts
public constructor(recipes: AlloyRecipe[])
public wouldForm(present: string[], adding: string, wanted?: string): AlloyRecipe | undefined
```

```ts
export interface AlloyRecipe { result: string; ingredients: string[]; }
export interface AlloyRatio { result: string; amount: number; inputs: {fluid: string; amount: number}[]; }
```

The Smeltery alloys on its own as soon as it holds every ingredient of a recipe, so the check must happen
**before** an item goes in. `wouldForm` returns the recipe that `adding` would complete with the fluids
already there (in the Smeltery or still melting), or `undefined` when adding it is safe. Only recipes
`adding` is an ingredient of count, and `wanted` (an alloy made on purpose) never counts.

## Usage

```ts
import { Inventory } from "@core/inventory";
import { Caster, Smeltery } from "@modules/tinkers";

const smeltery = Smeltery.fromNames("tconstruct:drain_0", "tconstruct:chute_0");
const table    = Caster.fromName("tconstruct:table_0");
const output   = Inventory.fromName("minecraft:chest_0");

const state = table.read();
if (state.status === "blocked") table.collect(output);
else if (state.status === "idle") table.pour(smeltery, "tconstruct:molten_iron");
```

## Manifest

```json
{
  "id": "modules/tinkers",
  "dependencies": ["core/inventory", "core/tank"]
}
```

👉 See [[Manifests]]

## Notes
- Every peripheral call costs at least one game tick (50 ms): the `...Planned` methods exist for the loops
  that read everything once per tick.
- Tested with TConstruct 3.7.2 and CC:Tweaked 1.101.3.

## Related
- [[Modules]]
- [[Core/Tank]]
- [[Core/Inventory]]
- [[Modules/Fluids]]
- [[Projects/Smeltery]]
