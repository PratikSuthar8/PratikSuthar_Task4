# 📸 Centered Image Card (CSS Assignment)

## 📌 Overview

This project demonstrates how to create a centered image card layout using pure CSS under strict constraints.

The layout includes:

- An image section
- A button below the image
- Proper spacing from all sides using viewport units

---

## 🚀 How to Run

1. Clone or download the project
2. Open `index.html` in your browser

---

## 🎯 Requirements Followed

- ❌ No Flexbox
- ❌ No CSS Grid
- ❌ No Positioning (absolute, relative, etc.)
- ❌ No overflow:hidden
- ✅ Used margin, padding, and viewport units (vh, vw)
- ✅ No scrollbars
- ✅ Proper box-sizing applied

---

## 🧱 Layout Structure

wrapper (full viewport height)  
 └── container (main card)  
 ├── image-box (image section)  
 └── button

---

## 🎨 Key CSS Concepts Used

### 1. Viewport Units

- `vh` → height relative to viewport
- `vw` → width relative to viewport

Used for:

- Top & bottom spacing: `10vh`
- Left & right spacing: `25vw`

---

### 2. Box Sizing

box-sizing: border-box;

---

### 3. Full Viewport Layout

.wrapper {
height: 100vh;
padding: 10vh 25vw;
}

---

### 4. Preventing Scrollbars

- Avoided margins that add extra height
- Used padding inside a fixed-height container

---

## 🖼️ Features

- Fully centered layout (viewport-based spacing)
- Responsive design using viewport units
- Clean and structured HTML & CSS
- Gradient styled button

---

## 📂 Files

- `index.html` → Structure
- `style.css` → Styling

---

## 💡 Learning Outcome

- Understanding margin vs padding
- Working without Flexbox/Grid
- Handling viewport-based layouts
- Preventing overflow issues

---

## 🏁 Final Result

A clean, centered card layout that follows all assignment constraints.
