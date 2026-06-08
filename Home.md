# What's Today — Frontend Wiki

Vanilla JS + Vite 8 multi-page application. Static Site deployed on Render.

This wiki covers frontend-specific topics. For project-wide topics (architecture, API, data model, auth, Q&A), see the [BE repo Wiki](https://github.com/ehdgus4173/WP_Final-Projcet_BE/wiki).

## Links

- App: https://wp-final-project-fe.onrender.com
- Backend: https://wp-final-projcet-be.onrender.com/api
- Swagger: https://wp-final-projcet-be.onrender.com/api/docs

## Frontend members

| Member | Pages |
|--------|-------|
| Kim Byungchan | Home, Board, Post Detail, Admin |
| Kim Sinwoo | Login, Register, Write, OAuth/Callback, mention system |

## Wiki pages

| Page | Content |
|------|---------|
| [Vite and Build](Vite-and-Build) | Vite config, multi-page input, custom plugin |
| [Pages and JS](Pages-and-JS) | Page-to-JS mapping and responsibility |
| [Patterns](Patterns) | `apiFetch`, `Auth`, `escapeHTML`, `handleVote`, optimistic UI |
| [Local Dev Setup](Local-Dev-Setup) | Install, env vars, common issues |

## Repository layout

```
WP_Final-Project_FE/
├── *.html              # 8 pages at root
├── css/style.css       # Single stylesheet, design tokens
├── js/
│   ├── api.js          # API client (apiFetch + 17 endpoint functions)
│   ├── shared.js       # Auth, escapeHTML, renderNav, renderFooter, handleVote
│   ├── supabaseClient.js  # OAuth (Supabase init)
│   └── <page>.js       # One per HTML page
├── vite.config.js
├── package.json
├── .env / .env.example
└── README.md
```