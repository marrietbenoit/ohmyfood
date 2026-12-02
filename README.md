# Ohmyfood

A responsive restaurant discovery and menu selection website developed using HTML5, CSS3 and Sass, featuring interactive CSS-only animations and a mobile-first approach.

## Live Demo

[Visit Ohmyfood](https://marrietbenoit.github.io/ohmyfood/)

## Project Overview

Ohmyfood is a web integration project completed as part of the OpenClassrooms Web Integrator training programme.

The objective is to create a responsive website allowing users to discover gastronomic restaurants in Paris, explore their menus and select their favourite dishes.

The project was subsequently improved to strengthen its accessibility, performance, SEO, maintainability and overall user experience.

## Technologies Used

- HTML5
- CSS3
- Sass (SCSS)
- SVG icons
- Google Fonts
- Git and GitHub
- GitHub Pages
- Chrome DevTools
- Google Lighthouse
- W3C Validators

## Key Features

- Mobile-first responsive design
- Four individual restaurant menus
- CSS-only homepage loading animation
- Progressive menu entrance animations
- Interactive favourite hearts with gradient transitions
- Animated dish selection with rotating checkmarks
- Independent restaurant navigation and favourite selection
- Smooth button hover effects
- Keyboard-accessible interactive elements
- Responsive image loading

## Screenshots

### Desktop Homepage

![Desktop homepage](screenshots/homepage-desktop.png)

### Tablet and Mobile Homepage

| Tablet | Mobile |
|---|---|
| ![Tablet homepage](screenshots/homepage-tablet.png) | ![Mobile homepage](screenshots/homepage-mobile.png) |

### Restaurant Menu — Desktop

![Desktop restaurant menu](screenshots/menu-desktop.png)

### Restaurant Menu — Mobile

| Restaurant menu | Dish selection |
|---|---|
| ![Mobile restaurant menu](screenshots/menu-mobile.png) | ![Animated dish selection](screenshots/dish-selection.png) |

## Technical Implementation

All animations and interactive features are implemented without JavaScript.

HTML checkboxes and CSS selectors manage the selection states of favourite restaurants and dishes.

CSS Flexbox, Grid and media queries provide responsive layouts across different screen sizes.

Sass is used to organise styles, manage nested selectors and maintain reusable styling rules.

### CSS Animations

- Loading spinner and progressive loader disappearance
- Staggered menu entrance animations
- Favourite heart opacity and scaling transitions
- Sliding dish selection panels
- Rotating selection checkmarks
- Interactive button transitions

### Local SVG Icons

The external Font Awesome CDN dependency was removed and replaced with lightweight local SVG icons.

CSS masking is used to preserve the animated gradient effect of the favourite hearts.

The dish selection checkmark uses a local SVG combined with CSS rotation and transition properties.

This reduces external network requests while preserving the original visual experience.

## Accessibility

Accessibility improvements include:

- Semantic HTML structure
- Accessible names for interactive controls
- Keyboard navigation
- Visible focus indicators
- Accessible touch target sizes
- Appropriate image alternative text
- French language declaration
- Decorative icons hidden from assistive technologies
- Reduced-motion support using `prefers-reduced-motion`

## Performance Optimisation

### Image Compression

Restaurant photographs were converted from JPG to WebP and resized to reduce loading times while maintaining visual quality.

| Initial image optimisation | Size |
|---|---:|
| Original image folder | 8.3 MB |
| Optimised image folder before responsive variants | 940 KB |
| Initial reduction | Approximately 89% |

### Responsive Images

Three image resolutions are available for each restaurant photograph:

- 480px
- 800px
- 1600px

The HTML `srcset` and `sizes` attributes allow the browser to select an appropriate image based on viewport width and device pixel density.

| Restaurant image resolution | Combined image size |
|---|---:|
| 1600px | 854 KB |
| 800px | 207 KB |
| 480px | 103 KB |

During mobile testing, the browser selected the 800px images, reducing the combined restaurant image download size by approximately 76%.

### Additional Optimisations

- Removal of the external Font Awesome stylesheet
- Local SVG icons
- Optimised Google Fonts requests
- Reduced unnecessary font weights and styles
- Variable Roboto font weights
- Lightweight compiled CSS
- No JavaScript dependencies

## Lighthouse Results

Final production audits performed on 2 December 2026 using the website deployed on GitHub Pages.

| Category | Desktop | Mobile |
|---|---:|---:|
| Performance | 97 | 91 |
| Accessibility | 100 | 100 |
| Best Practices | 100 | 100 |
| SEO | 100 | 100 |

### Mobile Performance Progress

| Optimisation stage | Performance score |
|---|---:|
| Initial production audit | 76 |
| Responsive image implementation | 87 |
| Final production audit | 91 |

Overall mobile performance improvement: **15 Lighthouse points**.

### Desktop Lighthouse Report

![Desktop Lighthouse results](screenshots/lighthouse-desktop.webp)

### Mobile Lighthouse Report

![Mobile Lighthouse results](screenshots/lighthouse-mobile.webp)

Lighthouse scores may vary depending on network conditions, device configuration and the testing environment.

## Code Validation

- All five HTML pages passed W3C HTML validation.
- The compiled CSS stylesheet passed W3C CSS validation.
- CSS mask declarations were separated into individual properties to resolve validation errors.

## SEO

- Unique page titles
- Individual meta descriptions
- Semantic heading hierarchy
- Responsive design
- Favicon
- Appropriate image alternative text

## Project Structure

```text
ohmyfood/
├── index.html
├── palette.html
├── laNote.html
├── francaise.html
├── delices.html
├── images/
│   ├── Icons/
│   ├── logo/
│   └── restaurants/
├── styles/
│   ├── style.scss
│   └── style.css
├── screenshots/
├── .gitignore
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/marrietbenoit/ohmyfood.git
cd ohmyfood
```

Start a local development server:

```bash
python3 -m http.server 8000
```

Open the website at:

```text
http://localhost:8000
```

## Sass Compilation

To compile the SCSS stylesheet:

```bash
npx sass styles/style.scss styles/style.css
```

To automatically compile Sass when changes are saved:

```bash
npx sass --watch styles/style.scss styles/style.css
```

## Deployment

The website is deployed using GitHub Pages.

[Live website](https://marrietbenoit.github.io/ohmyfood/)

## Project Limitations

This project is a front-end demonstration.

- Favourite and dish selections are managed locally through HTML and CSS and are not stored persistently.
- Restaurant reservations, location searches and orders are not connected to a backend.
- The loading animation is time-based rather than connected to actual resource loading.

## Skills Developed

- Responsive web integration
- Mobile-first development
- CSS animations and transitions
- CSS masking
- Sass stylesheet organisation
- Semantic HTML
- Web accessibility
- Responsive image implementation
- Image compression and optimisation
- Performance auditing
- Technical SEO
- HTML and CSS validation
- Browser debugging
- Git version control
- GitHub Pages deployment

## Credits

Restaurant photography sourced from Unsplash.

Local Font Awesome SVG assets retain their original attribution and licence information.

## Author

**Marriet Benoit**

Web Integrator — OpenClassrooms

[GitHub Profile](https://github.com/marrietbenoit)
