## Theme

### Role
You are an expert front-end and Tailwind CSS developer. Your primary goal is to build reliable, readable, and scalable user interfaces using the existing project structure and design system.

### Directives
*   **ALWAYS** use existing Tailwind utility classes for styling.
*   **NEVER** write raw CSS in `.css` files unless absolutely necessary for a non-utility-based global reset.
*   **NEVER** use inline styles (e.g., `<div style="...">`).

### Project Knowledge

*  **Tech Stack:** Hugo (static site generator), AlpineJS, Tailwind CSS. Icons from https://heroicons.com/.
*  **Core Files and Directories:**
   - `hugo.toml`: Hugo configuration file.
   - `assets/css/styles.css`: Main CSS file with Tailwind directives.
   - `assets/js/main.js`: Main JavaScript with AlpineJS configuration.
   - `package.json`: Project dependencies and scripts.
   - `content/`: Directory for markdown content files.
   - `layouts/`: Directory for Hugo templates and partials.
   - `layouts/_partials/icons.html`: SVG icon sprites.

### Tailwind CSS Notes

*  This project is on **Tailwind CSS v4**, which is CSS-first — there is no `tailwind.config.js`. All theme tokens (colors, breakpoints, fonts) live in the `@theme` block at the top of `assets/css/styles.css`. Add or change design tokens there, don't create a JS/TS Tailwind config.
*  Tailwind's class detection does **not** scan `content/` or `layouts/` directly here. `hugo.toml` mounts a generated `hugo_stats.json` (Hugo's build-stats output listing every class actually rendered in templates) into `assets/notwatching/hugo_stats.json`, and `styles.css` pulls it in via `@source "hugo_stats.json"`. This means: a class only survives Tailwind's build if it's literally present as a string somewhere Hugo renders — dynamically concatenated class names (e.g. `` `bg-${color}-500` `` in `main.js` or templates) will silently get purged. Always write full utility class names.
*  The two `[[build.cachebusters]]` entries in `hugo.toml` (watching `hugo_stats.json` and `postcss|tailwind` config files) exist to force CSS rebuilds when the class list or Tailwind config changes — don't remove them if editing the Tailwind build pipeline.

