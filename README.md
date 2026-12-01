# Ohmyfood

A responsive restaurant booking and menu selection website developed using HTML5, CSS3 and Sass, featuring interactive CSS-only animations and a mobile-first approach.

## Live Demo

[View the website](https://marrietbenoit.github.io/ohmyfood/)

## Project Overview

Ohmyfood is a web integration project completed as part of the OpenClassrooms Web Integrator training programme.

The objective is to create a responsive website allowing users to discover gastronomic restaurants in Paris, explore their menus and select their favourite dishes.

The project was subsequently improved to strengthen its accessibility, performance, SEO and overall user experience.

## Technologies Used

- HTML5
- CSS3
- Sass (SCSS)
- Font Awesome
- Google Fonts
- Git and GitHub
- GitHub Pages

## Key Features

- Responsive mobile, tablet and desktop layouts
- Four individual restaurant menus
- CSS-only homepage loading animation
- Progressive menu entrance animations
- Interactive favourite hearts with gradient transitions
- Animated dish selection with rotating checkmarks
- Independent restaurant navigation and favourite selection
- Smooth button hover effects
- Keyboard-accessible interactive elements

## Technical Implementation

All animations and interactive features are implemented without JavaScript.

HTML checkboxes and CSS selectors manage the selection states of favourite restaurants and dishes.

CSS Flexbox, Grid and media queries provide responsive layouts across different screen sizes.

Sass is used to organise styles, manage nested selectors and maintain reusable styling rules.

## Accessibility

Accessibility improvements include:

- Semantic HTML structure
- Accessible names for interactive controls
- Keyboard navigation
- Visible focus indicators
- Accessible touch target sizes
- Appropriate image alternative text
- French language declaration
- Reduced-motion support using `prefers-reduced-motion`

## Performance Optimisation

Restaurant photographs were converted from JPG to WebP and resized to reduce loading times while maintaining visual quality.

| Image optimisation | Size |
|---|---:|
| Original image folder | 8.3 MB |
| Optimised image folder | 940 KB |
| Total reduction | Approximately 89% |

Google Fonts requests were also optimised by using variable font weights and limiting unnecessary font styles.

## Lighthouse Results

Local homepage audit results:

| Category | Desktop | Mobile |
|---|---:|---:|
| Performance | 97 | 91 |
| Accessibility | 100 | 100 |
| Best Practices | 100 | 100 |
| SEO | 100 | 100 |

Mobile performance improved from 73 to 91 following font optimisation.

Lighthouse scores may vary depending on network conditions and the testing environment.

## Code Validation

- All five HTML pages passed W3C HTML validation.
- The compiled stylesheet passed W3C CSS validation.

## SEO

- Unique page titles
- Individual meta descriptions
- Semantic heading hierarchy
- Responsive design
- Favicon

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

## Project Limitations

This project is a front-end demonstration.

- Favourite and dish selections are managed locally through HTML and CSS and are not stored persistently.
- Restaurant reservations, location searches and orders are not connected to a backend.
- The loading animation is time-based rather than connected to actual resource loading.

## Skills Developed

- Responsive web integration
- CSS animations and transitions
- Sass stylesheet organisation
- Semantic HTML
- Web accessibility
- Performance optimisation
- Technical SEO
- HTML and CSS validation
- Git version control

## Author

**Marriet Benoit**

Web Integrator — OpenClassrooms

[GitHub Profile](https://github.com/marrietbenoit)


 
