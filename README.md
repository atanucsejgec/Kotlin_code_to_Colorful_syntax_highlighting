<p align="center">
  <img src="docs/hero.svg" alt="Kotlin Code Beautifier Pro: pasted Kotlin starts flat and grey; Format indents it and colours keywords, functions, types and numbers with GitHub-dark colours and pairs the brackets; Preview then renders the Jetpack Compose UI the code describes on a phone — a Task Manager list of cards with checkboxes and an add button — and Dark switches the preview to a dark theme" width="100%">
</p>

<div align="center">

[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-preview-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**Kotlin Code Beautifier Pro: paste Kotlin, get it formatted and colour-highlighted, then preview the Jetpack Compose UI it describes on a phone — all in one HTML page**

<a href="https://atanu.tech/Kotlin_code_to_Colorful_syntax_highlighting/"><img src="docs/website.svg" alt="Open Kotlin Code Beautifier Pro" width="266"></a>

[🌐 Open Beautifier](https://atanu.tech/Kotlin_code_to_Colorful_syntax_highlighting/) • [🐛 Report Bug](https://github.com/atanucsejgec/Kotlin_code_to_Colorful_syntax_highlighting/issues/new) • [💡 Request Feature](https://github.com/atanucsejgec/Kotlin_code_to_Colorful_syntax_highlighting/issues/new)

</div>

---

## ✨ Features

### 🎨 Every token in its colour

<p align="center"><img src="docs/tokens.svg" alt="A formatted Kotlin snippet with each token type in its GitHub-dark colour — comment, annotation, keyword, function, type, number, string — and the editor tools: search, font size 1 to 17 px, paste and copy, save as .kt, fullscreen and bracket pairs" width="100%"></p>

### 📱 See the UI your code describes

<p align="center"><img src="docs/compose.svg" alt="The composables Preview draws in a phone frame, grouped: layout, lists and screens, text and input, buttons and controls, media and progress; plus Light, Dark and Rotate preview controls" width="100%"></p>

### 🧰 In detail

| Feature | What it does |
|---|---|
| ✨ **Format** | Re-indents pasted Kotlin so blocks line up |
| 🎨 **Highlighting** | Keywords, functions, types, strings, string templates, numbers, annotations and comments in GitHub-dark colours |
| ⟦⟧ **Bracket pairs** | Matching brackets and their blocks are highlighted |
| 📱 **Compose preview** | Draws Column, Row, Box, Card, LazyColumn, Text, TextField, Button, Checkbox, Switch, progress indicators and more — Scaffold with TopAppBar and FAB too |
| 🌗 **Preview themes** | Light or dark, and rotate the phone |
| 🔍 **Search** | `Ctrl+F` with next / previous |
| 🔠 **Font size** | From 1 px to 17 px |
| 📋 **Samples** | One click loads a Kotlin sample or a full Compose task-manager screen |
| 💾 **Copy · Paste · Save** | Copy all, paste from the clipboard, download as a `.kt` file |
| ⛶ **Fullscreen** | `F11` for a distraction-free view |

---

## 📲 Setup

Nothing to install — open the **[Beautifier online](https://atanu.tech/Kotlin_code_to_Colorful_syntax_highlighting/)**.

To run your own copy:

```bash
git clone https://github.com/atanucsejgec/Kotlin_code_to_Colorful_syntax_highlighting.git
cd Kotlin_code_to_Colorful_syntax_highlighting
```

Then open `index.html` in a browser. It's a single file — no build step, no server; the only outside resource is the JetBrains Mono font from Google Fonts.

---

## 🚀 How to Use

1. Paste your Kotlin (**📥 Paste**) — or load **📋 Sample Code** / **🎨 Compose Sample**
2. Press **✨ Format** to indent and colour it
3. Press **👁️ Preview** to see the Compose UI on a phone; switch **☀️ Light / 🌙 Dark** or **🔄 Rotate**
4. Use **🔍 Search** (`Ctrl+F`) and the font-size picker as needed
5. **📋 Copy** the result or **💾 Save** it as a `.kt` file

> 💡 The preview reads your Composable calls and draws an approximation in HTML — it's a quick visual check, not the Android renderer.

---

## 🏗️ Tech Stack

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=html,css,js,kotlin&theme=dark)](https://skillicons.dev)

</div>

One HTML file with plain CSS and vanilla JavaScript: a hand-written Kotlin tokenizer for the highlighting, an indenter for **Format**, and a small Compose parser that turns composable calls into styled HTML for the preview.

---

## 🏛️ Architecture

```mermaid
flowchart LR
    I[Pasted Kotlin] --> F[Format<br/>re-indent]
    F --> H[Tokenizer<br/>colour spans]
    H --> E[Editor view<br/>search · brackets · font size]
    I --> C[Compose parser<br/>Column · Row · Card · Text …]
    C --> P[Phone preview<br/>light · dark · rotate]
```

---

## 📁 Project Structure

```text
Kotlin_code_to_Colorful_syntax_highlighting/
├── index.html   # the whole app: editor, highlighter, formatter, Compose preview
├── LICENSE
└── docs/        # README pictures (animated SVG)
```

---

## ❓ FAQ

**Does it compile or run my code?**
No. It formats, highlights and previews — nothing is compiled, and nothing leaves your browser.

**Is the Compose preview exact?**
It's an approximation drawn with HTML and CSS, good for a quick look at layout and content.

**Can I use it offline?**
Yes — save `index.html` and open it anywhere (offline it falls back to your system monospace font).

---

## 👨‍💻 Developer

<div align="center">

**Atanu Biswas**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/atanucsejgec)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/atanu-biswas-58aa0b28b/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/atanubiswas7450/)

</div>

---

## 👥 Contributors

<div align="center">

[![Contributors](https://contrib.rocks/image?repo=atanucsejgec/Kotlin_code_to_Colorful_syntax_highlighting)](https://github.com/atanucsejgec/Kotlin_code_to_Colorful_syntax_highlighting/graphs/contributors)

</div>

---

## 📄 License

Released under the [MIT License](LICENSE).

## 🙏 Acknowledgements

* [JetBrains Mono](https://www.jetbrains.com/lp/mono/) (SIL Open Font License), served by Google Fonts

---

<div align="center">

⭐ If this makes your Kotlin snippets prettier, please star the repository! ⭐

[🌐 Open Beautifier](https://atanu.tech/Kotlin_code_to_Colorful_syntax_highlighting/) • [🐛 Report Bug](https://github.com/atanucsejgec/Kotlin_code_to_Colorful_syntax_highlighting/issues/new)

</div>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F52FF,50:C711E1,100:E24462&height=120&section=footer&animation=fadeIn" width="100%"/>
</p>
