# Abdu Site — Personal Portfolio Website

A fully responsive personal portfolio website built from scratch in my free time using **HTML**, **CSS**, and **JavaScript**.

---

## Live Preview

![Portfolio Preview](./img/Port.jpeg)

---

## Sections

| Section | Description |
|---------|-------------|
| **Header** | Fixed navigation bar with animated hamburger menu (mobile) and scroll-triggered background color change |
| **Hero** | Full-screen background with animated text reveal using CSS keyframes |
| **Services** | Cards displaying skills: Web Design, Motion Design, Web Development, Photo Editing |
| **Projects** | Portfolio showcase with hover zoom effect on project images |
| **About** | Personal introduction with photo and skills overview |
| **Contact** | Contact info (phone, email, location) with hover effects |
| **Footer** | Social media links with grayscale-to-color hover transition |

---

## Features

- 📱 **Fully responsive** — works on mobile, tablet, and desktop (CSS Media Queries)
- 🍔 **Animated hamburger menu** — opens/closes the mobile navigation with smooth slide transition
- 🎨 **CSS Keyframe animations** — hero text reveals letter by letter on page load
- 🖱️ **Scroll event** — navigation background changes from transparent to dark after 250px scroll
- 🖼️ **Project image hover zoom** — smooth `scale(1.1)` transform on hover
- 🔗 **Smooth scroll** — clicking navigation links scrolls smoothly to sections

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Full page structure with 7 sections |
| CSS3 | Flexbox layout, animations, keyframes, media queries |
| JavaScript (Vanilla) | Hamburger menu toggle, scroll event listener |
| Google Fonts | Montserrat font family |

---

## JavaScript Functionality

Three main features handled in `app.js`:

```javascript
// 1. Hamburger menu toggle (open/close)
hamburger.addEventListener('click', () => {
    hamburger.classList.toggle('active');
    mobile_menu.classList.toggle('active');
});

// 2. Scroll-triggered navigation background
document.addEventListener('scroll', () => {
    if (window.scrollY > 250) {
        header.style.backgroundColor = '#29323c';
    } else {
        header.style.backgroundColor = 'transparent';
    }
});

// 3. Close menu when a nav link is clicked
menu_item.forEach((item) => {
    item.addEventListener('click', () => {
        hamburger.classList.toggle('active');
        mobile_menu.classList.toggle('active');
    });
});
```

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Abdu-fix/Abdu_site.git
   ```
2. Open `index.html` in your browser — no installation needed.

---

## What I Learned

- Building a **multi-section website** from scratch with no frameworks
- **CSS Flexbox** for complex layouts
- **CSS Keyframe animations** for text reveal effects
- **Responsive design** using media queries for mobile, tablet, and desktop
- **DOM events** — scroll, click, and classList toggling
- Structuring a real project with separate HTML, CSS, and JS files

---

## Author

**Abdelwahid Abdelmahmoud**  
GitHub: [@Abdu-fix](https://github.com/Abdu-fix)
