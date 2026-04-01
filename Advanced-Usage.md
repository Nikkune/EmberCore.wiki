# UI / Advanced Usage

## Overview

This page covers advanced patterns and techniques when working with the UI module.

It focuses on:

* focus management
* event handling
* dynamic updates
* layout strategies
* performance considerations

---

## Focus Management

Interactive components support focus out of the box via `PressableComponent`.

### Example

```ts
button.focus();
```

Focus affects:

* styling (active/selected state)
* event handling (keyboard, press)

---

## Event Handling

The UI system is built on a centralized event bus (`UIEventBus`).

Components can:

* handle events (`handleEvent`)
* stop propagation
* trigger invalidation

### Example: custom event handling

```ts
protected override handleEvent(event: UIEvent, context: UIContext) {
  if (event.type === 'key') {
    if (event.key === 'enter') {
      this.onPress(context);
      return this.createStateInvalidation();
    }
  }

  return super.handleEvent(event, context);
}
```

---

## Manual Invalidation

UI updates are driven by invalidation.

### Example

```ts
this.invalidate(this.createStateInvalidation());
```

Common reasons:

* state change
* layout change
* theme update

---

## Dynamic UI Updates

You can update UI dynamically by mutating props/state and invalidating.

### Example

```ts
button.props.label = 'Updated';
button.invalidate(button.createStateInvalidation());
```

---

## Layout Patterns

### Vertical layout (column)

```ts
new StackComponent({
  direction: 'column',
  spacing: 1,
});
```

### Horizontal layout (row)

```ts
new StackComponent({
  direction: 'row',
  spacing: 2,
});
```

### Grid layout

```ts
new GridComponent({
  columns: 3,
  columnSpacing: 1,
  rowSpacing: 1,
});
```

---

## Composition Pattern

Instead of inheritance, use composition:

```ts
new BoxComponent({}, {}, [
  new PanelComponent({}, {}, [
    new StackComponent({}, {}, [
      new ButtonComponent({label: 'Click'}),
    ])
  ])
]);
```

---

## Performance Tips

* Avoid unnecessary invalidations
* Keep component trees shallow when possible
* Prefer fixed sizes when possible
* Batch updates instead of multiple invalidations

---

## Custom Components

You can create your own components by extending base classes.

### Example

```ts
class MyComponent extends BaseComponent<'my', MyProps, UIDrawSurface> {
  public override render(context: RenderContext<UIDrawSurface>) {
    context.draw.writeAt({x: this.x, y: this.y}, 'Hello');
  }
}
```

---

## Notes

* The system follows a **measure → layout → render** pipeline
* Events are propagated top-down
* Rendering is clipped using `clipRect`

---

## Related

* [[UI]]
* [[Event System]]
* [[Rendering System]]