# Daksh Patidar | Personal Portfolio

A responsive, single-page personal portfolio for Daksh Patidar, Software Engineer and SAP Integration Developer. It is built with plain HTML5 and CSS3 only: no JavaScript, no frameworks, and no build step.

## Features

- Dark navy theme with cyan accents and CSS variables for easy customization
- Semantic sections: header and navigation, hero, about, skills, projects, contact, and footer
- Responsive layout for desktop, tablet, and mobile using Flexbox, CSS Grid, and media queries
- Accessibility basics: skip link, visible focus states, alt text, and reduced-motion support
- Subtle hover effects and smooth scrolling
- Static contact form (needs a form service such as Formspree to send messages)

## Folder Structure

```
portfolio/
├── index.html      # Page content and structure
├── style.css       # All styles and design tokens
├── README.md       # This file
└── images/
    └── profile.png # Your profile photo (optional, see below)
```

## Getting Started

No installation is needed.

1. Download or clone this folder.
2. Double-click `index.html` to open it in your browser.

The Google Fonts import needs an internet connection. Without one, the page uses a system font.

## Customization

**Personal details.** Edit `index.html` and replace:

- The email address `dakshpatidar@example.com` (appears in the contact section)
- The GitHub link `https://github.com/` and LinkedIn link `https://linkedin.com/` with your profile URLs
- The project text, technology tags, and `#` link placeholders with your real projects

**Profile photo.** Add your photo as `images/profile.png`. Then in `index.html`, replace the `<div class="profile-placeholder">` block with:

```html
<img class="profile-img" src="images/profile.png"
     alt="Portrait of Daksh Patidar, Software Engineer">
```

**Contact form.** The form has no backend, so it cannot send messages by itself. Create a free form on [Formspree](https://formspree.io) or use Netlify Forms, then replace the `action` URL in the `<form>` tag with your endpoint.

**Colors and fonts.** Change the values in the `:root` block at the top of `style.css`, such as `--color-accent` for the accent color or `--font-main` for the typeface.

## Browser Support

Works in current versions of Chrome, Edge, Firefox, and Safari.

## Deploying

Because the site is static, you can host it for free on GitHub Pages, Netlify, or Vercel. Upload the `portfolio` folder or connect the repository.

## Git Setup

```bash
git init
git add .
git commit -m "Initial commit: personal portfolio website"
```

To push to GitHub:

```bash
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

## License

This project is for personal use. Feel free to adapt the layout for your own portfolio, but replace all personal details and content before publishing.