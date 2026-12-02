# Veedu Vadagaiku (வீடு வாடகைக்கு)

> **Chennai's Dedicated Rental Marketplace for Houses & Commercial Shops**

A complete, production-ready rental marketplace web application connecting tenants with verified property owners across Chennai. Built with a clean, decoupled architecture ready to be converted into an Android/iOS app via Capacitor without re-architecting the core code.

---

## Table of Contents
1. [Architecture & Tech Stack](#architecture--tech-stack)
2. [Project Structure](#project-structure)
3. [Environment Variables](#environment-variables)
4. [Database Setup & Migrations](#database-setup--migrations)
5. [Local Development Instructions](#local-development-instructions)
6. [Production Deployment Instructions](#production-deployment-instructions)
7. [Admin Account Creation](#admin-account-creation)
8. [Razorpay Payment Gateway Setup](#razorpay-payment-gateway-setup)
9. [Cloudinary Image Storage Configuration](#cloudinary-image-storage-configuration)
10. [Firebase OTP & Google Auth Setup](#firebase-otp--google-auth-setup)
11. [Testing Checklist](#testing-checklist)
12. [Future Mobile App Conversion (Capacitor)](#future-mobile-app-conversion-capacitor)

---

## 1. Architecture & Tech Stack

### Frontend
- **Framework**: React 18 + Vite + TypeScript
- **Styling**: Tailwind CSS (Mobile-first responsive real estate theme)
- **State Management**: Zustand (Auth, Local persistence)
- **Data Fetching / Cache**: TanStack React Query v5
- **Routing**: React Router DOM v6 (35 dedicated routes)
- **Forms**: React Hook Form + Zod
- **Image Uploads**: react-dropzone
- **Notifications**: react-hot-toast
- **SEO**: react-helmet-async with Open Graph tags
- **Auth SDK**: Firebase JS SDK (reCAPTCHA Phone OTP + Google OAuth)

### Backend
- **Runtime**: Node.js + Express + TypeScript
- **Database / ORM**: PostgreSQL via Prisma ORM
- **Authentication**: Firebase Admin SDK (token verification) + JWT session cookies/Bearer tokens
- **Payment Processing**: Razorpay (Server-side HMAC-SHA256 signature verification + Webhook capture)
- **Cloud Storage**: Cloudinary (Automatic resizing, optimization, and secure asset management)
- **Security**: Helmet, CORS, Express-Rate-Limit (Auth & Upload limiters), Zod input sanitization

---

## 2. Project Structure

```
veeduvadagaiku-web/
├── package.json                   # Root monorepo scripts
├── README.md                      # Comprehensive documentation
├── backend/                       # Express + Prisma API
│   ├── .env.example
│   ├── package.json
│   ├── tsconfig.json
│   ├── nodemon.json
│   ├── prisma/
│   │   ├── schema.prisma          # PostgreSQL Schema (Users, Owners, Properties, Payments, etc.)
│   │   └── seed.ts                # Database Seeder (Listing plans & defaults)
│   └── src/
│       ├── server.ts              # Server startup & graceful shutdown
│       ├── app.ts                 # Express configuration, CORS, rate limits
│       ├── config/
│       │   ├── database.ts        # Prisma client singleton
│       │   ├── firebase.ts        # Firebase Admin SDK init
│       │   ├── cloudinary.ts      # Cloudinary image client
│       │   └── razorpay.ts        # Razorpay payment client
│       ├── controllers/           # Route logic (Auth, Properties, Payments, Admin, etc.)
│       ├── middleware/            # Auth, AdminAuth, OwnerAuth, Upload, ErrorHandler
│       ├── routes/                # Express API routes
│       ├── utils/                 # JWT, Response helpers, Validators, Chennai Localities
│       └── types/                 # TypeScript interfaces
│
└── frontend/                      # React 18 + Vite App
    ├── .env.example
    ├── package.json
    ├── vite.config.ts
    ├── tailwind.config.js
    ├── index.html
    └── src/
        ├── App.tsx                # Master routing (35 pages)
        ├── main.tsx               # Bootstrap & Providers
        ├── config/firebase.ts     # Firebase Client SDK
        ├── lib/                   # Axios client & TanStack Query client
        ├── store/authStore.ts     # Zustand auth store with localStorage
        ├── hooks/                 # Custom hooks (useAuth, useProperties, useFavourites, etc.)
        ├── services/              # API Client Services
        ├── components/
        │   ├── common/            # Navbar, Footer, Loader, ConfirmDialog, EmptyState
        │   ├── property/          # PropertyCard, PropertyGrid, PropertyFilters, Gallery, Uploader
        │   ├── auth/              # PhoneOTPForm, GoogleSignInButton
        │   └── dashboard/         # StatCard, DashboardSidebar
        ├── layouts/               # PublicLayout, UserLayout, OwnerLayout, AdminLayout
        └── pages/
            ├── public/            # Home, Search, Houses, Shops, Details, Login, Register, Terms, Privacy
            ├── user/              # UserDashboard, Profile, Favourites, Enquiries
            ├── owner/             # OwnerDashboard, Properties, Add, Edit, Plans, Payment, Result
            └── admin/             # AdminLogin, Dashboard, Users, Owners, Properties, Pending, Payments, Plans
```

  ```
