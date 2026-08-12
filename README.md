# Yalla To Egypt - Tourism Platform 🇪🇬

![Angular](https://img.shields.io/badge/Angular-21.1-dd0031?style=flat&logo=angular)
![Supabase](https://img.shields.io/badge/Supabase-Backend-3ECF8E?style=flat&logo=supabase)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4.0-38B2AC?style=flat&logo=tailwind-css)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=flat&logo=vercel)

**Yalla To Egypt** is a modern, high-performance web platform dedicated to showcasing tourism in Egypt. Built with the latest web technologies, it offers a fast, responsive, and seamless user experience for discovering Egyptian destinations, tours, and services.

---

## 🚀 Production Demo

**Experience the live platform here:**  
👉 **[https://yallatoegypt.com/home](https://yallatoegypt.com/home)**

---

## 🏗️ Tech Stack & Architecture

The project is built on a modern frontend stack using a Server-Side Rendering (SSR) approach to ensure excellent SEO, fast First Contentful Paint (FCP), and a robust user experience.

### **Core Technologies**
- **Frontend Framework:** Angular 21 (Standalone Components, Signals, Control Flow)
- **Server-Side Rendering (SSR):** Angular Universal / Express integration
- **Backend as a Service (BaaS):** Supabase (PostgreSQL, Auth, Storage)
- **Styling:** Tailwind CSS v4 & Angular Material
- **Localization:** `@ngx-translate` for multi-language support (RTL/LTR)
- **Interactive Elements:** `Swiper` (Carousels), `Lucide-Angular` (Icons)
- **Hosting & Deployment:** Vercel

### **Project Architecture**

The application follows a clean, modular, and feature-driven architecture, strictly separating concerns to maintain scalability and readability.

```text
src/app/
 ├── components/    # Reusable, presentational UI components (buttons, cards, headers)
 ├── pages/         # Smart components acting as routed views (Home, About, Contact)
 ├── services/      # Business logic, state management, and Supabase data fetching
 ├── shared/        # Shared utilities, pipes, and common application logic
 ├── data/          # Static data, mock data, and TypeScript interfaces/models
 ├── enums/         # TypeScript enumerations for centralized type safety
 ├── app.routes.ts  # Centralized application routing structure
 └── app.config.ts  # Core application configurations & providers
```

---

## ⚙️ Key Features

- **Server-Side Rendering (SSR):** Content is pre-rendered on the server, optimizing the platform for search engines (SEO) and improving page load speeds.
- **Internationalization (i18n):** Full multi-language support (English & Arabic) allowing seamless switching between languages and layout directions (RTL support).
- **Responsive UI:** Fully responsive and mobile-first design powered by Tailwind CSS.
- **Dynamic Content:** Real-time data integration and management using Supabase.
- **Modern Angular Features:** Utilizing Angular's latest features such as Standalone Components, Signals for reactive state management, and the new Control Flow syntax.

---