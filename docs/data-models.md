# Data models

These are the source of truth for the MongoDB collections. Update this file
before changing a schema. All money is stored as integer cents.

## User
- name: string, required
- email: string, required, unique, lowercase
- passwordHash: string, required
- role: "customer" | "admin", default "customer"
- createdAt: date

## Product (a perfume)
- name: string, required
- brand: string, required
- description: string
- gender: "men" | "women" | "unisex"
- scentNotes: { top: [string], heart: [string], base: [string] }
- sizes: [ { ml: number, priceCents: number, stock: number } ]
- images: [string]        // URLs
- category: string        // e.g. "Eau de Parfum"
- featured: boolean, default false
- ratingAvg: number, default 0
- createdAt: date

## Cart
- userId: ref User, required
- items: [ { productId: ref Product, ml: number, qty: number } ]
- updatedAt: date

## Order
- userId: ref User, required
- items: [ { productId: ref Product, name: string, ml: number,
             qty: number, priceCents: number } ]  // snapshot at purchase
- totalCents: number, required
- status: "pending" | "paid" | "shipped" | "delivered" | "cancelled"
- shippingAddress: { line1, line2, city, state, postalCode, country }
- paymentStatus: "unpaid" | "paid" | "refunded"
- createdAt: date
