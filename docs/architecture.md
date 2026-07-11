# Architecture

## Overview
A classic MERN split. The React client is a separate app that talks to the
Express API over HTTP/JSON. MongoDB stores all data. Auth is stateless via
JWT — the client stores the token and sends it in the Authorization header.

    Browser (React, :5173)  --HTTP/JSON-->  Express API (:5000)  -->  MongoDB

## Backend structure (server/src)
- `config/`      db connection, env loading
- `models/`      Mongoose schemas (see docs/data-models.md)
- `routes/`      URL -> controller wiring (thin)
- `controllers/` request/response handling, calls services
- `services/`    business logic
- `middleware/`  auth (JWT verify), error handler, validation

## Frontend structure (client/src)
- `pages/`       route-level screens (Home, Product, Cart, Checkout, Admin)
- `components/`  reusable UI pieces
- `api/`         all backend calls live here (one file per resource)
- `context/`     AuthContext, CartContext
- `hooks/`       custom hooks

## API surface (v1)
- POST   /api/auth/register
- POST   /api/auth/login
- GET    /api/products            (list + filter by brand/gender/notes)
- GET    /api/products/:id
- POST   /api/products            (admin only)
- PUT    /api/products/:id        (admin only)
- DELETE /api/products/:id        (admin only)
- GET    /api/cart                (auth)
- POST   /api/cart/items          (auth)
- DELETE /api/cart/items/:id      (auth)
- POST   /api/orders              (auth) — create order from cart
- GET    /api/orders              (auth) — my orders
- GET    /api/orders/all          (admin only)

## Build order (vertical slices)
1. Auth (register/login + JWT middleware)
2. Product catalog (model + list/detail API + browse UI)
3. Admin product CRUD
4. Cart
5. Checkout + orders
6. Payments (Stripe test mode)
