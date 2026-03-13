# MacBook Landing Page

An experimental MacBook landing page project developed to explore and test animations with **GSAP** and 3D rendering with **Three.js** (via React Three Fiber).

## 🚀 Overview

This project is a high-performance, interactive landing page for a MacBook. It features smooth scroll-triggered animations and a 3D product viewer.

### Key Features
- **3D Model Interaction**: Interactive 14" and 16" MacBook models using `@react-three/fiber` and `@react-three/drei`.
- **GSAP Animations**: Complex scroll-based animations and transitions using `gsap` and `ScrollTrigger`.
- **Responsive Design**: Optimized for different screen sizes using `react-responsive` and Tailwind CSS.
- **State Management**: Centralized state for model switching and UI components using `zustand`.

## 🛠️ Tech Stack

- **Framework**: [React 19](https://react.dev/)
- **Build Tool**: [Vite 7](https://vitejs.dev/)
- **Animations**: [GSAP](https://gsap.com/)
- **3D Rendering**: [Three.js](https://threejs.org/), [@react-three/fiber](https://docs.pmnd.rs/react-three-fiber), [@react-three/drei](https://github.com/pmndrs/drei)
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com/)
- **State Management**: [Zustand](https://github.com/pmndrs/zustand)
- **Linting**: [ESLint](https://eslint.org/)

## 📋 Requirements

- **Node.js**: v18.0.0 or higher (recommended)
- **npm**: v9.0.0 or higher (or equivalent package manager like yarn/pnpm)

## ⚙️ Setup & Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd macbook-gsap-app
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Run the development server**:
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:5173`.

## 📜 Available Scripts

- `npm run dev`: Starts the development server with Hot Module Replacement (HMR).
- `npm run build`: Compiles the application for production.
- `npm run preview`: Locally previews the production build.
- `npm run lint`: Runs ESLint to check for code quality issues.

## 📂 Project Structure

```text
├── public/              # Static assets (3D models, images, fonts, videos)
├── src/
│   ├── components/      # React components
│   │   ├── models/      # 3D MacBook models (JSX)
│   │   ├── three/       # Three.js specific components (Lights, Switchers)
│   │   └── ...          # Page sections (Hero, Highlights, etc.)
│   ├── constants/       # Static text content and configuration
│   ├── store/           # Zustand store for state management
│   ├── App.jsx          # Main application component
│   ├── index.css        # Global styles and Tailwind imports
│   ├── main.jsx         # Entry point
│   └── ...              # Other files
├── eslint.config.js     # ESLint configuration
├── vite.config.js       # Vite configuration
└── package.json         # Project dependencies and scripts
```

## 🔐 Environment Variables

Currently, no environment variables are required for this project.
// TODO: Add any future environment variables here (e.g., Analytics keys, API endpoints).

## 🧪 Tests

No automated tests are currently implemented.
// TODO: Implement unit tests for components and integration tests for animations.

## 📄 License

// TODO: Specify the license (e.g., MIT, UNLICENSED).
Currently, this project is for experimental/educational purposes.
