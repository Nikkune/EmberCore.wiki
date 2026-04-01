Voici la version **entièrement en anglais**, propre et prête pour ton wiki 👇

---

# Modules / UI

## Overview

The **UI** module provides a complete framework for building user interfaces in terminal/monitor environments.

It is based on a declarative architecture with:

* components (`BaseComponent`, `Container`, etc.)
* dynamic layout system (stack, grid)
* event system (focus, input, press)
* abstract rendering surface (`UIDrawSurface`)
* configurable theming

It enables building complex interactive UIs with a pipeline similar to modern frameworks (React / Flutter-like).

---

## Features

* 🧱 Composable components (Container, Box, Panel, etc.)
* 📐 Layout engine (Stack, Grid, constraints)
* 🎨 Full theming system (palette, tone, styles)
* 🖱️ Event handling (click, focus, keyboard)
* 🔁 Invalidation & optimized rendering
* 🧩 Interactive components (Button, Checkbox, Radio, Pagination…)
* 🖥️ Surface abstraction (terminal, monitor…) 

---

## Usage

### 🧪 Mini project: Interactive terminal dashboard

We will build:

* a main container
* a log panel
* a status bar
* buttons + pagination
* an interactive checkbox

---

### 1️⃣ Setup runtime

```ts
import {UIRuntime} from '@modules/ui/runtime';
import {ComputerCraftSurfaceAdapter} from '@modules/ui/surface';
import {defaultTheme} from '@modules/ui/theme';

const surface = ComputerCraftSurfaceAdapter.fromTerminal();
const runtime = new UIRuntime({
  surface,
  theme: defaultTheme,
});
```

---

### 2️⃣ Create UI components

```ts
import {
  BoxComponent,
  StackComponent,
  PanelComponent,
  ButtonComponent,
  CheckboxComponent,
  LogViewerComponent,
  StatusBarComponent,
  PaginationComponent,
} from '@modules/ui/components';

const logs = [
  {level: 'info', message: 'App started'},
  {level: 'warning', message: 'Low memory'},
  {level: 'error', message: 'Something failed'},
];

const checkbox = new CheckboxComponent({
  label: 'Enable feature',
  checked: true,
  onChange: (value) => {
    logs.push({level: 'info', message: `Feature: ${value}`});
  },
});

const button = new ButtonComponent({
  label: 'Add log',
  onPress: () => {
    logs.push({level: 'info', message: 'Manual log'});
  },
});

const pagination = new PaginationComponent({
  page: 1,
  pageSize: 5,
  totalItems: 50,
  onPageChange: (page) => {
    logs.push({level: 'info', message: `Page: ${page}`});
  },
});

const logViewer = new LogViewerComponent({
  entries: logs,
});

const statusBar = new StatusBarComponent({
  segments: [
    {text: 'UI Demo', alignment: 'left'},
    {text: 'v1.0', alignment: 'right'},
  ],
});
```

---

### 3️⃣ Layout

```ts
const app = new BoxComponent({
  title: 'Dashboard',
  padding: 1,
}, {}, [
  new StackComponent({
    direction: 'column',
    spacing: 1,
  }, {}, [
    new PanelComponent({
      title: 'Logs',
      height: 10,
    }, {}, [
      logViewer,
    ]),

    new StackComponent({
      direction: 'row',
      spacing: 2,
    }, {}, [
      button,
      checkbox,
      pagination,
    ]),

    statusBar,
  ]),
]);
```

---

### Example render

```
┌── Dashboard ─────────────────────────┐
│ ┌── Logs ──────────────────────────┐ │
│ │ [INFO] App started               │ │
│ │ [WARN] Low memory                │ │
│ │ [ERROR] Something failed         │ │
│ └──────────────────────────────────┘ │
│ [Add log] [x] Enable feature  <1/10> │
│ UI Demo                         v1.0 │
└──────────────────────────────────────┘
```

---

### 4️⃣ Mount and run

```ts
runtime.mount(app);
runtime.start();
```

---

## Structure

```text
src/modules/ui/
├── components/
│   ├── base/
│   ├── containers/
│   ├── interactive/
│   └── leaf/
├── runtime/
├── surface/
├── theme/
├── utils/
├── event/
└── types/
```

---

## Manifest

```json
{
  "id": "ui",
  "version": "1.0.0",
  "dependencies": []
}
```

👉 See [[Manifests]]

---

## Notes

* Inspired by:

  * React (composition)
  * Flutter (layout + render pipeline)
* Rendering pipeline:

  * **measure → layout → render**
* Supports partial updates through invalidation
* Interactive components extend `PressableComponent`

---

## Related

* [[Modules]]
* [[Rendering System]]
* [[Event System]]
* [[Theming]]
* [[Advanced Usage]]
* [[State Manager]]