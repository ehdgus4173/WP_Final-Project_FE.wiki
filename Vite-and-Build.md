# Vite and Build

## Why Vite

- Fast dev server (sub-second cold start)
- Multi-page input via Rollup
- Built-in env variable injection (`%VITE_*%` tokens in HTML)
- No framework lock-in (works with vanilla JS)

## `vite.config.js` walkthrough

```javascript
import { defineConfig } from 'vite';
import { resolve } from 'path';
import { fileURLToPath } from 'url';
import { copyFileSync, readdirSync, mkdirSync, existsSync } from 'fs';

const __dirname = fileURLToPath(new URL('.', import.meta.url));

export default defineConfig({
  build: {
    rollupOptions: {
      input: {
        main: resolve(__dirname, 'index.html'),
        login: resolve(__dirname, 'login.html'),
        register: resolve(__dirname, 'register.html'),
        board: resolve(__dirname, 'board.html'),
        post: resolve(__dirname, 'post.html'),
        write: resolve(__dirname, 'write.html'),
        admin: resolve(__dirname, 'admin.html'),
        callback: resolve(__dirname, 'callback.html')
      },
    },
  },
  plugins: [
    {
      name: 'copy-js',
      closeBundle() {
        const srcDir = resolve(__dirname, 'js');
        const destDir = resolve(__dirname, 'dist/js');
        if (!existsSync(destDir)) mkdirSync(destDir, { recursive: true });
        readdirSync(srcDir).forEach(file => {
          copyFileSync(resolve(srcDir, file), resolve(destDir, file));
        });
      },
    },
  ],
});
```

### The two important things

**1. `rollupOptions.input` — 8 entry HTMLs**

Vite's default expects a single `index.html`. Our app has 8 pages, so each one is registered as a separate entry. At build, Vite processes each HTML, injects env tokens, and outputs to `dist/`.

**2. `copy-js` plugin**

Our HTMLs load scripts as non-modules:
```html
<script src="/js/api.js"></script>
```

Vite's default bundler only processes `<script type="module">`. Non-module scripts are not bundled, so our `js/` folder would not appear in `dist/`. The plugin runs on the `closeBundle` hook (after build completes) and copies the entire `js/` folder to `dist/js/`.

### Why non-modules?

HTML uses inline handlers like:
```html
<button onclick="handleVote(event, this, 1, 5)">▲</button>
```

For these to work, `handleVote` must be in global scope. ES modules scope their declarations, so the inline handler couldn't find the function. Non-module scripts keep all declarations global — at the cost of needing the custom copy plugin.

### `__dirname` shim

ES modules don't have Node's built-in `__dirname`. The line:
```javascript
const __dirname = fileURLToPath(new URL('.', import.meta.url));
```
reconstructs the absolute path of the directory containing `vite.config.js`, which is needed for `resolve(__dirname, '...')`.

## Environment variable injection

`.env` file:
```
VITE_API_URL=https://wp-final-projcet-be.onrender.com/api
VITE_SUPABASE_URL=https://xxxxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGc...
```

HTML uses `%VITE_*%` tokens:
```html
<script>
  window.__API_BASE__       = '%VITE_API_URL%';
  window.__SUPABASE_URL__   = '%VITE_SUPABASE_URL%';
  window.__SUPABASE_ANON_KEY__ = '%VITE_SUPABASE_ANON_KEY%';
</script>
```

At dev (`npm run dev`) or build (`npm run build`), Vite replaces these tokens with the values from `.env`. Runtime code reads them off `window.__VAR__`.

This pattern is uniform — both `api.js` and `supabaseClient.js` read their config the same way.

## Commands

| Command | Purpose | Output |
|---------|---------|--------|
| `npm run dev` | Dev server with HMR | http://localhost:5173 |
| `npm run build` | Production build | `dist/` |
| `npm run preview` | Preview the build locally | http://localhost:4173 |

## Output structure

```
dist/
├── index.html       # Each HTML, with %VITE_*% tokens replaced
├── board.html
├── post.html
├── admin.html
├── login.html
├── register.html
├── write.html
├── callback.html
├── assets/
│   └── style-<hash>.css   # Bundled CSS
└── js/              # Copied as-is by the copy-js plugin
    ├── api.js
    ├── shared.js
    ├── index.js
    ├── ...
```

Render's Static Site deploy is configured with:
- **Build Command:** `npm install && npm run build`
- **Publish Directory:** `dist`