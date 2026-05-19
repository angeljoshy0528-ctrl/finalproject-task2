# First REST API Spring

A RESTful API built with **Java 17** and **Spring Boot** as part of the
Vistula University Spring Framework course.

## Technologies Used

- Java 17
- Spring Boot 3.2.5
- Spring Data JPA
- H2 In-Memory Database
- Swagger UI (OpenAPI 3.0)
- Maven

---

## How to Run the Application

### Prerequisites
- Java 17 installed
- IntelliJ IDEA (or any Java IDE)
- Maven

### Steps
1. Clone the repository:

---

## API Endpoints

Base URL: `http://localhost:8080/api/v1/products`

| Method | URL | Description | Status Code |
|--------|-----|-------------|-------------|
| POST | `/api/v1/products` | Create a new product | 201 Created |
| GET | `/api/v1/products` | Get all products | 200 OK |
| GET | `/api/v1/products/{id}` | Get product by ID | 200 OK |
| PUT | `/api/v1/products/{id}` | Update a product | 200 OK |
| DELETE | `/api/v1/products/{id}` | Delete a product | 204 No Content |

---

## Testing the API

You can test the API using:
- **Swagger UI:** `http://localhost:8080/swagger-ui/index.html`
- **Postman**
- **Browser** (for GET requests only)

---

## Use Cases with Screenshots

### 1. Create a Product — POST

**Request:**
- Method: `POST`
- URL: `http://localhost:8080/api/v1/products`
- Body (JSON):
```json
{
  "name": "First product"
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "name": "First product"
}
```

![Create Product](screenshots/post-create-product.png)

---

### 2. Get All Products — GET

**Request:**
- Method: `GET`
- URL: `http://localhost:8080/api/v1/products`

**Response (200 OK):**
```json
[
  { "id": 1, "name": "First product" },
  { "id": 2, "name": "Second product" },
  { "id": 3, "name": "Third product" }
]
```

![Get All Products](screenshots/get-all-products.png)

---

### 3. Get Product by ID — GET

**Request:**
- Method: `GET`
- URL: `http://localhost:8080/api/v1/products/1`

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "First product"
}
```

![Get Product By ID](screenshots/get-product-by-id.png)

---

### 4. Update a Product — PUT

**Request:**
- Method: `PUT`
- URL: `http://localhost:8080/api/v1/products/1`
- Body (JSON):
```json
{
  "name": "First product UPDATED"
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "First product UPDATED"
}
```

![Update Product](screenshots/put-update-product.png)

---

### 5. Delete a Product — DELETE

**Request:**
- Method: `DELETE`
- URL: `http://localhost:8080/api/v1/products/3`

**Response: 204 No Content**
(No body returned — means deleted successfully)

![Delete Product](screenshots/delete-product.png)

---

### 6. H2 Database Console

The H2 in-memory database console is available at:
`http://localhost:8080/console`

- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: *(leave empty)*

Run this SQL query to see all products:
```sql
SELECT * FROM PRODUCTS;
```

![H2 Console](screenshots/h2-console.png)

---

### 7. Swagger UI

Full API documentation available at:
`http://localhost:8080/swagger-ui/index.html`

![Swagger UI](screenshots/swagger-ui.png)

---

## Database Configuration

Located in `src/main/resources/application.properties`:

```properties
spring.h2.console.enabled=true
spring.h2.console.path=/console
spring.datasource.url=jdbc:h2:mem:testdb
logging.level.org.hibernate.SQL=DEBUG
```

---

## Author

- **Your Name**
- Vistula University
- Spring Framework Course 2026