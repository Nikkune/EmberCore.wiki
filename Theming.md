# UI / Theming

## Overview

The **Theming System** defines the visual appearance of the UI.

It provides:

* a color palette
* component styles
* border presets
* tone-based styling

The system allows consistent styling across all components while remaining fully customizable.

---

## Theme Structure

A theme is defined as a `Theme` object:

```ts
interface Theme {
  name: string;
  palette: {...};
  borders: {...};
  components: {...};
}
```

👉 Default implementation: `defaultTheme` 

---

## Palette

The palette defines core colors used across the UI.

### Example

```ts id="cajqdp"
palette: {
  backgroundColor,
  surface,
  panel,
  text,
  muted,
  primary,
  secondary,
  accent,
  error,
  success,
  warning,
  info,
  border,
  selection,
}
```

These values are used by components as defaults.

---

## Borders

Themes define reusable border presets.

### Available presets

* `ascii`
* `single`
* `double`
* `colored`

👉 Defined in theme system 

---

### Example

```ts id="dz6qec"
border: {
  enabled: true,
  preset: 'single',
}
```

---

## Component Styles

Themes can define default styles per component.

```ts id="cdd8oi"
components: {
  button: {...},
  panel: {...},
}
```

These styles are merged with component props at runtime.

---

## Style Resolution

Each component resolves its final style via:

```ts id="m3vpmw"
getResolvedStyle(context)
```

This combines:

1. theme defaults
2. component overrides (props)
3. runtime state (focus, disabled, etc.)

---

## Color Utilities

The system provides helpers for color handling.

### `makeColors`

Creates partial color styles:

```ts id="g63k0m"
makeColors({
  foregroundColor,
  backgroundColor,
});
```

👉 Implementation 

---

## Tone System

The tone system provides semantic colors.

### Available tones

* `default`
* `primary`
* `success`
* `warning`
* `info`
* `error`

---

### Example

```ts id="7h6y1k"
tone: 'primary'
```

Resolved via:

```ts
resolveToneColors(theme, tone)
```

👉 Implementation 

---

## Tone Overrides

Components can override colors while keeping tone logic:

```ts id="6y3r9h"
makeToneColorOverride(
  tone,
  theme,
  foregroundColor,
  backgroundColor
);
```

---

## Applying Theme to Components

Components typically resolve styles like:

```ts id="vkpzqg"
return {
  ...themeStyle,
  ...overrides,
};
```

Example: Button dynamically adapts colors based on state 

---

## Text Styling

Text styles include:

* alignment (`left`, `center`, `right`)
* wrapping (`wrap`, `none`)
* ellipsis
* foreground/background colors

Used in:

* Label 
* Table 
* LogViewer 

---

## Background & Surface Layers

The theme distinguishes multiple layers:

* `backgroundColor` → root
* `surface` → generic containers
* `panel` → elevated surfaces

---

## Custom Theme Example

```ts id="9ej5go"
const myTheme = {
  ...defaultTheme,
  palette: {
    ...defaultTheme.palette,
    primary: colors.green,
    backgroundColor: colors.black,
  },
};
```

---

## Switching Theme

```ts id="sv0e9t"
runtime.setTheme(myTheme);
```

Triggers a full UI re-render.

---

## Best Practices

* Use tones instead of hardcoded colors
* Keep palette consistent
* Define component styles in theme, not inline
* Avoid mixing theme and logic
* Prefer semantic colors (`success`, `error`, etc.)

---

## Advanced Usage

### Component-level overrides

```ts id="a7ylpf"
new ButtonComponent({
  label: 'Click',
  backgroundColor: colors.red,
});
```

---

### Partial style merging

```ts id="yr0f4s"
mergeComponentStyle(baseStyle, overrideStyle);
```

👉 Implementation 

---

## Notes

* Theming is fully runtime-driven
* Styles are resolved per render
* Supports partial overrides
* Designed for consistency and extensibility

---

## Related

* [[Modules/UI]]
* [[Rendering System]]
* [[Advanced Usage]]
* [[State Manager]]