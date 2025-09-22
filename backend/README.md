# AromaLuxe E-commerce Backend

## Overview
AromaLuxe is a comprehensive e-commerce platform backend built with Spring Boot 3.5.5 and Java 21. This backend provides RESTful APIs for a multi-vendor e-commerce platform supporting customers, sellers, and administrators.

## Technology Stack
- **Framework**: Spring Boot 3.5.5
- **Java Version**: 21
- **Database**: MySQL
- **Security**: Spring Security
- **ORM**: Spring Data JPA
- **Build Tool**: Maven
- **Development Tools**: Spring Boot DevTools, Lombok

## Key Features

### Authentication & Authorization
- JWT-based authentication
- Role-based access control (Customer, Seller, Admin)
- Secure password handling

### User Management
- Customer registration and profile management
- Seller onboarding and verification
- Admin user management
- Address management for users

### Product Management
- Multi-level category system
- Product CRUD operations
- Image upload and management
- Inventory tracking
- Product variants (size, color)

### Order Management
- Order creation and processing
- Order status tracking (Pending, Shipped, Delivered, Cancelled)
- Order history for customers and sellers
- Order cancellation functionality

### Payment Integration
- Payment processing
- Transaction management
- Payment success/failure handling

### Admin Features
- Seller management and approval
- Coupon and discount management
- Deal management
- Category management
- Home page content management

## Project Structure
```
src/
├── main/
│   ├── java/com/aromaluxe/aromaluxeco/
│   │   └── AromaluxecoApplication.java
│   └── resources/
│       ├── application.properties
│       ├── static/
│       └── templates/
└── test/
    └── java/com/aromaluxe/aromaluxeco/
```

## Dependencies
- `spring-boot-starter-data-jpa` - Database operations
- `spring-boot-starter-security` - Security framework
- `spring-boot-starter-web` - Web application framework
- `mysql-connector-j` - MySQL database driver
- `lombok` - Code generation
- `spring-boot-devtools` - Development tools

## Configuration
The application uses `application.properties` for configuration. Key configurations include:
- Database connection settings
- JWT secret configuration
- File upload settings
- CORS configuration

## API Endpoints

### Authentication
- `POST /auth/register` - User registration
- `POST /auth/login` - User login
- `POST /auth/seller/register` - Seller registration
- `POST /auth/seller/login` - Seller login

### Products
- `GET /api/products` - Get all products
- `GET /api/products/{id}` - Get product by ID
- `POST /api/products` - Create product (Seller)
- `PUT /api/products/{id}` - Update product (Seller)
- `DELETE /api/products/{id}` - Delete product (Seller)

### Orders
- `GET /api/orders` - Get user orders
- `POST /api/orders` - Create order
- `PUT /api/orders/{id}/status` - Update order status
- `DELETE /api/orders/{id}` - Cancel order

### Admin
- `GET /api/admin/sellers` - Get all sellers
- `PUT /api/admin/sellers/{id}/approve` - Approve seller
- `POST /api/admin/coupons` - Create coupon
- `GET /api/admin/coupons` - Get all coupons

## Database Schema
The application uses a relational database with the following main entities:
- Users (customers, sellers, admins)
- Products
- Categories
- Orders
- Order Items
- Addresses
- Coupons
- Deals

## Security Features
- JWT token-based authentication
- Password encryption
- Role-based authorization
- CORS configuration
- Input validation

## Running the Application

### Prerequisites
- Java 21 or higher
- Maven 3.6 or higher
- MySQL 8.0 or higher

### Setup
1. Clone the repository
2. Configure database connection in `application.properties`
3. Run MySQL database migrations
4. Build the project: `mvn clean install`
5. Run the application: `mvn spring-boot:run`

### Development
- The application runs on port 5454 by default
- Use Spring Boot DevTools for hot reloading
- Access the application at `http://localhost:5454`

## Testing
Run tests using: `mvn test`

## Deployment
The application can be deployed as a JAR file:
1. Build: `mvn clean package`
2. Run: `java -jar target/aromaluxeco-0.0.1-SNAPSHOT.jar`

## Contributing
1. Follow Java coding standards
2. Write unit tests for new features
3. Update documentation for API changes
4. Use meaningful commit messages

## License
This project is part of the AromaLuxe e-commerce platform.
