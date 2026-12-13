# Zatouna AI Analyzer

A lightweight browser-based tool for identifying common programming and technical error messages, explaining them in Arabic or English, and saving personal technical notes.

**Live demo:** https://mohamed-mma.github.io/Ai-Analyser/

## Features

- Arabic and English interface
- Analysis of common JavaScript and programming errors
- Technical explanations and suggested fixes
- Technical notes with categories and search
- Local note storage using `localStorage`
- Dark and light themes
- Exportable technical summary as an image
- Responsive layout for desktop and mobile

## Important Note

This project is a **local rule-based demo**, not a hosted AI service. It searches its built-in error database for known messages and does not send user input to an external API.

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Browser `localStorage`
- html2canvas

## Run Locally

No build step or package installation is required.

```bash
git clone https://github.com/mohamed-Mma/Ai-Analyser.git
cd Ai-Analyser
python -m http.server 8080
```

Open `http://localhost:8080` in your browser.

You can also open `index.html` directly in a modern browser.

## Project Structure

```text
Ai-Analyser/
├── index.html
└── README.md
```

## Author

Built by [Mohamed Mahmoud](https://github.com/mohamed-Mma).
