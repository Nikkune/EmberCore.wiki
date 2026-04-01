# UI / Rendering System

## Overview

The **Rendering System** is responsible for transforming the component tree into visual output on a target surface (terminal, monitor, etc.).

It follows a structured pipeline inspired by modern UI frameworks:

```
measure → layout → render
```

Each phase is deterministic and ensures consistent and predictable UI behavior.

---

## Rendering Pipeline

### 1️⃣ Measure

Each component computes its desired size based on:

* constraints (min/max width & height)
* content (text, children)
* style (padding, border)

### Example

```ts
measure(constraints, context): MeasuredSize
```

Container components measure their children and aggregate results.

👉 Example: a `BoxComponent` computes size from children + padding + border 

---

### 2️⃣ Layout

Components are assigned a final position and size.

```ts
layout(rect, context)
```

* `rect` = `{ x, y, width, height }`
* children receive sub-rectangles

👉 Layout responsibilities:

* positioning children
* applying padding/border offsets
* handling alignment

---

### 3️⃣ Render

Components draw themselves on the surface.

```ts
render(context)
```

Rendering uses:

* `UIDrawSurface`
* drawing helpers (`drawBox`, `drawText`, etc.)
* clipping (`clipRect`)

---

## Render Context

The `RenderContext` provides everything needed for drawing:

* `draw` → surface adapter
* `theme` → current theme
* `clipRect` → clipping region

---

## Surface Abstraction

Rendering is decoupled from the actual output using `UIDrawSurface`.

👉 Example implementation: `ComputerCraftSurfaceAdapter` 

### Responsibilities

* cursor positioning
* text drawing
* color handling
* rectangle operations

### Example

```ts
draw.writeAt({x: 1, y: 1}, 'Hello');
```

---

## Drawing Primitives

The system provides reusable helpers:

* `drawBox` → borders + background
* `drawText` → text rendering
* `fillRect` → filled areas
* `drawHorizontalLine`

### Example

```ts
drawBox(context.draw, {
  rect,
  style,
});
```

Used extensively in components like:

* Box 
* Panel 
* Button 

---

## Clipping

Rendering is constrained using `clipRect`.

This prevents drawing outside component bounds.

```ts
.with('clipRect', context.clipRect)
```

---

## Styling & Theme Resolution

Before rendering, components resolve their style:

```ts
getResolvedStyle(context)
```

This merges:

* theme defaults
* component overrides
* runtime state (focused, disabled, etc.)

👉 Example: Button style adapts to focus/disabled state 

---

## Container Rendering

Container components:

1. draw themselves (background, border)
2. render children

```ts
this.renderChildren(context);
```

👉 Example: ContainerComponent 

---

## Text Rendering

Text rendering supports:

* alignment (left, center, right)
* wrapping
* ellipsis

```ts
drawText(context, {
  rect,
  text,
  style,
});
```

Used in:

* Label 
* Table 
* LogViewer 

---

## Stateful Rendering

Rendering reacts to state changes via invalidation.

When state changes:

```ts
this.invalidate(this.createStateInvalidation());
```

The runtime schedules a re-render.

---

## Partial Rendering (Invalidation System)

The system supports targeted updates:

### Invalidation reasons

* `state`
* `layout`
* `theme`
* `event`
* `mount`

This allows:

* efficient updates
* avoiding full redraws

---

## Rendering Order

Rendering follows the component tree order:

```
parent → children
```

This ensures:

* proper layering
* predictable draw order

---

## Example Flow

```text
UIRuntime.start()
  → measure(root)
  → layout(root)
  → render(root)
```

---

## Performance Considerations

* Avoid unnecessary invalidations
* Keep layout simple when possible
* Reduce deep nesting
* Use clipping to limit draw cost

---

## Extending the Renderer

You can:

* create custom surfaces (e.g. web, canvas, logs)
* create custom drawing helpers
* override render methods

### Example

```ts
class CustomComponent extends BaseComponent<'custom', {}, UIDrawSurface> {
  render(context) {
    context.draw.writeAt({x: this.x, y: this.y}, 'Custom');
  }
}
```

---

## Notes

* Rendering is **stateless** (driven by props + state)
* Layout is **separated from rendering**
* Surface abstraction makes the system portable
* Inspired by Flutter’s rendering pipeline

---

## Related

* [[Modules/UI]]
* [[Advanced Usage]]
* [[State Manager]]
* [[Event System]]