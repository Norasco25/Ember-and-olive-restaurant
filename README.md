# 🌿 Ember & Olive — Restaurant Website

A clean, modern restaurant website built from scratch to practice semantic HTML and foundational web development skills.

## 📖 About the Project
**Ember & Olive** is a concept restaurant website created as a hands-on front-end practice project. The goal of this build was to structure a realistic business website using proper HTML5 semantics, accessible navigation, and well-organized page layouts.

## ✨ Features
* **Navigation Bar:** Smooth section links for easy browsing across the site.
* **Hero Section:** Welcoming header introducing the restaurant's concept and atmosphere.
* **Menu Showcase:** Structured food and drink offerings organized by category.
* **About Us:** Brief story highlighting the culinary inspiration behind Ember & Olive.
* **Location & Hours:** Clear display of operating hours, address, and contact details.
* **Reservation / Contact Form:** Interactive form layout for table inquiries.

## 🛠️ Built With
* **HTML5** — Semantic structure (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`)
* **CSS** and **vanilla JavaScript**
* **Python / Django** — server and reservation handling (SQLite)
* **Node.js** — static-preview build tooling (no npm dependencies)

## 🚀 How to View
The site lives in the `ember-olive/` folder. Clone the repository and run the Django site from there (requires Python 3.10+ and Node.js 18+):

```bash
git clone https://github.com/Norasco25/Ember-and-olive-restaurant.git
cd Ember-and-olive-restaurant/ember-olive
python -m venv .venv
source .venv/bin/activate  # Windows instead: .venv\Scripts\activate
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000 in your browser. For a static design preview only (no reservation submission), run `npm run build` in `ember-olive/` and open `dist/index.html`. See [`ember-olive/README.md`](ember-olive/README.md) for admin setup, customization, and production notes.

## 🎯 What I Practiced
* Writing clean, semantic HTML5 markup
* Structuring multi-section web pages
* Building forms, lists, and navigation links
* Organizing project files and assets
