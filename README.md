# 🛒 OpenWholesale

<p align="center">
  <img src="https://img.shields.io/badge/15%20Days-Dev%20Challenge-064E3B?style=for-the-badge" alt="15 Days Dev Challenge"/>
  <img src="https://img.shields.io/badge/Project-Open%20Source-blue?style=for-the-badge" alt="Open Source"/>
  <img src="https://img.shields.io/badge/Stack-MERN-green?style=for-the-badge" alt="MERN Stack"/>
</p>

<h3 align="center">🥬 A Smarter Way to Manage Wholesale Grocery Shopping</h3>

<p align="center">
  A MERN-Stack Wholesale Grocery Marketplace
</p>

<p align="center">
  <b>Developed for the 15 Days Dev Challenge 2026</b>
</p>

<p align="center">
  <a href="#about">About</a> •
  <a href="#features">Features</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#setup">Setup</a> •
  <a href="#contributing">Contributing</a>
</p>

---

## 📌 About

OpenWholesale is a MERN-stack-based wholesale grocery marketplace developed as part of the **15 Days Dev Challenge 2026**.

The platform provides an integrated environment for customers, administrators, and delivery partners to manage wholesale grocery shopping, orders, inventory, and deliveries.

It is an educational contribution project where developers can explore the codebase, understand existing functionalities, identify improvements, and contribute to its development.

> ⚠️ **Educational Project Notice**
>
> This is a sanitized educational contribution project, not an operating business. All sample customers, addresses, statistics, and tracking records are illustrative. Contact and payment details must be configured by the local operator.

---

## ✨ Features

<table>
<tr>
<td align="center" width="33%">
<h3>🛍️ Customer Storefront</h3>
Browse products, manage carts, wishlists, orders and reviews.
</td>
<td align="center" width="33%">
<h3>⚙️ Admin Panel</h3>
Manage products, inventory, customers, orders and reports.
</td>
<td align="center" width="33%">
<h3>🚚 Delivery Portal</h3>
View assigned orders and manage delivery updates.
</td>
</tr>
</table>

### 🛍️ Customer Storefront
- Browse products and categories.
- Add products to the shopping cart.
- Manage wishlist items.
- Complete checkout processes.
- View order history and invoices.
- Submit product reviews and feedback.

### ⚙️ Administration Panel
- Manage products and inventory.
- Manage customer and delivery partner records.
- Monitor and manage orders.
- Manage coupons and promotional banners.
- Access reports and payment information.
- Manage website page content.

### 🚚 Delivery Partner Portal
- View assigned orders.
- Update delivery status.
- Manage payment collection records.
- View delivery history.

### 🔗 Backend & Integrations
- Express.js REST APIs.
- MongoDB database with Mongoose.
- JWT-based authentication.
- Role-based authorization.
- Cloudinary for media and document management.
- SMTP integration for notifications.

---

## 💻 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=react,vite,tailwind,redux,nodejs,express,mongodb,js,html,css&perline=5" alt="Technology Stack"/>
</p>

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Development and build tool |
| Tailwind CSS | UI styling |
| Redux | State management |
| Zustand | State management |
| Node.js | Backend runtime |
| Express.js | Backend framework |
| MongoDB | Database |
| Mongoose | Database management |
| JWT | Authentication |
| Cloudinary | Media and document storage |
| SMTP | Email notifications |

---

## 🏗️ Project Structure

```text
OpenWholesale/
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── config/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── CONTRIBUTING.md
└── README.md
