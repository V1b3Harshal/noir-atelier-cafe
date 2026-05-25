# Noir Atelier Café ☕

> An ultra-premium, dark-themed static landing page for **Noir Atelier Café**, featuring elegant font pairings, glassmorphism layouts, and automatic opening status verification.

---

## 🔗 Live Links & Repository

*   **Live Deployment URL:** [https://noir-atelier-cafe.pages.dev](https://noir-atelier-cafe.pages.dev)
*   **GitHub Repository:** [https://github.com/V1b3Harshal/noir-atelier-cafe](https://github.com/V1b3Harshal/noir-atelier-cafe)

---

## 🎯 Project Overview & Creative Focus

This landing page serves as the premium digital storefront for Noir Atelier Café. Built with a rich dark aesthetic, it evokes an atmosphere of cozy sophistication and craft coffee quality.

### Key Visual & UX Design Decisions:
*   **Dark Premium Palette:** Combines rich charcoals, soft blacks, and warm metallic accents to create an intimate, elegant, and high-end feel.
*   **Interactive Menu Showcases:** Beautifully structured cards displaying specialty brews, artisanal single-origins, and freshly baked pastries.
*   **Live Operational Indicator:** Embedded Javascript logic checking if the shop is currently serving based on operational hours.
*   **Optimized Responsiveness:** Seamless grids and typography scaling that guarantee an aesthetic mobile, tablet, and desktop viewing experience.

---

## 🛠️ Technology Stack & Optimization

*   **Markup:** Semantic **HTML5** structure featuring OpenGraph, SEO meta tags, and structured JSON-LD schemas.
*   **Styling:** Modern vanilla **CSS3** utilizing custom layout grids, transitions, typography variables, active hover effects, and modern styling resets.
*   **Logic:** Native **Vanilla JavaScript** (ES6+) governing opening hours check indicators, responsive header scrolling, and mobile drawers.
*   **Deploy Configuration:** Fully ready for Cloudflare Pages out-of-the-box with:
    *   `wrangler.toml`: Pointed to serve from the root directory `.`.
    *   `package.json`: Configured with an automated build bypass script.

---

## ⚙️ How to Run & Build

### Local Preview
Simply open `index.html` in your browser or run a lightweight static file server in the project directory.

---

## ☁️ Cloudflare Pages Deploy Configuration

*   **Framework preset:** `None`
*   **Build command:** `npm run build` *(runs our lightweight echo script)*
*   **Build output directory:** `/` *(or leave empty / default to root)*
