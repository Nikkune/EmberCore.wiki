# UI / State Manager

## Overview

The UI module does not enforce a specific state management solution, but it provides all the primitives needed to build one.

This page describes recommended patterns for managing state in UI applications.

---

## Local State (Component State)

Components can manage their own internal state.

### Example

```ts
class CounterComponent extends BaseComponent<'counter', {}, UIDrawSurface> {
  private count = 0;

  increment() {
    this.count++;
    this.invalidate(this.createStateInvalidation());
  }
}
```

---

## Controlled Components

State can be managed externally and passed via props.

### Example

```ts
let checked = false;

const checkbox = new CheckboxComponent({
  label: 'Enable',
  checked,
  onChange: (value) => {
    checked = value;
  },
});
```

---

## Shared State

You can share state between components using simple objects or services.

### Example

```ts
const state = {
  logs: [],
};

const logViewer = new LogViewerComponent({
  entries: state.logs,
});
```

---

## Reactive Pattern (Recommended)

Use a simple observable pattern.

### Example

```ts
class Store<T> {
  private value: T;
  private listeners = new Set<(value: T) => void>();

  constructor(initial: T) {
    this.value = initial;
  }

  set(value: T) {
    this.value = value;
    this.emit();
  }

  get() {
    return this.value;
  }

  subscribe(fn: (value: T) => void) {
    this.listeners.add(fn);
    return () => this.listeners.delete(fn);
  }

  private emit() {
    for (const l of this.listeners) l(this.value);
  }
}
```

---

### Usage with UI

```ts
const counterStore = new Store(0);

const label = new LabelComponent({
  text: '0',
});

counterStore.subscribe((value) => {
  label.props.text = String(value);
  label.invalidate(label.createStateInvalidation());
});
```

---

## Derived State

You can compute values from other state.

```ts
const totalPages = () => Math.ceil(totalItems / pageSize);
```

---

## State + Events

Combine state with UI events:

```ts
const button = new ButtonComponent({
  label: 'Increment',
  onPress: () => {
    counterStore.set(counterStore.get() + 1);
  },
});
```

---

## Immutable vs Mutable

Both approaches work:

### Mutable (simple)

```ts
state.logs.push(newLog);
```

### Immutable (safer)

```ts
state.logs = [...state.logs, newLog];
```

---

## Best Practices

* Keep UI stateless when possible
* Centralize shared state
* Use stores for complex apps
* Always invalidate after state change
* Avoid tight coupling between components

---

## Future Improvements

Potential additions:

* built-in store system
* hooks-like API
* reactive bindings
* automatic invalidation

---

## Related

* [[Modules/UI]]
* [[Advanced Usage]]
* [[Event System]]