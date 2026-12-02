# Mierea Casei: Full E-commerce Application

A full e-commerce application for a fictional Romanian honey and bee products brand, built as a portfolio project. It includes a customer storefront, user authentication and an admin panel.

**Live demo:** [miereacasei.ro](https://www.miereacasei.ro)

> Demo project. Products and prices are fictional. For legal reasons, order placement is intentionally disabled in the live version, so no real orders are completed, no payments are processed and nothing is shipped. The complete order flow is implemented and working.

## Preview

![Home page](public/screenshots/home.png)
![Products page](public/screenshots/products.png)
![Admin panel](public/screenshots/admin.png)

## Features

**Storefront**
- Product catalog, product pages and shopping cart
- Full order flow, from cart to order confirmation
- Order confirmation emails sent to the customer
- Responsive layout for mobile and desktop

**Authentication**
- Sign in with Google
- User account page

**Admin panel**
- Dedicated admin page for managing the store
- Add and manage products
- [Add only if true: "view orders", "edit or delete products", "manage stock"]

**Other**
- Legal pages: Terms and Conditions, Privacy Policy, Cookies Policy, Delivery and Returns
- Optimized images with `next/image`

## Tech Stack

- Next.js (App Router)
- React.js
- JavaScript
- Tailwind CSS
- Google authentication: [library, e.g. NextAuth / Firebase Auth]
- Database: [e.g. Firebase / Supabase / MongoDB]
- Email service: [e.g. Resend / Nodemailer / EmailJS]
- Deployed on Vercel

## Getting Started

```bash
git clone https://github.com/dnc0298/mierea-casei.git
cd mierea-casei
npm install
npm run dev
```

Create a `.env.local` file with the required environment variables (see `.env.example`), then open [http://localhost:3000](http://localhost:3000).

## What I Learned

- Building a complete e-commerce flow: catalog, cart, checkout and order confirmation
- Implementing authentication with Google
- Building an admin panel for managing products
- Sending transactional emails
- Structuring a multi-page application with the Next.js App Router
- Deploying to Vercel with a custom domain

## Author

**Adrian-Daniel Cheța**
Junior Front-End Developer | [Portfolio](https://behance.net/chetadaniel) | [GitHub](https://github.com/dnc0298)
