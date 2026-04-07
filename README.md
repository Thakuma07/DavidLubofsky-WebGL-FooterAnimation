# David Lubofsky - Sticky Footer WebGL Experiment

![Website Preview](./public/website-preview-img.png)

A premium, interactive web experiment featuring a "Sticky Footer" reveal effect with an interactive 3D WebGL model. This project uses modern web technologies to create a high-fidelity user experience with smooth scrolling and responsive animations.

## 🚀 Features

- **Sticky Parallax Footer**: A smooth reveal effect as you scroll to the bottom of the page, where the footer content slides up into view.
- **Interactive 3D Model**: A GLTF model that floats in the footer background, responding dynamically to both mouse movement (parallax) and scroll progress.
- **Smooth Scrolling**: Integrated with **Lenis** for a refined, high-end scrolling feel across all browsers.
- **Fluid Animations**: High-performance animations powered by **GSAP** and **ScrollTrigger**.
- **Modern Build Tool**: Powered by **Vite** for lightning-fast development and optimized production builds.

## 🛠️ Technology Stack

- **Framework**: Vanilla JavaScript (ES Modules)
- **3D Engine**: [Three.js](https://threejs.org/)
- **Animations**: [GSAP](https://greensock.com/gsap/) (GreenSock Animation Platform)
- **Smooth Scroll**: [Lenis](https://github.com/darkroomengineering/lenis)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Styling**: Vanilla CSS with modern HSL color tokens and clamp-based typography.

## 📦 Installation

1.  **Clone the repository** (or download the files):
    ```bash
    git clone <repository-url>
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    ```

## 🏃 Usage

- **Start Development Server**:
  ```bash
  npm run dev
  ```
  This will start the local server (usually at `http://localhost:5173`).

- **Build for Production**:
  ```bash
  npm run build
  ```
  Optimizes the project for deployment into the `dist/` folder.

- **Preview Production Build**:
  ```bash
  npm run preview
  ```

## 📁 Project Structure

- `index.html`: The main entry point and structural layout.
- `script.js`: Core logic for Three.js scene setup, model loading, GSAP animations, and mouse tracking.
- `styles.css`: Design tokens, layout styling, and the footer reveal logic.
- `public/`: Contains static assets like the `model.glb` 3D model.
- `package.json`: Project dependencies and scripts.

## 🎨 Customizing the 3D Model

The 3D model is loaded in `script.js` from `public/model.glb`.
- **Sensitivity**: Adjust the mouse responsiveness by changing the `targetRotation` multipliers in the `animate()` function.
- **Scroll Mapping**: The model's depth (`z-position`) and rotation are bound to the footer's scroll progress via `ScrollTrigger`.

---

Built with ❤️ by **Thakuma.dev**
