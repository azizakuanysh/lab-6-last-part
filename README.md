# Recipe Book

A React + Vite web app for browsing, creating and managing recipes.

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Project Structure](#project-structure)
- [Environment Variables](#environment-variables)
- [Testing](#testing)
- [Screenshots](#screenshots)
- [Authors](#authors)

## Overview
Short description: what the app does and who it is for.

## Features
- Browse and search recipes
- Add, edit and delete recipes
- User profile with editing modal
- Email verification (EmailJS)
- Dark mode
- <!-- add or remove to match the app -->

## Tech Stack
- React, Vite
- React Router
- Context API
- EmailJS
- Vitest (testing)

## Getting Started
```bash
git clone <repo-url>
cd <repo-folder>
npm install
npm run dev
```
The app runs at http://localhost:5173.

## Available Scripts
| Command | Description |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build |
| `npm test` | Run tests |

## Project Structure
```
src/
├── components/
├── hooks/
├── hoc/
├── context/
├── pages/
└── main.jsx
```

## Environment Variables
Create a `.env` file in the root:
```
VITE_EMAILJS_SERVICE_ID=
VITE_EMAILJS_TEMPLATE_ID=
VITE_EMAILJS_PUBLIC_KEY=
```

## Screenshots
<img width="1420" height="723" alt="Screenshot 2026-11-17 at 00 46 33" src="https://github.com/user-attachments/assets/7722b13e-7391-437f-94b3-e094c83f762c" />
<img width="1428" height="723" alt="Screenshot 2026-11-17 at 00 45 48" src="https://github.com/user-attachments/assets/9156627a-b5e9-404a-b1dc-2e7e130e0da3" />
<img width="1427" height="721" alt="Screenshot 2026-11-17 at 00 46 55" src="https://github.com/user-attachments/assets/e20a14df-dddb-4c38-b528-73db8b608315" />


## Authors
- Aziza
- [zhanabbaevass](https://github.com/zhanabbaevass)
