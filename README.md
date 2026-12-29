# Product Hub — Spring Boot + FakeStore API

An independently structured Spring Boot REST backend for local product management, with a separate read-only integration to [FakeStore API](https://fakestoreapi.com/). Local CRUD data is persisted in an H2 database using Spring Data JPA; external FakeStore data is fetched live and is not mixed with local records.

## Technology
- Java 17+
- Spring Boot 3.4.5, Spring Web, Spring Data JPA, Bean Validation
- H2 in-memory database
- RestClient for FakeStore integration
- JUnit 5 / Spring Boot Test

## Run locally

Prerequisites: JDK 17+ and Maven 3.9+.

```bash
mvn clean test
mvn spring-boot:run
```

The API starts at `http://localhost:8080`. H2 console: `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:mem:producthub`, username `sa`, blank password).

## Local product API

Base path: `/api/products`

| Method | Endpoint | Success status | Purpose |
|---|---|---:|---|
| POST | `/api/products` | 201 Created | Create a product |
| GET | `/api/products?page=0&size=10&sortBy=id&direction=asc` | 200 OK | Paginated list |
| GET | `/api/products/{id}` | 200 OK | Get one product |
| GET | `/api/products/search?keyword=phone&category=electronics&minPrice=100&maxPrice=5000` | 200 OK | Filter products by keyword, category, and price range |
| PUT | `/api/products/{id}` | 200 OK | Replace editable product fields |
| DELETE | `/api/products/{id}` | 204 No Content | Delete a product |

Allowed sort fields: `id`, `title`, `price`, `category`. Page is zero-based; size must be 1–100. Invalid page/size/sort values return 400. Search filters are optional; keyword matches title or description, category matching is case-insensitive, and price bounds are inclusive.

### Example POST/PUT JSON

```json
{
  "title": "Wireless Mechanical Keyboard",
  "price": 2499.00,
  "category": "electronics",
  "description": "Compact keyboard with tactile switches and USB-C connectivity.",
  "imageUrl": "https://example.com/keyboard.jpg"
}
```

Validation rules: title/category/description are required and length-limited; price must be greater than zero and have at most two decimal places; imageUrl is optional but, when supplied, must use HTTP or HTTPS.

## FakeStore integration (external GET endpoints)

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/fakestore/products` | Fetch the external FakeStore product list |
| GET | `/api/fakestore/products/{id}` | Fetch one external FakeStore product |

These endpoints call `https://fakestoreapi.com`. They require internet access. FakeStore is a demo API; its write operations are not used for local CRUD persistence.

## Error responses

All errors are normalized by `GlobalExceptionHandler` (`@RestControllerAdvice`). Examples:

- `400 Bad Request`: validation or invalid pagination/sorting parameters.
- `404 Not Found`: local product ID does not exist.
- `502 Bad Gateway`: FakeStore cannot be reached or returns an error.
- `500 Internal Server Error`: unexpected server-side failure.

Example validation error:

```json
{
  "timestamp": "2026-12-29T10:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Request validation failed",
  "path": "/api/products",
  "validationErrors": { "title": "Title is required" }
}
```

## Postman

Import `postman/Product-Hub.postman_collection.json` into Postman. The collection includes create, list, get-by-id, update, delete, invalid-input, missing-ID, and FakeStore GET requests. Set `baseUrl` to `http://localhost:8080`. The create request stores the returned product ID in the collection variable `productId` for subsequent requests. Run the collection in order; run DELETE last because it removes the created record.

## Design overview

`controller → service → repository → H2/JPA` is the local persistence path. `FakeStoreClient` is an isolated external API adapter. Request/response DTOs keep validation and API contracts separate from the JPA entity. `GlobalExceptionHandler` centralizes consistent HTTP error payloads.

## Notes for submission

- Run `mvn clean test` and capture the successful test/build output before submitting.
- Start the app and run the included Postman collection; capture screenshots of successful and error responses if your evaluator requests evidence.
- Verify locally with `mvn clean test` and `mvn spring-boot:run`. Maven was not available in the editing environment, so automated tests could not be executed here.
- To publish: create an empty GitHub repository, then run the commands below from this directory.

```bash
git init
git add .
git commit -m "Build Product Hub Spring Boot API"
git branch -M main
git remote add origin https://github.com/<your-username>/product-hub.git
git push -u origin main
```
