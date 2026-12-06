# CodeCanvas - Frontend Portfolio

## Overview  
CodeCanvas is a responsive portfolio website designed to showcase my frontend development skills and projects. This portfolio features a clean, modern interface with smooth animations and responsive design that works seamlessly across all device sizes.

**Important Note**: The design of this portfolio is credited to Marwan Ghareeb. I've implemented this design as a demonstration of my frontend development capabilities. You can find the original designer here:  
[Marwan Ghareeb on LinkedIn](https://www.linkedin.com/in/marwan-ghareeb-a36b2b163/)

## Features

### 1. Responsive Design
- Fully responsive layout that adapts to all screen sizes (mobile, tablet, desktop)
- Mobile-first approach with media queries for larger screens
- Flexible grid system and fluid typography

### 2. Sections
- **Hero Section**: Eye-catching introduction with animated elements
- **Work/Projects**: Showcase of 13 portfolio projects across WordPress/WooCommerce/Elementor, Full-Stack/Local-First Desktop, and React/React Native/TypeScript with interactive flip cards
- **Skills**: Visual representation of 16 technical skills (HTML5, CSS3, JavaScript, TypeScript, React, React Native, Tailwind CSS, Styled Components, WordPress, WooCommerce, Elementor, PHP 8, Node.js, SQLite, GraphQL, Tauri v2)
- **About**: Personal introduction and full-stack engineering background
- **Contact**: Social media and direct contact links

### 3. Interactive Elements
- Smooth scrolling navigation
- Animated transitions between sections
- Interactive project cards with hover effects
- Form validation for the contact section
- Dark/light mode toggle

## Technologies Used

### Core Technologies
- **HTML5**: Semantic markup for better accessibility and SEO
- **CSS3**: Modern styling with Flexbox, Grid, and custom animations
- **JavaScript**: Interactive elements and dynamic functionality

### Additional Features
- **ES6+ Syntax**: Modern JavaScript practices
- **Responsive Images**: Optimized for different screen sizes


## Installation & Usage

This is a static website that requires no installation. Simply:

1. Clone the repository or download the files
2. Open `index.html` in any modern web browser
3. Alternatively, deploy to any static hosting service (Netlify, Vercel, GitHub Pages, etc.)

## Design Attribution

As mentioned above, the visual design of this portfolio belongs to Marwan Ghareeb. This implementation is for educational and demonstration purposes only, to showcase my frontend development skills in converting a design to a functional website.

**Designer's LinkedIn**:  
[Marwan Ghareeb](https://www.linkedin.com/in/marwan-ghareeb-a36b2b163/)

## Performance Optimizations

- Viewport-driven lazy loading (`IntersectionObserver` + native `loading="lazy"` and `decoding="async"`) for all offscreen project covers, skill icons, and section imagery with shimmer skeleton placeholders and intrinsic dimensions to prevent layout shift (CLS)
- High-priority preloading (`fetchpriority="high"`) for the above-the-fold hero portrait (LCP)
- Non-blocking, deduplicated Google Fonts stylesheet delivery
- Efficient CSS with minimal redundancy

## License

This project is for personal/educational use only. The design rights belong to Marwan Ghareeb. Please contact the original designer for commercial use of the design.

## Contact

For questions about this implementation, you can reach me at [shehab.gamal333@gmail.com].
