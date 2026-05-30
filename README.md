# 🌸 Nataniel — Personal Link Page

A beautifully crafted personal link-in-bio page with animated petal effects, smooth theme switching, and a modern glassmorphism UI.

---

## ✨ Features

- **Animated Petal Canvas** — Falling petal animation rendered on an HTML5 Canvas, triggered on every theme change. Petals adapt their color to the active theme (pink in light mode, grey in dark mode).
- **Dark / Light Theme Toggle** — Smooth animated toggle with emoji feedback (🖤 / 🩷). Each switch triggers a burst of petals for a delightful user experience.
- **Glassmorphism Design** — Link buttons use `backdrop-filter: blur` with semi-transparent surfaces and subtle border strokes for a polished frosted-glass look.
- **Responsive Layout** — Centered, max-width container that adapts gracefully to any screen size.
- **Custom Background System** — Two distinct full-cover background images (`florpreta.png` for dark, `florrosa.png` for light), driven entirely by CSS custom properties.
- **Social Icon Bar** — Quick-access icons for TikTok, Rocketseat, Spotify, and Discord, powered by [Ionicons](https://ionic.io/ionicons).
- **Smooth Transitions** — All color, background, and border transitions are eased over 0.6s for a fluid feel throughout the interface.

---

## 🛠️ Tech Stack

| Technology           | Purpose                         |
| -------------------- | ------------------------------- |
| HTML5                | Markup and structure            |
| CSS3                 | Styling, variables, transitions |
| Vanilla JavaScript   | Theme logic, canvas animation   |
| HTML5 Canvas API     | Falling petal particle system   |
| Ionicons v5          | Social media icons              |
| Google Fonts (Inter) | Typography                      |

No frameworks. No dependencies. Pure web.

---

## 📁 Project Structure

```
/
├── index.html          # Main page — markup, canvas, theme logic
├── style.css           # All styles, CSS variables, dark/light theming
└── assets/
    ├── Avatar.png      # Profile picture
    ├── florpreta.png   # Dark mode background
    └── florrosa.png    # Light mode background
```

---

## 🚀 Getting Started

No build tools or package managers required.

**Option 1 — Open directly:**

Just open `index.html` in any modern browser.

**Option 2 — Serve locally (recommended for asset loading):**

```bash
# Using Python
python -m http.server 8080

# Using Node.js (npx)
npx serve .
```

Then visit `http://localhost:8080`.

---

## 🎨 Theming

Colors and backgrounds are fully controlled via CSS custom properties on `:root` (dark) and `.light` (light):

```css
:root {
  --text-color: white;
  --bg-url: url(./assets/florpreta.png);
  --stroke-color: rgba(255, 255, 255, 0.6);
  --surface-color: rgba(255, 255, 255, 0.08);
  --surface-color-hover: rgba(255, 255, 255, 0.12);
  --highlight-color: rgba(255, 255, 255, 0.2);
}
```

To change backgrounds or accent colors, simply update the values in `style.css`.

---

## 🌸 Petal Animation — How It Works

The canvas covers the full viewport at `z-index: 999`, sitting above all content but ignoring pointer events (`pointer-events: none`).

When the theme toggle fires:

1. The existing petal array is cleared.
2. `animating = true` — new petals are created per frame (up to 80 on screen).
3. After **3 seconds**, `animating` is set to `false` — no new petals spawn.
4. The animation loop runs until all remaining petals fall off-screen, then cancels itself via `cancelAnimationFrame`.

Each petal has randomized: position, size, fall speed, horizontal drift, rotation, sway frequency, and opacity — producing an organic, non-repetitive effect.

---

## 🔗 Links

| Platform  | URL                                                                    |
| --------- | ---------------------------------------------------------------------- |
| Instagram | [@natanzrdc_01](https://www.instagram.com/natanzrdc_01)                |
| GitHub    | [nataniel-48](https://github.com/nataniel-48)                          |
| LinkedIn  | [Nataniel Ramos](https://www.linkedin.com/in/nataniel-ramos-2778b4411) |
| TikTok    | [@natanzrdc_01](https://www.tiktok.com/@natanzrdc_01)                  |
| Spotify   | [Profile](https://open.spotify.com/user/314fam3ac7pwwyc7ccosirzg4zbe)  |
| Discord   | [Server](https://discord.gg/HHYHxnwrUV)                                |

---

## 📄 License

This project is personal and open for inspiration. Feel free to fork and adapt it for your own link page.

---

<p align="center">Made with ❤️ by <strong>Nataniel</strong></p>
