# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

## DEV
# 1. Go to a directory where you keep projects
cd ~/projects   # or anywhere outside an existing repo

# 2. Create Vite app
- npm create vite@latest my-vite-app

- cd my-vite-app
- npm install
- npm run dev


Now export it to GitHub:
# 3. Initialize git
- git init
- git add .
- git commit -m "Initial commit"

# 4. Create an empty repo on GitHub (no README, no .gitignore)
- git branch -M main
- git remote add origin https://github.com/<username>/my-vite-app.git
- git push -u origin main

# 5. Remove boilerplate code
- App.css, index.css - clean up
- App.jsx - remove main code

# 6. Install tailwindcss: https://v3.tailwindcss.com/docs/guides/create-react-app
- npm install -D tailwindcss@3
- npx tailwindcss init
- follow all steps till last hello world example

# 7. Install npm packages
- toastify - npm i react-toastify
- typing effect - npm i react-simple-typewriter
- tilt - npm i react-parallax-tilt
- npm i react-router-dom
-  npm i react-icons

# 8. Changes
1. Add Components - Navbar, About, Experience, Work, Skills, Education, Contact
2. Add postcss.config.js to fix tailwind css rendering
3. add package toastify, typing effect, parallax tilt, router dom
4. Add title and icon
5. import all components, add line grid, bg color
6. Remove boiler plate code from main.jsx
7. Add title and icon comptable with different view size
8. Add index.html to support tailwind css


