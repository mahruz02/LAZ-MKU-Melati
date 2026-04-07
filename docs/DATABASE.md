# LAZ MKU Melati - Database Schema

## Database: laz_mku_melati
MySQL 8.0+

## Tables

### users
User accounts for admin, staff, and donors
```
id (INT, PK, AUTO_INCREMENT)
organization_id (INT, FK)
name (VARCHAR 255)
email (VARCHAR 255, UNIQUE)
password (VARCHAR 255)
phone (VARCHAR 20)
role (ENUM: admin, staff, donor)
status (ENUM: active, inactive, suspended)
profile_image_url (VARCHAR 255, NULLABLE)
created_at (TIMESTAMP)
updated_at (TIMESTAMP)
```

### organizations
LAZ/Yayasan entities
```
id (INT, PK, AUTO_INCREMENT)
name (VARCHAR 255)
slug (VARCHAR 255, UNIQUE)
description (TEXT)
logo_url (VARCHAR 255)
website (VARCHAR 255)
phone (VARCHAR 20)
email (VARCHAR 255)
address (TEXT)
city (VARCHAR 100)
province (VARCHAR 100)
postal_code (VARCHAR 10)
country (VARCHAR 100)
bank_account_name (VARCHAR 255)
bank_account_number (VARCHAR 50)
bank_name (VARCHAR 100)
status (ENUM: active, inactive)
created_at (TIMESTAMP)
updated_at (TIMESTAMP)
```

### campaigns
Fundraising campaigns
```
id (INT, PK, AUTO_INCREMENT)
organization_id (INT, FK)
title (VARCHAR 255)
slug (VARCHAR 255)
description (TEXT)
banner_image_url (VARCHAR 255)
category (ENUM: disaster_relief, education, health, orphans, others)
target_amount (BIGINT)
current_amount (BIGINT)
status (ENUM: draft, active, paused, completed, cancelled)
start_date (DATETIME)
end_date (DATETIME)
donor_count (INT)
transaction_count (INT)
created_at (TIMESTAMP)
updated_at (TIMESTAMP)
```

### donations
Donation transactions
```
id (INT, PK, AUTO_INCREMENT)
campaign_id (INT, FK)
user_id (INT, FK, NULLABLE) # NULL for anonymous donors
donor_name (VARCHAR 255)
donor_email (VARCHAR 255)
donor_phone (VARCHAR 20)
amount (BIGINT)
payment_method (ENUM: bank_transfer, credit_card, e_wallet)
payment_status (ENUM: pending, completed, failed, refunded)
midtrans_order_id (VARCHAR 255, NULLABLE)
reference_number (VARCHAR 255)
notes (TEXT, NULLABLE)
is_anonymous (BOOLEAN)
receipt_url (VARCHAR 255, NULLABLE)
created_at (TIMESTAMP)
updated_at (TIMESTAMP)
```

### beneficiaries
Recipients of aid/donations
```
id (INT, PK, AUTO_INCREMENT)
organization_id (INT, FK)
name (VARCHAR 255)
email (VARCHAR 255, NULLABLE)
phone (VARCHAR 20, NULLABLE)
id_card_number (VARCHAR 50, NULLABLE)
address (TEXT)
city (VARCHAR 100)
province (VARCHAR 100)
postal_code (VARCHAR 10)
category (ENUM: orphan, widow, ibtida, poor_family, disable, student)
status (ENUM: active, inactive)
documents_url (JSON, NULLABLE) # File paths
notes (TEXT, NULLABLE)
created_at (TIMESTAMP)
updated_at (TIMESTAMP)
```

### disbursements
Aid distribution transactions
```
id (INT, PK, AUTO_INCREMENT)
organization_id (INT, FK)
beneficiary_id (INT, FK)
campaign_id (INT, FK, NULLABLE)
amount (BIGINT)
disbursement_type (ENUM: cash, goods, monthly_aid)
description (TEXT)
status (ENUM: pending, approved, completed, rejected)
approved_by (INT, FK, NULLABLE)
approved_at (DATETIME, NULLABLE)
completed_at (DATETIME, NULLABLE)
proof_image_url (VARCHAR 255, NULLABLE)
notes (TEXT)
created_at (TIMESTAMP)
updated_at (TIMESTAMP)
```

### financial_entries
Journal entries for financial records (PSAK 109)
```
id (INT, PK, AUTO_INCREMENT)
organization_id (INT, FK)
entry_date (DATE)
type (ENUM: receipt, expense)
category (ENUM: zakat, infaq, sedekah, operational, distribution)
description (VARCHAR 255)
reference_id (INT) # References donation or disbursement
amount (BIGINT)
payment_method (VARCHAR 100)
status (ENUM: recorded, verified)
created_by (INT, FK)
verified_by (INT, FK, NULLABLE)
verified_at (DATETIME, NULLABLE)
created_at (TIMESTAMP)
updated_at (TIMESTAMP)
```

### audit_logs
Track all system activities
```
id (INT, PK, AUTO_INCREMENT)
user_id (INT, FK)
action (VARCHAR 255)
entity_type (VARCHAR 100)
entity_id (INT)
old_values (JSON)
new_values (JSON)
ip_address (VARCHAR 45)
user_agent (TEXT)
created_at (TIMESTAMP)
```

### sessions
User sessions/JWT tokens
```
id (INT, PK, AUTO_INCREMENT)
user_id (INT, FK)
token_hash (VARCHAR 255)
refresh_token_hash (VARCHAR 255)
ip_address (VARCHAR 45)
user_agent (TEXT)
expires_at (DATETIME)
created_at (TIMESTAMP)
```

## Relationships

```
organizations (1) -> (M) users
organizations (1) -> (M) campaigns
organizations (1) -> (M) beneficiaries
organizations (1) -> (M) financial_entries

campaigns (1) -> (M) donations
users (1) -> (M) donations

beneficiaries (1) -> (M) disbursements
campaigns (1) -> (M) disbursements (optional)

users (1) -> (M) audit_logs
users (1) -> (M) sessions
```

## Indexes

```sql
-- users
CREATE INDEX idx_users_organization_id ON users(organization_id);
CREATE INDEX idx_users_email ON users(email);
CREATE UNIQUE INDEX idx_users_organization_email ON users(organization_id, email);

-- campaigns
CREATE INDEX idx_campaigns_organization_id ON campaigns(organization_id);
CREATE INDEX idx_campaigns_status ON campaigns(status);
CREATE INDEX idx_campaigns_created_at ON campaigns(created_at);

-- donations
CREATE INDEX idx_donations_campaign_id ON donations(campaign_id);
CREATE INDEX idx_donations_user_id ON donations(user_id);
CREATE INDEX idx_donations_payment_status ON donations(payment_status);
CREATE INDEX idx_donations_created_at ON donations(created_at);

-- beneficiaries
CREATE INDEX idx_beneficiaries_organization_id ON beneficiaries(organization_id);
CREATE INDEX idx_beneficiaries_status ON beneficiaries(status);

-- disbursements
CREATE INDEX idx_disbursements_organization_id ON disbursements(organization_id);
CREATE INDEX idx_disbursements_beneficiary_id ON disbursements(beneficiary_id);
CREATE INDEX idx_disbursements_status ON disbursements(status);

-- financial_entries
CREATE INDEX idx_financial_entries_organization_id ON financial_entries(organization_id);
CREATE INDEX idx_financial_entries_entry_date ON financial_entries(entry_date);
CREATE INDEX idx_financial_entries_category ON financial_entries(category);

-- audit_logs
CREATE INDEX idx_audit_logs_user_id ON audit_logs(user_id);
CREATE INDEX idx_audit_logs_entity_type ON audit_logs(entity_type);
CREATE INDEX idx_audit_logs_created_at ON audit_logs(created_at);
```

## Sample Data

Initial setup includes:
- 1 Organization: LAZ MKU Melati
- 1 Admin user
- Sample campaigns
- Sample donors (anonymized)
- Sample beneficiaries
- Sample transactions
