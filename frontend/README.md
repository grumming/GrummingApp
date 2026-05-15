# Grumming Frontend

Next.js + React web application for salon appointment booking.

## 🚀 Quick Start

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📁 Project Structure

```
frontend/
├── app/                    # Next.js 13+ App Router
│   ├── layout.tsx
│   ├── page.tsx
│   ├── (auth)/            # Auth routes
│   ├── (dashboard)/       # Dashboard routes
│   └── api/               # API routes
├── components/            # Reusable React components
│   ├── common/           # Common components (Header, Footer, etc.)
│   ├── auth/             # Auth components
│   └── salon/            # Salon-related components
├── lib/                  # Utility functions
│   ├── api.ts           # API client
│   ├── auth.ts          # Auth utilities
│   └── validators.ts    # Zod schemas
├── store/               # Zustand stores
├── hooks/               # Custom React hooks
├── styles/              # Global styles
└── public/              # Static assets
```

## 🔑 Key Pages

- `/` - Home
- `/auth/login` - OTP Login
- `/auth/signup` - OTP Signup
- `/dashboard` - User Dashboard
- `/salons` - Browse Salons
- `/appointments` - My Appointments

## 🛠️ Development

```bash
# Run dev server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Type checking
npm run type-check

# Linting
npm run lint
```
