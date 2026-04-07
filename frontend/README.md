# Frontend - LAZ MKU Melati Admin Dashboard

React + Next.js + TypeScript frontend for LAZ MKU Melati platform.

## Features

- Admin Dashboard
- Campaign Management UI
- Donor Analytics & Reports
- Beneficiary Management
- Financial Reports
- User Management
- Responsive Design
- Dark Mode Support

## Tech Stack

- React 18+
- Next.js 14+
- TypeScript
- Tailwind CSS
- Redux / Zustand (State Management)
- Axios (HTTP Client)
- Chart.js / Recharts (Visualizations)

## Getting Started

```bash
# Install dependencies
npm install

# Setup environment
cp .env.local.example .env.local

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
├── pages/           # Next.js pages & routes
├── components/      # Reusable React components
├── hooks/           # Custom React hooks
├── utils/           # Utility functions
├── styles/          # Global styles
├── types/           # TypeScript types
└── api/            # API integration layer
```

## Pages

- `/` - Dashboard
- `/campaigns` - Campaign Management
- `/donors` - Donor Management & Analytics
- `/beneficiaries` - Beneficiary Management
- `/reports` - Financial Reports
- `/settings` - Settings

## Environment Variables

See `.env.local.example` for configuration template.

## Testing

```bash
npm run test
npm run test:watch
```

## License

MIT
