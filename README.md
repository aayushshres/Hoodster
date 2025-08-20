# 🛍️Hoodster

Hoodster is a full-stack e-commerce platform built on the MERN stack. It features a comprehensive client-side for browsing and purchasing products and a dedicated admin panel for store management. The application is designed to be scalable and secure, with integrated payment gateways and user authentication.

![thumbnail](thumbnail/hoodsterthumbnail.png)

## ✨Features

- **MERN Stack:** Utilizes MongoDB, Express.js, React, and Node.js for a robust and modern architecture.
- **Dual Portals:** Separate client-facing frontend and an administrative backend for full control over the store.
- **User Management:** Allows users to sign up, log in, and manage their profiles.
- **Order Management:** Admins have the ability to track and update the status of orders.
- **Cloudinary Integration:** Uses Cloudinary for efficient and reliable cloud-based image and media storage.
- **Secure Payments:** Integrated payment gateways with Razorpay and Stripe to provide a seamless and secure checkout experience.

## 📁Project Structure

The project is divided into three main repositories, designed to be run as interconnected services:

- `client`: The client-side application where users can browse products, add items to their cart, and complete purchases.
- `server`: The central API and server logic, handling all data interactions and business processes.
- `admin`: The administrative dashboard for managing products, users, orders, and viewing sales analytics.

## 🚀How to Run Locally

**1. Clone the repository:**

```
git clone https://github.com/aayushshres/hoodster.git
```

**2. Install dependencies for each part:**
Navigate into each directory (`client`, `server`, `admin`) and run:

```
npm install
```

**3. Setup environment variables:**
Create a `.env` file in the `server`, `client` and `admin` directories. You will need to add your credentials for the database, Cloudinary, Razorpay, and Stripe.

```
#Add this to server .env
MONGODB_URI = ""
CLOUDINARY_API_KEY= ""
CLOUDINARY_SECRET_KEY= ""
CLOUDINARY_NAME= ""
JWT_SECRET= ""
ADMIN_EMAIL= ""
ADMIN_PASSWORD= ""
STRIPE_SECRET_KEY= ""
RAZORPAY_KEY_SECRET= ""
RAZORPAY_KEY_ID= ""
```

```
#Add this to client and admin .env
VITE_BACKEND_URL = "http://localhost:4000"
```

**4. Start the application**

- In the `server` directory, run the server:

```
npm start
```

- In the `client` and `admin` directories, start the clinet servers:

```
npm run dev
```

## 🤝Contribution

Contributions are welcome! If you find a bug or have an improvement, please open an issue or create a pull request.
