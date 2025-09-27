# WonJYou Scroll Animation Portfolio

A modern, single-page portfolio website featuring sophisticated scroll animations built with GSAP and Lenis. This project demonstrates advanced scroll-triggered animations and smooth scrolling techniques.

## 🚀 Features

- **Scroll-Triggered Text Reveal**: Text elements animate with a clipping effect that reveals content as you scroll
- **Complex Services Animation**: Three animated headers with multi-directional movement and scaling effects
- **Smooth Scrolling**: Buttery-smooth scrolling experience powered by Lenis
- **Responsive Design**: Mobile-optimized with adaptive typography and layouts
- **Modern Typography**: Clean Manrope font family for optimal readability

## 🛠️ Tech Stack

- **GSAP 3.13.0** - Advanced animation library with ScrollTrigger plugin
- **Lenis 1.3.11** - Smooth scrolling library
- **Vite 7.1.6** - Fast development server and build tool
- **Vanilla JavaScript** - No framework dependencies
- **CSS3** - Modern styling with custom properties and animations

## 📁 Project Structure

```
component-39/
├── index.html          # Main HTML structure
├── script.js           # GSAP animations and Lenis setup
├── styles.css          # Styling and responsive design
├── package.json        # Dependencies and scripts
├── public/             # Static assets
│   ├── hero.jpg        # Hero section image
│   ├── outro.jpg       # Outro section image
│   └── whatido.svg     # Services section graphics
└── README.md           # This file
```

## 🎨 Design Philosophy

The website embodies minimalist design principles:
- **Dark Theme**: Deep black background (#1a1a1a) for modern aesthetic
- **Typography-First**: Large, bold text with careful letter spacing
- **Intentional Animation**: Every animation serves a purpose in storytelling
- **Clarity Above Excess**: Clean, uncluttered interface

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn package manager

### Installation

1. **Clone or download the project**
   ```bash
   cd component-39
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   Navigate to `http://localhost:5173` (or the port shown in terminal)

## 🎯 Key Animations

### Text Reveal Animation
- Text elements with `.animate-text` class use CSS `clip-path` for reveal effect
- Animation triggered when element enters viewport (50% from top)
- Creates typewriter-like effect revealing text from bottom to top

### Services Section Animation
- **Phase 1**: Headers slide in from left and right directions
- **Phase 2**: Vertical movement as user scrolls through section
- **Phase 3**: Dramatic scaling effect (down to 10% on desktop, 30% on mobile)
- **Pinning**: Section stays fixed during animation for immersive experience

### Smooth Scrolling Integration
- Lenis handles smooth scrolling
- GSAP ticker synchronizes with Lenis for seamless animation updates
- ScrollTrigger updates automatically with scroll position

## 📱 Responsive Design

- **Desktop**: Full-size typography (4rem) and complex animations
- **Mobile**: Reduced font size (2rem) and optimized animation scales
- **Breakpoint**: 1000px width for mobile/desktop transition
- **Viewport Units**: Uses `svh` for consistent mobile viewport handling

## 🎛️ Customization

### Adding New Animated Text
```html
<h1 class="animate-text">Your text here</h1>
```

### Modifying Animation Timing
```javascript
// In script.js, adjust ScrollTrigger settings
ScrollTrigger.create({
  trigger: textElement,
  start: "top 50%",    // When animation starts
  end: "bottom 50%",   // When animation ends
  scrub: 1,           // Animation duration (1 = 1 second)
});
```

### Changing Colors
```css
/* In styles.css */
body {
  background-color: #1a1a1a;  /* Background color */
}

.animate-text {
  color: #4f4f4f;            /* Base text color */
}

.animate-text::before {
  color: #fff;               /* Revealed text color */
}
```

## 📦 Dependencies

- **gsap**: ^3.13.0 - Animation library
- **lenis**: ^1.3.11 - Smooth scrolling
- **vite**: ^7.1.6 - Development server

## 🚀 Deployment

The project is ready for deployment on any static hosting service:

- **Vercel**: Connect your GitHub repository
- **Netlify**: Drag and drop the build folder
- **GitHub Pages**: Push to GitHub and enable Pages
- **Any CDN**: Upload the built files

## 🎨 Assets

- **hero.jpg**: Portrait image for hero section
- **outro.jpg**: Final section image
- **whatido.svg**: Services section graphics (used 3 times for animation)

## 📄 License

ISC License - See package.json for details

## 🤝 Contributing

This is a demonstration project showcasing scroll animation techniques. Feel free to use as inspiration for your own projects!

---

**Built with ❤️ using GSAP and modern web technologies**
