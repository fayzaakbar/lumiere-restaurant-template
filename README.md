# LUMIÈRE | Fine Dining HTML Template

Welcome to **Lumière**, a premium frontend template designed for high-end restaurants, boutique gastronomy, and fine dining establishments. This template is optimized for speed, SEO, and visual impact.

## 🚀 Getting Started

To get your website live, follow these simple steps to customize the content.

### 1. Customizing Text
All text content is located in `index.html`. 
- **Restaurant Name:** Search for `<div class="logo">` and replace "LUMIÈRE" with your brand name.
- **Hero Title:** Locate the `<h1>` tag inside the `#hero` section.
- **Menu Items:** Scroll down to the `#menu` section. You can easily update dish names, descriptions, and prices within the `.item-info` divs.

### 2. Swapping Images
Images are managed via `style.css` to ensure performant loading and styling.
- **Hero Background:** Open `style.css` and find `#hero`. Change the `background-image` URL.
- **Menu Images:** Look for IDs like `#img-dish-1`, `#img-dish-2`, etc., and replace the URLs with your high-quality food photography.
- **About Section:** Find the `.about-image` class in the CSS to swap the story image.

### 3. Modifying Colors & Styles
This template uses **CSS Variables** for easy branding. Look at the top of `style.css` under the `:root` selector:
- Change `--accent` to update the primary branding color (buttons, labels, prices).
- Change `--bg-dark` to adjust the overall background mood.

### 4. Updating the Google Map
Look for the `<iframe>` inside the `#location` section in `index.html`. 
- Visit Google Maps, search for your restaurant, click **Share** > **Embed a map**, and copy only the `src` URL into the template.
- The map is automatically styled to match the dark theme via CSS (`filter: grayscale...`).

### 5. Customizing the Reservation Form
The form in `index.html` is ready for backend integration. To make it functional:
- Update the `<form>` action attribute to point to your backend script (PHP, Node.js, etc.).
- The interactive feedback (e.g., "Processing...") is handled in `script.js`.

---

## 💎 Design Tips for a $30+ Value
To maintain the premium feel of this template:
- **Use High-Resolution Images:** Small or blurry images will immediately lower the perceived value. Use images with a minimum width of 1920px for the hero.
- **Consistent Photography:** Try to use food photos with similar lighting and color grading.
- **Keep it Minimal:** Avoid adding too many bright colors. Let the photography and typography do the work.

---
*Created by Antigravity AI for Professional Frontend Developers.*
