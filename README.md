# Theme Switcher

Accessible, unopinionated, and stateful React Light/Dark theme switch component powered by **Headless UI**, **Tailwind CSS v4**, and **TypeScript**.

![Theme Switcher](./docs/preview.gif "Theme Switcher")

[![Theme Switcher CI](https://github.com/lc-2025/theme-switcher/actions/workflows/ci.yml/badge.svg)](https://github.com/lc-2025/theme-switcher/actions/workflows/ci.yml) [![Theme Switcher CD](https://github.com/lc-2025/theme-switcher/actions/workflows/cd.yml/badge.svg)](https://github.com/lc-2025/theme-switcher/actions/workflows/cd.yml)

**NPM Registry:** [https://npmjs.com/package/@lc-2025/theme-switcher](https://npmjs.com/package/@lc-2025/theme-switcher)

---

## Overview

**`@lc-2025/theme-switcher`** is a lightweight, tree-shakeable ESM component library built for **React 19** and **Tailwind CSS v4**. It encapsulates OS/browser color-scheme detection, persistent client state via [`@lc-2025/storage-manager`](https://github.com/lc-2025/storage-manager), and accessible switch primitives via **Headless UI**, while giving consumers full styling control via Tailwind utility overrides, custom CSS classes, or theme-aware icon variants.

### Key Capabilities

- **System & Persistent State Management:** Automatically detects `prefers-color-scheme` on first visit and persists explicit user preferences across sessions via `@lc-2025/storage-manager`.
- **Zero-Lock-In Styling Architecture:** Supports Tailwind CSS v4 utility overrides, custom BEM/scoped CSS classes, or hybrid per-slot (`container`, `field`, `switch`, `iconDark`, `iconLight`) theme variants.
- **Accessible by Default:** Built on `@headlessui/react` (`Switch`) with full keyboard interaction, focus rings, and ARIA state semantics.
- **Modern Build & Supply-Chain Security:** Bundled as an ESM module with full TypeScript declarations via **Rollup**, tested with **Jest** & **Testing Library**, and published to NPM with **SLSA provenance** (`--provenance`).

### Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Core & Peer Runtime** | React 19.2, TypeScript 5.9, Headless UI 2.2, Tailwind CSS 4.1 |
| **State & Persistence** | React Context API, `@lc-2025/storage-manager` |
| **Bundling & Transpilation** | Rollup 4 (`terser`, `postcss`, `typescript`), Babel 7 |
| **Testing & Quality** | Jest 30, React Testing Library 16, ESLint 9, Prettier 3 |
| **CI/CD & Distribution** | Node.js 22 LTS, Husky, GitHub Actions, NPM Registry (Provenance) |

---

## Getting Started

### 1. Installation

Ensure peer dependencies (`react`, `tailwindcss`, `@headlessui/react`) are installed alongside the package:

```bash
npm install @lc-2025/theme-switcher tailwindcss @headlessui/react
```

### 2. Tailwind CSS Configuration

#### Tailwind CSS v4 (Recommended — CSS-First)

Register the package `dist` folder as a `@source` and define class-based dark mode in your main stylesheet (e.g., `src/index.css` or `src/globals.css`):

```css
@import "tailwindcss";

/* Register Theme Switcher compiled classes (adjust relative path as needed) */
@source "../node_modules/@lc-2025/theme-switcher/dist";

/* Enable class-based dark variant */
@custom-variant dark (&:where(.dark, .dark *));

@theme {
  --color-primary: #000000;
  --color-accent: #ffffff;
}

.dark {
  --color-primary: #ffffff;
  --color-accent: #000000;

  background-color: var(--color-accent);
  color: var(--color-primary);
}
```

<details>
<summary><strong>Legacy Tailwind CSS v3 Setup (<code>tailwind.config.{js,ts}</code>)</strong></summary>

```ts
const config = {
  content: [
    './src/**/*.{js,ts,jsx,tsx}',
    './node_modules/@lc-2025/theme-switcher/**/*.js',
  ],
  darkMode: 'class',
};

export default config;
```
</details>

### 3. Wrap Your Application Root

Wrap your application tree with `ThemeProvider` to expose theme state and synchronization across components:

```tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { ThemeProvider } from '@lc-2025/theme-switcher';
import App from './App';
import './index.css';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <ThemeProvider>
      <App />
    </ThemeProvider>
  </StrictMode>
);
```

---

## Usage Examples

### Basic Usage & Reading Theme Context

```tsx
import { ThemeSwitcher, useThemeContext } from '@lc-2025/theme-switcher';

export const NavbarThemeToggle = () => {
  const theme = useThemeContext(); // 'light' | 'dark'

  return (
    <div className="flex items-center gap-3">
      <ThemeSwitcher
        iconLight={<span>☀️</span>}
        iconDark={<span>🌙</span>}
      />
      <span className="text-sm">Active theme: {theme}</span>
    </div>
  );
};
```

### Tailwind CSS Slot Overrides

Override any internal slot using Tailwind utility classes:

```tsx
import { ThemeSwitcher } from '@lc-2025/theme-switcher';

export const StyledToggle = () => {
  const styleOverride = {
    container: 'flex items-center mt-8',
    field: 'h-8 w-14 bg-blue-300 data-checked:bg-blue-300 data-focus:outline-blue-300',
    iconLight: 'font-bold mr-4 uppercase',
    iconDark: 'font-bold ml-4 uppercase',
    switch: 'bg-blue-600 group-data-[checked]:bg-blue-600 group-data-checked:translate-x-6 size-6',
  };

  return (
    <ThemeSwitcher
      iconLight={<>Light</>}
      iconDark={<>Dark</>}
      style={styleOverride}
    />
  );
};
```

### Theme-Aware Icon & Slot Variants

Pass `{ light, dark }` objects to dynamically swap icons or classes depending on the active theme:

```tsx
import { ThemeSwitcher } from '@lc-2025/theme-switcher';

export const AdaptiveToggle = () => (
  <ThemeSwitcher
    iconLight={{
      light: <span>☀️ Day</span>,
      dark: <span>🌤️ Dim</span>,
    }}
    iconDark={{
      light: <span>🌘 Dusk</span>,
      dark: <span>🌙 Night</span>,
    }}
    style={{
      container: 'my-container',
      field: {
        light: 'my-field my-field--light bg-yellow-300',
        dark: 'my-field my-field--dark bg-red-300',
      },
    }}
  />
);
```

<details>
<summary><strong>Default BEM CSS Class Reference</strong></summary>

If you prefer styling purely via external stylesheets without utility classes, target the built-in class hooks:

```css
.theme-switcher {
  /* Root wrapper */
}
.theme-switcher__field {
  /* Headless UI Switch track */
}
.field__switch {
  /* Sliding thumb */
}
.theme-switcher__icon {
  /* Base icon wrapper */
}
.theme-switcher__icon--light {
  /* Light icon modifier */
}
.theme-switcher__icon--dark {
  /* Dark icon modifier */
}
```
</details>

---

## API Reference

### `<ThemeProvider />`

Context provider that initializes theme detection (`prefers-color-scheme` + storage lookup), toggles the `.dark` class on the root document, and broadcasts updates via `useThemeContext()`.

### `useThemeContext()`

Returns the current active theme string (`'light' | 'dark'`). Must be called within a `<ThemeProvider />` tree.

### `<ThemeSwitcher />` Props

| Prop | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `iconLight` | `ReactNode \| { light?: ReactNode; dark?: ReactNode }` | Yes | Icon or label rendered for the light theme state (or theme-specific variants). |
| `iconDark` | `ReactNode \| { light?: ReactNode; dark?: ReactNode }` | Yes | Icon or label rendered for the dark theme state (or theme-specific variants). |
| `style` | `ThemeSwitcherStyle` | No | Slot-level class overrides (`string` or `{ light?: string; dark?: string }`). |

#### `ThemeSwitcherStyle` Slots

| Slot Key | Type | Target Element |
| :--- | :--- | :--- |
| `container` | `string \| { light?: string; dark?: string }` | Outer wrapper container. |
| `field` | `string \| { light?: string; dark?: string }` | Headless UI `Switch` track background. |
| `switch` | `string \| { light?: string; dark?: string }` | Sliding toggle thumb inside the track. |
| `iconLight` | `string \| { light?: string; dark?: string }` | Wrapper around `iconLight`. |
| `iconDark` | `string \| { light?: string; dark?: string }` | Wrapper around `iconDark`. |

---

## Local Development & Contributing

Requires **Node.js `>=22 <=22.20.0`** and **npm `>=10`**. See [CONTRIBUTING.md](./.github/CONTRIBUTING.md) for commit and PR guidelines.

| Command | Description |
| :--- | :--- |
| `npm install` | Installs package dependencies and configures Husky git hooks. |
| `npm run lint` | Runs ESLint auto-fix and Prettier formatting/validation. |
| `npm run test` | Runs **Jest** unit & React Testing Library suites in watch mode. |
| `npm run test:ci` | Runs deterministic **Jest** tests for CI pipelines. |
| `npm run build` | Cleans `dist/` and bundles ESM output + `.d.ts` declarations via **Rollup**. |
| `npm run deploy` | Publishes the package to NPM with `--provenance --access public`. |

---

## License

Released under the [MIT License](./LICENSE).
