# AromaLuxe E-commerce Platform

## Project Overview
AromaLuxe is a comprehensive full-stack e-commerce platform built with modern web technologies. The platform supports a multi-vendor marketplace with separate interfaces for customers, sellers, and administrators, providing a complete e-commerce solution.

## Architecture
This is a full-stack application consisting of:
- **Backend**: Spring Boot REST API (Port 5454)
- **Frontend**: React TypeScript SPA (Port 3000)
- **Database**: MySQL
- **Authentication**: JWT-based

## Technology Stack

### Backend Technologies
- **Framework**: Spring Boot 3.5.5
- **Language**: Java 21
- **Database**: MySQL
- **Security**: Spring Security with JWT
- **ORM**: Spring Data JPA
- **Build Tool**: Maven

### Frontend Technologies
- **Framework**: React 19.1.1
- **Language**: TypeScript 4.9.5
- **UI Library**: Material-UI (MUI) 7.3.2
- **Styling**: Tailwind CSS 3.4.17
- **State Management**: Redux Toolkit 2.9.0
- **Routing**: React Router DOM 7.8.2
- **HTTP Client**: Axios 1.12.2

## Project Structure
```
aromaluce exo web ap/
├── aromaluxeco/              # Spring Boot Backend
│   ├── src/main/java/       # Java source code
│   ├── src/main/resources/  # Configuration files
│   └── pom.xml              # Maven dependencies
└── ecommerce-react/         # React Frontend
    ├── src/                 # React source code
    ├── public/              # Static assets
    └── package.json         # Node dependencies
```

## Key Features

### Multi-Role System
1. **Customer Features**
   - Product browsing and search
   - Shopping cart and wishlist
   - Order management and tracking
   - User account management
   - Product reviews and ratings

2. **Seller Features**
   - Product management (CRUD)
   - Order processing
   - Inventory management
   - Payment tracking
   - Seller dashboard with analytics

3. **Admin Features**
   - Seller approval and management
   - Coupon and discount management
   - Deal management
   - Category management
   - Platform analytics

### Core Functionality
- **Authentication & Authorization**: JWT-based with role-based access
- **Product Management**: Multi-level categories, variants, inventory
- **Order Processing**: Complete order lifecycle management
- **Payment Integration**: Secure payment processing
- **Search & Filtering**: Advanced product search with multiple filters
- **Responsive Design**: Mobile-first, cross-device compatibility

## Getting Started

### Prerequisites
- Java 21 or higher
- Node.js 16 or higher
- MySQL 8.0 or higher
- Maven 3.6 or higher

### Backend Setup
1. Navigate to `aromaluxeco/` directory
2. Configure database connection in `application.properties`
3. Run database migrations
4. Build and run: `mvn spring-boot:run`
5. Backend will be available at `http://localhost:5454`

### Frontend Setup
1. Navigate to `ecommerce-react/` directory
2. Install dependencies: `npm install`
3. Start development server: `npm start`
4. Frontend will be available at `http://localhost:3000`

### Database Setup
1. Create MySQL database
2. Update connection string in `application.properties`
3. Run the application to create tables via JPA

## API Documentation

### Authentication Endpoints
- `POST /auth/register` - Customer registration
- `POST /auth/login` - Customer login
- `POST /auth/seller/register` - Seller registration
- `POST /auth/seller/login` - Seller login

### Product Endpoints
- `GET /api/products` - Get all products
- `GET /api/products/{id}` - Get product by ID
- `POST /api/products` - Create product (Seller)
- `PUT /api/products/{id}` - Update product (Seller)
- `DELETE /api/products/{id}` - Delete product (Seller)

### Order Endpoints
- `GET /api/orders` - Get user orders
- `POST /api/orders` - Create order
- `PUT /api/orders/{id}/status` - Update order status
- `DELETE /api/orders/{id}` - Cancel order

### Admin Endpoints
- `GET /api/admin/sellers` - Get all sellers
- `PUT /api/admin/sellers/{id}/approve` - Approve seller
- `POST /api/admin/coupons` - Create coupon
- `GET /api/admin/coupons` - Get all coupons

## Development Workflow

### Backend Development
1. Use Spring Boot DevTools for hot reloading
2. Follow Java coding standards
3. Write unit tests for new features
4. Use Lombok for boilerplate code reduction

### Frontend Development
1. Use TypeScript for type safety
2. Follow React best practices
3. Use Material-UI components consistently
4. Implement responsive design with Tailwind CSS

### State Management
- Redux Toolkit for global state
- Local state for component-specific data
- Async actions for API calls
- Proper error handling and loading states

## Security Features
- JWT token-based authentication
- Role-based authorization
- Password encryption
- CORS configuration
- Input validation and sanitization
- XSS protection

## Performance Optimizations
- **Backend**: Connection pooling, caching strategies
- **Frontend**: Code splitting, lazy loading, image optimization
- **Database**: Proper indexing, query optimization

## Testing
- **Backend**: JUnit tests for service and controller layers
- **Frontend**: React Testing Library for component testing
- **Integration**: API integration testing

## Deployment

### Backend Deployment
1. Build JAR: `mvn clean package`
2. Deploy JAR to server
3. Configure production database
4. Set environment variables

### Frontend Deployment
1. Build production: `npm run build`
2. Deploy `build/` directory to web server
3. Configure API endpoints for production

## Monitoring and Logging
- Application logging with Spring Boot
- Error tracking and monitoring
- Performance metrics
- User activity tracking

## Contributing Guidelines
1. Follow coding standards for each technology
2. Write comprehensive tests
3. Update documentation for new features
4. Use meaningful commit messages
5. Create feature branches for new development

## Future Enhancements
- Real-time notifications
- Advanced analytics dashboard
- Mobile app development
- Payment gateway integration
- Inventory management system
- Recommendation engine

## License
This project is part of the AromaLuxe e-commerce platform development.

## Support
For technical support or questions, please refer to the individual component README files or contact the development team.
