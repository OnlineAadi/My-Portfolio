# Aaditya Gupta — Personal Portfolio Website

A modern, premium, single-file personal portfolio website for **Aaditya Gupta**, an IT student (BICTE) from Makawanpur Multiple Campus, Nepal. Built with pure HTML, CSS, and vanilla JavaScript — no frameworks, no build step.

![Made with HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![Styled with CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Vanilla JS](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

---

## Demo

Just open `index.html` in any modern browser — that's it.

```bash
# Option 1: Double-click index.html
# Option 2: Serve locally
npx serve .
# or
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

---

## Features

### Design
- Modern dark theme with **glassmorphism** cards
- **Blue → Purple → Cyan** gradient accents
- Animated background blobs and floating particles
- Conic-gradient animated profile ring
- Custom scrollbar
- Professional spacing, rounded corners, soft shadows

### Animations
- Page loading animation
- Typing text effect in the hero
- Scroll-reveal animations (Intersection Observer)
- Animated skill progress bars
- Animated number counters
- Ripple effect on buttons
- Light parallax on the hero profile
- Smooth scrolling and sticky navbar
- Back-to-top button

### Layout & UX
- Fully **responsive** (desktop / tablet / mobile)
- Mobile hamburger menu
- Floating social icons (desktop)
- Active-link highlighting on scroll
- Auto-playing testimonials slider with dots
- Accessible labels and semantic HTML

---

## Sections

1. **Hero** — greeting, name, typing subtitle, intro, CV & contact buttons, animated profile
2. **About Me** — biography, interests, mini stats
3. **Education** — timeline (BICTE @ Makawanpur Multiple Campus)
4. **Skills** — Programming, Web Dev, Digital, Creative, Soft skills (animated bars)
5. **Services** — Python Dev, Web Dev, Responsive Design, Digital Marketing, Content, Tech Support
6. **Projects** — Portfolio, Calculator, Python Scripts, Student Management, Landing Page
7. **Achievements** — animated counters
8. **Resume** — summary + download button
9. **Testimonials** — slider
10. **Contact** — form + email / phone / location + social icons
11. **Footer** — © 2026 Aaditya Gupta · Made with ❤ in Nepal

---

## Tech Stack

- **HTML5** — semantic, SEO-friendly markup
- **CSS3** — variables, Flexbox, Grid, glassmorphism, custom keyframes
- **Vanilla JavaScript** — Intersection Observer, slider, typing effect, counters
- **Google Fonts** — Poppins
- **Font Awesome 6** — icons (loaded via CDN)

No build tools. No dependencies to install.

---

## Project Structure

```
.
├── index.html      # Entire site (HTML + CSS + JS embedded)
└── README.md       # You are here
```

---

## Customization

All styling is driven by CSS variables defined at the top of the `<style>` block in `index.html`:

```css
:root{
  --primary:#3b82f6;     /* blue   */
  --secondary:#8b5cf6;   /* purple */
  --accent:#22d3ee;      /* cyan   */
  --grad: linear-gradient(135deg,#3b82f6,#8b5cf6,#22d3ee);
  /* ...spacing, radius, shadows */
}
```

### Common edits

| What to change       | Where in `index.html`                                  |
| -------------------- | ------------------------------------------------------ |
| Name / tagline       | Hero `<section id="home">`                             |
| Typing words         | `typing()` IIFE → `words` array                        |
| About text           | `<section id="about">`                                 |
| Education entries    | `.timeline` inside `<section id="education">`          |
| Skills & percentages | `.skill-groups` (set `data-w="85"` on the bar)         |
| Projects             | `.projects` cards inside `<section id="projects">`     |
| Counter targets      | `[data-count]` on `<section id="achievements">`        |
| Contact info         | `.contact-info` inside `<section id="contact">`        |
| Social links         | `.floating-socials` + footer/contact `.socials`        |
| Colors               | `:root` CSS variables                                  |

### Replace the profile initials with a photo

In the CSS, replace `.profile-inner` content:

```css
.profile-inner{
  background-image: url('your-photo.jpg');
  background-size: cover;
  background-position: center;
}
.profile-inner::before{ content: none; } /* remove "AG" initials */
```

### Hook the contact form to a real backend

The current form shows a thank-you message client-side. To send real emails, use a service like [Formspree](https://formspree.io), [Web3Forms](https://web3forms.com), or [EmailJS](https://www.emailjs.com), and update the `<form>` action / submit handler.

---

## Browser Support

Works on the latest versions of Chrome, Edge, Firefox, Safari, and mobile browsers. Requires CSS `backdrop-filter` support for the full glassmorphism look.

---

## Credits

- Fonts — [Google Fonts: Poppins](https://fonts.google.com/specimen/Poppins)
- Icons — [Font Awesome](https://fontawesome.com)
- Design & code — **Aaditya Gupta**

---

## License

Released under the [MIT License](https://opensource.org/licenses/MIT). Free to use, modify, and learn from — attribution appreciated.

---

Made with ❤ in Nepal by **Aaditya Gupta**.
