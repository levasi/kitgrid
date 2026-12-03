# Kitgrid

> **Work in progress.** APIs, persistence, and export coverage are still evolving. Expect rough edges.

**[Live demo →](https://kitgrid.vercel.app/)**

## Problem

Design systems usually live in a drawing tool, then get reimplemented by hand in code. Tokens drift, component variants go out of sync, and there is no single place to edit layout, tokens, and exportable UI together.

## What it is

**Kitgrid** is an open-source **design-system editor**. You compose frames, text, and components on a canvas, bind **design tokens** (color, spacing, typography), and export **React + CSS** generated from the document model — not from the canvas DOM.

The same Nuxt frontend runs in the **browser** and as an **Electron** desktop app.

## Stack

| Layer | Tech |
|-------|------|
| UI | Vue 3, Nuxt 4 (SPA / static generate) |
| State | Pinia |
| Language | TypeScript, Zod |
| Desktop | Electron |
| Icons | Lucide Vue |

## Live demo

Try the current web build: **[https://kitgrid.vercel.app/](https://kitgrid.vercel.app/)**

## How to run

Requires **Node.js** (npm).

```bash
git clone https://github.com/levasi/kitgrid.git
cd kitgrid
npm install
```

| Command | What it does |
|---------|----------------|
| `npm run dev` | Web app (Nuxt dev server) |
| `npm run build` | Static web build (`nuxt generate`) |
| `npm run typecheck` | Typecheck app + Electron |
| `npm run lint` | ESLint |
| `npm run desktop:dev` | Electron against the web dev server |
| `npm run desktop:build` | Relative-path web build + Electron main bundle |
| `npm run desktop:start` | Launch the desktop build |

Optional: copy `.env.example` if you want local Google sign-in (`NUXT_PUBLIC_GOOGLE_CLIENT_ID`).

## License

See the repository for license and contribution details as they land. This project is actively under construction.
