# ðŸš BlueShell â€“ E-Commerce Platform

A modern full-stack e-commerce platform featuring a customer storefront and an admin dashboard, built with **Node.js, Express.js, MongoDB and JavaScript**.

<p align="center">
  <a href="https://blue-shell-main-mhix.vercel.app/"><strong>ðŸŒ Live Demo</strong></a> Â·
  <a href="https://github.com/KaviArasu37/BlueShell"><strong>ðŸ’» GitHub Repository</strong></a>
</p>

## ðŸ“Œ About the Project

BlueShell is a team-developed e-commerce web application designed to provide a seamless online shopping experience. It includes a customer-facing storefront and an administrative dashboard for managing products, orders and customer-related operations.

## âœ¨ Key Features

- User Registration and Login
- JWT-Based Authentication
- Product Browsing and Shopping Experience
- Shopping Cart and Wishlist
- Guest Cart Migration After Login
- Admin Dashboard
- Razorpay Payment Integration
- Cash on Delivery (COD)
- Payment Webhook and Refund Handling
- User-Specific Data Management
- API Security and Rate Limiting

## ðŸ› ï¸ Tech Stack

| Category        | Technologies            |
| --------------- | ----------------------- |
| Frontend        | HTML5, CSS3, JavaScript |
| Styling         | Tailwind CSS            |
| Backend         | Node.js, Express.js     |
| Database        | MongoDB                 |
| Authentication  | JWT                     |
| Payment Gateway | Razorpay                |
| Testing         | Jest, Supertest         |
| Deployment      | Render                  |

## ðŸ“¸ Screenshots

| Home | Shop |
| --- | --- |
| ![BlueShell home page](docs/screenshots/home.png) | ![BlueShell shop page](docs/screenshots/shop.png) |

| Product Details | Cart |
| --- | --- |
| ![BlueShell product details](docs/screenshots/product-details.png) | ![BlueShell shopping cart](docs/screenshots/cart.png) |

## ðŸ›¡ï¸ Admin Dashboard

![BlueShell admin dashboard](docs/screenshots/admin-dashboard.png)

> The screenshot shows the Products view with account details masked. No customer, order or payment information is exposed.

The storefront and the admin dashboard share the same sign-in. When an account with the `admin` role logs in, an **Admin** link appears in the account navigation and opens the dashboard (available at `/admin` on the live deployment, or `frontend/admin-dashboard.html` locally).

The dashboard covers:

- Store overview and statistics
- Product, category and banner management
- Order management and status updates
- Payment verification and refund handling
- Customer, cart and wishlist views
- Store settings

Admin access is enforced on the server; non-admin users are redirected back to the account page.

## ðŸš€ Live Demo

Experience BlueShell here:

[https://blue-shell-main-mhix.vercel.app/](https://blue-shell-main-mhix.vercel.app/)

## âš™ï¸ Local Setup

### Prerequisites

- Node.js
- MongoDB
- Git

### Installation

```bash
git clone https://github.com/KaviArasu37/BlueShell.git
cd BlueShell
cd backend
npm install
```

Create your environment file:

```bash
cp .env.example .env
```

Configure your environment variables in `backend/.env` (MongoDB URI, JWT secret, admin seed credentials and optional Razorpay keys). See [`backend/.env.example`](backend/.env.example) for the full list.

Start the development server:

```bash
npm run dev
```

Application URL: [http://localhost:5000](http://localhost:5000)

**Important:** The `npm run seed` command drops all collections in the database specified by `MONGO_URI`. Never execute it against a shared or production database.

## ðŸ§ª Testing

Run the backend tests:

```bash
cd backend
npm test
```

Testing is implemented using Jest, Supertest and an in-memory MongoDB environment.

## ðŸ‘¥ Meet the Team

<table>
  <tr>
    <td align="center" width="25%">
      <img src="docs/team/hariharan.png" width="150" alt="Hariharan"><br>
      <strong>Hariharan</strong><br>
      <sub>Founder &amp; Engineering</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/team/kaviarasu.png" width="150" alt="Kaviarasu"><br>
      <strong>Kaviarasu</strong><br>
      <sub>Design Lead</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/team/danush.png" width="150" alt="Danush Kumar"><br>
      <strong>Danush Kumar</strong><br>
      <sub>Growth &amp; Partnerships</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/team/dhanush.png" width="150" alt="Dhanush"><br>
      <strong>Dhanush</strong><br>
      <sub>Customer Experience</sub>
    </td>
  </tr>
</table>

## ðŸ“š Documentation

- [Project Portfolio (PDF)](docs/BlueShell-Project-Portfolio.pdf) â€” 19-page visual walkthrough of the product, architecture and code
- [Payment Integration & Webhooks](docs/payments.md)
- [Authentication Architecture](docs/adr/0001-auth-bearer-jwt.md)
- [Pre-deployment Checks & Known Issues](docs/follow-ups.md)

## ðŸ” Security

- JWT-based authentication.
- Protected administrative endpoints.
- User-specific data access.
- Rate limiting on sign-in, registration and contact flows.
- Input, id, URL and dynamic HTML safety checks.

Never commit `.env` files, API keys, passwords or other sensitive credentials.

---

<p align="center">
  <strong>BlueShell â€“ Built Together, Designed for Better Shopping ðŸš</strong>
</p>


