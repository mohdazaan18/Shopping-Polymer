# Shopping Polymer Project

## Directory Structure

```
/
├── index.html
├── mens_outerwear.html
├── ladies_outerwear.html
├── mens_tshirts.html
├── ladies_tshirts.html
├── cart.html
├── checkout.html
├── styles.css
│
└── images/
├── bg-top.svg
├── bg-bottom.svg
├── cart.svg
├── cross-icon.png
├── mens-outerwear/
├── ladies-outerwear/
├── mens-tshirts/
└── ladies-tshirts/
```

## HTML Files Overview

### 1. index.html  
Landing page of the application.  
Contains:
- Header with navigation
- Mobile hamburger menu
- Desktop navigation layout
- Category sections
- Links to product category pages

### each clothing html
Product listing page for men's t-shirts.  
Contains:
- Header and navigation
- Product grid layout
- Product images
- Product name and price

### cart.html  
Shopping cart page.  
Contains:
- Selected product details
- Product image
- Quantity selector
- Size information
- Price per item
- Total price
- Checkout button

### checkout.html  
Checkout and payment page.  
Contains:
- Account information form
- Shipping address form
- Optional billing address toggle
- Payment method inputs
- Order summary
- Place order button

## CSS

### styles.css  
Main stylesheet used across all pages.  
Includes:
- CSS reset
- Layout styles (Flexbox and Grid)
- Responsive media queries
- Navigation and sidebar styles
- Form styles with floating labels
- Button and component styling

## Images

### images/  
Contains all visual assets used in the project:
- Background illustrations
- Product images
- Icons (cart, close icon, etc.)
- Category-specific product folders
