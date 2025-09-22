# AromaLuxe E-commerce Frontend

## Overview
AromaLuxe is a modern, responsive e-commerce frontend built with React 19, TypeScript, and Material-UI. This application provides a comprehensive shopping experience with separate interfaces for customers, sellers, and administrators.

## Technology Stack
- **Frontend Framework**: React 19.1.1
- **Language**: TypeScript 4.9.5
- **UI Library**: Material-UI (MUI) 7.3.2
- **Styling**: Tailwind CSS 3.4.17, Styled Components 6.1.19
- **State Management**: Redux Toolkit 2.9.0
- **Routing**: React Router DOM 7.8.2
- **HTTP Client**: Axios 1.12.2
- **Form Handling**: Formik 2.4.6 with Yup validation
- **Build Tool**: Create React App 5.0.1

## Key Features

### Customer Features
- **User Authentication**: Login/Register with JWT
- **Product Browsing**: Category-based product filtering
- **Product Search**: Advanced search with filters
- **Shopping Cart**: Add/remove items, quantity management
- **Wishlist**: Save favorite products
- **Order Management**: Order history, tracking, cancellation
- **Account Management**: Profile, addresses, order history
- **Checkout Process**: Secure checkout with address selection
- **Payment Integration**: Payment success/failure handling
- **Product Reviews**: View and submit product reviews

### Seller Features
- **Seller Dashboard**: Analytics and overview
- **Product Management**: Add, edit, delete products
- **Order Management**: View and process orders
- **Inventory Management**: Track product quantities
- **Payment Tracking**: Transaction history and payments
- **Profile Management**: Seller account settings

### Admin Features
- **Admin Dashboard**: Platform analytics
- **Seller Management**: Approve/manage sellers
- **Coupon Management**: Create and manage discount coupons
- **Deal Management**: Create promotional deals
- **Category Management**: Manage product categories
- **Content Management**: Home page content control

## Project Structure
```
src/
├── admin/                    # Admin-specific components
│   ├── components/          # Admin UI components
│   └── Pages/              # Admin pages
├── customer/               # Customer-specific components
│   ├── components/         # Customer UI components
│   ├── pages/             # Customer pages
│   └── Wishlist/          # Wishlist functionality
├── seller/                 # Seller-specific components
│   ├── components/         # Seller UI components
│   └── pages/             # Seller pages
├── component/              # Shared components
├── config/                 # API configuration
├── data/                   # Static data and categories
├── Routes/                 # Route definitions
├── State/                  # Redux store and slices
├── Theme/                  # Material-UI theme configuration
├── types/                  # TypeScript type definitions
└── Util/                   # Utility functions
```

## State Management
The application uses Redux Toolkit for state management with the following slices:
- **authSlice**: User authentication state
- **cartSlice**: Shopping cart management
- **orderSlice**: Order management
- **wishlistSlice**: Wishlist functionality
- **productSlice**: Product data management
- **sellerSlice**: Seller-specific state
- **adminSlice**: Admin functionality state
- **customerSlice**: Customer-specific state

## Key Components

### Customer Interface
- **Navbar**: Main navigation with search and cart
- **Home**: Product showcases, deals, categories
- **Product**: Product listing with filters
- **ProductDetails**: Detailed product view
- **Cart**: Shopping cart management
- **Checkout**: Order completion process
- **Account**: User profile and order history

### Seller Interface
- **SellerDashboard**: Analytics and overview
- **AddProduct**: Product creation form
- **Products**: Product management table
- **Orders**: Order processing interface
- **Payment**: Transaction tracking

### Admin Interface
- **AdminDashboard**: Platform overview
- **SellersTable**: Seller management
- **Coupon**: Coupon management
- **Deal**: Deal management
- **Category Management**: Category administration

## API Integration
- **Base URL**: `http://localhost:5454`
- **Authentication**: JWT token-based
- **HTTP Client**: Axios with interceptors
- **Error Handling**: Centralized error management

## Styling and Theming
- **Primary Color**: #00927c (Teal)
- **Secondary Color**: #EAF0F1 (Light Gray)
- **Responsive Design**: Mobile-first approach
- **Component Library**: Material-UI components
- **Custom Styling**: Tailwind CSS utilities

## Form Handling
- **Formik**: Form state management
- **Yup**: Schema validation
- **Validation**: Client-side and server-side validation
- **Error Display**: User-friendly error messages

## Routing
- **Customer Routes**: `/`, `/products`, `/cart`, `/checkout`, etc.
- **Seller Routes**: `/seller/*` (protected)
- **Admin Routes**: `/admin/*` (protected)
- **Authentication Routes**: `/login`, `/register`

## Development Scripts
```bash
# Install dependencies
npm install

# Start development server
npm start

# Build for production
npm run build

# Run tests
npm test

# Eject from Create React App
npm run eject
```

## Environment Setup
1. **Node.js**: Version 16 or higher
2. **npm**: Version 8 or higher
3. **Backend API**: Spring Boot application running on port 5454

## Installation and Setup
1. Clone the repository
2. Install dependencies: `npm install`
3. Start the backend API server
4. Start the development server: `npm start`
5. Open `http://localhost:3000` in your browser

## Build and Deployment
1. **Development Build**: `npm run build`
2. **Production Build**: Optimized for production
3. **Static Files**: Served from `build/` directory
4. **Environment Variables**: Configure API endpoints

## Key Features Implementation

### Shopping Cart
- Add/remove products
- Quantity management
- Price calculations
- Persistent storage

### Product Filtering
- Category-based filtering
- Price range filtering
- Brand filtering
- Color filtering
- Discount filtering

### Order Management
- Order creation
- Order tracking
- Order history
- Order cancellation

### Responsive Design
- Mobile-first approach
- Tablet and desktop optimization
- Touch-friendly interfaces
- Adaptive layouts

## Performance Optimizations
- **Code Splitting**: Route-based code splitting
- **Lazy Loading**: Component lazy loading
- **Image Optimization**: Optimized product images
- **Bundle Optimization**: Webpack optimization

## Security Features
- **JWT Authentication**: Secure token-based auth
- **Route Protection**: Protected routes for authenticated users
- **Input Validation**: Client and server-side validation
- **XSS Protection**: Sanitized user inputs

## Testing
- **Unit Tests**: Component testing with React Testing Library
- **Integration Tests**: API integration testing
- **E2E Tests**: End-to-end testing capabilities

## Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing
1. Follow React and TypeScript best practices
2. Use Material-UI components consistently
3. Write meaningful component names
4. Add proper TypeScript types
5. Test components thoroughly

## License
This project is part of the AromaLuxe e-commerce platform.