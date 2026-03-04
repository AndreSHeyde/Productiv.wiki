# Architecture Overview

This document describes the **structural architecture of the Productiv mobile application** — how code is organized and where new code should live.

The goal of this document is to help developers quickly understand:

* how the application is structured
* where new features should be added
* how routing and feature modules work

This document intentionally avoids listing every file in the repository so it remains accurate as the codebase evolves.

---

# Technology Stack

Productiv is currently implemented as a **mobile application built with Expo and React Native**.

Core technologies:

* **React Native**
* **Expo**
* **Expo Router** (file-based navigation)
* **TypeScript**

The architecture is designed to keep features modular and the codebase easy to navigate.

---

# High-Level Structure

At a high level, the project separates responsibilities into three main areas.

| Directory   | Purpose                                      |
| ----------- | -------------------------------------------- |
| `app/`      | Application routes and screens (Expo Router) |
| `features/` | Feature-specific UI and logic                |
| `assets/`   | Static assets such as images and icons       |

Generated directories such as `.expo` and `node_modules` are not part of the application architecture.

---

# Routing (Expo Router)

Productiv uses **Expo Router**, which maps files in the `app/` directory to application routes.

Example structure:

```
app/
  _layout.tsx
  index.tsx
  calendar/
    index.tsx
```

Each file represents a **screen** in the application.

`_layout.tsx` defines shared layout or navigation wrappers for child routes.

Routes should remain **lightweight**, delegating most UI and logic to feature modules.

---

# Feature Modules

Productiv organizes most application logic using a **feature-based structure**.

Feature code lives under:

```
features/<feature-name>/
```

Example:

```
features/calendar/
  components/
  layout/
```

This structure groups all code related to a specific domain area together.

Typical contents of a feature module may include:

* UI components
* layout structures
* hooks
* utilities
* feature-specific types

The goal is to keep feature logic **self-contained and easy to reason about**.

---

# Feature Component Organization

Inside a feature module, components are typically organized by purpose.

Example:

```
features/calendar/
  components/
  layout/
```

### components

Reusable UI elements specific to that feature.

Examples:

* event card
* day cell
* calendar header

### layout

Larger UI structures that organize a full feature view.

Examples:

* week view layout
* day view layout
* calendar grid layout

---

# Shared Code

Code should remain inside feature modules whenever possible.

If a piece of code becomes reused across multiple features, it can be promoted to a shared location such as:

```
components/
hooks/
lib/
```

Shared modules should only be introduced when necessary to avoid premature abstraction.

---

# Assets

Static resources such as images and icons live in:

```
assets/
  images/
```

These assets can be imported into React Native components as needed.

---

# Architectural Guidelines

The following principles guide the architecture of the application.

### Feature Isolation

Feature logic should live inside its feature module rather than being spread across the project.

### Thin Routes

Files inside `app/` should remain lightweight and primarily responsible for navigation.

### Gradual Abstraction

Shared folders should only be introduced once code reuse becomes clear.

### Predictable Structure

New developers should be able to find code by asking:

> “Which feature does this belong to?”

and navigating to that feature folder.

---

This architecture allows the application to grow while keeping code organized around **product functionality rather than file types**.