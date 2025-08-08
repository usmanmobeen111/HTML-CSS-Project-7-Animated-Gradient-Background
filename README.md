# Animated Gradient Background

This is a **highly saturated, dramatic animated gradient background** effect using pure HTML and CSS.  
The colors smoothly transition across the screen, creating a vibrant and dynamic look. Perfect for landing pages, hero sections, or full-screen effects.

---

## Features
- Pure HTML + CSS (no JavaScript needed)
- Highly saturated multi-color gradient
- Smooth looping animation
- Blur effect for inner content
- Fully responsive

---

## How It Works
1. **Gradient Colors:** Defined with `linear-gradient()` using 5 vibrant colors.
2. **Background Animation:** `background-size` is set to `500% 500%` and animated using `@keyframes` to shift positions.
3. **Backdrop Blur:** Inner content uses `backdrop-filter: blur()` for a frosted glass effect.

---

## Usage
1. Copy the HTML and CSS into your project.
2. Customize the gradient colors or animation speed to your preference.
3. Use it for hero sections, portfolio intros, or full-page backgrounds.

---

## Customization
- **Colors:** Change the values in `linear-gradient()`.
- **Speed:** Modify the animation duration in `animation: gradientBG 8s ease infinite;`.
- **Content Style:** Adjust padding, font size, or shadow inside `.content`.

---

## Example Color Palette
```css
background: linear-gradient(-45deg, #ff0077, #ff7300, #fffb00, #00f0ff, #7d00ff);
