# Koçovalı Movies 🎬

A cinematic free movie & series streaming site powered by TMDB + OpenSubtitles.

## 🚀 Deploy in 60 seconds

### Option A — Netlify (recommended, free)
1. Go to https://netlify.com → "Add new site" → "Deploy manually"
2. Drag & drop this entire folder
3. Done! You get a free `.netlify.app` domain instantly
4. To use a custom domain: Site settings → Domain management → Add custom domain

### Option B — Vercel (free)
1. Install: `npm i -g vercel`
2. Run: `vercel` in this folder
3. Follow the prompts — live in ~30 seconds

### Option C — GitHub Pages (free)
1. Create a GitHub repo
2. Push all files
3. Settings → Pages → Source: main branch / root
4. Live at `yourusername.github.io/reponame`

### Option D — Any static host
Just upload `index.html` to any web server.
Works on: Firebase Hosting, Cloudflare Pages, Surge.sh, Render, etc.

## 🔑 Custom TMDB API Key (optional but recommended)
1. Register free at https://www.themoviedb.org/settings/api
2. Open `index.html`, find `const TK = '...'`
3. Replace with your key

## ✨ Features
- 🎬 Live trending movies & series (TMDB)
- 📺 5 streaming servers (VidSrc, 2Embed, EmbedSU, VidLink, SuperEmbed)  
- 📝 Subtitles from OpenSubtitles (auto-loads English)
- ▶️ YouTube trailers via TMDB video API
- ♥ Watchlist (localStorage)
- 🔍 Search movies & series
- 🎭 Browse by genre
- 📱 Fully responsive

## 📁 Files
- `index.html` — entire app (single file)
- `netlify.toml` — Netlify config
- `vercel.json` — Vercel config
- `README.md` — this file
