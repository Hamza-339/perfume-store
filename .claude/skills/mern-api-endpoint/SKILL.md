---
name: mern-api-endpoint
description: How to build a new REST API endpoint in this project the right way. Use this skill whenever you add or change a backend endpoint, route, controller, service, or Mongoose model in server/ — even if the user just says "add an API for X" without mentioning these words.
---

# Building an API endpoint

Follow this exact pattern for every new endpoint so the backend stays
consistent. Layering is: route -> controller -> service -> model.

## Steps

1. Model (server/src/models/): if a new resource, create a Mongoose schema
   matching docs/data-models.md. Use integer cents for money.

2. Service (server/src/services/): pure business logic. No req/res here.
   Functions take plain arguments and return data or throw an Error.

3. Controller (server/src/controllers/): reads req, calls the service,
   sends the response. Always this shape:
   - success: `res.json({ success: true, data })`
   - handled error: `res.status(code).json({ success: false, error: msg })`
   - wrap in try/catch and pass unexpected errors to next(err).

4. Route (server/src/routes/): wire the URL to the controller. Keep it thin.
   Add auth middleware for protected routes, admin middleware for admin-only.

5. Register the route in server/src/index.js (e.g. app.use('/api/x', xRoutes)).

## Rules

- Validate input in the controller before calling the service. Reject bad
  input with 400 and a clear error message.
- Never trust the client for price, role, or userId — read userId from the
  verified JWT, not the request body.
- Return the same { success, data?, error? } shape everywhere.
- After building, give an example curl command to test it.

## Minimal example (a controller)

```js
// controllers/productController.js
import * as productService from '../services/productService.js';

export async function getProducts(req, res, next) {
  try {
    const products = await productService.list(req.query);
    res.json({ success: true, data: products });
  } catch (err) {
    next(err);
  }
}
```
