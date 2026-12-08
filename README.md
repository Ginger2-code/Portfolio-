# Techleng — Personal Portfolio Website

A responsive personal portfolio website built from scratch with **HTML, CSS, and JavaScript**. It showcases who I am, my projects, services, skills, and a way for visitors to get in touch.

🔗 **Live demo:** _add your deployed link here (e.g. GitHub Pages, Netlify, Vercel)_

## Preview

_Add a screenshot or GIF of the site here, e.g.:_
```md
![Portfolio preview](assets/img/preview.png)
```

## Features

- **Fully responsive** layout — works on mobile, tablet, and desktop
- **Animated mobile navigation menu** with blurred background and auto-close on link click
- **Active link highlighting** that updates as you scroll through sections
- **Sticky header** that changes style on scroll
- **Custom cursor** effect on desktop
- **Typing animation** in the hero section (rotating job titles)
- **Circular rotating text** animation
- **Projects carousel** (swipeable, autoplay)
- **Expandable accordion** for the services section
- **Scroll reveal animations** as sections come into view
- **Working contact form** that sends real emails (no backend required)

## Sections

| Section | Description |
|---|---|
| Home | Intro, title, and call-to-action |
| About | Short bio |
| Projects | Swipeable carousel of past work |
| Services | Accordion list of what I offer |
| Skills | Tools and technologies I use, grouped by category |
| Testimonials | Feedback from clients/collaborators |
| Contact | Working form + social/contact links |

## Tech Stack

- **HTML5** — semantic structure
- **CSS3** — custom properties, Grid & Flexbox, responsive breakpoints
- **JavaScript (vanilla)** — DOM interactivity, scroll logic, form handling
- **[Swiper.js](https://swiperjs.com/)** — projects carousel
- **[Typed.js](https://github.com/mattboldt/typed.js/)** — typing animation
- **[ScrollReveal](https://scrollrevealjs.org/)** — on-scroll animations
- **[RemixIcon](https://remixicon.com/)** — icon set
- **[EmailJS](https://www.emailjs.com/)** — sends contact form submissions without a backend

## Project Structure

```
Html Css JS Portfolio/
├── index.html
├── assets/
│   ├── Css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── img/
│       ├── Skills/
│       ├── Certificate/
│       └── (hero & project images)
└── README.md
```

## Getting Started

This is a static site — no build step or dependencies to install.

1. Clone or download this repository
2. Open `index.html` directly in your browser, **or** serve it locally for the best experience:
   ```bash
   # using Python
   python3 -m http.server 5500

   # or using the VS Code "Live Server" extension
   ```
3. Visit `http://localhost:5500` in your browser

## Setting Up the Contact Form

The contact form uses [EmailJS](https://www.emailjs.com/) to send messages. To make it work with your own email:

1. Create a free account at emailjs.com
2. Create an email service and a template
3. In `assets/js/script.js`, replace the placeholder IDs with your own:
   ```js
   emailjs.init({ publicKey: 'YOUR_PUBLIC_KEY' });
   emailjs.sendForm('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', '#contact-form');
   ```

## Customizing

- **Colors / fonts:** edit the CSS custom properties at the top of `assets/Css/style.css`
- **Content:** update text directly in `index.html`
- **Images:** replace files in `assets/img/` (keep the same filenames, or update the `src` paths)

## Credits

- Built while following a web development tutorial on creating a responsive portfolio site with HTML, CSS & JS
- Icons by [RemixIcon](https://remixicon.com/)

## License

This project is open source and available for personal/educational use. Feel free to fork it and make it your own.
