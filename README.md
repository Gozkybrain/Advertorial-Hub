# Advertorial Hub: Fullstack Software with Next.js

Advertorial Hub is a sleek and fully responsive fullstack application built with Next.js 14 using the App Router. It combines both frontend and backend into a single unified project, offering a modern platform where users can create stores, list products, and sell to shoppers. The system provides user authentication, subscription plans, Paystack-powered payments, product and store management, and an analytics dashboard, all under one integrated platform.

---

## Project Overview

Advertorial Hub allows sellers to open their own store and list products for shoppers to buy. Shoppers can browse stores and products without an account, or log in for a personalized experience. Sellers choose from multiple subscription plans to gain different levels of access to products, images, videos, and ads. Admins have full control over user management, product approvals, and analytics.

Previously, the system used a standalone Express backend. All backend logic has now been fully migrated into the Next.js API routes, simplifying deployment, reducing maintenance, and allowing for tighter integration between frontend and backend.

Key capabilities include user authentication, secure data management, product listings, storefronts, subscription plan handling, and integration with Paystack for payments.

---

## Core Features

### User Authentication

- Users can register, log in, and manage their profiles securely.
- Passwords are hashed and user sessions are maintained with JWT for authentication.
- Forgot password and reset password flows are fully implemented.
- Users can verify accounts via email links.
- Shopping is open to everyone. You do not need an account to browse stores or place an order as a guest.

### User Data Management

- User profiles store first and last names, email, profile picture, phone number, gender, plan information, product count, and ad count.
- Admins can view all users, edit any profile, and delete accounts if needed.

### Product Management

- Sellers can add products to their store with a title, description, price, images, and stock quantity.
- Products support multiple images (up to 5 depending on plan) and a single video for higher-tier plans.
- Products go through review before they appear publicly. While pending, shoppers cannot see or buy them.
- Sellers can edit and delete their own products, while admins can manage all products.
- Sellers can update prices at any time and mark products as out of stock when inventory runs out.
- Each product tracks purchases, including buyer details and order status.

### Storefronts

- Every seller gets one store with a name, description, logo, and banner.
- Store pages display all approved products in one place.
- Shoppers can browse any store without logging in.
- Store owners can update their store details anytime.

### Guest Shopping

- Shoppers can place orders without creating an account.
- Guest orders are linked to a unique guest ID based on the shopper's name and phone number.
- Guests can view and manage their orders through a guest cart page.
- Guest orders appear in the store's sales just like orders from logged-in users.

### Advertisement Management

- Sellers can promote products as ads to specific platforms.
- Targeting options include age range, gender, country, and state.
- Users can view their own ads, while all approved ads are publicly viewable.
- Admins can approve, reject, or edit ads.
- Ads integrate with user subscription plans.

### Subscription Plans

Users can choose from the following plans:

- **Personal Plan (Free)**
  - 3 products, 1 image per product
  - No ads
  - No videos

- **Starter Plan (₦5,000 per month)**
  - 7 products, up to 2 images per product
  - 1 ad per month
  - No videos

- **Business Plan (₦30,000 per month)**
  - 15 products, up to 3 images per product
  - 3 ads per month
  - No videos

- **Team Plan (₦50,000 per month)**
  - Unlimited products, up to 5 images per product
  - 5 ads per month
  - Videos allowed

All plans include email support. Users can upgrade at any time. Subscription plans are verified using Paystack payments. Admins can manually change plans or user roles without payment verification.

---

### Security

- Passwords are hashed using bcrypt.
- Authentication is token-based via JWT.
- Sensitive routes require Bearer token authorization.
- Payment references are verified and cannot be reused.

### Frontend Features

- Built entirely in Next.js 14 with React 18.
- Responsive layout optimized for both desktop and mobile devices.
- Uses React hooks and Context API for state management.
- Product gallery and interactive components improve shopper engagement.
- Handles API requests efficiently using `/api/*` endpoints.

### Backend Features

- Backend APIs are fully integrated with Next.js.
- MongoDB with Mongoose is used for database management.
- Multer handles file uploads for images and videos.
- Nodemailer is used for sending emails for verification and password resets.
- Paystack SDK handles subscription payments and verification.
- Admin endpoints provide analytics, product approval, and role management.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend Framework | Next.js 14 (React 18) |
| Styling | CSS |
| State Management | React Hooks & Context |
| HTTP Requests | Fetch API |
| Backend Communication | Next.js API Routes (Migrated from Express) |
| Payments | Paystack Inline SDK |
| Database | MongoDB |
| Authentication | JWT & bcrypt |
| File Uploads | Multer |
| Email Service | Nodemailer |
| API Testing | Postman |

---

## Key Advantages

- Single unified fullstack solution without maintaining separate backend and frontend repositories.
- Flexible subscription plans that allow both casual sellers and large teams to scale.
- Guest shopping lets anyone buy without creating an account.
- Ad management and promotion built directly into the platform.
- Secure authentication and data handling ensures user safety.
- Responsive design ensures accessibility on all devices.
- Full admin control over users, products, ads, and analytics.

---

## Ideal Users

- Individual creators looking to sell products online.
- Small businesses seeking to reach an online audience.
- Marketing teams managing multiple products and ads.
- Agencies needing analytics, ad management, and store operations.

---

## Summary

Advertorial Hub is a modern, all-in-one platform for selling products online. It allows users to register, open a store, list products, create and manage ads, subscribe to paid plans, track analytics, and fulfill orders from both logged-in and guest shoppers. Admins have full oversight of the platform, enabling effective user management and content control.

The platform leverages the latest Next.js features with full backend integration, responsive frontend design, secure authentication, and Paystack-powered payments, making it a complete solution for individual creators, small businesses, and marketing teams alike.
