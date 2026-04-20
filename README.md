# ✨ Gemini Clone

A fully functional clone of **Google Gemini** built with React + Vite, powered by the **Gemini API**. This project replicates the core UI and functionality of Google's Gemini AI chatbot.

---

## 📸 Preview
| Desktop | Mobile |
|---|---|
| ![Desktop](./Screenshot.png) | ![Mobile](./Screenshot-mobile.png) |

---
## 🌐 Live Demo
👉 [Click here to view the live demo](https://gemini-clone-alpha-blush.vercel.app/)


## 🔥 Features

- 💬 **Real AI Responses** — Integrated with Google Gemini API for live AI-generated answers
- 🎨 **Gemini-like UI** — Closely matches the look and feel of Google Gemini
- 📝 **Prompt Suggestions** — Displays suggestion cards on the home screen
- ⏳ **Loading Animation** — Shimmer loader while waiting for API response
- 📜 **Chat History** — Recent conversations shown in the sidebar
- 🔍 **Multi-line Results** — Responses rendered with proper formatting (bold, line breaks)
- 📱 **Responsive Design** — Works on both desktop and mobile screens
- 🧹 **New Chat** — Start a fresh conversation anytime

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| React.js | Frontend UI |
| Vite | Build tool & dev server |
| JavaScript (ES6+) | Logic & API handling |
| CSS3 | Styling & animations |
| Google Gemini API | AI responses |

---

## 📁 Project Structure

```
gemini-clone/
├── src/
│   ├── assets/          # Icons and images
│   ├── components/
│   │   ├── Main/        # Main chat area
│   │   │   ├── Main.jsx
│   │   │   └── Main.css
│   │   └── Sidebar/     # Sidebar with history
│   │       ├── Sidebar.jsx
│   │       └── Sidebar.css
│   ├── context/
│   │   └── context.jsx  # Global state (React Context API)
│   ├── config/
│   │   └── gemini.js    # Gemini API configuration
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── public/
├── .env                 # API Key (not pushed to GitHub)
├── .gitignore
├── package.json
└── README.md
```

## 🙌 Acknowledgements

- [Google Gemini](https://gemini.google.com/) — for the original design inspiration
- [Google Generative AI SDK](https://www.npmjs.com/package/@google/generative-ai) — for the API

---

## 📄 License

This project is for **educational purposes only** and is not affiliated with or endorsed by Google.

---

> Made with ❤️ by [Pankaj Joshi](https://github.com/PankajJosi21)