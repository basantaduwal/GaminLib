# GaminLib

A game library tracker built with **Next.js** (App Router), **React**, **Tailwind CSS**, and **Zustand** to organize and track your video game collection.

## Features

- **Home**: Landing page with quick navigation and live collection stats (`Total`, `Completed`, `Playing`, `New`).
- **Library** (`/page/library`): Searchable and filterable game collection by genre and play status, with the ability to remove games.
- **Dashboard** (`/dashboard`): Overview of your collection, latest additions, genre breakdown, play state summary, and library management.
- **Import Game** (`/page/addgame`): Form to add new games with cover image upload, title, release year, genre, platform, status, and description.
- **Login** (`/login`): Placeholder login page UI.

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **UI**: React 19, Tailwind CSS 4, Lucide React
- **State Management**: Zustand

## Getting Started

1. **Install dependencies**

```bash
npm install
```

2. **Run the development server**

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `npm run dev` — Start the development server
- `npm run build` — Create an optimized production build
- `npm run start` — Start the production server
- `npm run lint` — Run ESLint

## Project Structure

```text
app/
├── components/
│   ├── common/Navbar.jsx
│   └── Home/
│       ├── Landing.jsx
│       └── ShortInfo.jsx
├── dashboard/page.jsx
├── login/page.jsx
├── page/
│   ├── addgame/page.jsx
│   └── library/page.jsx
├── Store/gameStore.js
├── globals.css
├── layout.jsx
└── page.jsx
```
