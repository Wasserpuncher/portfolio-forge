# Portfolio Forge

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

Professional portfolio and CV website generator with modern templates, smooth animations, dark mode support, and full customization. Create your stunning portfolio in minutes!

## ✨ Features

### 🎨 Modern Design
- **Multiple Templates**: Choose from minimalist, creative, and professional designs
- **Gradient Orbs**: Animated background gradients for visual appeal
- **Smooth Animations**: CSS animations and transitions throughout
- **Responsive Layout**: Perfect on mobile, tablet, and desktop
- **Glass Morphism**: Modern frosted glass effects

### 🌓 Dark Mode
- **Automatic Theme**: Respects system preferences
- **Manual Toggle**: Easy theme switching
- **Persistent Choice**: Remembers your preference
- **Smooth Transition**: Animated theme changes

### 📱 Sections
- **Hero Section**: Eye-catching introduction with statistics
- **About**: Detailed information with feature highlights
- **Skills**: Visual skill cards with progress bars
- **Experience/Timeline**: Professional journey visualization
- **Projects**: Showcase your work with hover effects
- **Contact**: Functional contact form and social links

### ⚡ Performance
- **Fast Loading**: Optimized CSS and JavaScript
- **Minimal Dependencies**: Only Font Awesome for icons
- **SEO Friendly**: Semantic HTML structure
- **Accessibility**: ARIA labels and keyboard navigation

### 🛠️ Customization
- **JSON Configuration**: Easy customization via config.json
- **CSS Variables**: Simple color and spacing adjustments
- **Modular Code**: Clean, commented, and organized
- **Deploy Ready**: Works with GitHub Pages, Netlify, Vercel

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/Wasserpuncher/portfolio-forge.git
cd portfolio-forge

# Open in browser
open index.html
```

### Customization

1. **Edit `config.json`**:
```json
{
  "personalInfo": {
    "name": "Your Name",
    "title": "Your Title",
    "email": "your@email.com"
  }
}
```

2. **Update colors in `styles.css`**:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
}
```

3. **Add your content**:
- Replace placeholder text in `index.html`
- Add your project images
- Update social media links

## 📁 Project Structure

```
portfolio-forge/
├── index.html          # Main HTML file
├── styles.css          # All styles and animations
├── script.js           # JavaScript functionality
├── config.json         # Configuration file
├── README.md           # Documentation
└── assets/             # Images and resources (create this)
    └── images/
```

## 🎯 Sections Breakdown

### 1. Navigation Bar
- Sticky header with blur effect
- Mobile hamburger menu
- Active section highlighting
- Theme toggle button

### 2. Hero Section
- Animated gradient background
- Large typography with gradients
- Call-to-action buttons
- Statistics display
- Scroll indicator

### 3. About Section
- Two-column layout
- Feature checklist
- Image placeholder (add your photo)
- Responsive grid

### 4. Skills Section
- Grid of skill cards
- Icon integration
- Animated progress bars
- Hover effects

### 5. Timeline/Experience
- Vertical timeline design
- Alternating left/right items
- Date badges
- Technology tags

### 6. Projects Section
- Card-based layout
- Image overlays
- Hover animations
- External links

### 7. Contact Section
- Setup instructions
- Social media links
- Contact form
- Two-column layout

### 8. Footer
- Links and resources
- Copyright information
- Responsive columns

## 🎨 Customization Guide

### Colors

Edit CSS variables in `styles.css`:

```css
:root {
    --primary-color: #6366f1;      /* Main brand color */
    --secondary-color: #8b5cf6;    /* Secondary brand color */
    --accent-color: #ec4899;       /* Accent highlights */
    --text-primary: #1f2937;       /* Main text */
    --text-secondary: #6b7280;     /* Secondary text */
    --bg-primary: #ffffff;         /* Background */
}
```

### Fonts

Change font families:

```css
:root {
    --font-primary: 'Your Font', sans-serif;
    --font-heading: 'Your Heading Font', sans-serif;
}
```

Add Google Fonts in `index.html`:

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
```

### Animations

Adjust animation speeds:

```css
:root {
    --transition-fast: 0.2s ease;
    --transition-normal: 0.3s ease;
    --transition-slow: 0.5s ease;
}
```

### Spacing

Modify spacing scale:

```css
:root {
    --spacing-xs: 0.5rem;
    --spacing-sm: 1rem;
    --spacing-md: 1.5rem;
    --spacing-lg: 2rem;
    --spacing-xl: 3rem;
}
```

## 📱 Responsive Breakpoints

- **Desktop**: > 1024px
- **Tablet**: 768px - 1024px
- **Mobile**: < 768px
- **Small Mobile**: < 480px

## 🎭 Features Showcase

### Smooth Scroll
Automatic smooth scrolling between sections with active link highlighting.

### Intersection Observer
Elements fade in as they enter the viewport for a dynamic feel.

### Parallax Effect
Background orbs move at different speeds creating depth.

### Animated Progress Bars
Skill bars animate when scrolled into view.

### Form Validation
Built-in HTML5 validation with custom styling.

## 🚀 Deployment

### GitHub Pages

1. Push to GitHub repository
2. Go to Settings > Pages
3. Select branch and folder
4. Save and wait for deployment

### Netlify

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --prod
```

### Vercel

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel --prod
```

## 🔧 Advanced Customization

### Add New Sections

1. Create HTML structure:
```html
<section id="new-section" class="section">
    <div class="container">
        <!-- Your content -->
    </div>
</section>
```

2. Add to navigation:
```html
<li><a href="#new-section" class="nav-link">New Section</a></li>
```

3. Style in CSS:
```css
.new-section {
    /* Your styles */
}
```

### Integrate Backend

For contact form functionality:

**Option 1: Formspree**
```html
<form action="https://formspree.io/f/your-id" method="POST">
    <!-- form fields -->
</form>
```

**Option 2: EmailJS**
```javascript
emailjs.send('service_id', 'template_id', formData)
    .then(() => alert('Sent!'));
```

**Option 3: Custom Backend**
```javascript
fetch('/api/contact', {
    method: 'POST',
    body: JSON.stringify(formData)
});
```

### Add Analytics

**Google Analytics:**
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_ID');
</script>
```

## 🎓 Usage Examples

### For Developers
- Showcase your coding projects
- Display technical skills
- Link to GitHub repositories

### For Designers
- Present your design portfolio
- Show case studies
- Highlight creative work

### For Freelancers
- Professional online presence
- Client testimonials section
- Services offered

### For Job Seekers
- Interactive CV/Resume
- Work experience timeline
- Skills visualization

## 💡 Tips & Best Practices

### Images
- Use WebP format for better compression
- Optimize images before upload (use TinyPNG)
- Recommended sizes:
  - Avatar: 400x400px
  - Project images: 800x600px
  - Background: 1920x1080px

### Content
- Keep text concise and scannable
- Use action verbs in descriptions
- Highlight achievements with numbers
- Update regularly

### SEO
- Add meta descriptions
- Use semantic HTML
- Include alt text for images
- Create a sitemap.xml

### Performance
- Minify CSS and JavaScript for production
- Use CDN for external libraries
- Enable browser caching
- Compress images

## 🐛 Troubleshooting

**Theme not saving:**
- Check browser localStorage permissions
- Clear cache and reload

**Animations not working:**
- Ensure JavaScript is enabled
- Check browser console for errors

**Responsive issues:**
- Test in different browsers
- Use browser dev tools
- Check viewport meta tag

**Form not submitting:**
- Set up backend or form service
- Check form action attribute
- Verify field names

## 📊 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ⚠️ IE11 (limited support)

## 🤝 Contributing

Contributions welcome! Areas for improvement:

- Additional templates
- More animation options
- Accessibility enhancements
- Multi-language support
- CMS integration
- Build process automation

## 📄 License

MIT License - see LICENSE file for details

## 👨‍💻 Author

Created by [Wasserpuncher](https://github.com/Wasserpuncher)

## 🙏 Credits

- **Font Awesome**: Icons
- **Google Fonts**: Typography
- **CSS Tricks**: Animation inspiration

## 🗺️ Roadmap

- [ ] Blog section integration
- [ ] Testimonials carousel
- [ ] Certificate/Awards section
- [ ] Multi-language support
- [ ] PDF export functionality
- [ ] Admin panel for easier editing
- [ ] More template variations
- [ ] Video backgrounds option
- [ ] Integration with headless CMS
- [ ] Dark mode auto-detection

## 📞 Support

For questions or issues:
- Open an issue on GitHub
- Check existing documentation
- Review example configurations

---

**Made with ❤️ for developers and creatives**

Create your professional portfolio today! ⚡