# Grumming Backend

Express.js API server for salon appointment booking.

## 🚀 Quick Start

```bash
cd backend
npm install
cp .env.example .env
# Fill in your environment variables
npm run dev
```

Server runs on `http://localhost:3001`

## 📁 Project Structure

```
backend/
├── src/
│   ├── config/          # Configuration files
│   ├── controllers/      # Route controllers
│   ├── middleware/       # Express middleware
│   ├── models/          # Mongoose schemas
│   ├── routes/          # API routes
│   ├── services/        # Business logic
│   ├── utils/           # Utility functions
│   ├── validators/      # Input validation
│   └── index.ts         # Entry point
├── .env.example         # Environment variables template
└── package.json
```

## 🔑 API Endpoints

### Authentication
- `POST /api/auth/send-otp` - Send OTP
- `POST /api/auth/verify-otp` - Verify OTP
- `POST /api/auth/logout` - Logout
- `GET /api/auth/profile` - Get profile
- `PUT /api/auth/profile` - Update profile

### Salons
- `GET /api/salons` - List salons
- `GET /api/salons/:id` - Get salon details
- `GET /api/salons/:id/services` - Get services
- `GET /api/salons/:id/stylists` - Get stylists
- `GET /api/salons/:id/availability` - Get slots

### Appointments
- `POST /api/appointments` - Book appointment
- `GET /api/appointments` - List appointments
- `GET /api/appointments/:id` - Get appointment
- `PUT /api/appointments/:id` - Update appointment
- `DELETE /api/appointments/:id` - Cancel appointment

### Payments
- `POST /api/payments/create-order` - Create order
- `POST /api/payments/verify-payment` - Verify payment
- `GET /api/payments/history` - Payment history

## 🛠️ Development

```bash
# Run dev server with auto-reload
npm run dev

# Build TypeScript
npm run build

# Start production
npm start

# Run tests
npm test

# Lint code
npm run lint

# Seed database
npm run seed
```

## 🗄️ Database

MongoDB Atlas connection string in `.env`:
```
MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/grumming
```

## 🔐 Environment Variables

See `.env.example` for all required variables.

## 🚀 Deployment

Deploy to Microsoft Azure:
```bash
az webapp up --name grumming-api --resource-group grumming-rg
```
