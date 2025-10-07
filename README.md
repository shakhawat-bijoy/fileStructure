# Dream Holidays - Travel Booking Platform

A comprehensive travel booking platform built with the MERN stack (MongoDB, Express.js, React, Node.js) that enables users to search and book tours, hotels, and flights with integrated payment gateways.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [File Count Summary](#file-count-summary)
- [Setup Instructions](#setup-instructions)
- [Environment Variables](#environment-variables)
- [Development Order](#development-order)
- [Features](#features)
- [Best Practices](#best-practices)

## 🎯 Project Overview

Dream Holidays is a full-stack travel booking application that provides:
- Tour package browsing and booking
- Hotel search and reservations
- Flight search integration (Amadeus API)
- User authentication and profiles
- Review and rating system
- Payment gateway integration (Bkash, SSLCommerz)
- Admin dashboard for management
- Reward points system

## 🛠 Tech Stack

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB
- **Authentication:** JWT (JSON Web Tokens)
- **File Upload:** Multer
- **Cloud Storage:** Cloudinary
- **Email:** Nodemailer
- **Payment Gateways:** Bkash, SSLCommerz
- **Flight API:** Amadeus

### Frontend
- **Framework:** React 18
- **Build Tool:** Vite
- **State Management:** Redux Toolkit
- **Routing:** React Router v6
- **Styling:** Tailwind CSS
- **HTTP Client:** Axios
- **UI Components:** Custom components


## 📁 Project Structure

```
dream-holidays/
│
├── server/                                 # Backend (Node.js/Express)
│   ├── config/
│   │   └── db.js                          # MongoDB connection
│   │
│   ├── controllers/
│   │   ├── authController.js              # Authentication logic
│   │   ├── tourController.js              # Tour operations
│   │   ├── hotelController.js             # Hotel operations
│   │   ├── bookingController.js           # Booking operations
│   │   ├── reviewController.js            # Review operations
│   │   ├── flightController.js            # Flight search operations
│   │   └── userController.js              # User profile operations
│   │
│   ├── models/
│   │   ├── User.js                        # User schema
│   │   ├── Tour.js                        # Tour schema
│   │   ├── Hotel.js                       # Hotel schema
│   │   ├── Booking.js                     # Booking schema
│   │   └── Review.js                      # Review schema
│   │
│   ├── routes/
│   │   ├── auth.js                        # Auth routes
│   │   ├── tours.js                       # Tour routes
│   │   ├── hotels.js                      # Hotel routes
│   │   ├── bookings.js                    # Booking routes
│   │   ├── reviews.js                     # Review routes
│   │   ├── flights.js                     # Flight routes
│   │   └── users.js                       # User routes
│   │
│   ├── middleware/
│   │   ├── auth.js                        # JWT authentication middleware
│   │   ├── errorHandler.js                # Global error handler
│   │   └── upload.js                      # File upload middleware (multer)
│   │
│   ├── services/
│   │   ├── flightService.js               # Amadeus API integration
│   │   ├── bkashService.js                # Bkash payment gateway
│   │   ├── sslcommerzService.js           # SSLCommerz payment gateway
│   │   └── emailService.js                # Email service (nodemailer)
│   │
│   ├── utils/
│   │   ├── sendEmail.js                   # Email utility
│   │   ├── generateToken.js               # JWT token generator
│   │   └── cloudinary.js                  # Cloudinary config
│   │
│   ├── .env                               # Environment variables
│   ├── .env.example                       # Environment variables template
│   ├── .gitignore                         # Git ignore file
│   ├── server.js                          # Entry point
│   ├── package.json                       # Dependencies
│   └── package-lock.json
│
├── client/                                # Frontend (React/Vite)
│   ├── public/
│   │   ├── images/                        # Static images
│   │   │   ├── logo.png
│   │   │   └── placeholder.jpg
│   │   └── favicon.ico
│   │
│   ├── src/
│   │   ├── app/
│   │   │   └── store.js                   # Redux store configuration
│   │   │
│   │   ├── features/                      # Redux slices
│   │   │   ├── auth/
│   │   │   │   ├── authSlice.js           # Auth state management
│   │   │   │   └── authService.js         # Auth API calls
│   │   │   │
│   │   │   ├── tours/
│   │   │   │   ├── tourSlice.js           # Tour state management
│   │   │   │   └── tourService.js         # Tour API calls
│   │   │   │
│   │   │   ├── hotels/
│   │   │   │   ├── hotelSlice.js          # Hotel state management
│   │   │   │   └── hotelService.js        # Hotel API calls
│   │   │   │
│   │   │   ├── flights/
│   │   │   │   ├── flightSlice.js         # Flight state management
│   │   │   │   └── flightService.js       # Flight API calls
│   │   │   │
│   │   │   ├── bookings/
│   │   │   │   ├── bookingSlice.js        # Booking state management
│   │   │   │   └── bookingService.js      # Booking API calls
│   │   │   │
│   │   │   └── reviews/
│   │   │       ├── reviewSlice.js         # Review state management
│   │   │       └── reviewService.js       # Review API calls
│   │   │
│   │   ├── components/
│   │   │   ├── common/                    # Reusable components
│   │   │   │   ├── Navbar.jsx
│   │   │   │   ├── Footer.jsx
│   │   │   │   ├── Button.jsx
│   │   │   │   ├── Card.jsx
│   │   │   │   ├── Loading.jsx
│   │   │   │   ├── Modal.jsx
│   │   │   │   ├── Pagination.jsx
│   │   │   │   └── SearchBar.jsx
│   │   │   │
│   │   │   ├── home/                      # Home page components
│   │   │   │   ├── Hero.jsx
│   │   │   │   ├── SearchBar.jsx
│   │   │   │   ├── FeaturedDeals.jsx
│   │   │   │   ├── PopularDestinations.jsx
│   │   │   │   ├── Testimonials.jsx
│   │   │   │   └── Newsletter.jsx
│   │   │   │
│   │   │   ├── tours/                     # Tour components
│   │   │   │   ├── TourList.jsx
│   │   │   │   ├── TourCard.jsx
│   │   │   │   ├── TourDetail.jsx
│   │   │   │   ├── TourFilter.jsx
│   │   │   │   ├── TourSearch.jsx
│   │   │   │   └── TourGallery.jsx
│   │   │   │
│   │   │   ├── hotels/                    # Hotel components
│   │   │   │   ├── HotelList.jsx
│   │   │   │   ├── HotelCard.jsx
│   │   │   │   ├── HotelDetail.jsx
│   │   │   │   ├── HotelFilter.jsx
│   │   │   │   ├── RoomCard.jsx
│   │   │   │   └── HotelAmenities.jsx
│   │   │   │
│   │   │   ├── flights/                   # Flight components
│   │   │   │   ├── FlightSearchForm.jsx
│   │   │   │   ├── FlightCard.jsx
│   │   │   │   ├── FlightList.jsx
│   │   │   │   ├── FlightFilter.jsx
│   │   │   │   └── AirportSearch.jsx
│   │   │   │
│   │   │   ├── booking/                   # Booking components
│   │   │   │   ├── BookingForm.jsx
│   │   │   │   ├── DateSelector.jsx
│   │   │   │   ├── GuestSelector.jsx
│   │   │   │   ├── PaymentForm.jsx
│   │   │   │   ├── BookingSummary.jsx
│   │   │   │   ├── GuestInfoForm.jsx
│   │   │   │   └── BookingConfirmation.jsx
│   │   │   │
│   │   │   ├── dashboard/                 # Dashboard components
│   │   │   │   ├── DashboardSidebar.jsx
│   │   │   │   ├── DashboardOverview.jsx
│   │   │   │   ├── BookingHistory.jsx
│   │   │   │   ├── BookingCard.jsx
│   │   │   │   ├── RewardPoints.jsx
│   │   │   │   ├── ProfileSettings.jsx
│   │   │   │   └── StatCard.jsx
│   │   │   │
│   │   │   ├── reviews/                   # Review components
│   │   │   │   ├── ReviewList.jsx
│   │   │   │   ├── ReviewCard.jsx
│   │   │   │   ├── ReviewForm.jsx
│   │   │   │   ├── RatingStars.jsx
│   │   │   │   └── ReviewStats.jsx
│   │   │   │
│   │   │   └── admin/                     # Admin components
│   │   │       ├── AdminSidebar.jsx
│   │   │       ├── AdminDashboard.jsx
│   │   │       ├── ManageTours.jsx
│   │   │       ├── ManageHotels.jsx
│   │   │       ├── ManageBookings.jsx
│   │   │       ├── ManageUsers.jsx
│   │   │       ├── Analytics.jsx
│   │   │       └── TourForm.jsx
│   │   │
│   │   ├── pages/                         # Page components
│   │   │   ├── Home.jsx
│   │   │   ├── Tours.jsx
│   │   │   ├── TourDetails.jsx
│   │   │   ├── Hotels.jsx
│   │   │   ├── HotelDetails.jsx
│   │   │   ├── Flights.jsx
│   │   │   ├── Booking.jsx
│   │   │   ├── BookingConfirmation.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── ForgotPassword.jsx
│   │   │   ├── ResetPassword.jsx
│   │   │   ├── VisaInfo.jsx
│   │   │   ├── Contact.jsx
│   │   │   ├── About.jsx
│   │   │   ├── PrivacyPolicy.jsx
│   │   │   ├── TermsConditions.jsx
│   │   │   └── NotFound.jsx
│   │   │
│   │   ├── routes/
│   │   │   ├── AppRoutes.jsx              # Main routing
│   │   │   ├── PrivateRoute.jsx           # Protected route wrapper
│   │   │   └── AdminRoute.jsx             # Admin route wrapper
│   │   │
│   │   ├── hooks/                         # Custom hooks
│   │   │   ├── useAuth.js
│   │   │   ├── useBooking.js
│   │   │   ├── useSearch.js
│   │   │   ├── useDebounce.js
│   │   │   └── useLocalStorage.js
│   │   │
│   │   ├── utils/                         # Utility functions
│   │   │   ├── api.js                     # Axios instance
│   │   │   ├── helpers.js                 # Helper functions
│   │   │   ├── validators.js              # Validation functions
│   │   │   ├── formatters.js              # Format functions (date, price)
│   │   │   ├── constants.js               # Constants
│   │   │   └── cn.js                      # Class name utility
│   │   │
│   │   ├── assets/                        # Static assets
│   │   │   ├── images/
│   │   │   ├── icons/
│   │   │   └── fonts/
│   │   │
│   │   ├── styles/                        # Additional styles (if needed)
│   │   │   └── custom.css
│   │   │
│   │   ├── App.jsx                        # Main App component
│   │   ├── main.jsx                       # Entry point
│   │   └── index.css                      # Global styles (Tailwind)
│   │
│   ├── .env                               # Environment variables
│   ├── .env.example                       # Environment template
│   ├── .env.production                    # Production env
│   ├── .gitignore                         # Git ignore
│   ├── index.html                         # HTML entry point
│   ├── vite.config.js                     # Vite configuration
│   ├── tailwind.config.js                 # Tailwind configuration
│   ├── postcss.config.js                  # PostCSS configuration
│   ├── package.json                       # Dependencies
│   ├── package-lock.json
│   └── README.md                          # Frontend documentation
│
├── .gitignore                             # Root gitignore
└── README.md                              # Project documentation
```

## 📊 File Count Summary

### Backend (server/) - 28 files
- **Config (1):** Database connection
- **Controllers (7):** Business logic handlers
- **Models (5):** Database schemas
- **Routes (7):** API endpoints
- **Middleware (3):** Authentication, error handling, file upload
- **Services (4):** Third-party integrations
- **Utils (3):** Helper utilities
- **Root files (5):** server.js, package.json, .env, etc.

### Frontend (client/) - 80+ files
- **Redux (12):** Store + 6 feature slices with services
- **Components (45+):**
  - Common (9): Reusable UI components
  - Home (6): Landing page sections
  - Tours (7): Tour browsing & details
  - Hotels (7): Hotel browsing & details
  - Flights (5): Flight search & results
  - Booking (8): Booking flow
  - Dashboard (8): User dashboard
  - Reviews (5): Review system
  - Admin (9): Admin panel
- **Pages (17):** Main page components
- **Routes (3):** Routing configuration
- **Hooks (5):** Custom React hooks
- **Utils (6):** Helper functions
- **Root files (10):** App.jsx, main.jsx, configs, etc.

**TOTAL: 108+ files**

## 🚀 Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn
- Git

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd dream-holidays
   ```

2. **Install backend dependencies**
   ```bash
   cd server
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Start the backend server**
   ```bash
   npm run dev
   ```

### Frontend Setup

1. **Install frontend dependencies**
   ```bash
   cd client
   npm install
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

## 🔐 Environment Variables

### Backend (.env)
```env
NODE_ENV=development
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRE=30d

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Email
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
EMAIL_FROM=noreply@dreamholidays.com

# Payment Gateways
BKASH_APP_KEY=your_bkash_app_key
BKASH_APP_SECRET=your_bkash_app_secret
BKASH_USERNAME=your_bkash_username
BKASH_PASSWORD=your_bkash_password
BKASH_BASE_URL=https://checkout.sandbox.bka.sh/v1.2.0-beta

SSLCOMMERZ_STORE_ID=your_store_id
SSLCOMMERZ_STORE_PASSWORD=your_store_password
SSLCOMMERZ_IS_LIVE=false

# Amadeus API
AMADEUS_API_KEY=your_amadeus_api_key
AMADEUS_API_SECRET=your_amadeus_api_secret
```

### Frontend (.env)
```env
VITE_API_URL=http://localhost:5000/api
VITE_GOOGLE_MAPS_API_KEY=your_google_maps_key (optional)
```

## 📝 Development Order

Follow this recommended order for building the application:

### Phase 1: Backend Foundation
1. Set up `package.json` and install dependencies
2. Create `.env` file with configurations
3. Set up `server.js` entry point
4. Configure database connection (`config/db.js`)

### Phase 2: Database Models
5. Create User model
6. Create Tour model
7. Create Hotel model
8. Create Booking model
9. Create Review model

### Phase 3: Middleware & Auth
10. Implement authentication middleware
11. Set up error handler
12. Configure file upload middleware

### Phase 4: Controllers & Routes
13. Build authentication controller and routes
14. Implement tour CRUD operations
15. Implement hotel CRUD operations
16. Create booking system
17. Add flight search integration

### Phase 5: Services Integration
18. Integrate Amadeus flight API
19. Set up Bkash payment gateway
20. Configure email service

### Phase 6: Frontend Foundation
21. Initialize Vite project
22. Configure Tailwind CSS
23. Set up Redux store
24. Create routing structure

### Phase 7: Core Features
25. Build authentication pages
26. Create home page
27. Implement tour browsing and details
28. Add flight search functionality
29. Build booking flow
30. Create user dashboard

### Phase 8: Advanced Features
31. Implement review system
32. Add admin panel
33. Create analytics dashboard
34. Polish UI/UX Design

## ✨ Features

### User Features
- User registration and authentication
- Browse tours with filters and search
- Hotel search and booking
- Flight search integration
- Booking management
- Review and rating system
- Reward points program
- Profile management

### Admin Features
- Dashboard with analytics
- Tour management (CRUD)
- Hotel management (CRUD)
- Booking management
- User management
- Revenue tracking

### Payment Integration
- Bkash payment gateway
- SSLCommerz payment gateway
- Secure payment processing
- Booking confirmation emails

### Technical Features
- JWT authentication
- Image upload to Cloudinary
- Email notifications
- Responsive design
- Redux state management
- Protected routes
- Error handling

## 📚 Best Practices

### Naming Conventions
- **Components:** PascalCase (e.g., `TourCard.jsx`)
- **Utilities:** camelCase (e.g., `authService.js`)
- **Routes:** kebab-case (e.g., `/api/tours`)
- **Constants:** UPPER_SNAKE_CASE (e.g., `API_URL`)

### Code Organization
- Keep components small and focused (Single Responsibility Principle)
- Use custom hooks for reusable logic
- Implement proper error handling
- Write meaningful commit messages
- Add comments for complex logic
- Use ESLint and Prettier for code quality

### Security
- Never commit `.env` files
- Use environment variables for sensitive data
- Implement proper authentication and authorization
- Sanitize user inputs
- Use HTTPS in production
- Implement rate limiting
- Validate data on both client and server

### Performance
- Implement pagination for large datasets
- Optimize images (lazy loading, compression)
- Use React.memo for expensive components
- Implement debouncing for search inputs
- Cache API responses where appropriate
- Minimize bundle size

## 🔧 Optional Enhancements

### Backend
- `server/tests/` - Unit & integration tests
- `server/seeds/` - Database seeders
- `server/logs/` - Application logs
- `server/uploads/` - Temporary file uploads

### Frontend
- `client/src/contexts/` - React Context (alternative to Redux)
- `client/src/types/` - TypeScript types
- `client/src/tests/` - Component tests
- `client/public/locales/` - i18n translations

## 🛠 Additional Tools (Optional)

- **Testing:** Jest, React Testing Library
- **Linting:** ESLint, Prettier
- **Version Control:** Git, GitHub
- **Containerization:** Docker, Docker Compose
- **CI/CD:** GitHub Actions
- **Error Tracking:** Sentry
- **Process Management:** PM2
- **Reverse Proxy:** Nginx

## 📄 License

This project is licensed under the MIT License.

## 👥 Contributing

Contributions are welcome! Please follow these steps:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a pull request

## 📧 Contact

For questions or support, please contact the development team.

---

**Happy Coding! ✈️🏨🎉**