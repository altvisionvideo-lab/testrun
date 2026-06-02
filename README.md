# Professional Portfolio Website

A modern, responsive portfolio website built with vanilla HTML, CSS, and JavaScript. Perfect for showcasing your projects and skills to potential employers or clients.

## Features

✨ **Modern Design**
- Clean, professional interface with gradient accents
- Smooth animations and transitions
- Fully responsive design (mobile, tablet, desktop)

🚀 **Key Sections**
- **Hero Section** - Eye-catching introduction
- **About** - Tell your story
- **Projects** - Showcase your work with project cards
- **Skills** - Display technical expertise
- **Contact** - Get in touch form
- **Navigation** - Sticky header with smooth scrolling

💻 **Technologies**
- HTML5
- CSS3 (CSS Grid, Flexbox, Gradients)
- Vanilla JavaScript (no frameworks)
- Google Fonts (Poppins)

## Getting Started

### 1. Customize Your Information

Edit `index.html` and replace the following:

```html
<!-- Update your name -->
<h1 class="hero-title">Hi, I'm Your Name</h1>

<!-- Update your role -->
<p class="hero-subtitle">Full Stack Developer | Creative Problem Solver</p>

<!-- Update navigation logo -->
<div class="logo">YourName</div>

<!-- Update social links and email -->
<a href="mailto:your.email@example.com">your.email@example.com</a>
<a href="https://linkedin.com/in/yourprofile" target="_blank">linkedin.com/in/yourprofile</a>
<a href="https://github.com/yourprofile" target="_blank">github.com/yourprofile</a>
```

### 2. Add Your Projects

Replace the project cards in the "Projects Section":

```html
<div class="project-card">
    <div class="project-image">
        <div class="image-placeholder">Project Image</div>
    </div>
    <div class="project-content">
        <h3 class="project-title">Your Project Title</h3>
        <p class="project-description">What your project does</p>
        <div class="project-tech">
            <span class="tech-tag">Technology</span>
        </div>
        <div class="project-links">
            <a href="your-link" class="btn btn-secondary btn-sm">Live Demo</a>
            <a href="github-link" class="btn btn-secondary btn-sm">Source Code</a>
        </div>
    </div>
</div>
```

### 3. Update Skills

Modify the skills in each category:

```html
<div class="skill-category">
    <h3 class="skill-category-title">Frontend</h3>
    <div class="skill-items">
        <span class="skill-item">Your Skill</span>
    </div>
</div>
```

### 4. Customize Colors (Optional)

Edit the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #6366f1;        /* Main brand color */
    --primary-dark: #4f46e5;         /* Darker shade */
    --secondary-color: #ec4899;      /* Accent color */
    --text-dark: #1f2937;            /* Dark text */
    --text-light: #6b7280;           /* Light text */
    --bg-light: #f9fafb;             /* Light background */
    --bg-white: #ffffff;             /* White background */
}
```

## File Structure

```
testrun/
├── index.html          # Main HTML file
├── styles.css          # All styling
├── script.js           # Interactivity
└── README.md          # This file
```

## Features Breakdown

### 🎨 Design Highlights
- **Gradient Hero** - Eye-catching purple gradient background
- **Hover Effects** - Smooth transitions on buttons and project cards
- **Project Cards** - Elevation effect on hover
- **Skills Display** - Organized by category with color tags
- **Responsive Grid** - Auto-adjusts from 3 columns to 1 on mobile

### ⚡ JavaScript Features
- **Smooth Scrolling** - Click navigation links for smooth page scroll
- **Scroll Animations** - Projects fade in as you scroll
- **Active Navigation** - Highlights current section
- **Form Handling** - Simple contact form with validation
- **Intersection Observer** - Performance-optimized animations

## Deployment

### Option 1: GitHub Pages (Recommended)

1. Push this repository to GitHub
2. Go to Settings → Pages
3. Select `main` branch as source
4. Your site will be live at `https://yourusername.github.io/testrun`

### Option 2: Netlify

1. Push to GitHub
2. Connect repo to Netlify
3. Netlify auto-deploys on push

### Option 3: Vercel

1. Push to GitHub
2. Connect repo to Vercel
3. Auto-deploy on push

## Enhancement Ideas

- 📸 Add real images to project cards
- 🎬 Embed video demonstrations
- 📝 Add a blog section
- 🌙 Implement dark mode toggle
- 🔔 Add email notifications for contact form
- 📊 Add project statistics/metrics
- 🏆 Add testimonials section
- 📱 Add mobile navigation menu
- 🔍 Add search functionality
- 🎯 Add analytics tracking

## Best Practices for Your Portfolio

1. **Keep It Updated** - Refresh projects regularly
2. **High-Quality Images** - Use professional screenshots
3. **Link Everything** - Connect to GitHub, LinkedIn, live demos
4. **Mobile First** - Test on all devices
5. **Fast Loading** - Optimize images and assets
6. **SEO Friendly** - Add meta descriptions and keywords
7. **Professional Content** - Proofread all text
8. **Clear Call-to-Action** - Make contact easy

## Browser Support

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers
- ⚠️ IE11 (not supported)

## License

Free to use and modify for your portfolio.

---

**Made with ❤️ for your portfolio**
