<div align="center">

# 🖤🧡 ApexNoir — Full-Stack Fashion E-Commerce Store

**A modern, full-stack streetwear & fashion e-commerce web application featuring a sleek Dark Black & Orange theme, interactive video stories, customer reviews, and an authentication-protected Admin Dashboard.**

<!-- Tech Stack Badges -->
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_Web_API-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)

<img width="1493" height="640" alt="image" src="https://github.com/user-attachments/assets/b39be612-004f-4705-b31a-31b5b8f1813a" />

</div>

---

## 🌟 Project Overview

**ApexNoir** is an end-to-end fashion e-commerce platform built with a **Vite + React + TypeScript** frontend and a **C# (.NET Web API) + Entity Framework Core + SQLite** backend. Designed with a bold obsidian-black and vibrant orange aesthetic, it delivers a smooth shopping experience for customers alongside a full inventory and content management system for store administrators.

<!-- ===================================================================== -->
<!-- MAIN HERO SCREENSHOT: Take a full screenshot of your Home/Hero page   -->
<!-- Save it as: docs/images/hero-preview.png                              -->
<!-- ===================================================================== -->
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/ce4a7083-2497-4b56-80ae-9cff669e4c7a" />

---
## 🛍️ Product Add to cart
<img width="864" height="1152" alt="image" src="https://github.com/user-attachments/assets/8c960b94-27f2-4cfa-9a2b-397e79f751cb" />

## 🛍️ Storefront & Product Catalog

The customer-facing storefront is built for speed, visual clarity, and effortless browsing:

- **Obsidian & Orange UI + Theme Switcher:** Defaults to a deep dark black (`#0A0A0A`) interface with vibrant orange (`#F97316`) accents, paired with a **one-click Light/Dark mode toggle** persisted in `localStorage`.
- **Live Trending Marquee:** A continuous scrolling ticker bar directly below the hero section highlighting trending and featured items.
- **Dynamic Catalog & Filtering:** Real-time product search, category filter pills (*Hoodies, Jackets, Sneakers, Trousers, T-Shirts*), size/color tags, and live stock availability.
- **Product Details & Customer Reviews:** Clicking any product opens a detailed modal where customers can view full descriptions, read verified star ratings, and submit their own reviews directly into SQLite.
- **Slide-Out Shopping Cart:** Interactive cart drawer with quantity controls, automatic subtotal calculation, and streamlined checkout confirmation.

<!-- ===================================================================== -->
<!-- SHOP / CATALOG SCREENSHOT: Take a screenshot of Product Grid & Modal  -->
<!-- Save it as: docs/images/shop-catalog.png                              -->
<!-- ===================================================================== -->
![Shop Catalog and Product Details]

---
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/5fe6d09d-88bc-41ed-b048-7a986a194132" />


## 🎬 Interactive Admin Video Stories

To bring social-style engagement to the storefront, ApexNoir features an **Instagram-inspired Story Bar** designed with **rounded-square cards** and glowing orange borders matching the brand theme:

- **Storefront Experience:** Visitors can click any rounded-square story card to launch a clean video player modal showcasing new drops, lookbooks, or announcements.
- **Admin Management:** Administrators can upload local video files directly from their device along with a custom title—no external video URLs required.

<!-- ===================================================================== -->
<!-- STORIES SCREENSHOT: Take a screenshot of the Rounded-Square Stories   -->
<!-- Save it as: docs/images/stories-section.png                           -->
<!-- ===================================================================== -->
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/db66d7ea-bae7-4576-878a-126ab2a9c514" />

---

## 🛡️ Protected Admin Dashboard

The **Admin Dashboard** gives the store owner complete control over inventory and media while keeping write operations secure:

- **Authentication Protection:** Secured with email/password login (`AdminAuth` stored safely via .NET User Secrets / environment configuration) so unauthorized visitors cannot modify store data.
- **Inventory Overview Cards:** Instant metrics displaying Total Products, Total Stock Units, Low-Stock Alerts, and Total Inventory Value.
- **Full Product CRUD with Local Image Uploads:** Add new fashion products with local image file uploads (`wwwroot/uploads`), edit prices/stock/details in real time, or remove products from the catalog.
- **Story Manager:** Upload new video stories or delete expired ones with instant updates on the storefront.

<!-- ===================================================================== -->
<!-- ADMIN DASHBOARD SCREENSHOT: Take a screenshot of your Admin Panel     -->
<!-- Save it as: docs/images/admin-dashboard.png                           -->
<!-- ===================================================================== -->
<img width="1152" height="864" alt="image" src="https://github.com/user-attachments/assets/2eab12c8-0227-480d-a251-c5217b5f6108" />

---

## 🛠️ Technologies Used

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, TypeScript, Vite, Tailwind CSS |
| **Backend** | C#, .NET Web API, Entity Framework Core |
| **Database** | SQLite (`fashionstore.db`) |
| **Security & Storage** | Token-based Admin Auth, .NET User Secrets (`secrets.json`), Local Static Media Uploads (`wwwroot/uploads`) |

---

## 📂 Project Structure

```text
E_commerece/
├── backend/                  # C# .NET Web API & SQLite Database
│   ├── Controllers/          # Products, Stories, Reviews & Auth APIs
│   ├── Data/                 # Entity Framework DbContext
│   ├── Models/               # Product, Story, and Review entities
│   └── wwwroot/uploads/      # Locally uploaded product images & story videos
├── frontend/                 # Vite + React + TypeScript + Tailwind CSS
│   └── src/                  # Storefront, Admin Dashboard, Cart & Theme components
└── docs/
    └── images/               # Screenshots used in this README
