# First REST API

## About the Project

An educational REST API for managing products. It supports creating, reading, updating and deleting products through HTTP endpoints. Spring Data JPA stores products in an H2 in-memory database, and Swagger UI provides an interface for exploring the API.

## Technologies Used

- Java 21
- Spring Boot 4.2.0 (declared in `pom.xml`)
- Spring Web MVC
- Spring Data JPA and Hibernate
- H2 Database
- springdoc-openapi 3.2.1
- Maven and Maven Wrapper

## Features

- Create, list, find, update and delete products.
- Generate product IDs through JPA.
- Separate controller, service, repository and mapping responsibilities.
- Return a JSON error message when a product is not found.
- Explore endpoints in Swagger UI and inspect data using H2 Console.

## Project Structure

The Maven project is inside the `FirstRestAPI` directory.

```text
FirstRestAPI/
├── src/main/java/pl/edu/vistula/FirstRestAPI/
│   ├── FirstRestApiApplication.java
│   ├── product/
│   │   ├── api/          # Controller, requests and responses
│   │   ├── domain/       # Product entity
│   │   ├── repository/   # JPA repository
│   │   ├── service/      # Product operations
│   │   └── support/      # Mapper and exception handling
│   └── shared/           # Error response
├── src/main/resources/application.properties
├── src/test/
├── pom.xml
├── mvnw
└── mvnw.cmd
```

## How to Run

Install JDK 21 and set `JAVA_HOME` to its installation directory. The first run requires internet access to download Maven and dependencies.

From the repository root, run in PowerShell.

```powershell
cd FirstRestAPI
.\mvnw.cmd spring-boot:run
```

On Linux or macOS, enter `FirstRestAPI` and run `./mvnw spring-boot:run`. In IntelliJ IDEA, open `FirstRestAPI/pom.xml`, select JDK 21 and run `FirstRestApiApplication`.

The default port is 8080. Press Ctrl+C to stop the application. Run tests with `.\mvnw.cmd test` from the Maven project directory.

## REST API Endpoints

| Method | Path | Action | Success |
| --- | --- | --- | --- |
| POST | `/api/v1/products` | Create a product | 201 |
| GET | `/api/v1/products` | List products | 200 |
| GET | `/api/v1/products/{id}` | Find a product | 200 |
| PUT | `/api/v1/products/{id}` | Update a product | 200 |
| DELETE | `/api/v1/products/{id}` | Delete a product | 204 |

GET by ID, PUT and DELETE return 404 when the product does not exist. An empty product list is returned as `[]`.

### Example Requests

Send POST with `Content-Type: application/json`.

```json
{"name":"MacBook"}
```

Example response

```json
{"id":1,"name":"MacBook"}
```

Use the ID returned by POST for subsequent requests. To update that product, send PUT to `/api/v1/products/1` with

```json
{"id":1,"name":"iPhone"}
```

The URL ID selects the product. The mapper changes its name. A missing product can return

```json
{"message":"Product with 1 not found"}
```

## Swagger UI

With the application running, open [Swagger UI](http://localhost:8080/swagger-ui/index.html). Select an operation, click **Try it out**, enter any required values and click **Execute**. The OpenAPI document is available at [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs).

## Database Configuration

The application uses `jdbc:h2:mem:testdb` with Hibernate schema update and SQL logging enabled. Data is held in memory and is lost when the application stops.

Open [H2 Console](http://localhost:8080/console/) and use driver `org.h2.Driver`, JDBC URL `jdbc:h2:mem:testdb`, user `sa` and an empty password. To view products, run

```sql
SELECT * FROM PRODUCTS;
```

## Screenshots and Use Cases

### Swagger UI

The available product operations are listed in Swagger UI.

![Swagger UI](FirstRestAPI/src/main/resources/screenshots/swagger.png)

### Create a product

The POST response shows the created product.

![Create a product](FirstRestAPI/src/main/resources/screenshots/post.png)

### List products

GET returns the product collection.

![List products](FirstRestAPI/src/main/resources/screenshots/get-all.png)

### Find by ID

GET retrieves a product using its ID.

![Find by ID](FirstRestAPI/src/main/resources/screenshots/get-by-id.png)

### Update a product

PUT changes the product name.

![Update a product](FirstRestAPI/src/main/resources/screenshots/put.png)

### Delete a product

DELETE removes a product.

![Delete a product](FirstRestAPI/src/main/resources/screenshots/delete.png)

### Missing product

A subsequent GET for a missing ID returns 404.

![Missing product](FirstRestAPI/src/main/resources/screenshots/not-found.png)

### H2 Console

The products table can be inspected with SQL.

![H2 Console](FirstRestAPI/src/main/resources/screenshots/h2-products.png)

## Learning Outcomes

- Build CRUD endpoints with Spring MVC.
- Use JPA entities and Spring Data repositories.
- Map request and response objects through a service layer.
- Handle missing products with a controller advice.
- Explore the API with Swagger UI and inspect records in H2 Console.
