# XiaoHan Personal Homepage

A minimal personal homepage built with pure HTML/CSS/JS, featuring a digital avatar chatbot.

## Features

- **Personal Profile** - About, skills, and highlights showcase
- **Digital Avatar Chat** - AI-powered chatbot with streaming SSE responses
- **Articles & Works** - Blog posts with category filtering (AI / Quant / Life)
- **WeChat QR Modal** - Quick contact via WeChat
- **Responsive Design** - Mobile-friendly layout

## Project Structure

```
frontend/
├── index.html          # Homepage (profile + chat)
├── articles.html       # Articles list with filter
├── articles/
│   ├── ai-homepage.html
│   └── crypto-dca.html
└── img/
    ├── yu.jpg          # Avatar
    └── WeChat.JPG      # WeChat QR code
```

## Tech Stack

- Pure HTML / CSS / JavaScript
- SSE (Server-Sent Events) for streaming chat
- CSS Grid & Flexbox for responsive layout
- No frameworks or build tools required

## Usage

Open `index.html` in a browser directly, or serve with any static file server:

```bash
# Python
python -m http.server 8000

# Node.js
npx serve .
```

> Note: The chat feature requires a backend API (`/api/chat`) to function.
