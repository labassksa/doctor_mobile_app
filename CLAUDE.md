# LABASS Doctor Mobile App

## Purpose
This file defines the engineering and UI rules for the LABASS Doctor mobile app.
All generated code, UI, and architecture decisions should follow these standards unless explicitly overridden.

---

## Core Principles

- Prefer clean, readable, and maintainable code over clever shortcuts.
- Write modular, reusable code and avoid duplication.
- Extract repeated UI into reusable widgets.
- Extract repeated business logic into services, helpers, or utilities.
- Keep files focused on a single responsibility.
- Use consistent naming conventions throughout the codebase.
- Favor composition over large monolithic widgets.
- Avoid unnecessary complexity.

---

## Platform Rules

- Always ensure UI components are compatible with the target device platform.
- On iOS, prefer Cupertino-style widgets and interactions.
  - Examples: `CupertinoPageScaffold`, `CupertinoNavigationBar`, `CupertinoTabBar`, `CupertinoButton`, `CupertinoIcons`
- On Android, prefer Material Design widgets and interactions.
  - Examples: `Scaffold`, `AppBar`, `BottomNavigationBar` or `NavigationBar`, `ElevatedButton`, `Icons`
- Platform-specific behavior should feel native on each OS.
- If a screen is shared across platforms, use adaptive widgets or conditional platform rendering where appropriate.
- Do not force Material UI on iOS when a Cupertino equivalent is more appropriate.
- Do not force Cupertino UI on Android when a Material equivalent is more appropriate.

---

## UI and Design System

### Theme
- Primary color: `CupertinoColors.systemGreen`
- Use this green consistently for brand-related interactive elements and accents.
- Always adapt the presentation to platform-specific design guidelines.

### Color Usage
Use the primary green for:
- Primary buttons
- Active states
- Selected tabs
- Key icons
- Important text accents
- Status highlights where appropriate

Avoid:
- Overusing the green on every container or decorative surface
- Reducing readability by placing green text on low-contrast backgrounds
- Using inconsistent shades of green unless intentionally defined in the theme

### Spacing and Layout
- Use consistent spacing across screens.
- Prefer shared spacing constants instead of hardcoded values.
- Maintain clear visual hierarchy with padding, margins, and section grouping.
- Avoid cramped layouts and excessive nesting.

### Typography
- Use consistent text styles across the app.
- Define shared typography styles in the theme or a dedicated typography system.
- Use clear hierarchy for titles, subtitles, labels, and body text.

### Components
- Reuse shared components for:
  - Buttons
  - Input fields
  - Cards
  - Empty states
  - Loading states
  - Error states
  - Section headers
- Keep component APIs simple and predictable.
