# 🛒 Online Market (Интернет-магазин)

A simple frontend-only online store built with HTML, CSS, and JavaScript. Features a product catalog with images, prices, a search bar, and individual product pages.

## 📁 Project Structure

```
online-market/
├── internet_shop.html      # Main store page with product catalog and search
├── product.html            # Individual product detail page template
├── internet_shop_logic.js  # Client-side JavaScript logic
├── internet_shop_styles.css # Stylesheet for layout and components
├── README.md               # This file
└── assets (images):
    ├── айфон.png           # iPhone 14 product image
    ├── аксессуары.png      # Phone accessories product image
    ├── диван.png           # Sofa product image
    ├── кросовки.png        # Air Max sneakers product image
    ├── наклейка.png        # Sticker product image
    ├── баннер_1.jpg        # Banner image
    ├── баннер_2.jpg        # Banner image
    ├── баннер_3.jpg        # Banner image
    └── баннер_4.jpg        # Banner image
```

## 🚀 Getting Started

This is a static frontend project — no build step, server, or dependencies are required.

### Option 1: Open directly
1. Clone or download this repository.
2. Open `internet_shop.html` in your web browser.

### Option 2: Use a local server (recommended)
For the best experience (and to avoid CORS or file-path issues), serve the folder with a local server:

**Using Python 3:**
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000/internet_shop.html`

**Using Node.js (http-server):**
```bash
npx http-server
```

**Using VS Code:**
Install the "Live Server" extension, right-click `internet_shop.html`, and select "Open with Live Server".

## 🛠️ Technologies

- **HTML5** — Page structure
- **CSS3** — Styling (CSS Grid layout, Flexbox, responsive design)
- **JavaScript** — Client-side interactivity

## 📖 Features

- Product catalog displayed in a 4-column CSS Grid
- Product cards with image, name, and price
- Links to individual product detail pages (`product.html?id=1`…`5`)
- Search bar at the top of the page
- Hover effects on product cards and links
- Fixed-position search prompt

## 🛍️ Products

| Product | Price |
|---------|-------|
| iPhone 14 | 500 000 |
| Phone Accessories | 20 000 |
| Sofa | 250 000 |
| Sticker | 200 |
| Air Max Sneakers (Original) | 100 000 |

## 🧩 File Overview

### `internet_shop.html`
Main entry point. Contains:
- A fixed-position search bar (`userPrompt`) with an input field and "Искать" (Search) button
- A product grid (`container`) displaying 5 product articles, each linking to `product.html?id=N`

### `internet_shop_styles.css`
- Resets `box-sizing` to `border-box` for all elements
- Styles the fixed search bar with a green `#4CAF50` search button (hover: `#45a049`)
- Defines a 4-column product grid with gaps
- Styles product cards with borders, border-radius, box-shadow, and hover cursor
- Centers product descriptions and formats name/price paragraphs

### `internet_shop_logic.js`
Currently logs the document width to the console. Intended for future client-side logic (search filtering, cart, etc.).

### `product.html`
Placeholder product detail page. Currently contains an empty `.container` div. Can be extended to render product details based on the `id` query parameter.

## 🤝 Contributing

Feel free to fork this project, open issues, and submit pull requests. Improvements are welcome — for example:

- Implementing the search functionality
- Adding a shopping cart
- Populating `product.html` with dynamic product details
- Making the layout fully responsive (currently has a `min-width: 800px`)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

*Русскоязычный интернет-магазин на HTML/CSS/JS. Каталог товаров, поиск, карточки товаров и страницы продуктов.*