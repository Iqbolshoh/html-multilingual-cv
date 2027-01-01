# 🌍 Multilingual CV — Iqbolshoh Ilhomjonov

A one-page, interactive developer CV that speaks **five languages**: English, Russian, Uzbek, Tajik and Persian. 🗣 Pick a language and the whole CV (name, title, profile details, bio, experience, section titles) switches instantly, with no page reload. Your choice is remembered for the next visit. 💾

One `index.html` file: plain **HTML, CSS and JavaScript**. No build step, no dependencies. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Languages-EN%20%7C%20RU%20%7C%20UZ%20%7C%20TJ%20%7C%20FA-blue.svg?style=for-the-badge" alt="EN, RU, UZ, TJ, FA">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🕹 How to Use](#-how-to-use)
- [🚀 Getting Started](#-getting-started)
- [🌍 Languages](#-languages)
- [✏️ Editing the Content](#️-editing-the-content)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🌐 **Five languages:** English, Russian, Uzbek, Tajik and Persian, switched with one click.
- 🔄 **Instant switching:** the profile details, bio, experience, section titles and spoken-language list are rebuilt in place, without a reload.
- ↔️ **Right-to-left Persian:** the CV cards switch to RTL layout for Persian.
- 💾 **Remembers your choice:** the selected language is saved in `localStorage` and restored on the next visit.
- 🔘 **Active state:** the current language button is highlighted with a gradient.
- 🍞 **Toast notice:** a short "Language changed!" message, in the chosen language, confirms each switch (not shown on page load).
- 🧊 **Glassmorphism design:** blurred translucent cards on a deep purple gradient.
- 🪪 **Profile card:** avatar, name, title, location, university, experience, spoken languages and working contact links (GitHub, Telegram, Email, LinkedIn).
- 💼 **Experience timeline** and 🛠 **skill tags** in the content card.
- 📱 **Responsive:** two columns on desktop, one column below 850 px.

## 📸 Screenshots

| 🇬🇧 English (desktop) | 🇷🇺 Russian (desktop) |
|---|---|
| ![English](screenshots/desktop-en.webp) | ![Russian](screenshots/desktop-ru.webp) |

| 🇺🇿 Uzbek (desktop) | 🇹🇯 Tajik (desktop) |
|---|---|
| ![Uzbek](screenshots/desktop-uz.webp) | ![Tajik](screenshots/desktop-tj.webp) |

| 🇮🇷 Persian (desktop) | 🍞 Toast after a switch |
|---|---|
| ![Persian](screenshots/desktop-fa.webp) | ![Toast](screenshots/language-switch-toast.webp) |

**🔘 Language switcher**

![Language switcher](screenshots/language-switcher.webp)

| 📱 Mobile, first screen | 📱 Mobile, English | 📱 Mobile, Uzbek | 📱 Mobile, Persian |
|---|---|---|---|
| ![Mobile top](screenshots/mobile-top.webp) | ![Mobile English](screenshots/mobile-en.webp) | ![Mobile Uzbek](screenshots/mobile-uz.webp) | ![Mobile Persian](screenshots/mobile-fa.webp) |

## 🕹 How to Use

1. 🖱 Open the page. It starts in English, or in the language you picked last time.
2. 🌐 Click a language button: **English**, **Russian**, **Uzbek**, **Tajik** or **Persian (Farsi)**.
3. 📖 The name, title, profile details, bio, experience and section titles change at once.
4. 🔁 Reload the page: your language is still selected.

## 🚀 Getting Started

```bash
git clone https://github.com/Iqbolshoh/html-multilingual-cv.git
cd html-multilingual-cv
```

Then either open `index.html` directly in a browser 🖥, or serve the folder locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## 🌍 Languages

| Language | Flag | Code |
|---|---|---|
| English | 🇬🇧 | `en` |
| Russian | 🇷🇺 | `ru` |
| Uzbek | 🇺🇿 | `uz` |
| Tajik | 🇹🇯 | `tj` |
| Persian (Farsi) | 🇮🇷 | `fa` |

## ✏️ Editing the Content

All text lives in the `content` object inside the `<script>` block of `index.html`, one entry per language code:

```js
const content = {
  en: {
    labels: { about, experience, skills, toast },
    location, university, years,
    name, title, bio, skills: [...], experience: [{ title, date, desc }], languagesList
  },
  ru: { ... }, uz: { ... }, tj: { ... }, fa: { ... }
};
```

- ✍️ Change a field in every language to keep the versions in sync.
- ➕ To add a language, add an entry to `content` and a `<button class="lang-btn" data-lang="xx">` to the switcher.

## 🗂 Structure

```text
html-multilingual-cv/
├── index.html      # the whole CV: markup, styles and script
├── screenshots/    # README screenshots (WebP)
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5:** semantic page structure.
- 🎨 **CSS3:** Grid, Flexbox, gradients, `backdrop-filter` glass cards, media queries.
- ⚙️ **Vanilla JavaScript:** DOM updates, `localStorage`, event listeners.

## 🤝 Contributing

Ideas and fixes are welcome! 🙌

1. 🍴 Fork the repository.
2. 🌿 Create a branch: `git checkout -b feature/my-idea`.
3. 💾 Commit your change: `git commit -m "Add my idea"`.
4. 🚀 Push and open a pull request.

## 📄 License

This project is released under the [MIT License](LICENSE).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
