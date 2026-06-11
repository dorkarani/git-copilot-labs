# FoodFlow - Food Blogging Website Project

This workspace contains a complete, simple food blogging website built with HTML, CSS, and JavaScript.

## Project Overview

FoodFlow is a fully functional food blogging platform featuring:
- Multiple recipe pages with search and filtering
- Responsive design for all devices
- Modern UI with smooth animations
- Contact and newsletter forms
- Team and about pages

## Getting Started

### Option 1: Open in Browser
Simply open `index.html` in your web browser to start using the website.

### Option 2: Use a Local Server (Recommended)
For the best experience, run a local server:

**Python 3:**
```bash
python -m http.server 8000
```

**Python 2:**
```bash
python -m SimpleHTTPServer 8000
```

**Node.js (if installed):**
```bash
npx http-server
```

Then visit `http://localhost:8000` in your browser.

## Project Features

### Pages
- **index.html** - Homepage with featured recipes
- **recipes.html** - Full recipe collection with search and filters
- **recipe-detail.html** - Detailed recipe page
- **about.html** - About the blog and team
- **contact.html** - Contact form and information

### Styling
- **css/styles.css** - Complete responsive styling
- Mobile-first responsive design
- Modern color scheme
- Smooth animations and transitions

### Functionality
- **js/script.js** - All interactive features
- Recipe search and filtering
- Form handling
- Smooth navigation
- Image loading animations

## Customization Guide

### Colors
Edit CSS variables in `css/styles.css` (lines 7-14):
```css
--primary-color: #FF6B6B;      /* Change brand color */
--secondary-color: #4ECDC4;    /* Change secondary color */
```

### Content
- Replace placeholder images with real recipe photos
- Update recipe titles, descriptions, and instructions
- Add your own team member information
- Update contact information

### Recipes
To add new recipes:
1. Create cards in `recipes.html`
2. Create detail pages following `recipe-detail.html` template
3. Update navigation links

## Browser Compatibility

- Chrome/Chromium - ✓
- Firefox - ✓
- Safari - ✓
- Edge - ✓
- Mobile browsers - ✓

## File Structure

```
sample_project/
├── index.html           # Homepage
├── recipes.html         # All recipes
├── recipe-detail.html   # Recipe details
├── about.html          # About page
├── contact.html        # Contact page
├── README.md           # Documentation
├── css/
│   └── styles.css      # All styling (~20KB)
├── js/
│   └── script.js       # All interactivity (~5KB)
└── images/             # Images folder
```

## Features Included

✓ Responsive design
✓ Recipe search functionality
✓ Category filtering
✓ Newsletter subscription
✓ Contact form
✓ Smooth animations
✓ Mobile optimization
✓ Modern UI design
✓ Team showcase
✓ Social media links

## Performance

- No external dependencies
- Fast loading times
- Optimized for mobile
- SEO-friendly structure
- Accessibility features

## Next Steps

1. **Customize Content**: Update recipes, team info, and branding
2. **Add Images**: Replace placeholder images with real photos
3. **Enhance Features**: Add comments, ratings, or user accounts
4. **Deploy**: Host on GitHub Pages, Netlify, or your own server
5. **SEO**: Add meta tags and improve search optimization

## Deployment Options

- **GitHub Pages** - Free hosting for static sites
- **Netlify** - Easy deployment with drag-and-drop
- **Vercel** - Optimal for web projects
- **Traditional Hosting** - Upload files to any web host
- **AWS/Azure** - For larger projects

## Support & Troubleshooting

### Images not loading?
Update image URLs to point to valid image sources.

### Forms not working?
Forms currently display alerts. To save data, implement backend with:
- Node.js/Express
- Python/Flask
- PHP
- Firebase

### Styling issues on mobile?
All styles are responsive. If issues persist, check browser console for errors.

## License

Free to use and modify for personal and commercial projects.

## Version

Current Version: 1.0
Created: 2024
