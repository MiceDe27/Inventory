# Inventory Frontend

Simple static frontend for the Inventory (Food & Beverage) project.

This README covers:
- How to run the frontend locally
- How the frontend connects to your backend
- Endpoints the frontend expects
- Troubleshooting (CORS, 404s, ObjectId cast errors)
- Quick backend route examples (Express + Mongo style)

---

## Run locally (static)
The frontend is static HTML/CSS/JS. To serve it locally (recommended for correct fetch behavior):

PowerShell (from project folder `d:\4B\Project\F&B\Frontend`):

```powershell
cd 'd:\4B\Project\F&B\Frontend'
python -m http.server 5500
# open http://localhost:5500/index.html
```

You can use any static server (VS Code Live Server, http-server, etc.).

## Where to configure backend URL
The frontend uses a single base constant in `script.js`:

```js
const API_BASE = "https://inventory-store-nine.vercel.app";
```

If your API uses path prefixes (e.g. `/api`), you can change `API_BASE` or update the specific fetch paths in `script.js`.

## Endpoints the frontend expects
The UI currently calls these endpoints (relative to `API_BASE`):

- Products
  - GET `/products` → list of products
  - POST `/products` → create product (body: { sku, name, price, stock })
  - PUT `/products/:id` → update product
  - DELETE `/products/:id` → delete product
- Suppliers (your API uses `/supplies`)
  - GET `/supplies` → list of suppliers
  - POST `/supplies` → create supplier (body: { name, contact })
  - PUT `/supplies/:id` → update supplier
  - DELETE `/supplies/:id` → delete supplier
- Orders
  - GET `/orders` → list of orders
  - POST `/orders` → create order (body: { items, supplierId, status })
  - PUT `/orders/:id` → update order
  - DELETE `/orders/:id` → delete order

Notes:
- The frontend populates lists (products, supplies, orders) by calling the list endpoints. For edit flows, it prefers to use the cached list data to pre-fill forms because some backends may not implement GET `/resource/:id`. If your backend provides GET `/resource/:id`, the frontend will attempt it as a fallback.

## Common errors & fixes
- HTTP 400 duplicate key (E11000 duplicate key error):
  - Cause: form submitted with a duplicate SKU or placeholder value (e.g., the placeholder text "SKU" was sent). Fix: Enter a unique SKU; client-side validation is present to block empty values.
- Cast to ObjectId failed for value "...":
  - Cause: Orders were submitted with a product identifier that is not a valid MongoDB ObjectId (often because the product input was a free-text placeholder). Fix: Select products from the dropdown (the UI now populates product selects with actual product IDs). If your API expects a different id shape, update UI to send the expected identifier.
- Cannot GET /resource/:id (HTTP 404 returning an HTML page):
  - Cause: your backend does not implement GET for a single resource path. The frontend attempts to fetch `/products/:id`, `/supplies/:id`, and `/orders/:id` only as a fallback — it uses the list data (cache) first. To fully support per-id fetches, add GET routes on the backend for those endpoints.
- CORS errors in browser console:
  - Fix: Enable CORS on the backend for the origin where you serve the frontend (or serve frontend from same origin as API). Example using Express + `cors` middleware:

```js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors()); // allow all origins (for development)
app.use(express.json());
```

## Debugging tips
- Open DevTools (F12) → Network tab. Reload the page and inspect failing requests. Look at response body, status code and response headers.
- For object-render issues (you see `[object Object]` in table cells), inspect the JSON from GET `/orders` — items/supplier may be returned as nested objects; the frontend formatting helpers attempt to pick `.name` or `.sku` fields but can be tuned to your exact response shape.
- To quickly check an endpoint from the machine running the frontend, use curl or PowerShell `Invoke-RestMethod`:

```powershell
# curl (PowerShell or WSL)
curl https://inventory-store-nine.vercel.app/supplies

# PowerShell
Invoke-RestMethod 'https://inventory-store-nine.vercel.app/supplies'
```

## Example backend route (Express + Mongoose) — GET by id
If you want the frontend fallback to work smoothly, add GET `/products/:id`, GET `/supplies/:id`, GET `/orders/:id`. Example for Express + Mongoose:

```js
// products route example
app.get('/products/:id', async (req, res) => {
  try {
    const p = await Product.findById(req.params.id).lean();
    if (!p) return res.status(404).json({ message: 'Not found' });
    res.json(p);
  } catch (err) {
    res.status(500).json({ message: err.message });
  }
});
```

Repeat similarly for supplies and orders.

## Frontend details & behaviors
- File: `script.js` — primary place to change API paths, validation, and UI wiring.
- The frontend uses caches for products, suppliers, and orders (populated from the list endpoints) so edit operations can pre-fill forms without requiring `/resource/:id` endpoints.
- Orders table now shows an `ID` column (first column). When the backend returns the created order object (or the ID), the UI attempts to show it in the alert and cache.

## Next steps I can help with
- Add more robust order editing (support multiple item rows full round-trip).
- Add copy-to-clipboard for IDs or a detail view for orders/products.
- Add tests or a small build script to run the frontend with a dev server.

---

If you want, I can now:
- Update the README with any exact endpoint shapes your backend returns (paste a sample JSON for an order), or
- Add a small section with example `curl` commands for your specific backend responses.

File created: `d:\4B\Project\F&B\Frontend\README.md`
