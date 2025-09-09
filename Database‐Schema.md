# Database Schema

Complete database structure documentation for Expo Tournament platform.

## 📊 Database Overview

**Database Name**: `expo_tournament`  
**Character Set**: `utf8mb4`  
**Collation**: `utf8mb4_unicode_ci`  
**Engine**: InnoDB (for all tables)

## 🗄️ Table Structure

### Core Tables

#### 1. `admin` - Administrator Accounts
```sql
CREATE TABLE `admin` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `username` varchar(50) NOT NULL,
  `password` varchar(255) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `username` (`username`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Purpose**: Stores administrator login credentials  
**Key Fields**:
- `id`: Primary key, auto-increment
- `username`: Unique admin username
- `password`: bcrypt hashed password

---

#### 2. `users` - User Accounts
```sql
CREATE TABLE `users` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `username` varchar(50) NOT NULL,
  `email` varchar(100) NOT NULL,
  `password` varchar(255) NOT NULL,
  `phone` varchar(15) DEFAULT NULL,
  `upi_id` varchar(100) DEFAULT NULL,
  `referral_id` varchar(6) NOT NULL,
  `referred_by` varchar(6) DEFAULT NULL,
  `wallet_balance` decimal(10,2) DEFAULT 0.00,
  `created_at` timestamp NULL DEFAULT current_timestamp(),
  PRIMARY KEY (`id`),
  UNIQUE KEY `username` (`username`),
  UNIQUE KEY `email` (`email`),
  UNIQUE KEY `referral_id` (`referral_id`),
  KEY `idx_referred_by` (`referred_by`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Purpose**: Main user account information  
**Key Fields**:
- `id`: Primary key, auto-increment
- `username`: Unique username for login
- `email`: Unique email address
- `password`: bcrypt hashed password
- `phone`: Mobile number for contact
- `upi_id`: UPI ID for withdrawals
- `referral_id`: Unique 6-digit referral code
- `referred_by`: Referral code of the person who referred this user
- `wallet_balance`: Current wallet balance in rupees

---

#### 3. `tournaments` - Tournament Information
```sql
CREATE TABLE `tournaments` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `title` varchar(255) NOT NULL,
  `game_name` varchar(100) NOT NULL,
  `entry_fee` decimal(10,2) NOT NULL,
  `prize_pool` decimal(10,2) NOT NULL,
  `commission_percentage` decimal(5,2) DEFAULT 20.00,
  `match_time` datetime NOT NULL,
  `room_id` varchar(50) DEFAULT NULL,
  `room_password` varchar(50) DEFAULT NULL,
  `status` enum('Upcoming','Live','Completed') DEFAULT 'Upcoming',
  `winner_id` int(11) DEFAULT NULL,
  `created_at` timestamp NULL DEFAULT current_timestamp(),
  PRIMARY KEY (`id`),
  KEY `idx_status` (`status`),
  KEY `idx_match_time` (`match_time`),
  KEY `idx_game_name` (`game_name`),
  FOREIGN KEY (`winner_id`) REFERENCES `users` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Purpose**: Tournament details and management  
**Key Fields**:
- `id`: Primary key, auto-increment
- `title`: Tournament name/title
- `game_name`: Game being played
- `entry_fee`: Cost to join tournament
- `prize_pool`: Total prize money
- `commission_percentage`: Platform commission (default 20%)
- `match_time`: When tournament starts
- `room_id`: Game room ID (set when live)
- `room_password`: Game room password
- `status`: Tournament state (Upcoming/Live/Completed)
- `winner_id`: ID of winning user

---

#### 4. `participants` - Tournament Participation
```sql
CREATE TABLE `participants` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) NOT NULL,
  `tournament_id` int(11) NOT NULL,
  `joined_at` timestamp NULL DEFAULT current_timestamp(),
  `result` enum('Winner','Participant') DEFAULT 'Participant',
  PRIMARY KEY (`id`),
  UNIQUE KEY `unique_participation` (`user_id`,`tournament_id`),
  KEY `idx_tournament_id` (`tournament_id`),
  FOREIGN KEY (`user_id`) REFERENCES `users` (`id`) ON DELETE CASCADE,
  FOREIGN KEY (`tournament_id`) REFERENCES `tournaments` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Purpose**: Tracks which users joined which tournaments  
**Key Fields**:
- `id`: Primary key, auto-increment
- `user_id`: Reference to user
- `tournament_id`: Reference to tournament
- `joined_at`: When user joined tournament
- `result`: Tournament outcome for this user

---

#### 5. `transactions` - Financial Transactions
```sql
CREATE TABLE `transactions` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) NOT NULL,
  `amount` decimal(10,2) NOT NULL,
  `type` enum('credit','debit') NOT NULL,
  `description` text NOT NULL,
  `created_at` timestamp NULL DEFAULT current_timestamp(),
  PRIMARY KEY (`id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_type` (`type`),
  KEY `idx_created_at` (`created_at`),
  FOREIGN KEY (`user_id`) REFERENCES `users` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Purpose**: Complete transaction history  
**Key Fields**:
- `id`: Primary key, auto-increment
- `user_id`: Reference to user
- `amount`: Transaction amount (positive number)
- `type`: 'credit' (money added) or 'debit' (money spent)
- `description`: Human-readable transaction description
- `created_at`: When transaction occurred

---

### Payment Management Tables

#### 6. `deposits` - Deposit Requests
```sql
CREATE TABLE `deposits` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) NOT NULL,
  `amount` decimal(10,2) NOT NULL,
  `transaction_id` varchar(255) NOT NULL,
  `status` enum('Pending','Approved','Rejected') DEFAULT 'Pending',
  `admin_note` text DEFAULT NULL,
  `created_at` timestamp NULL DEFAULT current_timestamp(),
  `updated_at` timestamp NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  PRIMARY KEY (`id`),
  UNIQUE KEY `transaction_id` (`transaction_id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_status` (`status`),
  FOREIGN KEY (`user_id`) REFERENCES `users` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Purpose**: User deposit requests and admin approval  
**Key Fields**:
- `transaction_id`: Unique payment reference from user
- `status`: Pending/Approved/Rejected
- `admin_note`: Admin comments on approval/rejection

---

#### 7. `withdrawals` - Withdrawal Requests
```sql
CREATE TABLE `withdrawals` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) NOT NULL,
  `amount` decimal(10,2) NOT NULL,
  `upi_id` varchar(100) NOT NULL,
  `status` enum('Pending','Approved','Rejected') DEFAULT 'Pending',
  `admin_note` text DEFAULT NULL,
  `created_at` timestamp NULL DEFAULT current_timestamp(),
  `updated_at` timestamp NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  PRIMARY KEY (`id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_status` (`status`),
  FOREIGN KEY (`user_id`) REFERENCES `users` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Purpose**: User withdrawal requests and processing  
**Key Fields**:
- `upi_id`: User's UPI ID for payment
- `status`: Processing status
- `admin_note`: Admin processing notes

---

### Content Management Tables

#### 8. `banners` - Promotional Banners
```sql
CREATE TABLE `banners` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `title` varchar(255) NOT NULL,
  `image_path` varchar(500) NOT NULL,
  `link_url` varchar(500) DEFAULT NULL,
  `display_order` int(11) DEFAULT 0,
  `is_active` tinyint(1) DEFAULT 1,
  `created_at` timestamp NULL DEFAULT current_timestamp(),
  `updated_at` timestamp NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  PRIMARY KEY (`id`),
  KEY `idx_active_order` (`is_active`,`display_order`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Purpose**: Homepage banner management  
**Key Fields**:
- `image_path`: Path to banner image file
- `link_url`: Optional click destination
- `display_order`: Banner sequence (higher = first)
- `is_active`: Whether banner is currently shown

---

#### 9. `legal_pages` - Legal Content
```sql
CREATE TABLE `legal_pages` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `page_type` enum('terms','privacy','refund') NOT NULL,
  `title` varchar(255) NOT NULL,
  `content` longtext NOT NULL,
  `created_at` timestamp NULL DEFAULT current_timestamp(),
  `updated_at` timestamp NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  PRIMARY KEY (`id`),
  UNIQUE KEY `page_type` (`page_type`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Purpose**: Legal and policy pages  
**Key Fields**:
- `page_type`: Type of legal page (terms/privacy/refund)
- `content`: Full HTML content of the page

---

#### 10. `settings` - System Configuration
```sql
CREATE TABLE `settings` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `setting_key` varchar(100) NOT NULL,
  `setting_value` text DEFAULT NULL,
  `created_at` timestamp NULL DEFAULT current_timestamp(),
  `updated_at` timestamp NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  PRIMARY KEY (`id`),
  UNIQUE KEY `setting_key` (`setting_key`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Purpose**: System-wide configuration settings  
**Common Settings**:
- `admin_upi_id`: Admin's UPI ID for deposits
- `admin_qr_code`: Path to QR code image
- `referral_reward_referrer`: Money given to referrer
- `referral_reward_referred`: Money given to new user
- `min_deposit_amount`: Minimum deposit amount
- `min_withdrawal_amount`: Minimum withdrawal amount

---

## 🔗 Relationships and Constraints

### Foreign Key Relationships

```
users (id) ← participants (user_id)
users (id) ← transactions (user_id)
users (id) ← deposits (user_id)
users (id) ← withdrawals (user_id)
users (id) ← tournaments (winner_id)

tournaments (id) ← participants (tournament_id)

users (referral_id) ← users (referred_by) [self-referential]
```

### Indexes for Performance

**Primary Indexes:**
- All tables have primary key indexes on `id`

**Unique Indexes:**
- `users`: username, email, referral_id
- `admin`: username
- `deposits`: transaction_id
- `legal_pages`: page_type
- `settings`: setting_key
- `participants`: user_id + tournament_id (composite)

**Performance Indexes:**
- `users`: referred_by
- `tournaments`: status, match_time, game_name
- `participants`: tournament_id
- `transactions`: user_id, type, created_at
- `deposits`: user_id, status
- `withdrawals`: user_id, status
- `banners`: is_active + display_order (composite)

## 📈 Sample Data Queries

### Common Queries

**Get user tournament history:**
```sql
SELECT t.title, t.game_name, p.joined_at, p.result, t.entry_fee, t.prize_pool
FROM participants p
JOIN tournaments t ON p.tournament_id = t.id
WHERE p.user_id = ?
ORDER BY p.joined_at DESC;
```

**Calculate user wallet balance:**
```sql
SELECT 
  u.wallet_balance,
  SUM(CASE WHEN tr.type = 'credit' THEN tr.amount ELSE 0 END) as total_credits,
  SUM(CASE WHEN tr.type = 'debit' THEN tr.amount ELSE 0 END) as total_debits
FROM users u
LEFT JOIN transactions tr ON u.id = tr.user_id
WHERE u.id = ?
GROUP BY u.id;
```

**Get tournament participants:**
```sql
SELECT u.username, u.email, p.joined_at
FROM participants p
JOIN users u ON p.user_id = u.id
WHERE p.tournament_id = ?
ORDER BY p.joined_at ASC;
```

**Financial summary:**
```sql
SELECT 
  COUNT(DISTINCT u.id) as total_users,
  SUM(u.wallet_balance) as total_wallet_balance,
  COUNT(DISTINCT t.id) as total_tournaments,
  SUM(t.prize_pool * t.commission_percentage / 100) as total_commission
FROM users u
CROSS JOIN tournaments t
WHERE t.status = 'Completed';
```

## 🔧 Maintenance Queries

### Database Cleanup

**Archive old transactions (older than 1 year):**
```sql
CREATE TABLE transactions_archive LIKE transactions;
INSERT INTO transactions_archive 
SELECT * FROM transactions 
WHERE created_at < DATE_SUB(NOW(), INTERVAL 1 YEAR);

DELETE FROM transactions 
WHERE created_at < DATE_SUB(NOW(), INTERVAL 1 YEAR);
```

**Remove inactive users (no login for 6 months):**
```sql
-- Note: Add last_login_at column to users table first
UPDATE users 
SET is_active = 0 
WHERE last_login_at < DATE_SUB(NOW(), INTERVAL 6 MONTH);
```

### Performance Optimization

**Analyze table performance:**
```sql
ANALYZE TABLE users, tournaments, participants, transactions;
```

**Check index usage:**
```sql
SHOW INDEX FROM tournaments;
EXPLAIN SELECT * FROM tournaments WHERE status = 'Upcoming';
```

## 🔐 Security Considerations

### Data Protection

1. **Sensitive Data Encryption**
   - Passwords: bcrypt hashed
   - UPI IDs: Consider encryption at rest
   - Personal information: Restrict access

2. **Database Access Control**
   - Use dedicated database user with minimal privileges
   - No direct root access from application
   - Regular password rotation

3. **Backup Strategy**
   - Daily automated backups
   - Offsite backup storage
   - Regular restore testing

### Audit Logging

**Add audit table for sensitive operations:**
```sql
CREATE TABLE audit_log (
  id int(11) NOT NULL AUTO_INCREMENT,
  table_name varchar(50) NOT NULL,
  operation enum('INSERT','UPDATE','DELETE') NOT NULL,
  record_id int(11) NOT NULL,
  old_values JSON,
  new_values JSON,
  user_id int(11),
  admin_id int(11),
  created_at timestamp DEFAULT current_timestamp(),
  PRIMARY KEY (id),
  KEY idx_table_operation (table_name, operation),
  KEY idx_created_at (created_at)
);
```

---

**This database schema provides a robust foundation for the tournament platform with proper relationships, indexes, and scalability considerations.**
