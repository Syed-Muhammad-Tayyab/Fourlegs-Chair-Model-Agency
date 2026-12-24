<!-- ======================= HEADER ======================= -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0e0f12,40:152ca6,75:2448f0,100:ffd21f&height=150&section=header&text=Developed%20by%20Syed%20Muhammad%20Tayyab&fontSize=26&fontColor=ffffff&fontAlignY=36&animation=fadeIn" width="100%" alt="Developed by Syed Muhammad Tayyab"/>

<img src="docs/assets/banner.svg" width="100%" alt="Fourlegs animated banner: six chairs in a line-up with a moving seat height line"/>

<a href="https://github.com/Syed-Muhammad-Tayyab/Fourlegs-Chair-Model-Agency">
  <img src="https://readme-typing-svg.demolab.com?font=Rethink+Sans&weight=700&size=30&duration=2600&pause=700&color=2448F0&center=true&vCenter=true&width=720&lines=A+model+agency+for+chairs.;Twenty-four+on+the+books.;Line+them+up.+Find+your+height.;Put+them+on+set.+Book+the+cast." alt="Typing SVG"/>
</a>

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/No_Build_Step-0e0f12?style=for-the-badge&logo=lightning&logoColor=ffd21f" alt="No Build Step"/>
</p>
<p>
  <img src="https://img.shields.io/badge/Models-24_Chairs-2448f0?style=flat-square" alt="24 chairs"/>
  <img src="https://img.shields.io/badge/Line--up-Spring_Physics-152ca6?style=flat-square" alt="Spring physics line-up"/>
  <img src="https://img.shields.io/badge/Room-Drag_and_Drop-f4a9bd?style=flat-square" alt="Drag and drop room"/>
  <img src="https://img.shields.io/badge/Dependencies-0-0e0f12?style=flat-square" alt="0 dependencies"/>
  <img src="https://img.shields.io/badge/Responsive-Yes-1d8a3c?style=flat-square" alt="Responsive"/>
  <img src="https://img.shields.io/badge/License-MIT-ffd21f?style=flat-square" alt="MIT License"/>
  <img src="https://img.shields.io/github/last-commit/Syed-Muhammad-Tayyab/Fourlegs-Chair-Model-Agency?style=flat-square&color=0e0f12" alt="Last commit"/>
</p>

**[🌐 Live demo](https://syed-muhammad-tayyab.github.io/Fourlegs-Chair-Model-Agency/)** ·
**[📸 Gallery](#-gallery)** ·
**[✨ Features](#-features)** ·
**[🚀 Getting started](#-getting-started)** ·
**[🗺️ Roadmap](#%EF%B8%8F-roadmap)**

</div>

---

> **Fourlegs** is a concept chair shop run like a **model agency**. Twenty-four chairs each have a name, a portrait, measurements and an opinion. Flip through them like cinema seats, stand them against the wall to **find the ones that fit your height**, arrange them **on set** and book your cast. It's built with **pure HTML, CSS and vanilla JavaScript**, with no frameworks and no build step.

<div align="center">
  <img src="docs/screenshots/seat-wave.gif" width="92%" alt="Seats flipping in a wave, then a chair opening"/>
  <br/><sub>Seats flip up in a wave, then the chosen chair takes over the screen</sub><br/><br/>
  <img src="docs/screenshots/line-up.gif" width="46%" alt="The height slider changing which chairs fit"/>
  <img src="docs/screenshots/on-set.gif" width="46%" alt="Chairs dropping into a room and being dragged"/>
  <br/><sub>Left: slide to your height. Right: call a new cast and move it around.</sub>
</div>

<details>
<summary><b>📑 Table of contents</b></summary>

- [✨ Features](#-features)
- [📸 Gallery](#-gallery)
- [🪑 Meet the models](#-meet-the-models)
- [🧰 Tech stack](#-tech-stack)
- [🏗️ Architecture](#%EF%B8%8F-architecture)
- [📂 Project structure](#-project-structure)
- [🎨 Colour palette](#-colour-palette)
- [⚙️ How it works](#%EF%B8%8F-how-it-works)
- [🚀 Getting started](#-getting-started)
- [☁️ Deployment](#%EF%B8%8F-deployment)
- [🗺️ Roadmap](#%EF%B8%8F-roadmap)
- [❓ FAQ](#-faq)
- [🤝 Contributing](#-contributing)
- [📜 License and credits](#-license-and-credits)
- [💻 Developer](#-developer)

</details>

---

## ✨ Features

| | Feature | Details |
|:--:|---|---|
| 💺 | **Flip-up seats** | Every portrait is hinged like a cinema seat and lifts to show the chair on its own colour |
| 🌊 | **The wave** | Ask for it and the whole grid flips in sequence, like a stadium crowd |
| 🎬 | **Full-screen cards** | The grid turns one colour, then the chair drops in with its measurements and fee |
| 🔄 | **Other side** | Turn any chair around, or move through all 24 with the arrow keys |
| 📏 | **Line-up by height** | Chairs stand against a measured wall, sorted by seat height and drawn to one scale |
| 🧍 | **Find your fit** | Set your height and where you will sit, and the chairs that fit light up and jump |
| 🤸 | **Chairs that lean** | Drag or throw the rail and every chair sways on its own spring |
| 🛋️ | **On set** | Drag chairs around a table, double-click to turn one and choose from six wall and floor sets |
| 🎭 | **New cast** | One button drops a fresh group into the room, and booked chairs walk on by themselves |
| 🧾 | **Call sheet** | Bookings add up live in rupees, with one tap to release a chair |
| 📱 | **Responsive** | Grid, line-up, room and cards are all rearranged for phones |
| ♿ | **Accessible** | Arrow keys move chairs on set, with focus styles, labels and reduced-motion support |

---

## 📸 Gallery

<div align="center">

### The books

| The homepage | Mid-wave |
|:--:|:--:|
| <img src="docs/screenshots/01-seats.jpg" alt="The homepage"/> | <img src="docs/screenshots/02-seat-up.jpg" alt="Mid-wave"/> |
| **Dolly** | **Dr. Vega** |
| <img src="docs/screenshots/03-card-dolly.jpg" alt="Dolly"/> | <img src="docs/screenshots/04-card-vega.jpg" alt="Dr. Vega"/> |
| **Greta** | **Astrid** |
| <img src="docs/screenshots/05-card-greta.jpg" alt="Greta"/> | <img src="docs/screenshots/06-card-astrid.jpg" alt="Astrid"/> |

### Line-up and on set

| At a table | At a counter |
|:--:|:--:|
| <img src="docs/screenshots/07-lineup-table.jpg" alt="At a table"/> | <img src="docs/screenshots/08-lineup-counter.jpg" alt="At a counter"/> |
| **To read** | **On set** |
| <img src="docs/screenshots/09-lineup-read.jpg" alt="To read"/> | <img src="docs/screenshots/10-on-set.jpg" alt="On set"/> |
| **A new cast** | **The call sheet** |
| <img src="docs/screenshots/11-new-cast.jpg" alt="A new cast"/> | <img src="docs/screenshots/12-call-sheet.jpg" alt="The call sheet"/> |

### Footer

<img src="docs/screenshots/13-footer.jpg" width="80%" alt="Footer with every model listed"/>

### 📱 Mobile

<img src="docs/screenshots/14-mobile.jpg" width="80%" alt="Fourlegs on a phone"/>

</div>

---

## 🪑 Meet the models

<div align="center">

<table>
<tr><td align="center" width="16%"><img src="cut/dolly.webp" height="96" alt="Dolly"/><br/><b>Dolly</b><br/><sub>Armchair<br/>Seat 43 cm</sub></td><td align="center" width="16%"><img src="cut/fifi.webp" height="96" alt="Fifi"/><br/><b>Fifi</b><br/><sub>Folding chair<br/>Seat 45 cm</sub></td><td align="center" width="16%"><img src="cut/oakes.webp" height="96" alt="Mr. Oakes"/><br/><b>Mr. Oakes</b><br/><sub>Club chair<br/>Seat 44 cm</sub></td><td align="center" width="16%"><img src="cut/sol.webp" height="96" alt="Sol"/><br/><b>Sol</b><br/><sub>Dining chair<br/>Seat 45 cm</sub></td><td align="center" width="16%"><img src="cut/klaus.webp" height="96" alt="Klaus"/><br/><b>Klaus</b><br/><sub>Bar chair<br/>Seat 74 cm</sub></td><td align="center" width="16%"><img src="cut/juno.webp" height="96" alt="Juno"/><br/><b>Juno</b><br/><sub>Armchair<br/>Seat 46 cm</sub></td></tr>
<tr><td align="center" width="16%"><img src="cut/astrid.webp" height="96" alt="Astrid"/><br/><b>Astrid</b><br/><sub>Lounge chair<br/>Seat 38 cm</sub></td><td align="center" width="16%"><img src="cut/marin.webp" height="96" alt="Marin"/><br/><b>Marin</b><br/><sub>Dining chair<br/>Seat 46 cm</sub></td><td align="center" width="16%"><img src="cut/vega.webp" height="96" alt="Dr. Vega"/><br/><b>Dr. Vega</b><br/><sub>Desk chair<br/>Seat 48 cm</sub></td><td align="center" width="16%"><img src="cut/blanche.webp" height="96" alt="Blanche"/><br/><b>Blanche</b><br/><sub>Dining chair<br/>Seat 46 cm</sub></td><td align="center" width="16%"><img src="cut/otis.webp" height="96" alt="Otis"/><br/><b>Otis</b><br/><sub>Work stool<br/>Seat 62 cm</sub></td><td align="center" width="16%"><img src="cut/ines.webp" height="96" alt="Ines"/><br/><b>Ines</b><br/><sub>Ladder back<br/>Seat 45 cm</sub></td></tr>
<tr><td align="center" width="16%"><img src="cut/tango.webp" height="96" alt="Tango"/><br/><b>Tango</b><br/><sub>Armchair<br/>Seat 46 cm</sub></td><td align="center" width="16%"><img src="cut/bluma.webp" height="96" alt="Bluma"/><br/><b>Bluma</b><br/><sub>Lounge chair<br/>Seat 42 cm</sub></td><td align="center" width="16%"><img src="cut/pell.webp" height="96" alt="Pell"/><br/><b>Pell</b><br/><sub>Counter stool<br/>Seat 66 cm</sub></td><td align="center" width="16%"><img src="cut/wendell.webp" height="96" alt="Wendell"/><br/><b>Wendell</b><br/><sub>Spindle chair<br/>Seat 45 cm</sub></td><td align="center" width="16%"><img src="cut/rosalind.webp" height="96" alt="Rosalind"/><br/><b>Rosalind</b><br/><sub>Garden chair<br/>Seat 44 cm</sub></td><td align="center" width="16%"><img src="cut/vince.webp" height="96" alt="Vince"/><br/><b>Vince</b><br/><sub>Folding chair<br/>Seat 44 cm</sub></td></tr>
<tr><td align="center" width="16%"><img src="cut/greta.webp" height="96" alt="Greta"/><br/><b>Greta</b><br/><sub>Dining chair<br/>Seat 48 cm</sub></td><td align="center" width="16%"><img src="cut/twig.webp" height="96" alt="Twig"/><br/><b>Twig</b><br/><sub>Bar stool<br/>Seat 74 cm</sub></td><td align="center" width="16%"><img src="cut/rufus.webp" height="96" alt="Rufus"/><br/><b>Rufus</b><br/><sub>Desk chair<br/>Seat 47 cm</sub></td><td align="center" width="16%"><img src="cut/edith.webp" height="96" alt="Edith"/><br/><b>Edith</b><br/><sub>Dining chair<br/>Seat 45 cm</sub></td><td align="center" width="16%"><img src="cut/bruno.webp" height="96" alt="Bruno"/><br/><b>Bruno</b><br/><sub>Bar stool<br/>Seat 65 cm</sub></td><td align="center" width="16%"><img src="cut/olwen.webp" height="96" alt="Olwen"/><br/><b>Olwen</b><br/><sub>Lounge chair<br/>Seat 40 cm</sub></td></tr>
</table>

</div>

---

## 🧰 Tech stack

| Layer | Technology |
|---|---|
| Markup | **HTML5** with semantic sections, a native `<dialog>` card and ARIA labels |
| Styling | **CSS3**: 8-column grid, custom properties, `clamp()` type and 3D transforms |
| Logic | **Vanilla JavaScript** in a single script, no dependencies |
| Motion | CSS transitions, the **Web Animations API**, `requestAnimationFrame` springs and `IntersectionObserver` |
| Input | **Pointer Events** for mouse and touch, plus full keyboard control |
| Font | **Rethink Sans** (variable weight), self-hosted as WOFF2 |
| Images | 24 portraits in **JPG** and 24 transparent cut-outs in **WebP** |
| CI/CD | **GitHub Actions** to **GitHub Pages** |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    M[("M: 24 chairs")] --> S["Seat grid"]
    M --> L["Line-up"]
    M --> R["On set"]
    M --> F["Footer list"]
    S -->|"click"| C["Full-screen card"]
    L -->|"click"| C
    F -->|"click"| C
    C -->|"book"| B[("bk: bookings")]
    B --> K["Call sheet and total"]
    B -->|"walk()"| R
```

```mermaid
flowchart LR
    A["Your height"] --> D["Ideal seat height"]
    B["Table, counter<br/>or reading"] --> D
    D --> E["Yellow line moves"]
    D --> G{"Same use and<br/>close enough?"}
    G -->|"yes"| H["Light up and jump"]
    G -->|"no"| I["Fade back"]
    H --> J(["Rail slides to the first match"])
```

---

## 📂 Project structure

```text
📦 Fourlegs-Chair-Model-Agency
 ┣ 📄 index.html            ← the whole site (HTML + CSS + JS)
 ┣ 📂 img                   ← 24 portraits (JPG)
 ┣ 📂 cut                   ← 24 transparent cut-outs (WebP)
 ┣ 📂 fonts                 ← self-hosted WOFF2
 ┣ 📂 docs
 ┃ ┣ 📂 assets              ← animated banner.svg
 ┃ ┗ 📂 screenshots         ← README gallery and GIFs
 ┣ 📂 .github
 ┃ ┣ 📂 workflows           ← pages.yml (auto deploy)
 ┃ ┣ 📂 ISSUE_TEMPLATE
 ┃ ┗ 📄 PULL_REQUEST_TEMPLATE.md
 ┣ 📄 .gitattributes        ← LF line endings, binary assets
 ┣ 📄 .editorconfig
 ┣ 📄 .gitignore
 ┣ 📄 CONTRIBUTING.md
 ┣ 📄 CODE_OF_CONDUCT.md
 ┣ 📄 LICENSE
 ┗ 📄 README.md
```

---

## 🎨 Colour palette

### Interface

| Swatch | Role | Hex |
|:--:|---|---|
| ![#2448f0](https://placehold.co/24x24/2448f0/2448f0.png) | Agency blue: line-up wall and links | `#2448f0` |
| ![#152ca6](https://placehold.co/24x24/152ca6/152ca6.png) | Deep blue: line-up floor | `#152ca6` |
| ![#ffd21f](https://placehold.co/24x24/ffd21f/ffd21f.png) | Yellow: the sit line and slider | `#ffd21f` |
| ![#0e0f12](https://placehold.co/24x24/0e0f12/0e0f12.png) | Ink: text, buttons and footer | `#0e0f12` |
| ![#f1f2f3](https://placehold.co/24x24/f1f2f3/f1f2f3.png) | Light grey: page background | `#f1f2f3` |
| ![#ffffff](https://placehold.co/24x24/ffffff/ffffff.png) | White: booking form | `#ffffff` |

### Room sets

| Wall | Floor | Set | Hex |
|:--:|:--:|---|---|
| ![#f4a9bd](https://placehold.co/24x24/f4a9bd/f4a9bd.png) | ![#c98e5a](https://placehold.co/24x24/c98e5a/c98e5a.png) | Pink | `#f4a9bd` / `#c98e5a` |
| ![#0f6b52](https://placehold.co/24x24/0f6b52/0f6b52.png) | ![#d8b98c](https://placehold.co/24x24/d8b98c/d8b98c.png) | Green | `#0f6b52` / `#d8b98c` |
| ![#f2b705](https://placehold.co/24x24/f2b705/f2b705.png) | ![#7a3b24](https://placehold.co/24x24/7a3b24/7a3b24.png) | Yellow | `#f2b705` / `#7a3b24` |
| ![#bcd7ee](https://placehold.co/24x24/bcd7ee/bcd7ee.png) | ![#dfe2e4](https://placehold.co/24x24/dfe2e4/dfe2e4.png) | Pale blue | `#bcd7ee` / `#dfe2e4` |
| ![#e8482b](https://placehold.co/24x24/e8482b/e8482b.png) | ![#f0c9a0](https://placehold.co/24x24/f0c9a0/f0c9a0.png) | Red | `#e8482b` / `#f0c9a0` |
| ![#23252b](https://placehold.co/24x24/23252b/23252b.png) | ![#8a8d95](https://placehold.co/24x24/8a8d95/8a8d95.png) | Black | `#23252b` / `#8a8d95` |

Each chair also has its own card colour, and the text switches between ink and white to suit it.

---

## ⚙️ How it works

<details>
<summary><b>💺 Seats and waves</b></summary>

- Each photo is hinged along its top edge and rotates 89 degrees to show the cut-out behind it.
- `wave()` measures how far every seat is from a starting point and uses that distance as its delay, so the flip travels across the grid.
- Clicking a chair sends the wave outwards from that chair before the card opens.

</details>

<details>
<summary><b>📏 Finding a chair that fits</b></summary>

- The ideal seat height is a quarter of your height plus 3 cm. A counter adds 23 cm and reading takes off 4 cm.
- A chair fits when it is made for that use and its seat is within 2 cm for a table, 3 cm for reading or 6 cm for a counter.
- It's a simple rule of thumb for the demo, not ergonomic advice.

</details>

<details>
<summary><b>🤸 The swaying rail</b></summary>

- The rail keeps its speed when you let go, slows down gradually and pulls back at both ends.
- Each chair has its own spring that leans against the movement, plus gravity for the little jump.

</details>

<details>
<summary><b>🛋️ The room</b></summary>

- A chair's vertical position sets its size and stacking order, so chairs nearer to you are larger and pass in front of the table.
- Booked chairs always get a place before the rest of the cast is chosen.

</details>

---

## 🚀 Getting started

```bash
# 1. Clone
git clone https://github.com/Syed-Muhammad-Tayyab/Fourlegs-Chair-Model-Agency.git
cd Fourlegs-Chair-Model-Agency

# 2. Run: just open it
start index.html          # Windows
open index.html           # macOS

# or serve it locally
npx serve .               # http://localhost:3000
```

> **Requirements:** any modern browser. Node is only needed for the optional local server.

---

## ☁️ Deployment

| Platform | How |
|---|---|
| **GitHub Pages** | Go to **Settings → Pages → Source: GitHub Actions**. Every push to `main` then deploys through `.github/workflows/pages.yml` |
| **Vercel** | `npx vercel`, framework *Other*, output `./` |
| **Netlify** | Drag and drop the folder onto app.netlify.com/drop |

---

## 🗺️ Roadmap

- [x] Flip-up seat grid with waves
- [x] Full-screen card for all 24 chairs
- [x] Line-up with height matching
- [x] Room planner with six sets
- [x] Live call sheet
- [x] Responsive and reduced-motion support
- [ ] Save bookings between visits
- [ ] Share a room as an image or link
- [ ] Filter by type, colour and price
- [ ] Real checkout and stock

---

## ❓ FAQ

<details><summary><b>Can I buy these chairs?</b></summary>
<br/>No. Fourlegs is a concept shop. The names, prices and measurements are invented, and nothing is for sale.
</details>

<details><summary><b>Where does my booking go?</b></summary>
<br/>Nowhere. It stays on the page until you refresh, and nothing is ordered or sent.
</details>

<details><summary><b>How do I add a chair?</b></summary>
<br/>Add a portrait to <code>img/</code> and a transparent cut-out to <code>cut/</code>, list them in <code>IMG</code> and <code>CUT</code>, put the cut-out's width divided by height in <code>AR</code>, then add a row to <code>M</code>.
</details>

<details><summary><b>The seats aren't flipping. Why?</b></summary>
<br/>Your device probably has reduced motion turned on. The site respects that, and every chair still opens with a click.
</details>

---

## 🤝 Contributing

Contributions are welcome. Please read **[CONTRIBUTING.md](CONTRIBUTING.md)** and the **[Code of Conduct](CODE_OF_CONDUCT.md)**, then open a pull request. 🪑

---

## 📜 License and credits

- Code is released under the **[MIT License](LICENSE)**. Photographs stay under their own licence, and the chairs belong to their own designers and makers.
- Photographs on Unsplash by SCOPIC LTD, Sam Moghadam, Ruslan Bardash, Kelly Miller, Kelly Sikkema, Eugene Chystiakov, Declan Sun, Jesse Kojo Kuntoh, Virender Singh, Eugenia Pan'kiv, Guglielmo Basile, syahmi syahir, insung yoon, Hongly Oung, Rei Yamazaki, César Couto, Gahara Putra, Rabie Madaci, Ranurte, malwina nogaj, Jon Tyson, Vincent Botta, Krisztian Tabori and Keagan Henman.
- Layout studied from [vvisual.biz](https://vvisual.biz) (structure only). This project is not affiliated with Visual Business.
- Motion style: #477 “One Last Seat” from [cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) (MIT).
- Font: [Rethink Sans](https://fonts.google.com/specimen/Rethink+Sans) (SIL Open Font License).

---

## 💻 Developer

<div align="center">

<img src="https://github.com/Syed-Muhammad-Tayyab.png" width="110" alt="Syed Muhammad Tayyab"/>

### [Syed Muhammad Tayyab](https://syed-m-tayyab-portfolio.netlify.app/)
**BSCS · Information Security · Full-stack & Frontend Developer**

<a href="https://syed-m-tayyab-portfolio.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-Visit-2448f0?style=for-the-badge" alt="Portfolio"/></a>
<a href="https://github.com/Syed-Muhammad-Tayyab"><img src="https://img.shields.io/badge/GitHub-Syed--Muhammad--Tayyab-181717?style=for-the-badge&logo=github" alt="GitHub"/></a>

⭐ **If you found your seat, give the repo a star!** ⭐

</div>

<!-- ======================= FOOTER ======================= -->
<a href="https://syed-m-tayyab-portfolio.netlify.app/"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:ffd21f,30:2448f0,65:152ca6,100:0e0f12&height=120&section=footer&text=Developed%20by%20Syed%20Muhammad%20Tayyab&fontSize=20&fontColor=ffffff&fontAlignY=72" width="100%" alt="Developed by Syed Muhammad Tayyab"/></a>
