# Backend API - LAZ MKU Melati

Node.js + Express + TypeScript backend for LAZ MKU Melati platform.

## Features

- User Authentication & Authorization
- Campaign Management
- Donation Processing
- Beneficiary Management
- Financial Tracking & Reporting
- Payment Gateway Integration
- Role-Based Access Control

## Tech Stack

- Node.js 18+
- Express.js / Fastify
- TypeScript
- MySQL with Sequelize ORM
- JWT Authentication
- Midtrans Payment Gateway

## Getting Started

```bash
# Install dependencies
npm install

# Setup environment
cp .env.example .env

# Run migrations
npm run migrate

# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## Project Structure

```
src/
├── controllers/      # Request handlers
├── models/          # Database models
├── routes/          # API routes
├── middleware/      # Custom middleware
├── utils/           # Utility functions
├── types/           # TypeScript types
└── app.ts          # Express app setup
```

## API Routes

- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/campaigns` - List campaigns
- `POST /api/donations` - Create donation
- `GET /api/reports/financial` - Financial reports
- ... (more routes to be documented)

## Environment Variables

See `.env.example` for configuration template.

## Testing

```bash
npm run test
npm run test:coverage
```

## License

MIT
