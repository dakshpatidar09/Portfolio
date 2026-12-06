# Daksh Patidar - Personal Portfolio

A single-page personal portfolio built with plain HTML5 and CSS3. It introduces me as a Software Engineer specializing in SAP Integration, showcases three projects, and provides a contact section.

## Technologies Used

- HTML5 (semantic elements: `header`, `nav`, `main`, `section`, `article`, `footer`)
- CSS3 (variables, Flexbox, Grid, media queries, transitions)

No JavaScript, frameworks, or external libraries are used.

## Project Structure

```
Portfolio/
├── index.html        # Page structure and content
├── style.css         # All styling (colours defined as CSS variables)
├── README.md         # This file
└── images/
    └── profile.png   # Profile illustration (placeholder)
```

## How to Run Locally

1. Download or clone the project folder.
2. Open `index.html` in any modern browser (double-click it, or right-click and choose "Open with").

There is nothing to install and no build step.

## Customization

- **Colours and font:** edit the values inside `:root` at the top of `style.css`. Every colour in the page reads from these variables.
- **Email and social links:** in `index.html`, replace `your.email@example.com` in the `mailto:` link and replace the `#` placeholders for LinkedIn and GitHub.
- **Projects:** copy an `<article class="project-card">` block in `index.html`, then change the title, description, and link.
- **Profile picture:** replace `images/profile.png` with your own image (keep the same file name, or update the `src` attribute and `alt` text).
