# 🧩 Templates

> *Standardized templates for documenting Core, Modules, and Projects.*

---

## 🧱 Core Template

````md
# Core / Name

## Overview
Short description.

## Responsibilities
- ...

## API

### Function

```ts
// signature
```

## Usage

```ts
// example
```

## Manifest

```json
{
  "id": "name",
  "version": "major.minor.patch",
  "dependencies": [],
}
```

👉 See [[Manifests]]

## Notes
...

## Related
- [[Core]]
- [[Manifests]]
````

---

## 🧩 Module Template

````md
# Modules / Name

## Overview
...

## Features
...

## Usage

```ts
// example
```

## Structure

```text
src/modules/name/
```

## Manifest

```json
{
  "id": "name",
  "version": "major.minor.patch",
  "dependencies": [],
}
```

👉 See [[Manifests]]

## Notes
...

## Related
- [[Modules]]
````

---

## 🚀 Project Template

````md
# Project / Name

## Overview
...

## Usage

```lua
main
```

## Structure

```text
src/projects/name/
```

## Manifest

```json
{
  "id": "name",
  "version": "major.minor.patch",
  "dependencies": [],
  "install": {
    "root": "/apps/name",
  }
}
```

👉 See [[Manifests]]

## Notes
...

## Related
- [[Projects]]
````
