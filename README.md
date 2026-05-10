# Alilo Coding — Creative Agency Landing Page

> A sleek, modern single-page website template for creative agencies, built entirely with **Bootstrap 5** and **pure CSS** — zero custom JavaScript. Features a sticky navbar, portfolio grid with CSS-only hover overlays, blog cards, a newsletter bar, and a rich 4-column footer with social media links.

---

## 📸 Preview

| | |
|---|---|
| ![Preview 1](imageGithub/1.png) | ![Preview 2](imageGithub/2.png) |
| ![Preview 3](imageGithub/3.png) | ![Preview 4](imageGithub/4.png) |
| ![Preview 5](imageGithub/5.png) | ![Preview 6](imageGithub/6.png) |

![Preview 7](imageGithub/7.png)

---

## ✨ Features

- **100% Bootstrap 5** — No custom JavaScript whatsoever; all interactivity is handled by Bootstrap components
- **CSS Custom Properties** — Brand colors defined as CSS variables for instant global theming
- **Sticky Navbar** — Dark nav that stays fixed at the top with active/hover teal highlight
- **Portfolio Grid with CSS Hover Overlay** — A slide-in teal label appears on portfolio items on hover using only `::before` pseudo-element and CSS transitions
- **Portfolio Filter Tabs** — Styled filter tabs (All, Design, Code, Photo, App) with active state highlighting
- **Team Section** — 4 member cards with avatar photos, names, and quote blocks
- **Technology Logos Strip** — Responsive row of partner/tech stack logos
- **Project CTA Section** — Full-width dark call-to-action block with a Start Project button
- **Blog Cards** — Bootstrap card components with image, date, and title
- **Newsletter Subscribe Bar** — Yellow inline subscription form with email input
- **4-Column Footer** — Brand info, quick links, about links, contact details, and social media icons (Facebook, Twitter, LinkedIn, YouTube)
- **Dual Google Fonts** — Inter + Roboto for a modern typographic hierarchy
- **Self-Hosted Font Awesome 6** — No CDN dependency for icons

---

## 🎨 Color Palette

The entire template is themed through **5 CSS custom properties** defined in `bondi.css`:

```css
:root {
  --dark-color:    #19283f;  /* Navy — navbar, landing, footer, CTA backgrounds */
  --green-color:   #33d1cc;  /* Teal  — hover states, underlines, icon accents   */
  --red-color:     #ff3150;  /* Coral — primary CTA buttons, active filter tab   */
  --yellow-color:  #ffc400;  /* Amber — button text, team headings, subscribe bar */
  --section-color: #eff7fa;  /* Mist  — alternate section backgrounds             */
}
```

To rebrand the template, change only these 5 values — every color across all sections updates instantly.

---

## 🗂️ Project Structure

```
tmplelet6/
├── index.html                  # Single-page entry point
│
├── css/
│   ├── bondi.css               # Custom theme styles & CSS variables
│   ├── bootstrap.min.css       # Bootstrap 5 core styles
│   └── all.min.css             # Font Awesome 6 (self-hosted)
│
├── js/
│   ├── bootstrap.bundle.min.js # Bootstrap 5 JS + Popper (navbar collapse)
│   └── all.min.js              # Font Awesome JS
│
├── imag/
│   ├── alio coding.png         # Brand logo
│   ├── title.png               # Section title decorator image
│   ├── laptop.png              # About section mockup image
│   ├── img1.jpg – img8.jpg     # Portfolio grid images
│   ├── img11.jpg, img12.jpg,
│   │   img14.jpg               # Blog card images
│   ├── a.png, b.png,
│   │   o.png, Verny.png        # Team member avatars
│   ├── tech-1.png – tech-4.png # Technology / partner logos
│
├── webfonts/                   # Self-hosted Font Awesome 6 font files
│   ├── fa-solid-900.*
│   ├── fa-brands-400.*
│   ├── fa-regular-400.*
│   └── fa-v4compatibility.*
│
└── imageGithub/                # Preview screenshots for README
    └── 1.png – 7.png
```

---

## 📄 Sections Overview

| # | Section | ID | Key Details |
|---|---|---|---|
| 1 | **Navbar** | — | Sticky top, dark background, teal hover, Bootstrap collapse for mobile |
| 2 | **Landing / Hero** | `#home` | Full-viewport dark background, headline, subtitle, "Get Started" CTA |
| 3 | **Features / Services** | `#services` | 3 cards — large ghost number + teal icon overlay, Bootstrap grid |
| 4 | **Portfolio / Our Work** | `#portfolio` | Filter tabs + 8-image responsive grid, CSS slide-in hover overlay |
| 5 | **About** | `#about` | 2-column: text + "Order Me One" CTA on left, laptop mockup on right |
| 6 | **Team** | `#team` | 4 cards with avatar, teal name banner, italic quote block |
| 7 | **Technologies** | `#techs` | Responsive 6-logo strip for tech stack / partner brands |
| 8 | **Project CTA** | `#project` | Navy full-width section with headline and Start Project button |
| 9 | **Blog** | `#blog` | 3 Bootstrap card components with cover image, date, and title |
| 10 | **Subscribe** | `#subscribe` | Yellow bar with inline email input and Subscribe button |
| 11 | **Footer** | `#contact` | 4 columns: brand info, Links, About Us, Contact + social icons |

---

## 🛠️ Portfolio Hover Effect (CSS Only)

The portfolio grid's slide-in overlay is achieved with **zero JavaScript** using a CSS `::before` pseudo-element:

```css
.our-work .box::before {
  content: attr(data-work);          /* pulls the label from data-work="Application" */
  position: absolute;
  background-color: rgb(51 209 204 / 76%);
  transform: translateX(calc(-100% - 5px));   /* starts hidden off-screen left */
  transition: 0.3s;
}
.our-work .box:hover::before {
  transform: translateX(0);          /* slides in on hover */
}
```

To change a portfolio item's label, update the `data-work` attribute on its `.box` div:
```html
<div class="box mb-3 bg-white" data-work="UI Design">
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/tmplelet6.git
cd tmplelet6
```

### 2. Open in your browser

No build step needed — all CSS is precompiled:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

> **Tip:** Use a local server for the best experience:
> ```bash
> python -m http.server 8080
> ```
> Then visit `http://localhost:8080`

---

## 📝 Customization Guide

**Change brand colors:** Edit the 5 CSS variables at the top of `bondi.css` — all sections update automatically.

**Update the navbar links:**
```html
<ul class="navbar-nav ms-auto mb-2 mb-lg-0">
  <li class="nav-item">
    <a class="nav-link" href="#services">Services</a>
  </li>
</ul>
```
Each `href` points to the `id` of its target section.

**Add a portfolio item:**
```html
<div class="col-sm-6 col-md-4 col-lg-3">
  <div class="box mb-3 bg-white" data-work="Branding">
    <img class="img-fluid" src="imag/your-image.jpg" alt="" />
  </div>
</div>
```

**Add a team member:** Copy any `.col-md-6.col-lg-3` block in the Team section and update the `img src`, name, and quote.

**Add a technology logo:** Add a new `.col-sm-6.col-md-4.col-lg-2` column in the `#techs` section and place your logo image inside it.

**Add a blog post:** Copy any Bootstrap `.card` block in the Blog section and update the image, date, and title.

---

## 🛠️ Built With

| Technology | Version | Purpose |
|---|---|---|
| HTML5 | — | Semantic page structure |
| CSS3 + Custom Properties | — | Styling & global theming |
| [Bootstrap](https://getbootstrap.com/) | 5.x | Full UI framework — grid, navbar, cards, utilities |
| [Font Awesome](https://fontawesome.com/) | 6.x | Self-hosted icon library |
| [Google Fonts](https://fonts.google.com/) | — | Inter + Roboto typefaces |

> ⚡ **No custom JavaScript** — this template relies entirely on Bootstrap 5's built-in JS for the responsive navbar collapse. Everything else is pure HTML and CSS.

---

## 🌐 Browser Support

| Browser | Support |
|---|---|
| Chrome | ✅ Latest |
| Firefox | ✅ Latest |
| Safari | ✅ Latest |
| Edge | ✅ Latest |
| IE | ❌ Not supported (uses CSS Custom Properties & Bootstrap 5) |

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🙋 Author

**Alilo Alaedine**
- GitHub: [@BoutefahaAlaeddine](https://github.com/BoutefahaAlaeddine)

---

> ⭐ If you found this template useful, consider giving it a star on GitHub!
