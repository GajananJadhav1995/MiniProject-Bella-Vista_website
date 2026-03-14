
# Bella Vista Restaurant Website

Bella Vista Restaurant is a modern and responsive restaurant website built using HTML and CSS.
The website showcases the restaurant's menu, story, contact details, and reservation form with a clean and elegant design inspired by Italian dining culture.

This project demonstrates the use of Flexbox, CSS Grid, CSS Variables, Animations, and Responsive Design.

---

# Features

 Responsive navigation bar
 Hero section with background image
 Menu section displaying food items and prices
 About section describing the restaurant
 Contact section with reservation form
 Footer with quick links and opening hours
 CSS animations for smooth visual effects
 Mobile responsive layout using media queries

---

# Technologies Used

 HTML5
 CSS3
 Flexbox
 CSS Grid
 CSS Variables
 CSS Animations
 Media Queries

---

# Project Structure

```
bella-vista-restaurant/
│
├── index.html
├── style.css
├── images/
│   └── jason-leung-poI7DelFiVA-unsplash.jpg
└── README.md
```

---

# Website Sections

## Header / Navigation

The header contains the restaurant logo and navigation links.

Navigation links:

 Home
 Menu
 About
 Contact

The navigation bar is fixed at the top of the page.

---

## Hero Section

The hero section welcomes visitors with a background image and call-to-action buttons.

Buttons:

 View Menu
 Make Reservation

This section uses a linear gradient overlay with a background image.

---

## Menu Section

Displays restaurant menu items including appetizers and their prices.

Example items:

 Bruschetta Italiana — $12
 Antipasto Platter — $18

Menu cards use hover effects and animations.

---

## About Section

This section tells the story of Bella Vista Restaurant and highlights its focus on:

 Fresh ingredients
 Authentic Italian flavors
 Warm dining atmosphere
 Memorable dining experience

---

## Contact Section

Includes restaurant contact details and a reservation form.

Contact details include:

 Address
 Phone number
 Email

Reservation form fields:

 Full Name
 Email
 Phone
 Reservation Date
 Time
 Number of Guests
 Special Request

---

## Footer

The footer includes:

 Restaurant description
 Quick navigation links
 Opening hours
 Social media links

---

# CSS Concepts Used

This project demonstrates several important CSS concepts:

### Flexbox

Used in the navigation bar and hero buttons.

### Grid Layout

Used for:

 Menu items
 About section
 Contact section
 Footer layout

### CSS Variables

Reusable color variables are defined using `:root`.

Example:

```css
:root{
 --primary-color:#e74c3c;
 --secondary-color:#2c3e50;
}
```

### Animations

Two keyframe animations are used:

 fadeInUp
 slideInLeft

Example:

```css
@keyframes fadeInUp{
 from{
  opacity:0;
  transform:translateY(30px);
 }
 to{
  opacity:1;
  transform:translateY(0);
 }
}
```

### Media Queries

The layout becomes responsive for tablets and mobile devices.

Breakpoints used:

```
768px
480px
```

---

# How to Run the Project

1. Download or clone the repository

```
git clone https://github.com/yourusername/bella-vista-restaurant.git
```

2. Open the project folder.

3. Open the `index.html` file in any web browser.

Example:

```
Double click index.html
```

Or open using VS Code Live Server.

---

# Future Improvements

Possible enhancements for this project:

 Add JavaScript for form validation
 Add menu filtering
 Add image gallery
 Connect reservation form to backend
 Add Google Maps location
 Improve mobile navigation with hamburger menu

---

# Author

Gajanan Jadhav

Background:

 Digital Marketing Professional (6+ years experience)
 Learning Web Development and Full Stack Development


