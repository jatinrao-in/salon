# 💈 Skilled Craftsmen Barbershop | Luxury Men's Grooming Website

A highly sophisticated, premium, and fully responsive single-page landing page built with **pure Vanilla HTML5, CSS3, and ES6 Javascript**, featuring a retro-themed interactive **WebGL2 PixelSnow** falling background effect.

The design precisely mirrors high-end men's salon mockup structures, employing elegant typography, harmonized dark-brass palettes, staggered overlapping card clusters, and seamless micro-animations.

---

## ✨ Key Features

### 1. ❄️ WebGL2 PixelSnow Background Effect
Converted retro lo-fi canvas shaders into lightweight Vanilla Three.js WebGL2 code running directly in the browser:
* **Interactive Falling Snow**: Captures a low-resolution pixelated grid (`uPixelResolution = 200.0`) that mimics nostalgic 8-bit snow falling in the hero section.
* **CPU & Performance Guard**: Utilizes a highly efficient `IntersectionObserver` that pauses the WebGL rendering loop calculations automatically whenever the hero section leaves the viewport, maintaining 100% frame rate and device performance.
* **Custom Uniforms**: Includes square snow shape variant, speed modifiers (`1.25`), high-performance density thresholds (`0.3`), wind direction matrices (`125` degrees), and depth fade overlays.

### 2. 🎴 Overlapping Staggered Frames Layout
* Styled twin overlapping rounded cards (`border-radius: 20px` with custom borders) in both the **Hero graphics** and **About Us** sections to create sophisticated visual layering.
* Implemented keyframe-based floating animations for secondary background accent shapes to bring the screen elements to life.

### 3. 🛡️ White Accent Service Cards
* Features 4 clean white service cards detailing core styles (Cutting, Coloring, Washing, Spa) positioned on a deep charcoal background to create instant focal hierarchy.
* Outfitted cards with custom vector SVGs in caramel gold that spin smoothly on hover.

### 4. 📜 Double-Column Price Rates Menu
* Clean price rates structured as a double-column menu detailing shaves, cuts, spa rates, and beard shaping.
* SERVICE names and brass prices are neatly separated by dotted dynamic spacers, built symmetrically around a central tall portrait frame.

### 5. 👥 Specialists Showcase
* Grid layout showcasing 4 master barbers and grooming consultants.
* Cards are fitted with custom image scaling transitions and hover-triggered z-indexed overlay actions displaying social links.

### 6. 💬 Testimonial Swiper & Dot Controls
* Fully responsive testimonial swiper with custom linear slide controls.
* Dots navigation shifts quotes (Sarah Mitchell and Oliver Hughes) while smoothly transitioning their matching profile photo frames with fade-in details.

### 7. 📅 Gold-Brass Appointments Modal
* Modern booking overlay triggered gracefully by any primary book CTA buttons.
* Contains custom options selector, input validation, contact detail pickers, and simulates confirmation success states smoothly without page reloads.

---

## 📱 Breakpoint Adaptation & Responsiveness
* **Desktop (1024px+)**: Grand split views for all major sections (Hero dual columns, Pricing rates, Testimonials), maximizing modern widescreen formats.
* **Tablet (768px - 1024px)**: Condenses margins and layouts, hiding decorative overlays or centered portraits dynamically to preserve typography legibility and eliminate horizontal overflows.
* **Mobile (320px - 768px)**: Stacked single-column card decks, fluid grid widths, and a sliding drawer hamburger menu drawer.

---

## 📂 Project Architecture

```bash
SALON/
├── index.html            # Main single-page application (HTML, CSS, JS)
├── README.md             # Project documentation & usage instructions
├── barber_hero_1.png     # Hero section haircutting detail image
├── barber_hero_2.png     # Sharp side profile haircut image
├── barber_about_1.png    # Close-up clipper shave image
├── barber_about_2.png    # Styling hair vanity station image
├── barber_rates.png      # Tall portrait of client in barber chair
├── barber_spec_1.png     # Specialist 1 profile image
├── barber_spec_2.png     # Specialist 2 profile image
├── barber_spec_3.png     # Specialist 3 profile image
└── barber_spec_4.png     # Specialist 4 profile image
```

---

## 🚀 How to Run & Preview
This website is completely self-contained and operates entirely without server dependencies:
1. Double-click the root [index.html](file:///c:/Users/RAO-JATIN/OneDrive/SALON/index.html) file to launch it directly in your web browser.
2. Alternatively, run a local development server (e.g., Live Server in VS Code) to serve the page under `http://localhost`.

---

## 🛠️ Built With
* **Structure & Scripts**: HTML5 semantic markup, ES6+ Javascript
* **Style Engine**: CSS3 variables, transitions, and clip-paths
* **Graphics Rendering**: [Three.js](https://threejs.org/) library (loaded via CDN)
