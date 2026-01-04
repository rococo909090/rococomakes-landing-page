# RococoMakes Landing Page

A modern, responsive single-page landing page for [RococoMakes.ai](https://www.rococomakes.ai/), showcasing the AI and programming learning journey.

## Overview

This landing page is built with vanilla HTML, CSS, and JavaScript, featuring a clean, modern design that highlights the journey from curious coder to AI thinker. The page includes all key sections from the original website, including programs, about, contact, and support sections.

## Features

- **Responsive Design**: Mobile-first approach with breakpoints for mobile, tablet, and desktop
- **Smooth Scrolling**: Seamless navigation between sections
- **Interactive Navigation**: Fixed header with smooth scroll-to-section functionality
- **Mobile Menu**: Hamburger menu for mobile devices
- **Program Showcase**: Grid layout displaying C#, Python, .NET, and Vibe Coding programs
- **Contact Form**: Fully validated contact form with error handling
- **Support Section**: Donation information with PayID
- **Modern Animations**: Fade-in animations on scroll for enhanced user experience
- **Accessibility**: Semantic HTML5 and proper ARIA labels

## Sections

1. **Navigation Bar**: Fixed header with smooth scroll navigation
2. **Hero Section**: Impactful introduction with call-to-action buttons
3. **Programs Section**: Showcase of four program categories (C#, Python, .NET, Vibe Coding)
4. **About Section**: Personal introduction and mission statement
5. **Blog Section**: Placeholder for future blog content
6. **News Section**: Placeholder for news and announcements
7. **Support Section**: Donation information and PayID
8. **Contact Section**: Contact form with validation
9. **Footer**: Social links and quick navigation

## Setup Instructions

1. **Clone or Download** the project files to your local machine

2. **Open the Project**: Simply open `index.html` in your web browser

   - For local development, you can use a simple HTTP server:
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Node.js (with http-server)
     npx http-server
     
     # Using PHP
     php -S localhost:8000
     ```

3. **Access the Page**: Navigate to `http://localhost:8000` in your browser

## File Structure

```
lp/
├── index.html      # Main HTML structure
├── styles.css      # All styling and responsive design
├── script.js       # Interactive functionality
└── README.md       # Project documentation
```

## Customization

### Colors

The color scheme can be customized by modifying CSS custom properties in `styles.css`:

```css
:root {
    --primary-color: #2563eb;
    --primary-dark: #1e40af;
    --primary-light: #3b82f6;
    /* ... other color variables */
}
```

### Contact Form

The contact form currently shows a success message on submission. To integrate with a backend service:

1. Replace the form submission handler in `script.js`
2. Add your form submission endpoint (e.g., Formspree, Netlify Forms, or custom backend)
3. Update the `contactForm.addEventListener('submit', ...)` function

Example with Formspree:
```javascript
const formData = new FormData(contactForm);
fetch('https://formspree.io/f/YOUR_FORM_ID', {
    method: 'POST',
    body: formData,
    headers: {
        'Accept': 'application/json'
    }
})
.then(response => response.json())
.then(data => {
    if (data.ok) {
        showFormMessage('Thank you for your message!', 'success');
        contactForm.reset();
    } else {
        showFormMessage('Something went wrong. Please try again.', 'error');
    }
});
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with CSS Grid, Flexbox, and custom properties
- **Vanilla JavaScript**: No external dependencies
- **Responsive Design**: Mobile-first approach

## Performance

- No external dependencies or frameworks
- Optimized CSS with efficient selectors
- Smooth animations using CSS transitions
- Lazy loading animations with Intersection Observer API

## License

© 2035 by RococoMakes.

## Contact

For questions or support, visit [RococoMakes.ai](https://www.rococomakes.ai/) or use the contact form on the website.

