# Patterns

Common patterns shared across frontend code.

## `apiFetch` — single API wrapper

`js/api.js` exposes one helper that every endpoint function uses.

```javascript
async function apiFetch(path, options = {}) {
  const token = localStorage.getItem('wt_token');
  const res = await fetch(BASE + path, {
    headers: {
      'Content-Type': 'application/json',
      ...(token && { 'Authorization': `Bearer ${token}` }),
    },
    method: options.method || 'GET',
    body: options.body ? JSON.stringify(options.body) : undefined,
  });

  const data = await res.json().catch(() => ({}));

  if (!res.ok) {
    const error = new Error(data.error?.message || `Error ${res.status}`);
    error.code = data.error?.code;
    error.status = res.status;
    throw error;
  }

  // Unwrap { success, data } envelope
  return data.data !== undefined ? data.data : data;
}
```

Three behaviors in one place:

1. **Auto-attach JWT** if `wt_token` exists in localStorage
2. **Unwrap envelope** so callers get the inner `data` directly
3. **Throw on error** with `code` and `status` on the Error object for branch-able handlers

Endpoint functions become trivial:

```javascript
const API = {
  getHome:        ()        => apiFetch('/home'),
  getPost:        (id)      => apiFetch(`/posts/${id}`),
  createPost:     (issueId, payload) => apiFetch(`/issues/${issueId}/posts`, { method: 'POST', body: payload }),
  votePost:       (id, value) => apiFetch(`/posts/${id}/votes`, { method: 'POST', body: { value } }),
  // ... 17 total
};
```

## `Auth` — login state

`js/shared.js` keeps a small `Auth` object on top of localStorage:

```javascript
const Auth = {
  getToken: () => localStorage.getItem('wt_token'),
  getUser:  () => { try { return JSON.parse(localStorage.getItem('wt_user')); } catch { return null; } },
  setUser:  (user) => localStorage.setItem('wt_user', JSON.stringify(user)),
  isLoggedIn: () => !!localStorage.getItem('wt_token'),
  logout: () => {
    localStorage.removeItem('wt_token');
    localStorage.removeItem('wt_user');
  },
};
```

Convention:
- After login → `localStorage['wt_token'] = token` + `Auth.setUser(user)`
- Anywhere check → `Auth.isLoggedIn()` / `Auth.getUser().role === 'admin'`
- 401 from API → `Auth.logout()` + redirect to `/login.html?next=...`

## XSS escape on every render

Every string from the API that touches the DOM goes through `escapeHTML` first.

```javascript
function escapeHTML(s) {
  if (s === null || s === undefined) return '';
  return String(s).replace(/[&<>"']/g, ch => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
  }[ch]));
}
```

Usage:
```javascript
el.innerHTML = `<h1>${escapeHTML(post.title)}</h1>
                <p>${escapeHTML(post.content)}</p>`;
```

Combined with localStorage-based JWT, this is our XSS mitigation. Forgetting it on a single template is a hole, so it's applied uniformly.

## Optimistic UI (vote, like, delete)

User actions update the DOM immediately, then fire the API, then either confirm or roll back.

```javascript
async function handleVote(event, btn, value, postId) {
  if (!Auth.isLoggedIn()) {
    window.location.href = 'login.html?next=' + encodeURIComponent(window.location.href);
    return;
  }

  const wasActive = btn.classList.contains('active');
  const scoreEl = btn.parentElement.querySelector('.voteScore');
  const prevScore = parseInt(scoreEl.textContent);

  // Optimistic update
  btn.classList.toggle('active');
  scoreEl.textContent = wasActive ? prevScore - value : prevScore + value;

  try {
    const result = await API.votePost(postId, value);
    scoreEl.textContent = result.score;  // authoritative
  } catch (err) {
    // Rollback
    btn.classList.toggle('active');
    scoreEl.textContent = prevScore;
    showToast('Failed to vote');
  }
}
```

Same pattern in `handleCommentLike`, `handleDeleteComment`, `handleDeletePost`.

## ID type coercion

Backend serializes BIGINT user IDs as string in some routes, number in others (Postgres `pg` defaults to string to preserve 64-bit precision; some routes `parseInt` and some don't).

For any ID comparison, coerce both sides:

```javascript
const isOwner = user && String(user.id) === String(post.author?.id);
const isOwn   = user && String(user.id) === String(comment.author?.id);
```

Strict `===` would silently fail when one is `"4"` and the other is `4`.

## Reading URL params

Every page that takes an id:
```javascript
const postId  = new URLSearchParams(window.location.search).get('id');
const issueId = new URLSearchParams(window.location.search).get('issueId');
```

`?next=` for redirect-after-login is encoded with `encodeURIComponent`:
```javascript
window.location.href = 'login.html?next=' + encodeURIComponent(window.location.href);
```

## Three-tier admin guard

Defense in depth across nav, page, server.

**Tier 1 — Nav** (`shared.js`): admin link only rendered if `Auth.getUser()?.role === 'admin'`
```javascript
const adminLink = user?.role === 'admin'
  ? `<a href="admin.html">Admin</a>`
  : '';
```

**Tier 2 — Page** (`admin.js`): on load, check role and redirect if not admin
```javascript
const user = Auth.getUser();
if (!user || user.role !== 'admin') {
  window.location.href = '/';
}
```

**Tier 3 — Server** (`requireAdmin` middleware): all `/admin/*` endpoints reject non-admin with 403. This is the only one that matters for security — the first two are UX.

## Same ownership check, two places

Edit visibility and delete visibility on `post.html`:

```javascript
// post.js
const isOwner = user && String(user.id) === String(post.author?.id);
const isAdmin = user && user.role === 'admin';

// Edit/Delete on the post
if (isOwner || isAdmin) showOwnerActions();

// Delete on each comment
const canDelete = isOwn || isAdmin;
${canDelete ? `<button class="deleteCommentBtn" ...>delete</button>` : ''}
```

Edit is `isOwner` only (admin cannot edit other people's posts per spec). Delete is `isOwner || isAdmin` (admin moderation).

## Inline reply form

`Reply` button on a top-level comment doesn't scroll to a global form — it injects a mini-form directly below the parent.

```javascript
function handleReply(parentId, username) {
  // Only one inline form at a time
  document.querySelector('.inlineReplyForm')?.remove();

  const parentEl = document.querySelector(`[data-comment-id="${parentId}"]`);
  parentEl.insertAdjacentHTML('afterend', `
    <div class="inlineReplyForm">
      <div class="inlineReplyHeader">Replying to @${escapeHTML(username)} ...</div>
      <textarea ...></textarea>
      <button onclick="submitInlineReply(${parentId})">Post reply</button>
    </div>
  `);
}
```

Form removal + `appendNewComment` on success.

## Showing errors uniformly

```javascript
function handleCommentError(err) {
  if (err.code === 'UNAUTHORIZED') {
    Auth.logout();
    showToast('Session expired');
    setTimeout(() => window.location.href = 'login.html', 1200);
  } else if (err.code === 'VALIDATION_ERROR') {
    showToast('Invalid input');
  } else if (err.code === 'CANNOT_REPLY_TO_REPLY') {
    showToast('Cannot reply to a reply');
  } else {
    showToast('Failed to post comment');
  }
}
```

Pattern: branch on `err.code` (server-provided), fall through to a generic message.