# Meme Generator on Steroids 🔥

AI-powered meme generator built with React and Claude AI.

## Quick Start

### Deploy to Vercel (Free & Easy)

1. Create a new GitHub repo
2. Upload all these files to it
3. Go to [vercel.com](https://vercel.com)
4. Click "New Project" → Import your GitHub repo
5. Click "Deploy"
6. Done! You get a live URL

### Run Locally

```bash
npm install
npm run dev
```

Open http://localhost:5173

## Features

- Upload any image or choose meme templates
- AI-powered caption suggestions (Claude analyzes the image)
- Full text editing (position, size, color, font)
- Multiple text layers
- Export as PNG

## File Structure

```
/
├── index.html         # Entry point
├── package.json       # Dependencies
├── vite.config.js     # Build config
├── App.jsx           # Main component
└── src/
    └── main.jsx      # React entry
```

## How It Works

1. Upload image or select template
2. Click "AI Captions" - Claude analyzes and generates 5 funny captions
3. Click a suggestion to apply it
4. Customize text (drag position, change size/color/font)
5. Download your meme

Built for CS50 Final Project
