# 📚 Boom Books - Premium Book Management System

Boom Books is a sophisticated, high-performance web application designed for bibliophiles to discover, track, and visualize their reading journey. Built with **React 19**, **Vite**, and **Tailwind CSS**, it offers a premium user experience characterized by glassmorphic UI elements and interactive data visualizations.

![Boom Books Preview](https://img.shields.io/badge/Status-Live-success?style=for-the-badge&logo=react)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

---

## 🚀 Key Features

- **Dynamic Book Discovery**: Explore an extensive catalog of books with rich metadata (Author, Category, Publisher, Year, etc.).
- **Personalized Lists**: Effortlessly manage "Read" and "Wishlist" categories with real-time validation.
- **Interactive Reading Statistics**: Visualize your reading progress via custom-styled **Triangle Bar Charts** built with Recharts.
- **Glassmorphic UI**: Modern, sleek aesthetics featuring backdrop blurs, subtle gradients, and custom shadows.
- **Deep Linking**: Detailed individual book pages with dynamically loaded content using React Router Loaders.
- **Local Persistence**: Custom `localDB` logic ensures your reading lists persist across sessions.
- **Responsive Architecture**: Fully optimized for mobile, tablet, and desktop viewports.

---

## 🛠️ Technology Stack

| Technology | Purpose |
| :--- | :--- |
| **React 19** | Core Framework |
| **Vite** | Modern Build Tooling & HMR |
| **Tailwind CSS** | Utility-first CSS & Design System |
| **Recharts** | Advanced Data Visualization |
| **React Router 7** | Client-side Routing & Data Loading |
| **Lucide React** | Premium Iconography |
| **React Toastify** | Interactive User Notifications |

---

## 📂 Project Structure

```text
boom-books/
├── public/                 # Static assets & booksData.json
├── src/
│   ├── assets/             # Global images & brand assets
│   ├── components/         # Modular React components
│   │   ├── homepage/       # Hero sections & Featured components
│   │   ├── listedBooks/    # Components for managing reading lists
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

## ⚙️ Core Logic & Methods

### 🧪 State Management (`BookContext.jsx`)
The application utilizes the React Context API for centralized state handling, ensuring seamless updates between the book details page and the list pages.

- **`handleMarkasRead(currentBook)`**:
  - Performs duplicate checks against the current `storedBooks` state.
  - Updates state and triggers `saveReadlistToLocalDB`.
  - Dispatches success or error alerts via `toast`.
- **`handleWishlist(currentBook)`**:
  - Cross-references the "Read" list (cannot wishlist a book you've already read).
  - Validates if the book is already in the wishlist.
  - Syncs state with local storage.

### 💾 Data Persistence (`localDB.js`)
Abstraction layer for `localStorage` interaction, providing a clean API for components.

- **`getAllReadlistFromLocalDB()`**: Parses and returns the "readlist" array from storage.
- **`saveReadlistToLocalDB(book)`**: Logic to stringify and store book objects while preventing redundancy at the DB level.
- **`getAllWishlistFromLocalDB()`**: Retrieves the user's wishlist repository.
- **`saveWishlistToLocalDB(book)`**: Persists new wishlist entries.

### 📊 Visualization Logic (`ReadingGraphs.jsx`)
Features a custom SVG implementation to enhance standard bar charts.

- **`getPath(x, y, width, height)`**: Mathematical function to calculate the coordinates for a triangle-shaped bar.
- **`TriangleBar`**: A custom shape component that overrides the default Recharts `<Bar />` UI.

---

## 🛣️ Routing Architecture

The app uses `createBrowserRouter` with data loaders for efficient fetching:

- `/`: Home dashboard.
- `/books`: Full book listing.
- `/bookDetails/:bookId`: Dynamic route with `loader` fetching from `/booksData.json`.
- `/pages-to-read`: Stats page featuring reading progress graphs.

---

## 📥 Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/CoderGUY47/boom-books.git
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the development server**:
   ```bash
   npm run dev
   ```

4. **Build for production**:
   ```bash
   npm run build
   ```

---

## 📈 SEO Performance Optimizations

- **Semantic HTML5**: Optimized structure using `<main>`, `<section>`, and `<header>` tags.
- **Performance**: Leverages Vite's code-splitting and asset optimization for <1s load times.
- **Accessibility**: ARIA-compliant navigation and interactive elements.

Created with ❤️ by [CoderGUY47](https://github.com/CoderGUY47)
