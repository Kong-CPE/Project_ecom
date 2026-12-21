# Project_ecom — Full-Stack E-Commerce Web Application

A full-stack e-commerce web application built with a **React + Vite + Tailwind CSS** frontend and a **Node.js + Express + Prisma (MySQL)** REST API backend, featuring JWT authentication, product & category management, shopping cart, Stripe checkout, Cloudinary image uploads, and an admin dashboard.

---

## ✨ Features

- **Authentication & Access Control**: User registration, login, JWT authentication (`authCheck` / `adminCheck`), password strength meter (`zxcvbn`), and email password reset (`nodemailer`).
- **Storefront & Shopping**: Product catalog, product detail views, category/subcategory filtering, price range slider, shopping cart (`zustand`), checkout, and order history.
- **Online Payments**: Stripe payment intent and checkout integration (`stripe`, `@stripe/react-stripe-js`).
- **Admin Dashboard**: Manage products, categories, orders, and users; upload product images via **Cloudinary**; track product price history (`ProductPriceHistory`) and admin audit logs (`AdminLog`).

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite, React Router, Tailwind CSS, Zustand, Axios, React Hook Form + Zod, Framer Motion, Lucide React |
| **Backend** | Node.js, Express 5, Prisma ORM, MySQL, JWT, bcryptjs, Nodemailer |
| **Services** | Stripe (Payments), Cloudinary (Image Storage) |

---

## 📁 Project Structure

```text
Project_ecom/
├── client/                 # React + Vite frontend
│   └── src/
│       ├── api/            # Axios API client modules
│       ├── components/     # Reusable UI components
│       ├── layouts/        # Page layouts
│       ├── pages/          # Storefront, Auth, User, and Admin pages
│       ├── routes/         # Route definitions & guards
│       └── store/          # Zustand state management
└── server/                 # Express + Prisma backend
    ├── config/             # Prisma client setup
    ├── controllers/        # Business logic handlers
    ├── middlewares/        # Auth & admin guards
    ├── prisma/             # Prisma schema & migrations
    ├── routes/             # REST API routes (mounted under /api)
    └── server.js           # Express entry point (port 5001)
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- MySQL database
- Cloudinary, Stripe, and SMTP email accounts (for media, payments, and password reset)

### 1. Clone the repository
```bash
git clone https://github.com/Kong-CPE/Project_ecom.git
cd Project_ecom
```

### 2. Backend Setup (`server/`)
```bash
cd server
npm install
```

Create a `server/.env` file with the following environment variables:
```env
DATABASE_URL="mysql://USER:PASSWORD@HOST:3306/DATABASE_NAME"
SECRET="your_jwt_secret"
EMAIL_USER="your_email@example.com"
EMAIL_PASS="your_email_app_password"
CLOUDINARY_CLOUD_NAME="your_cloud_name"
CLOUDINARY_API_KEY="your_api_key"
CLOUDINARY_API_SECRET="your_api_secret"
STRIPE_SECRET_KEY="sk_test_your_stripe_secret_key"
```

Run Prisma migrations and start the backend server (defaults to `http://localhost:5001`):
```bash
npx prisma generate
npx prisma migrate dev
npm start
```

### 3. Frontend Setup (`client/`)
```bash
cd ../client
npm install
```

Create a `client/.env` file:
```env
VITE_STRIPE_PK="pk_test_your_stripe_publishable_key"
```

Start the Vite development server (defaults to `http://localhost:5173`):
```bash
npm run dev
```

---

## 🗄️ Database Models (Prisma / MySQL)
`User`, `Product`, `ProductPriceHistory`, `Category`, `SubCategory`, `Image`, `Cart`, `ProductOnCart`, `Order`, `ProductOnOrder`, `AdminLog`

## 🔌 API Route Modules
All route files in `server/routes/` are dynamically mounted under `/api`:
- `auth` — Register, login, password reset
- `user` — User profile, cart, checkout
- `product` — Product CRUD, search, filtering, image uploads
- `category` — Category & subcategory management
- `order` — Order creation & history
- `stripe` — Stripe payment intents
- `admin` — Admin management & activity logs

---

## 📄 License
This project is licensed under the [MIT License](LICENSE).
