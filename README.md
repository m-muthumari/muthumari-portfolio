# Muthumari Portfolio
## Edit
- `src/data.js`: contact details, links, photo, projects, results, skill levels (samples).
- Images: put them in `public/`, then use paths like `/photo.webp` (WebP, under 200 KB).
- Resume: replace `public/resume.pdf`.
- WhatsApp: digits with country code, e.g. 91XXXXXXXXXX.
- The contact form opens the visitor's email app.
- Check the "Available for new opportunities" line in `src/components/Hero.jsx`.

## Run locally (Node 20+)
    npm install
    npm run dev       # http://localhost:5173
    npm run build && npm run preview

## Structure
    public/          resume, favicon, images
    src/data.js      your content
    src/components/  Hero, Projects, Contact, shared ui
    src/App.jsx      page sections and footer

## GitHub
Create an empty repository, then run:

    git init
    git add .
    git commit -m "Portfolio"
    git branch -M main
    git remote add origin https://github.com/<username>/<repo>.git
    git push -u origin main

## Vercel
Sign in at vercel.com with GitHub, choose Add New > Project, import the repo, keep the Vite preset (build `npm run build`, output `dist`) and Deploy. Later pushes redeploy automatically.
