#  Apple Store 2026 — Interactive E-Commerce Web Application

A responsive, bilingual (**Arabic RTL / English LTR**), and multi-currency (**EGP / USD**) e-commerce web application built with **HTML5**, **CSS3**, and **Vanilla JavaScript** for a Management Information Systems (**MIS**) project. 🚀

---

## 📁 Project Structure

```text
apple-store/
├── 🏠 index.html                  # Main store catalog with search, filters, and color previews
├── 📱 product.html                # Product details, paint-sweep color transitions, reviews & related items
├── 🛒 cart.html                   # Shopping cart, quantity management, and order checkout receipt
├── ❤️ wishlist.html               # Saved favorite devices (localStorage persistence)
├── 📦 orders.html                 # Customer order history & tracking dashboard
├── ℹ️ about.html                  # Project overview and MIS system features
├── 📞 contact.html                # Customer support & inquiry form
├── ❓ faq.html                    # Frequently Asked Questions (interactive accordion)
├── 📄 README.md                   # Setup and running instructions
├── 🤖 AI_LOG_AND_REFERENCES.md    # AI usage log & technical specification references
├── 🎨 css/
│   ├── variables.css              # Theme variables (Light & Dark modes)
│   ├── main.css                   # Core layout and component styling
│   ├── animations.css             # Interactive hover effects & radial paint-sweep transitions
│   ├── features.css               # Styling for wishlist, orders, reviews, FAQ, and contact pages
│   ├── tech-futuristic.css        # Glassmorphism, ambient glow, and futuristic UI polish
│   └── responsive.css             # Mobile and tablet breakpoints
├── ⚙️ js/
│   ├── products.js                # Structured product catalog database
│   ├── i18n.js                    # Bilingual translation engine & EGP/USD currency converter
│   ├── cart.js                    # Shopping cart, checkout receipt, and order persistence
│   ├── features.js                # Wishlist, customer reviews, orders history, contact & newsletter
│   ├── loader.js                  # Smooth page entrance loader
│   └── main.js                    # DOM rendering, filtering, sorting, and navigation logic
├── 🌐 lang/
│   ├── ar.js                      # Arabic dictionary
│   └── en.js                      # English dictionary
└── 🖼️ images/                     # Product images mapped per color finish

🚀 How to Open and Run the Website
No backend server or package installation (such as Node.js) is required. You can run the project in either of the following ways:

🌐 Option 1: Direct Browser Launch (Fastest)
Extract the apple-store.zip archive to any folder on your computer.

Open the extracted apple-store folder.

Double-click index.html to open the website directly in any modern browser (Google Chrome, Microsoft Edge, Firefox, or Safari).

💻 Option 2: Using VS Code Live Server (Recommended for Development)
Open the extracted apple-store folder in Visual Studio Code.

Install the Live Server extension (by Ritwick Dey).

Right-click on index.html in the VS Code Explorer and select Open with Live Server.

✨ Key Features
🌍 Bilingual Support (AR / EN): Instant switching between Arabic (RTL) and English (LTR) with persistent preferences via localStorage.

💱 Multi-Currency Conversion (EGP / USD): Real-time price formatting across catalog cards, product details, wishlist, cart checkout, and order history.

🌓 Light & Dark Themes: Smooth glassmorphic theme toggle stored locally.

🎨 Interactive Color Previews: Swatch previews on catalog cards and a custom radial paint-sweep animation on the product details page.

🔍 Smart Search & Filtering: Filter by category (iPhone, MacBook, iPad), stock availability, and price sorting.

🛍️ Complete E-Commerce Lifecycle: Add to cart, place orders with instant receipt generation, track past orders (orders.html), save favorites (wishlist.html), and submit verified product reviews.
```
