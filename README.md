# Sashank Marasini – React Portfolio (front end only)

React + Vite. No server and no database needed.

## Run in VS Code
1. Install Node.js 18+.
2. Open this folder in VS Code, then in the terminal run `npm install` and `npm run dev`.
3. Open http://localhost:5173

## Customise
- Everything (bio, skills, projects, links, your key) is in `src/App.js`. Colors are in `src/styles.css`.
- Photo: save it as `public/assets/sashank.jpg`.
- CV: replace `public/assets/Sashank_Marasini_CV.pdf`.
- Project images: put files in `public/assets/` and set `img:"assets/yourfile.png"` in the `PROJECTS` list.

## Contact form
It posts straight to Web3Forms, so mail arrives with no server. The key is `WEB3FORMS_KEY` in `src/App.js` (messages go to the email that owns the key).

## Deploy (Netlify)
Connect the GitHub repo (build `npm run build`, publish `dist`; `netlify.toml` already says so), or run `npm run build` and drag the `dist` folder onto Netlify. Then set the project to **Public**.
