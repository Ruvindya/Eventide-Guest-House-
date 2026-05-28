# Eventide Guest House — Website

## 🚀 Deploy Instantly
This is a **single-file HTML website** — no build step, no framework, no server required.

Just open `index.html` in any browser, or upload to:
- **Netlify Drop** → drag the folder to netlify.com/drop
- **GitHub Pages** → push to repo, enable Pages
- **Shared hosting** → upload via FTP

---

## 🖼️ Adding Your Images

Create an `images/` folder **next to `index.html`** and add these files:

| Filename         | Where Used               | Recommended Size |
|------------------|--------------------------|-----------------|
| `hero.jpg`       | Full-screen hero section | 1920×1080px     |
| `ocean-bg.jpg`   | Parallax quote section   | 1920×900px      |
| `room1.jpg`      | Gallery — Ocean View Room| 800×1000px      |
| `room2.jpg`      | Gallery — Rooftop        | 800×1000px      |
| `exterior.jpg`   | Gallery — The Property   | 800×1000px      |
| `beach.jpg`      | Gallery — Beachfront     | 800×1000px      |
| `dining.jpg`     | Gallery — Dining         | 800×1000px      |

> **Tip:** All images gracefully degrade with dark placeholders if not provided.

---

## 📧 Contact Form Setup

The form uses **[FormSubmit.co](https://formsubmit.co)** — free, no sign-up required.

1. The first time someone submits the form, FormSubmit sends an activation email to `ruvindyasachinthani1@gmail.com`
2. Click the activation link in that email
3. All future submissions go directly to your inbox ✓

The form is already configured with:
- `_subject`: "New Reservation Enquiry — Eventide Guest House"
- `_template`: table (clean, formatted email)
- `_captcha`: disabled (enable if spam becomes an issue)

---

## 🗺️ Google Maps

The embedded map currently uses approximate coordinates for Marawila Beach Road. 

To use the **exact embed link** from Google Maps:
1. Go to your Google Maps listing: https://maps.app.goo.gl/UXfRSegeSmjn828w8
2. Click Share → Embed a map → Copy HTML
3. Replace the `<iframe src="...">` in the `#location` section

---

## ✨ Tech Stack

- **GSAP 3 + ScrollTrigger** — scroll animations, parallax
- **Lenis** — buttery smooth scrolling
- **Cormorant Garamond** — display typeface
- **Jost** — body typeface
- No frameworks, no build tools — pure HTML/CSS/JS

---

## 📞 Contact Details in Site

- **Phone:** 0772889100
- **Email:** ruvindyasachinthani1@gmail.com
- **Address:** Beach Rd, Marawila 61210, Sri Lanka
