# Custom Form Builder (Frontend)

A drag-and-drop style form builder: create a form, add fields from a palette, edit their labels, options and validation rules, and see a live preview as you go.

## Features

- Admin landing page to create and list forms
- Field palette with seven field types: text, textarea, number, select, checkbox, radio, date
- Per-field editor: label, placeholder, options, validation (required, min/max length, min/max, pattern), width and disabled state
- Live preview pane next to the builder
- Forms persist in the browser via `localStorage`, so there is no backend yet

## Tech stack

React 19, TypeScript, Vite, React Router, with the React Compiler enabled.

## Getting started

```bash
npm install
npm run dev
```

Then open the URL Vite prints (usually http://localhost:5173).

| Script            | What it does                      |
| ----------------- | --------------------------------- |
| `npm run dev`     | Start the dev server              |
| `npm run build`   | Type-check and build for production |
| `npm run preview` | Serve the production build        |
| `npm run lint`    | Run ESLint                        |

## Project layout

```
src/
  components/builder/   Palette, field list, field editor, preview, shell
  pages/                Admin landing and builder pages
  hooks/useForms.ts     Form state hook
  services/             In-memory store
  utils/storage.ts      localStorage persistence
  types/form.ts         Field and form types
```

## Roadmap

- Public form renderer route (`/f/:formId`), currently stubbed out in `App.tsx`
- Backend persistence instead of `localStorage`
