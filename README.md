# Foldable Login & Registration Form

A clean, responsive, and interactive HTML/CSS/JavaScript project demonstrating a foldable login and registration UI. Perfect for learning modern form UI techniques, CSS transitions, and basic frontend validation.

## ⭐ Features

- Two-panel foldable form interface (Login and Register)
- Smooth transformation animations between modes
- Responsive design for mobile and desktop
- Simple form input validation (email format, required fields, password match)
- Custom styles in style.css
- Interaction logic in script.js

## 📁 Project Structure

- index.html — main HTML structure and markup
- style.css — styles for layout, responsiveness, and transitions
- script.js — JavaScript for toggle behavior and validation
- images/ — optional assets (icons or background images)
- README.md — project documentation (you are here)

## 🚀 Getting Started

### Prerequisites

No backend server or build tools are required. Works in any modern browser (Chrome, Firefox, Edge, Safari).

### Run locally

1. Clone or download the repo.
2. Open index.html in your browser.
3. Interact with the Login/Register panel.

### Optional: Use a local dev server

- Python 3:
  - python -m http.server 8000
  - Visit http://localhost:8000

- Node (http-server):
  - 
pm install -g http-server
  - http-server --port 8000
  - Visit http://localhost:8000

## 🛠️ Customization

- Update colors and fonts in style.css
- Adjust form fields and placeholders in index.html
- Extend validation logic in script.js

## 🧩 JavaScript Validation Behavior

- Login:
  - Email and password required
  - Email format checked via simple regex

- Register:
  - Name, email, password, confirm password required
  - Email format checked via regex
  - Password and confirm password must match

> Note: This is front-end-only validation for demo purposes. Always validate again on server side before production use.

## 📌 Notes

- This project is a UI demo, not a full auth system.
- For production, connect to your auth API or service (OAuth, JWT, Firebase, Auth0, etc.).

## 📝 License

MIT License. Feel free to use, adapt, and share.

## 💬 Contact

Created for demo and learning purposes.
