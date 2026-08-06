# Portfolio-Website

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![License](https://img.shields.io/badge/license-unlicensed-lightgrey)
![Version](https://img.shields.io/badge/version-1.0.0-blue)

## Description

**Portfolio-Website** is a modern, responsive portfolio web application built with React, TypeScript, and Tailwind CSS. It serves as a personal showcase for a web developer and machine learning engineer, featuring a clean, futuristic design with smooth animations and interactive components.

The project is structured using a component-based architecture with reusable UI elements powered by Radix UI and custom-built sections. It includes a loading screen, navigation bar, hero section, about section, projects section, contact section, and footer.

This project was scaffolded with [Vite](https://vitejs.dev/) and uses [Lovable](https://lovable.dev/) for rapid development and deployment.

## Installation

### Prerequisites

Ensure you have the following installed:

- Node.js (v18 or higher)
- npm or [Bun](https://bun.sh/)

### Steps

1. **Clone the repository:**

   ```bash
   git clone https://github.com/duttabikram/Portfolio-Website.git
   ```

2. **Navigate to the project directory:**

   ```bash
   cd Portfolio-Website
   ```

3. **Install dependencies:**

   Using npm:

   ```bash
   npm install
   ```

   Or using Bun:

   ```bash
   bun install
   ```

4. **Start the development server:**

   ```bash
   npm run dev
   ```

   Or with Bun:

   ```bash
   bun run dev
   ```

5. Open your browser and visit `http://localhost:5173` to view the app.

## Usage

Once the development server is running, the application can be accessed in your browser. Key pages and features include:

- **Hero Section**: A visually striking introduction with animated elements.
- **About Section**: Details about the developer's skills and background.
- **Projects Section**: Showcases various projects with interactive cards.
- **Contact Section**: Includes a form for reaching out.
- **Responsive Navigation**: Smooth scrolling navigation between sections.
- **Loading Screen**: Animated transition before the full app loads.

Example component structure:

```tsx
// src/App.tsx
import { HeroSection } from "@/components/HeroSection";
import { AboutSection } from "@/components/AboutSection";

function App() {
  return (
    <main>
      <HeroSection />
      <AboutSection />
    </main>
  );
}
```

## Tech Stack

| Category       | Technologies Used                                                                 |
|----------------|-----------------------------------------------------------------------------------|
| **Frontend**   | React, TypeScript, HTML, CSS                                                    |
| **Styling**    | Tailwind CSS, PostCSS, Autoprefixer                                             |
| **UI Components** | Radix UI, Lucide React, Phosphor React                                          |
| **Animation**  | GSAP, Tailwind CSS Animate                                                      |
| **Build Tool** | Vite.js                                                                         |
| **Routing**    | React Router DOM                                                              |
| **Forms**      | React Hook Form, Zod                                                            |
| **State Mgmt** | TanStack React Query, Next Themes                                               |
| **Charts**     | Recharts                                                                        |
| **Scroll**     | Locomotive Scroll                                                               |
| **Carousel**   | Embla Carousel React                                                            |
| **Linting**    | ESLint, TypeScript ESLint, React Refresh Plugin                                 |
| **Package Mgmt** | npm / Bun                                                                     |

## Features

- ✅ Fully responsive layout
- ✅ Component-based architecture
- ✅ Modern UI with Radix and custom components
- ✅ Smooth animations and transitions
- ✅ Loading screen with progress indicator
- ✅ Dark/light mode support via `next-themes`
- ✅ Form validation with Zod and React Hook Form
- ✅ Interactive project showcases
- ✅ SEO-friendly metadata in `index.html`
- ✅ Accessible components using Radix UI primitives

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository.
2. Create a new branch:

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. Make your changes.
4. Commit your changes:

   ```bash
   git commit -m "Add some feature"
   ```

5. Push to the branch:

   ```bash
   git push origin feature/your-feature-name
   ```

6. Open a pull request.

Please ensure your code adheres to the existing style and passes linting checks:

```bash
npm run lint
```

## License

This project is currently **unlicensed**. You are free to use, modify, and distribute it as per your needs. Consider adding a license like MIT, Apache 2.0, or GPL if you plan to open-source this project publicly.

---

> Developed with ❤️ using [Lovable](https://lovable.dev/) – AI-powered full-stack development.