# UI / Event System

## Overview

The **Event System** handles all user interactions and input within the UI framework.

It is built around a centralized event bus and supports:

* mouse and touch input
* keyboard events
* focus management
* event propagation and cancellation

The system is inspired by the DOM event model but adapted for terminal-based UIs.

---

## Core Concepts

### Events

All interactions are represented as `UIEvent`.

Typical event types include:

* `mouse_click`
* `monitor_touch`
* `key`
* `focus`
* `blur`

---

### Event Bus

The system uses a centralized event dispatcher.

👉 Implementation: `BasicUIEventBus` 

Responsibilities:

* dispatch events to components
* manage listeners
* control propagation

---

## Event Flow

Events follow a structured flow:

```text
input → runtime → event bus → component tree
```

### Dispatch sequence

1. Input is received (terminal / monitor)
2. Runtime converts it into a `UIEvent`
3. Event is dispatched to the root component
4. It propagates through the component tree

---

## Event Handling

Each component can handle events via:

```ts
handleEvent(event, context)
```

---

### Example

```ts
protected override handleEvent(event: UIEvent, context: UIContext) {
  if (event.type === 'key' && event.key === 'enter') {
    this.onPress(context);
    return this.createStateInvalidation();
  }

  return super.handleEvent(event, context);
}
```

---

## Event Propagation

Events propagate through the component tree.

```text
parent → children
```

A component can:

* handle the event
* pass it to children
* stop propagation

---

## Event Result

Handlers can return:

* `null` → no change
* `Invalidation` → triggers UI update

---

## Pressable Components

Interactive components extend `PressableComponent`.

👉 Used by:

* Button 
* Checkbox 
* Radio 
* Pagination 

---

### Example

```ts
protected override onPress(context: UIContext): boolean {
  this.props.onPress?.();
  return true;
}
```

---

## Focus System

Components can receive focus.

### Methods

```ts
component.focus();
component.blur();
```

Focus affects:

* styling (active/selected)
* keyboard input handling

---

## Input Types

### Mouse / Touch

Handled via:

* `mouse_click`
* `monitor_touch`

Example:

```ts
if (event.type === 'mouse_click') {
  this.focus();
}
```

---

### Keyboard

Handled via:

```ts
if (event.type === 'key') {
  // handle key input
}
```

---

## Hit Testing

Interactive components receive events only if:

```text
event position ∈ component rect
```

This ensures correct targeting.

---

## Custom Event Handling

You can override `handleEvent` for custom logic.

### Example: clickable area

```ts
protected override handleEvent(event: UIEvent, context: UIContext) {
  if (event.type === 'mouse_click') {
    if (this.contains(event.x, event.y)) {
      this.onPress(context);
      return this.createStateInvalidation();
    }
  }

  return super.handleEvent(event, context);
}
```

---

## State + Events

Events typically trigger state changes:

```ts
onPress: () => {
  state.count++;
}
```

Then:

```ts
this.invalidate(this.createStateInvalidation());
```

---

## Event Cancellation

A component can stop propagation by:

* handling the event
* not forwarding it

This prevents other components from reacting.

---

## Example Flow

```text
User clicks button
  → mouse_click event
  → dispatched to tree
  → Button receives event
  → onPress triggered
  → state updated
  → invalidation triggered
  → UI re-rendered
```

---

## Advanced Pattern: Interactive Containers

Containers can manage interaction for children.

👉 Example: `InteractiveContainerComponent` 

Use cases:

* focus delegation
* keyboard navigation
* group interactions

---

## Performance Considerations

* Avoid heavy logic in `handleEvent`
* Minimize unnecessary invalidations
* Prefer early returns when event is irrelevant

---

## Notes

* Event system is synchronous
* Designed for deterministic behavior
* Closely tied to focus and rendering systems
* Inspired by DOM but simplified

---

## Related

* [[Modules/UI]]
* [[Rendering System]]
* [[Advanced Usage]]
* [[State Manager]]
