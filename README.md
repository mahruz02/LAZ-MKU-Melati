# LAZ MKU Melati - Donation & Charity Management Platform

Platform manajemen zakat, infaq, dan sedekah terintegrasi untuk Lembaga Amil Zakat (LAZ) MKU Melati.

## 🎯 Fitur Utama

### Backend
- RESTful API untuk admin dashboard & donor operations
- Manajemen donasi & donor database
- Manajemen penerima manfaat & penyaluran dana
- Pengelolaan keuangan & laporan finansial (PSAK 109)
- Payment gateway integration (Midtrans, PayPal)
- Authentication & authorization system
- Multi-organization support

### Frontend (Web)
- Admin dashboard untuk monitoring & management
- Donor portal untuk crowdfunding campaigns
- Campaign management interface
- Financial reports & analytics
- Responsive design (mobile-friendly)

### Mobile (iOS + Android)
- Admin mobile app untuk quick monitoring
- Donor app untuk campaign browsing & donations
- Push notifications
- Offline capability

## 📋 Tech Stack

| Component | Technology |
|-----------|-----------|
| **Backend** | Node.js, Express/Fastify, TypeScript, Sequelize ORM |
| **Frontend Web** | React, Next.js, TypeScript, Tailwind CSS |
| **Mobile** | React Native, Expo |
| **Database** | MySQL 8.0+ |
| **Authentication** | JWT |
| **DevOps** | Docker, Docker Compose |

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- Docker & Docker Compose
- MySQL 8.0+
- Git

### Setup Development Environment

```bash
# Clone atau navigate to project
cd LAZ-MKU-Melati

# Start services with Docker Compose
docker-compose up -d

# Backend setup
cd backend
cp .env.example .env
npm install
npm run dev

# Frontend setup (in new terminal)
cd frontend
cp .env.local.example .env.local
npm install
npm run dev

# Mobile setup (in new terminal)
cd mobile
npm install
npx expo start
```

## 📁 Project Structure

```
LAZ-MKU-Melati/
├── backend/              # Node.js Express API
│   ├── src/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── middleware/
│   │   ├── utils/
│   │   └── app.ts
│   ├── package.json
│   ├── tsconfig.json
│   └── .env.example
├── frontend/             # React + Next.js Admin Dashboard
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── utils/
│   │   └── styles/
│   ├── package.json
│   ├── tsconfig.json
│   └── .env.local.example
├── mobile/               # React Native Expo App
│   ├── app/
│   ├── components/
│   ├── screens/
│   ├── app.json
│   └── package.json
├── docs/                 # Documentation
│   ├── API.md
│   ├── DATABASE.md
│   └── SETUP.md
├── docker-compose.yml
├── .gitignore
└── README.md
```

## 📚 Documentation

- [API Documentation](docs/API.md) - RESTful API endpoints
- [Database Schema](docs/DATABASE.md) - Database structure
- [Setup Guide](docs/SETUP.md) - Detailed setup instructions

## 🔐 Security

- JWT-based authentication
- Role-based access control (RBAC)
- Password hashing with bcrypt
- Input validation & sanitization
- CORS protection

## 📞 Support

For support, contact: support@lazmkumelati.local

## 📄 License

MIT
