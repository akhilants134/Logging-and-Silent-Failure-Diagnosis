# Monitor & Debug Log
**Engineer:** Akhilan
**Date:** May 25, 2026

## 1. Before (Initial State Observations)
- **Status:** No logs / silent failure
- **Observation:** Hitting the endpoint `GET /api/products` returned a status of `200` with an empty array `[]`. There were no logs, no errors, and no request logs printed on the server console or Render logs, making this a completely silent failure with no visibility.

## 2. Telemetry Added
- Installed `morgan` logging middleware.
- Configured environment-aware Morgan format in `src/server.js`: `'combined'` format for production (`NODE_ENV === 'production'`) and `'dev'` format for development.
- Added `console.error('Error:', err.message)` in all catch blocks (specifically inside the `getProducts` controller catch block and the database connection catch block) to expose internal application errors.

## 3. Morgan Log Line
Exact log line after adding Morgan:
```
GET /api/products 200 23.692 ms - 2
```
*Note: In production (combined format), this request log line is structured as:*
```
::ffff:127.0.0.1 - - [25/May/2026:08:04:59 +0000] "GET /api/products HTTP/1.1" 200 2 "-" "curl/7.85.0" 24ms
```
- **Key Observation:** The response size is `2` bytes, which corresponds exactly to an empty JSON array `[]`, showing that the endpoint successfully returned but without any data.

## 4. Root Cause
- **File:** [productController.js](file:///Users/Akhilan/Downloads/Project-Engineering-main/Milestone%2008/Monitor%20Your%20Deploy%20-%20Logging%20and%20Silent%20Failure%20Diagnosis/src/controllers/productController.js)
- **Line Number:** 6
- **Issue:**
  ```javascript
  const products = await Product.find({ category: req.query.category });
  ```
  When hitting `/api/products` without a category query parameter, `req.query.category` is `undefined`. Mongoose executes the query as `{ category: undefined }`. Since all documents in the database require a valid category (defined as one of `electronics`, `clothing`, or `books`), no products match the query `{ category: undefined }`. Thus, the database query successfully returns 0 documents, resulting in an empty array `[]` (2 bytes) with HTTP 200 status and zero errors.

## 5. The Fix
- **Description:** Updated the query object in the `getProducts` controller to only query by category if `req.query.category` is provided. If `req.query.category` is undefined/falsy, it falls back to an empty query `{}` to return all products.
- **Code Change:**
  ```javascript
  const query = req.query.category ? { category: req.query.category } : {};
  const products = await Product.find(query);
  ```

## 6. After Fix (Log Confirmation)
Exact log line after the fix:
```
GET /api/products 200 61.540 ms - 1964
```
*Note: In production (combined format), this request log line is structured as:*
```
::ffff:127.0.0.1 - - [25/May/2026:08:13:05 +0000] "GET /api/products HTTP/1.1" 200 1964 "-" "curl/7.85.0" 62ms
```
- **Key Observation:** The response size changed from `2` bytes to `1964` bytes. This confirms that the endpoint is successfully returning the full list of products instead of an empty array.

