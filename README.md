# 🍎 Apple Store 2026 — Interactive E-Commerce Web Application

A responsive, bilingual (**Arabic RTL / English LTR**), dual-currency (**EGP / USD**) e-commerce web application built with **HTML5**, **CSS3**, and **Vanilla JavaScript** for the **Information Technology Infrastructure** course — AI-Powered Creative Project, **Track C: AI-Assisted Website** (Information Systems & Computers Department). 🚀

🔗 **Live Demo:** https://apple-store-team.github.io/apple-store/

---

## 👥 Team Members

| # | Name | Seat No. | Section |
|:-:|:--|:-:|:-:|
| 1 | Mohamed Yasser Mohamed | 26152 | English |
| 2 | Youssef Osman Radwan | 26171 | English |
| 3 | Belal Ragab Mohamed | 48569 | Arabic |
| 4 | Retaj Hisham Fathy Mahmoud | 48606 | Arabic |
| 5 | Rahma Hisham Zaki | 48504 | Arabic |
| 6 | Jana Taher Hassan | 48619 | Arabic |
| 7 | Haneen El-Sayed Abdel-Aziz | 48561 | Arabic |
| 8 | Ghada Ragab Badawy Arafa | 48564 | Arabic |
| 9 | Rewan Ashraf Fekry | 48597 | Arabic |
| 10 | Samia Mostafa | 48611 | Arabic |

**Total number of team members:** 10

---

## 📸 Screenshots

| Light Mode | Dark Mode |
|:---:|:---:|
| ![Home - Light](screenshots/home-light.png) | ![Home - Dark](screenshots/home-dark.png) |

---

## 📁 Project Structure

```text
apple-store/
├── 🏠 index.html                  # Main store catalog with search, filters, and color previews
├── 📱 product.html                # Product details, paint-sweep color transitions, reviews & related items
├── 🛒 cart.html                   # Shopping cart, quantity management, and order checkout receipt
├── ❤️ wishlist.html               # Saved favorite devices (localStorage persistence)
├── 📦 orders.html                 # Customer order history & tracking dashboard
├── ℹ️ about.html                  # Project overview and system features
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
│   ├── products.js                # Structured product catalog database (EGP & USD prices)
│   ├── i18n.js                    # Bilingual translation engine & EGP/USD price formatting
│   ├── cart.js                    # Shopping cart, checkout receipt, and order persistence
│   ├── features.js                # Wishlist, customer reviews, orders history, contact & newsletter
│   ├── loader.js                  # Smooth page entrance loader
│   └── main.js                    # DOM rendering, filtering, sorting, and navigation logic
├── 🌐 lang/
│   ├── ar.js                      # Arabic dictionary
│   └── en.js                      # English dictionary
├── 🖼️ images/                     # Product images mapped per color finish
└── 📸 screenshots/                # Home page previews (light & dark)
```

---

## 🚀 How to Open and Run the Website

No backend server or package installation (such as Node.js) is required. You can run the project in any of the following ways:

### 🌍 Option 1: Live Website (No Setup)

Open the deployed version on GitHub Pages:
👉 https://apple-store-team.github.io/apple-store/

### 🌐 Option 2: Direct Browser Launch

1. Download the project (**Code → Download ZIP** on GitHub) or clone it:
   ```bash
   git clone https://github.com/apple-store-team/apple-store.git
   ```
2. Extract the archive (if downloaded as ZIP) and open the `apple-store` folder.
3. Double-click `index.html` to open the website in any modern browser (Google Chrome, Microsoft Edge, Firefox, or Safari).

### 💻 Option 3: VS Code Live Server (Recommended for Development)

1. Open the `apple-store` folder in Visual Studio Code.
2. Install the **Live Server** extension (by Ritwick Dey).
3. Right-click `index.html` in the VS Code Explorer and select **Open with Live Server**.

---

## ✨ Key Features

- 🌍 **Bilingual Support (AR / EN):** Instant switching between Arabic (RTL) and English (LTR) with persistent preferences via `localStorage`.
- 💱 **Dual-Currency Pricing (EGP / USD):** Switch between Egyptian Pound and US Dollar prices across catalog cards, product details, wishlist, cart checkout, and order history.
- 🌓 **Light & Dark Themes:** Smooth glassmorphic theme toggle stored locally.
- 🎨 **Interactive Color Previews:** Swatch previews on catalog cards and a custom radial paint-sweep animation on the product details page.
- 🔍 **Smart Search & Filtering:** Filter by category (iPhone, MacBook, iPad), stock availability, and price sorting.
- 🛍️ **Complete E-Commerce Lifecycle:** Add to cart, place orders with instant receipt generation, track past orders (`orders.html`), save favorites (`wishlist.html`), and submit product reviews.
