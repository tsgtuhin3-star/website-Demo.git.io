# Tuhin Enterprise | E-Commerce Storefront

A modern, responsive e-commerce storefront built using **HTML5, CSS3, and Vanilla JavaScript**. This project demonstrates essential e-commerce frontend functionality, including product browsing, filtering, shopping cart management, wishlist, profile preview, and a simulated checkout experience.

## Live Demo

**[Visit Tuhin Enterprise – Live Website](https://website-demo-git-io.netlify.app/)**

## Source Code

**[View GitHub Repository](https://github.com/tsgtuhin3-star/website-Demo.git.io)**

## Key Features

- **Product Catalog:** Browse products through an organized storefront.
- **Product Filtering:** Filter products using available catalog options.
- **Shopping Cart:** Add, remove, and manage products in the cart.
- **Wishlist Management:** Save products for future reference.
- **Profile Preview:** View a sample user profile.
- **Sample Checkout:** Experience a simulated checkout workflow.
- **Local Data Persistence:** Store cart, wishlist, profile, and sample order information using browser Local Storage.
- **Dynamic Product Images:** Retrieve product images from Wikimedia Commons with source links and attribution where available.
- **Responsive Interface:** Designed for different screen sizes.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and markup |
| CSS3 | Styling, responsive layouts, and animations |
| JavaScript | Frontend logic and interactions |
| Browser Local Storage | Client-side data persistence |
| Wikimedia Commons | Product image retrieval |

## Project Structure

```text
website-Demo/
│
├── index.html
├── style.css
├── app.js
│
├── dist/
│   └── app.dev.js
│
└── README.md
```

## Getting Started

### Prerequisites

- A modern web browser.
- Internet connection for external product image retrieval.

No Node.js installation, package manager, or build process is required.

### Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/tsgtuhin3-star/website-Demo.git.io
   ```

2. Navigate to the project directory:

   ```bash
   cd website-Demo.git.io
   ```

3. Open `index.html` in your browser.

Alternatively, visit the live demo to explore the storefront directly.

## Data Storage and Architecture

This project follows a browser-based frontend architecture.

- Storefront interactions run entirely in the browser.
- Cart, wishlist, profile, and sample orders use browser Local Storage.
- Stored data is specific to the browser and device.
- Product images are retrieved from Wikimedia Commons when required.

## Project Limitations

This is a frontend demonstration project, not a production-ready e-commerce application.

- No backend server or database.
- No authentication system or admin dashboard.
- No server-side product or order management APIs.
- No real payment gateway integration.
- No actual order processing or delivery management.
- Product prices, ratings, reviews, and specifications are sample data.
- Customer data is not synchronized across devices or browsers.

The checkout functionality is simulated and does not transmit customer details or process payments.

## Future Improvements

- Backend integration and database management.
- Secure user authentication and authorization.
- Admin dashboard and product management.
- Real payment gateway integration.
- Order tracking and management.
- Server-side product and inventory APIs.

## Author

**Tuhin**

GitHub: [@tsgtuhin3-star](https://github.com/tsgtuhin3-star)

---

*Developed as a frontend development project to explore and implement modern e-commerce interface functionality using core web technologies.*
