# Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript.

## Features

- 🎨 Modern and clean design
- 📱 Fully responsive (mobile, tablet, desktop)
- ⚡ Smooth scrolling navigation
- 🎯 Interactive sections: Hero, About, Projects, Skills, Contact
- 🌟 Smooth animations and transitions
- 📧 Contact form (ready for backend integration)

## Sections

1. **Hero Section** - Introduction with call-to-action buttons
2. **About Section** - Personal information and statistics
3. **Projects Section** - Showcase of featured projects
4. **Skills Section** - Technical skills and technologies
5. **Contact Section** - Contact form and information

## Getting Started

### Prerequisites

No special prerequisites needed! Just a modern web browser.

### Installation

1. Clone or download this repository
2. Open `index.html` in your web browser

That's it! The website is ready to use.

## 🚀 Deploy to a Public URL

Want to make your portfolio accessible from anywhere? Check out **[DEPLOYMENT.md](DEPLOYMENT.md)** for step-by-step instructions to deploy your site for free using:

- **GitHub Pages** (Recommended - Free, Easy, Reliable)
- **Netlify** (Drag & Drop - Easiest)
- **Vercel** (Fast & Modern)
- **Surge.sh** (Quick Command Line)

Your site will be live at a URL like: `https://yourname.github.io/portfolio-website`

### Local Development Server (Optional)

If you want to run it on a local server:

```bash
# Using Python 3
python3 -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js (if you have http-server installed)
npx http-server
```

Then open `http://localhost:8000` in your browser.

## Customization

### Update Personal Information

1. **Name**: Replace "Piruthika" throughout the HTML file
2. **Email**: Update email addresses in the contact section and social links
3. **Phone**: Update phone number in the contact section
4. **Location**: Update location in the contact section
5. **Social Links**: Update GitHub, LinkedIn, Twitter links in the hero and footer sections

### Update Projects

Edit the project cards in the Projects section (`#projects`) with your own:
- Project titles
- Descriptions
- Technologies used (tags)
- Links to GitHub and live demos

### Update Skills

Modify the skills section to reflect your own:
- Frontend technologies
- Backend technologies
- Tools and other skills

### Update About Section

Customize the about section with:
- Your personal story
- Statistics (projects completed, years of experience, etc.)

### Change Colors

Edit the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #6366f1;    /* Main brand color */
    --primary-dark: #4f46e5;     /* Darker shade for hover */
    --secondary-color: #8b5cf6;  /* Secondary accent color */
    /* ... other variables */
}
```

### Add Your Photo

Replace the placeholder icon in the hero section with your actual photo:

```html
<div class="hero-image">
    <img src="your-photo.jpg" alt="Your Name" class="profile-photo">
</div>
```

Then add CSS for the image:

```css
.profile-photo {
    width: 400px;
    height: 400px;
    border-radius: 50%;
    object-fit: cover;
    box-shadow: var(--shadow-xl);
}
```

## Contact Form

The contact form is currently set up with client-side validation. To make it functional:

1. **Backend Integration**: Connect it to a backend service (Node.js, PHP, Python, etc.)
2. **Email Service**: Use services like:
   - EmailJS (client-side)
   - Formspree
   - Netlify Forms
   - Your own backend API

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Technologies Used

- HTML5
- CSS3 (with CSS Variables)
- JavaScript (Vanilla JS)
- Font Awesome (for icons)
- Google Fonts (Inter font family)

## License

This project is open source and available for personal and commercial use.

## Credits

- Icons: [Font Awesome](https://fontawesome.com/)
- Fonts: [Google Fonts - Inter](https://fonts.google.com/specimen/Inter)

---

Made with ❤️ by Piruthika

