# Installation Guide

This guide will walk you through the complete installation process of Expo Tournament platform.

## 📋 Prerequisites

Before installing Expo Tournament, ensure your system meets these requirements:

### Server Requirements
- **PHP**: 8.0 or higher
- **Database**: MySQL 8.0+ or MariaDB 10.4+
- **Web Server**: Apache 2.4+ or Nginx 1.18+
- **Memory**: Minimum 512MB RAM (2GB+ recommended)
- **Storage**: Minimum 1GB free space

### PHP Extensions Required
```bash
php-pdo
php-pdo-mysql
php-json
php-mbstring
php-openssl
php-curl
php-gd
php-zip
```

### Browser Support
- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## 🚀 Installation Methods

### Method 1: Quick Installation (Recommended)

#### Step 1: Download and Extract
```bash
# Clone from GitHub
git clone https://github.com/piyushmaji524/expo-tournament.git

# Or download ZIP and extract
wget https://github.com/piyushmaji524/expo-tournament/archive/main.zip
unzip main.zip
```

#### Step 2: Configure Web Server
```bash
# For Apache (ensure mod_rewrite is enabled)
sudo a2enmod rewrite
sudo systemctl restart apache2

# Set document root to project directory
# Example: /var/www/html/expo-tournament/
```

#### Step 3: Set Permissions
```bash
# Set proper permissions
sudo chown -R www-data:www-data /var/www/html/expo-tournament/
sudo chmod -R 755 /var/www/html/expo-tournament/
sudo chmod -R 777 /var/www/html/expo-tournament/uploads/
```

#### Step 4: Database Setup
```sql
-- Create database
CREATE DATABASE expo_tournament CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Create user (optional, use existing user if preferred)
CREATE USER 'tournament_user'@'localhost' IDENTIFIED BY 'your_secure_password';
GRANT ALL PRIVILEGES ON expo_tournament.* TO 'tournament_user'@'localhost';
FLUSH PRIVILEGES;
```

#### Step 5: Configure Database Connection
```bash
# Copy sample configuration
cp common/config.sample.php common/config.php

# Edit configuration file
nano common/config.php
```

Update the database settings:
```php
$host = 'localhost';
$username = 'tournament_user';
$password = 'your_secure_password';
$database = 'expo_tournament';
```

#### Step 6: Run Installation Wizard
1. Open your browser
2. Navigate to `http://your-domain.com/install.php`
3. Follow the installation wizard
4. The wizard will:
   - Import database schema
   - Create default admin account
   - Set up initial configuration
   - Create sample tournaments

### Method 2: Manual Installation

#### Step 1: Database Import
```bash
# Import database schema
mysql -u username -p expo_tournament < database.sql
```

#### Step 2: Manual Configuration
Edit `common/config.php` with your settings:
```php
<?php
$host = 'localhost';
$username = 'your_db_username';
$password = 'your_db_password';
$database = 'your_db_name';

// Database connection
try {
    $pdo = new PDO("mysql:host=$host;dbname=$database;charset=utf8mb4", $username, $password);
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    $pdo->setAttribute(PDO::ATTR_DEFAULT_FETCH_MODE, PDO::FETCH_ASSOC);
} catch(PDOException $e) {
    die("Connection failed: " . $e->getMessage());
}
?>
```

#### Step 3: Create Admin Account
```sql
-- Insert default admin (password: admin123)
INSERT INTO admin (username, password) VALUES 
('admin', '$2y$10$pc7lZaxsonSgnyVzVMs93uGZentyJb7A2VHAN7djtkuKJ3Le9AfIG');
```

## 🔧 Post-Installation Configuration

### 1. Security Hardening
```bash
# Remove installation file after setup
rm install.php

# Set restrictive permissions on config
chmod 600 common/config.php
```

### 2. Configure Upload Directory
```bash
# Ensure uploads directory is writable
chmod 755 uploads/
chmod 755 uploads/banners/

# Create .htaccess for security
cat > uploads/.htaccess << 'EOF'
Options -Indexes
<Files "*.php">
    Order Deny,Allow
    Deny from all
</Files>
EOF
```

### 3. SSL Configuration (Recommended)
```apache
# Apache SSL configuration
<VirtualHost *:443>
    ServerName your-domain.com
    DocumentRoot /var/www/html/expo-tournament
    
    SSLEngine on
    SSLCertificateFile /path/to/certificate.crt
    SSLCertificateKeyFile /path/to/private.key
    
    # Security headers
    Header always set X-Content-Type-Options nosniff
    Header always set X-Frame-Options DENY
    Header always set X-XSS-Protection "1; mode=block"
</VirtualHost>
```

### 4. Performance Optimization
```php
// PHP configuration (php.ini)
memory_limit = 256M
upload_max_filesize = 10M
post_max_size = 12M
max_execution_time = 300
```

## 🐳 Docker Installation (Alternative)

Create `docker-compose.yml`:
```yaml
version: '3.8'
services:
  web:
    build: .
    ports:
      - "80:80"
    volumes:
      - .:/var/www/html
    depends_on:
      - db
  
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: expo_tournament
      MYSQL_USER: tournament_user
      MYSQL_PASSWORD: password
    volumes:
      - db_data:/var/lib/mysql

volumes:
  db_data:
```

Run with Docker:
```bash
docker-compose up -d
```

## ✅ Verification

### 1. Check Installation
- Visit `http://your-domain.com`
- You should see the tournament dashboard
- Try logging in with admin credentials

### 2. Test Core Features
- [ ] User registration works
- [ ] Tournament creation works
- [ ] File uploads work
- [ ] Database connections are stable

### 3. Performance Check
```bash
# Check PHP configuration
php -m | grep -E 'pdo|mysql|json|mbstring'

# Check permissions
ls -la uploads/
```

## 🔍 Troubleshooting

### Common Issues

**Database Connection Failed**
```bash
# Check MySQL service
sudo systemctl status mysql

# Verify credentials
mysql -u username -p database_name
```

**Permission Denied**
```bash
# Fix file permissions
sudo chown -R www-data:www-data /var/www/html/expo-tournament/
sudo chmod -R 755 /var/www/html/expo-tournament/
```

**Upload Directory Not Writable**
```bash
chmod 777 uploads/
chmod 777 uploads/banners/
```

**PHP Extensions Missing**
```bash
# Ubuntu/Debian
sudo apt-get install php8.1-mysql php8.1-mbstring php8.1-json

# CentOS/RHEL
sudo yum install php-mysql php-mbstring php-json
```

## 📞 Getting Help

If you encounter issues:
1. Check the [Troubleshooting Guide](Troubleshooting)
2. Review [FAQ](FAQ)
3. Open an [Issue on GitHub](https://github.com/piyushmaji524/expo-tournament/issues)

## 🎉 Next Steps

After successful installation:
1. Review the [Admin Guide](Admin-Guide) to set up tournaments
2. Check [Configuration](Configuration) for advanced settings
3. Read [Security Features](Security-Features) for production deployment

---

**Installation complete! Welcome to Expo Tournament! 🎮**
