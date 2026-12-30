# Bg-Changer

A simple React app that changes the page background to whichever colour you click. It's a small exercise in React state and Tailwind CSS.

## Features

- A full-screen background that starts as lavender.
- A floating toolbar with six colour buttons: **Red, Green, Yellow, Olive, Pink and Dark Blue**.
- Clicking a button changes the background straight away, using `useState`.

## Tech stack

- React 18
- Vite 6
- Tailwind CSS 3

## Getting started

```bash
git clone https://github.com/tirthchoksi72/Bg-Changer.git
cd Bg-Changer
npm install
npm run dev
```

Open the URL Vite prints, usually http://localhost:5173.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run preview` | Preview the build |
| `npm run lint` | Run ESLint |

## Adding a colour

Add another button in `src/App.jsx`:

```jsx
<button onClick={() => setColor("purple")} className="outline-none px-4 py-1 rounded-lg"
  style={{ backgroundColor: "purple" }}>Purple</button>
```
