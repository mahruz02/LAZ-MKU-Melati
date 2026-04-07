# LAZ MKU Melati - API Documentation

## Base URL
```
Development: http://localhost:3000/api
Production: https://api.lazmkumelati.local/api
```

## Authentication

All protected endpoints require JWT token in Authorization header:
```
Authorization: Bearer <token>
```

## API Endpoints

### Authentication
- `POST /auth/register` - Register new user
- `POST /auth/login` - User login
- `POST /auth/refresh` - Refresh JWT token
- `POST /auth/logout` - User logout

### Campaigns
- `GET /campaigns` - List all campaigns
- `GET /campaigns/:id` - Get campaign detail
- `POST /campaigns` - Create campaign (Admin only)
- `PUT /campaigns/:id` - Update campaign (Admin only)
- `DELETE /campaigns/:id` - Delete campaign (Admin only)

### Donations
- `GET /donations` - List donations (filtered by user)
- `POST /donations` - Create donation
- `GET /donations/:id` - Get donation detail
- `GET /donations/:id/receipt` - Download receipt

### Donors
- `GET /donors` - List all donors (Admin only)
- `GET /donors/:id` - Get donor detail
- `GET /donors/:id/history` - Get donor donation history
- `PUT /donors/:id` - Update donor profile

### Beneficiaries
- `GET /beneficiaries` - List beneficiaries
- `POST /beneficiaries` - Create beneficiary (Admin only)
- `PUT /beneficiaries/:id` - Update beneficiary (Admin only)
- `DELETE /beneficiaries/:id` - Delete beneficiary (Admin only)

### Disbursements
- `GET /disbursements` - List disbursements
- `POST /disbursements` - Create disbursement (Admin only)
- `PUT /disbursements/:id/approve` - Approve disbursement (Admin only)
- `PUT /disbursements/:id/complete` - Mark as complete (Admin only)

### Reports
- `GET /reports/financial` - Financial statements (PSAK 109)
- `GET /reports/donors` - Donor analytics
- `GET /reports/campaigns` - Campaign performance
- `GET /reports/export` - Export reports (PDF/Excel)

### Users & Roles
- `GET /users` - List users (Admin only)
- `POST /users` - Create user (Admin only)
- `PUT /users/:id` - Update user (Admin only)
- `DELETE /users/:id` - Delete user (Admin only)

## Response Format

### Success Response
```json
{
  "success": true,
  "data": { ... },
  "message": "Operation successful"
}
```

### Error Response
```json
{
  "success": false,
  "error": "Error code",
  "message": "Error description",
  "details": { ... }
}
```

## HTTP Status Codes
- `200` - OK
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `500` - Internal Server Error

## Rate Limiting
- 100 requests per minute per IP

## Pagination

For list endpoints:
```
?page=1&limit=20&sort=created_at&order=desc
```

Response includes:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "pages": 5
  }
}
```

## Example Requests

### Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@lazmku.local",
    "password": "password123"
  }'
```

### Create Campaign
```bash
curl -X POST http://localhost:3000/api/campaigns \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Bantuan Bencana",
    "description": "Bantuan untuk korban bencana alam",
    "target_amount": 10000000,
    "category": "disaster_relief",
    "end_date": "2026-06-01"
  }'
```

### Create Donation
```bash
curl -X POST http://localhost:3000/api/donations \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "campaign_id": 1,
    "amount": 500000,
    "payment_method": "bank_transfer",
    "donor_name": "Ahmad Hendra"
  }'
```

## Payment Integration

### Midtrans Payment Flow
1. Frontend requests donation
2. Backend creates Snap token
3. Client opens Midtrans payment UI
4. Webhook confirms payment status
5. Update donation status in database

## Error Codes

- `INVALID_CREDENTIALS` - Login failed
- `UNAUTHORIZED` - Missing/invalid token
- `FORBIDDEN` - Insufficient permissions
- `NOT_FOUND` - Resource not found
- `VALIDATION_ERROR` - Input validation failed
- `PAYMENT_FAILED` - Payment processing failed
- `DATABASE_ERROR` - Database operation failed
