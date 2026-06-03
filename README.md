<div align="center">

# 📚 Boom Books

### Premium Book Discovery & Reading Journey Platform

*Bridging glassmorphic visual storytelling with conversion-optimized reading habit management.*

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-boom--book.netlify.app-8b5cf6?style=for-the-badge)](https://boom-book.netlify.app/)
&nbsp;
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
&nbsp;
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
&nbsp;
[![TailwindCSS](https://img.shields.io/badge/Tailwind-v3-06b6d4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

</div>

---

## 📖 Table of Contents

- [✨ Overview](#-overview)
- [🚀 Live Link](#-live-link)
- [❌ The Problem & ✅ The Solution](#-the-problem---the-solution)
- [💡 Business Value & SEO](#-business-value--seo)
- [🚀 Key Features](#-key-features)
- [📦 Tech Stack & Architecture](#-tech-stack--architecture)
- [📂 Project Structure](#-project-structure)
- [🛠️ Installation & Setup](#️-installation--setup)
- [🚢 Production Deployment](#-production-deployment)
- [🤝 Social & Contributing](#-social--contributing)

---

## ✨ Overview

**Boom Books** is a high-performance, glassmorphic book discovery and reading-journey management platform crafted for bibliophiles. Built with **React 19**, **Vite**, and **Tailwind CSS**, the application delivers a premium, cinematic reading experience that transforms how users discover, track, and visualize their personal literary collections.

At its core, Boom Books leverages a **React Context API** global state layer paired with a custom `localDB` persistence engine, ensuring your reading lists and wishlists survive every session. Advanced **Recharts data visualizations** with custom SVG triangle bars turn raw reading progress into actionable, beautiful analytics. From dynamic book catalogs to deep-linked detail pages powered by React Router 7 loaders, every screen is engineered to delight.

---

## ❌ The Problem & ✅ The Solution

> **Book lovers deserve more than a generic list app.**

Most reading trackers are dull, slow, and lack any visual identity. They miss the joy of the experience itself — offering nothing beyond checkboxes and plain tables.

| ❌ The Problem | ✅ Boom Books' Solution |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| Boring, plain-white reading trackers with no personality | A cinematic **glassmorphic UI** with backdrop blurs, gradients, and custom shadows |
| Reading progress impossible to visualize meaningfully | **Custom Triangle Bar Charts** (Recharts + SVG) showing stats at a glance |
| Book lists lost on page refresh or navigation | **Custom `localDB`** persistence layer syncing to `localStorage` automatically |
| No duplicate protection — same book added to lists multiple times | Smart **cross-list validation** rejecting duplicates between Read & Wishlist |
| Slow page loads when browsing large catalogs | **Vite 6** build tooling with code-splitting for sub-1s paint events |
| Static book pages with no per-item deep linking | **React Router 7 data loaders** providing fully dynamic, shareable book URLs |

---

## 🚀 Live Link

**→ [View Boom Books Live Demo](https://boom-book.netlify.app/)**

<br/>

<table>
  <tr>
    <td width="50%">
      <img src="https://images.unsplash.com/photo-1512820790803-83ca734da794?q=80&w=880&h=495&auto=format&fit=crop" alt="Boom Books Preview 1" width="100%" style="border-radius:8px;aspect-ratio:16/9;object-fit:cover" />
    </td>
    <td width="50%">
      <img src="https://images.unsplash.com/photo-1507842217343-583bb7270b66?q=80&w=880&h=495&auto=format&fit=crop" alt="Boom Books Preview 2" width="100%" style="border-radius:8px;aspect-ratio:16/9;object-fit:cover" />
    </td>
  </tr>
  <tr>
    <td align="center"><sub>📚 Premium Book Discovery Catalog</sub></td>
    <td align="center"><sub>📊 Interactive Reading Progress Analytics</sub></td>
  </tr>
</table>

---

## 💡 Business Value & SEO

| Feature | Impact |
| --------------------------------- | ------------------------------------------------------------------------------- |
| **Glassmorphic Design Identity** | Instantly distinguishes Boom Books from generic reading trackers |
| **Custom Data Visualization** | Triangle Bar Charts make reading habits measurable and motivating |
| **Persistent State Engine** | Zero data loss across refreshes drives daily return visits |
| **React Router 7 Loaders** | Deep-linked book URLs improve shareability and SEO indexing |

---

## 🚀 Key Features

- **📖 Dynamic Book Discovery** — Browse an extensive catalog with rich metadata including Author, Category, Publisher, and Publication Year.
- **✅ Smart Read List Management** — Mark books as read with real-time duplicate validation and toast notifications via **React Toastify**.
- **💜 Wishlist Engine** — Curate future reads; books already in your Read List are automatically blocked from re-adding.
- **📊 Interactive Reading Statistics** — Visualize your progress with custom-styled **Triangle Bar Charts** built via Recharts custom SVG shapes.
- **🔗 Deep Linking** — Each book has a dedicated detail page (`/bookDetails/:bookId`) powered by React Router 7 data loaders.
- **💾 Persistent Storage** — Custom `localDB.js` abstraction layer ensures your lists survive every browser refresh.
- **📱 Fully Responsive** — Mobile-first grid layouts optimized for all screen sizes.

---

## 📦 Tech Stack & Architecture

### Core Production Dependencies

| Layer | Technology |
| -------------------------- | ----------------------------------------------------- |
| **Framework** | `react@^19.0.0` & `react-dom@^19.0.0` |
| **Build Tool** | `vite@^6` (HMR, code-splitting, asset optimization) |
| **Routing & Data** | `react-router-dom@^7` (createBrowserRouter + Loaders) |
| **State Management** | React Context API (`BookContext.jsx`) |
| **Data Visualization** | `recharts@^2` (Custom Triangle Bar SVG shapes) |
| **Notifications** | `react-toastify@^11` |

### Styling & UI Layers

| Layer | Technology |
| --------------------- | --------------------------------------------------------- |
| **Foundation** | `tailwindcss@^3` (Utility-first design system) |
| **Iconography** | `lucide-react` (Premium icon set) |

---

## 📂 Project Structure

```text
boom-books/
├── public/                 # Static assets & booksData.json
├── src/
│   ├── assets/             # Global images & brand assets
│   ├── components/
│   │   ├── homepage/       # Hero sections & Featured components
│   │   ├── listedBooks/    # Read & Wishlist management components
│   │   ├── shared/         # Navbar, Footer (Application Shell)
│   │   └── ui/             # Reusable UI (Graphs, Badges, Buttons)
│   ├── context/            # BookContext (Global State Management)
│   ├── layout/             # MainLayout (Outlet & Shell)
│   ├── pages/              # Route-level view containers
│   ├── routes/             # App routing configuration (Routes.jsx)
│   ├── utils/              # Data persistence (localDB.js)
│   ├── App.jsx             # Root App component
│   └── main.jsx            # Entry point
```

---

## 🛠️ Installation & Setup

1. **Clone & Install**

   ```bash
   git clone https://github.com/CoderGUY47/boom-books.git
   cd boom-books
   npm install
   ```

2. **Develop Locally**

   ```bash
   npm run dev
   ```

   Access the web app at `http://localhost:5173`.

3. **Production Build**

   ```bash
   npm run build
   ```

---

## 🚢 Production Deployment

Boom Books is deployed on **Netlify** with continuous deployment from the `main` branch.

- **Live URL:** [boom-book.netlify.app](https://boom-book.netlify.app/)
- **Build Command:** `npm run build` (runs `vite build`)
- **Publish Directory:** `dist`
- **Static Data:** Book catalog served from `public/booksData.json` at runtime.

---

## 🤝 Social & Contributing

<div align="center">

Produced with precision by **[CoderGUY47](https://github.com/CoderGUY47)**.

*Join us in building the future of reading culture!*

[![GitHub](https://img.shields.io/badge/GitHub-CoderGUY47-181717?style=for-the-badge&logo=github)](https://github.com/CoderGUY47)

</div>
