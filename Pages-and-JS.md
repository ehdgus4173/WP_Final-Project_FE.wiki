# Pages and JS

Each HTML loads two shared scripts plus its own page script.

```html
<script src="/js/api.js"></script>
<script src="/js/shared.js"></script>
<script src="/js/<page>.js"></script>
```

For OAuth pages (`login.html`, `callback.html`), also:
```html
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script src="/js/supabaseClient.js"></script>
```

## Page map

| HTML | JS | Auth | Owner | Description |
|------|-----|------|-------|-------------|
| `index.html` | `js/index.js` | optional | 병찬 | Today's issue + past issues |
| `board.html` | `js/board.js` | optional | 병찬 | Issue header + post list (Top/Latest toggle) |
| `post.html` | `js/post.js` | optional | 병찬 | Post body + votes + comments + replies + likes + mentions |
| `admin.html` | `js/admin.js` | admin | 병찬 | Pending issue review + approve/reject/regenerate |
| `login.html` | `js/login.js` | guest | 신우 | Email + OAuth (Google, GitHub) login |
| `register.html` | `js/register.js` | guest | 신우 | Account creation |
| `write.html` | `js/write.js` | required | 신우 | Create / edit post |
| `callback.html` | `js/callback.js` | — | 신우 | OAuth provider callback handler |

## Page responsibilities

### `index.js` (Home)
- One API call: `API.getHome()` returns `{ today_issue, past_issues }`
- If `today_issue === null`, render "준비 중" message
- Past issues as compact cards

### `board.js` (Issue + posts)
- `API.getIssue(id, sort)` for the issue + post list
- Sort toggle (`top` / `latest`) re-fetches with the param
- `postRowHTML` from `shared.js` for each row (reused on post.html where applicable)

### `post.js` (Post + comments)
- `API.getPost(id)` returns post + score + your vote + comments tree
- Comments rendered as flat list: parents in order, replies immediately after each parent
- Reply uses an inline form (`.inlineReplyForm`) injected via `insertAdjacentHTML('afterend', ...)` directly below the parent comment
- `@mention` autocomplete (signed in only): types after `@` open a candidate dropdown sourced from current page users (post author + commenters, minus self)
- Mention clicks scroll the referenced comment into view

### `admin.js` (Pending review)
- Parallel fetch: `API.adminGetPendingIssues()` + `API.getHome()` via `Promise.all`
- `todayPublished` state derived from `getHome().today_issue`
- Approve disabled (with tooltip) when `todayPublished`
- Reject always available
- Regenerate button calls `API.adminRegenerateIssues(force)` and reloads pending list
- Three-tier admin guard: nav hide → page-level role check → server `requireAdmin`

### `login.js` (Email + OAuth)
- Email/password → `API.login(email, password)` → store `wt_token` + `wt_user` → redirect to `?next=` or `/`
- Google/GitHub buttons → `sb.auth.signInWithOAuth({ provider, options: { redirectTo: <callback_url> } })`

### `callback.js` (OAuth callback)
- Reads Supabase session from URL hash
- Derives username from provider profile (or asks user)
- Calls backend to create/link the account, gets our JWT
- Stores it, redirects to `/`

### `write.js` (Create/edit)
- `?postId=X` → edit mode: prefill via `API.getPost(postId)`
- `?issueId=X` → create mode
- Submit calls `API.createPost(issueId, ...)` or `API.updatePost(postId, ...)`
- Redirects to `/post.html?id=<new or updated id>`

### `register.js` (Sign up)
- `API.register(email, username, password)` → redirect to `/login`
- No auto-login on register

## Shared modules

### `js/api.js`
- Reads `window.__API_BASE__` (injected from `VITE_API_URL`)
- Exports global `API` object with 17 endpoint functions
- Core helper `apiFetch(path, options)`:
  - Attaches `Authorization: Bearer <wt_token>` if present
  - Sends/receives JSON
  - Unwraps `{ success, data }` envelope and returns inner `data`
  - On `!res.ok`, throws an `Error` with `.code` and `.status` from the error body

### `js/shared.js`
- `Auth` — `getUser()`, `setUser(user)`, `isLoggedIn()`, `logout()`, `getToken()`
- `escapeHTML(s)` — XSS-safe text rendering
- `renderNav({ activePage, container })` — header nav with logged-in/out variants, admin link if `role==='admin'`
- `renderFooter(container)` — 4-column site footer
- `handleVote(event, btn, value, postId)` — optimistic vote toggle (shared by board.js + post.js)
- `postRowHTML(post, issueId)` — single post card template
- `showToast(msg)` — bottom toast notification
- `formatDate(iso)`, `formatDateShort(iso)`

### `js/supabaseClient.js`
- Reads `window.__SUPABASE_URL__` + `window.__SUPABASE_ANON_KEY__`
- Calls `window.supabase.createClient(...)` (CDN-loaded SDK)
- Exposes global `sb` for use in `login.js` and `callback.js`

## Why no module imports

Each page's JS uses functions from `api.js` and `shared.js` directly by name — `API.getHome()`, `Auth.isLoggedIn()`, `escapeHTML(...)`. No `import` statements. This works because all scripts are loaded as non-modules, putting their declarations in the global scope.

The trade-off: HTML inline `onclick` handlers (which we use heavily for vote buttons, delete buttons, etc.) need their functions in global scope. ES modules would have broken those inline handlers.