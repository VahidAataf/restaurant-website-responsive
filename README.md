# Responsive Restaurant Website

A responsive, multi-device restaurant website built with **HTML5**, **CSS3**, **Bootstrap 3.3.6**, and **jQuery 2.1.4**.

## Features

- **Fully Responsive Layout:** Tailored breakpoints for Large (`≥1200px`), Medium (`992px–1199px`), Small (`768px–991px`), Extra Small (`<768px`), and Super Extra Small (`<480px`) screens.
- **Interactive Navigation:** Collapsible mobile navigation bar with auto-close behavior on blur and link selection.
- **Smooth Scrolling:** Smooth anchor navigation across page sections.
- **Menu & Specials Showcase:** Dedicated tiles for the restaurant menu, daily specials, interactive map, category grids, and detailed dish listings with pricing.
- **Custom Typography & Branding:** Styled with Google Fonts (`Oxygen` and `Lora`) alongside a custom color palette (`#61122f`, `#f6b319`, `#557c3e`).

## Project Structure

```text
restaurant-website/
├── index.html
├── css/
│   ├── bootstrap.css
│   └── styles_2.css
├── js/
│   ├── jquery-2.1.4.min.js
│   ├── bootstrap.min.js
│   └── script.js
├── fonts/
├── images/
└── README.md
```

## Technologies Used
- **Bootstrap v3.3.6** — Responsive 12-column grid system, navbar components, and Glyphicons.

- **jQuery v2.1.4** — DOM manipulation and event handling.

- **Custom CSS (styles_2.css)** — Layout styling, media queries, and responsive hero banners.

- **Custom JS (script.js)** — Mobile menu collapse handling and smooth anchor scrolling.


## Setup & Usage
1. Clone the repository:

   git clone [https://github.com/VahidAataf/restaurant-website-responsive.git](https://github.com/VahidAtaf/restaurant-website-responsive.git)
   
3. Navigate to the project folder:

  cd restaurant-website
5. Open index.html directly in your browser or serve it using a local development server (e.g., VS Code Live Server).

## Script Load Order
Ensure scripts are loaded at the bottom of <body> in the following order:
<script src="js/jquery-2.1.4.min.js"></script>
<script src="js/bootstrap.min.js"></script>
<script src="js/script.js"></script>
