<div align="center">

# 📚 Boom Books

### Premium Book Tracker & Reading Analytics Dashboard

*A high-fidelity personal library management platform built with Vite 8, React 19, and Recharts for visualizing your reading journey.*

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-boom--books.netlify.app-f97316?style=for-the-badge)](https://boom-book.netlify.app/)
&nbsp;
[![React 19](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
&nbsp;
[![Vite 8](https://img.shields.io/badge/Vite-8.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
&nbsp;
[![TailwindCSS](https://img.shields.io/badge/Tailwind-v4.2-38bdf8?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

</div>

---

## 📖 Table of Contents

- [✨ Overview](#-overview)
- [❌ The Problem & ✅ The Solution](#-the-problem---the-solution)
- [🚀 Live Link](#-live-link)
- [💡 Business Value & Analytics](#-business-value--analytics)
- [🚀 Key Features](#-key-features)
- [📦 Tech Stack & Architecture](#-tech-stack--architecture)
- [📂 Project Structure](#-project-structure)
- [🛠️ Installation & Setup](#️-installation--setup)
- [🚢 Production Deployment](#-production-deployment)
- [🤝 Social & Contributing](#-social--contributing)

---

## ✨ Overview

**Boom Books** is a feature-rich personal reading tracker and library dashboard. Built on **Vite 8**, **React 19**, and **Tailwind CSS v4**, the platform helps avid readers catalog their book collections, track reading progress, and visualize reading habits through beautiful **Recharts** analytics.

Persistent user data is stored using **localStorage**, ensuring your library survives page refreshes without needing a backend. Tab-based filtering powered by **react-tabs** and smooth notifications via **react-toastify** deliver a polished user experience.

---

## ❌ The Problem & ✅ The Solution

> **Readers need a beautiful, organized system to track their books and reading habits.**

Most reading trackers are ugly spreadsheets or locked inside premium subscriptions that sync to cloud services readers don't trust.

| ❌ The Problem | ✅ Boom Books' Solution |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| Spreadsheet trackers are ugly and hard to navigate | Beautiful **DaisyUI card grids** displaying book metadata with cover previews |
| Cloud trackers expose personal reading data to third parties | **100% localStorage persistence** keeps all data local and private |
| No visual feedback on reading progress | **Recharts bar/pie charts** visualizing books read per month and genre distribution |
| Inconvenient filtering requiring manual scrolling | **react-tabs** category filters for instant read/unread/wishlist switching |
| No notification on completed actions | **react-toastify** alerts for every add, update, and remove action |

---

## 🚀 Live Link

→ [View Boom Books Live Demo](https://boom-book.netlify.app/)

<br/>

<table>
  <tr>
    <td width="50%">
      <img src="https://images.unsplash.com/photo-1481627834876-b7833e8f5570?q=80&w=880&h=495&auto=format&fit=crop" alt="Boom Books Library Dashboard" width="100%" style="border-radius:8px;aspect-ratio:16/9;object-fit:cover" />
    </td>
    <td width="50%">
      <img src="https://images.unsplash.com/photo-1512820790803-83ca734da794?q=80&w=880&h=495&auto=format&fit=crop" alt="Boom Books Analytics Charts" width="100%" style="border-radius:8px;aspect-ratio:16/9;object-fit:cover" />
    </td>
  </tr>
  <tr>
    <td align="center"><sub>📚 Personal Book Library Dashboard</sub></td>
    <td align="center"><sub>📊 Reading Progress & Analytics Charts</sub></td>
  </tr>
</table>

---

## 💡 Business Value & Analytics

| Feature | Impact |
| --------------------------------- | ------------------------------------------------------------------------------- |
| **Recharts Visualizations** | Transforms raw book lists into motivating reading habit trend displays |
| **Local Persistence** | Zero-backend approach ensures full GDPR compliance and offline capability |
| **Tab Filtering System** | Reduces cognitive load by categorizing books by reading status |

---

## 🚀 Key Features

- **📚 Book Catalog Management** — Add, edit, and remove books with title, author, genre, and cover image URL.
- **📊 Reading Analytics Charts** — Recharts-powered bar and pie charts showing reading trends.
- **🏷️ Status Tabs** — Instantly switch between *Reading*, *Finished*, and *Wishlist* filtered views.
- **💾 LocalStorage Persistence** — Full library data survives page refreshes with zero backend dependency.
- **🔔 Toast Notifications** — Smooth confirmation alerts for every CRUD action via react-toastify.
- **📱 Fully Responsive** — DaisyUI grid adapts fluidly across mobile and desktop screens.

---

## 📦 Tech Stack & Architecture

### Core Stack

| Layer | Technology |
| -------------------------- | ----------------------------------------------------- |
| **Framework** | `react@^19.2.4` |
| **Build Tool** | `vite@^8.0.6` |
| **Routing** | `react-router-dom@^7.14.0` |
| **UI Library** | `daisyui@^5.5.19` |
| **Charts** | `recharts@^3.8.1` |

### Supporting Libraries

| Tool | Purpose |
| --------------------- | --------------------------------------------------------- |
| `react-tabs@^6.1.1` | Tab-based category filtering system |
| `react-toastify@^11.0.5` | User action feedback notifications |
| `react-icons@^5.6.0` | Scalable icon set integration |
| `lucide-react@^1.3.0` | Modern icon primitives |

---

## 📂 Project Structure

```text
boom-books/
├── src/
│   ├── assets/             # Static images and SVG icons
│   ├── components/         # BookCard, Charts, TabFilter components
│   ├── pages/              # Home, Library, Analytics views
│   ├── main.jsx            # App entry point
│   └── App.jsx             # Routing configuration
├── index.html
└── vite.config.js
```

---

## 🛠️ Installation & Setup

1. **Clone & Install**

   ```bash
   git clone https://github.com/CoderGUY47/boom-books.git
   cd boom-books
   npm install
   ```

2. **Run Locally**

   ```bash
   npm run dev
   ```

   Access at `http://localhost:5173`.

---

## 🚢 Production Deployment

- **Hosting:** Deployed on **Netlify** via drag-and-drop build folder.
- **Build Command:** `npm run build`
- **Publish Directory:** `dist/`

---

## 🤝 Social & Contributing

<div align="center">

Produced with precision by **[CoderGUY47](https://github.com/CoderGUY47)**.

[![GitHub](https://img.shields.io/badge/GitHub-CoderGUY47-181717?style=for-the-badge&logo=github)](https://github.com/CoderGUY47)

</div>
