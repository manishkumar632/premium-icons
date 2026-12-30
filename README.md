# premium-icons

My own hand-made **24x24 stroke icon set** (drawn with `stroke: currentColor`, round caps, strokeWidth 1.8). Framework-agnostic SVGs + a single React `<Icon/>`. No third-party icon library — these are mine, reused across every app.

## Single pull — add it to any app

**Git submodule (recommended — stays updatable):**
```bash
git submodule add https://github.com/<your-username>/premium-icons.git vendor/premium-icons
git submodule update --init --recursive
```

**Or a one-off clone / sparse pull:**
```bash
git clone https://github.com/<your-username>/premium-icons.git
```

Update later with `git submodule update --remote vendor/premium-icons`.

## Use (React / Next.js)
```tsx
import { Icon } from "vendor/premium-icons/src";

<Icon name="capsule" size={22} className="text-primary" />
```
Icons inherit the current text color (`currentColor`) and scale via the `size` prop.

## Use (plain HTML / any framework)
Copy any file from `src/svg/` (e.g. `src/svg/cart.svg`). Each is a self-contained 24x24 SVG using `currentColor`, so it takes the surrounding text color.

## Add a new icon (one place)
1. Add one entry to `src/icons.ts` — the inner markup of a 24x24 icon.
2. (Optional) add a matching `src/svg/<name>.svg`.
Every app that pulled this repo gets the new icon on `git submodule update --remote`.

## Icon set
`grid`, `capsule`, `users`, `cart`, `user`, `store`, `license`, `phone`, `location`, `bell`, `chart`, `help`, `chevron`, `warning`, `search`, `plus`, `image` (17, growing).

MIT License.
