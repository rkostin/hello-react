# Hello React (Sandbox)

This repository is a **learning sandbox** for getting up to speed with modern React development using **Vite**, **ESLint**, **Prettier**, and **GitHub**.

It is intentionally minimal and focused on fundamentals rather than production complexity.

## Purpose

This project is used to:

* Learn how React works at a conceptual level
* Understand JSX, components, and state
* Observe how React runs in the browser
* Practice a modern frontend development workflow
* Integrate Git and GitHub incrementally

This is **not** a production app.

## Tech Stack

* **React** – UI library
* **Vite** – Development server and build tool
* **Node.js** – Tooling runtime (not application logic)
* **ESLint** – Code linting
* **Prettier** – Code formatting
* **Git + GitHub** – Version control

## Project Structure (high level)

* `index.html`
  Single HTML entry point. React mounts into `<div id="root">`.

* `src/`
  Application code.

  * `main.jsx` – React bootstrap
  * `App.jsx` – Main component
  * `assets/` – Images and static assets

* `eslint.config.js`
  Project-specific linting rules.

* `vite.config.js`
  Vite configuration.

* `node_modules/`
  Installed dependencies (not committed).

## Development Workflow

### Start the dev server

```bash
npm run dev
```

* App runs at: `http://localhost:5173`
* Changes update instantly via hot module reload (HMR)

### Stop the server

Press **Ctrl + C** in the terminal.

## React Concepts Covered So Far

* Functional components
* JSX syntax
* State with `useState`
* Event handling (`onClick`)
* Conditional rendering
* How React controls the UI inside a single HTML page
* How JSX is compiled to standard JavaScript

## Linting and Formatting

* **Prettier** formats code on save
* **ESLint** checks for common JavaScript and React issues
* ESLint rules have been adjusted for modern React (no `React` import required for JSX)

Run lint manually:

```bash
npm run lint
```

## Version Control

This project uses Git and GitHub.

Typical workflow:

```bash
git status
git add .
git commit -m "Describe change"
git push
```

Commits are made at meaningful learning milestones.

## Scope (What This Is Not Yet)

This project does **not** yet include:

* Routing
* Backend APIs
* Databases
* Authentication
* Deployment

Those will be introduced later, deliberately and incrementally.

## Notes

This repository prioritizes **clarity and learning** over optimization or completeness.
Code may be refactored or replaced as understanding deepens.
