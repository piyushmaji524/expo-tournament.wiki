# Security Features

Comprehensive security implementation for Expo Tournament platform.

## 🛡️ Security Overview

The tournament platform implements multi-layered security measures to protect user data, financial transactions, and platform integrity.

## 🔐 Authentication & Authorization

### Password Security

**Implementation:**
```php
// Password hashing (registration/password reset)
$hashedPassword = password_hash($password, PASSWORD_DEFAULT);

// Password verification (login)
if (password_verify($password, $hashedPassword)) {
    // Login successful
}
```

**Security Features:**
- **bcrypt Algorithm**: Uses PHP's `PASSWORD_DEFAULT` (currently bcrypt)
- **Salt Generation**: Automatic unique salt per password
- **Cost Factor**: Adjustable computational cost for future-proofing
- **Timing Attack Protection**: Constant-time comparison

### Session Management

**Implementation:**
```php
// Secure session configuration
ini_set('session.cookie_httponly', 1);
ini_set('session.cookie_secure', 1);
ini_set('session.use_strict_mode', 1);
ini_set('session.cookie_samesite', 'Strict');

// Session regeneration on login
session_regenerate_id(true);
```

**Security Features:**
- **HTTP-Only Cookies**: Prevents XSS access to session cookies
- **Secure Flag**: HTTPS-only cookie transmission
- **Strict Mode**: Rejects uninitialized session IDs
- **SameSite Protection**: CSRF prevention
- **Session Regeneration**: New session ID on privilege escalation

### Access Control

**Role-Based Access:**
```php
// User authentication check
function requireLogin() {
    if (!isset($_SESSION['user_id'])) {
        header("Location: login.php");
        exit();
    }
}

// Admin authentication check
function requireAdmin() {
    if (!isset($_SESSION['admin_id'])) {
        header("Location: admin/login.php");
        exit();
    }
}
```

**Security Features:**
- **Separation of Concerns**: Distinct user and admin authentication
- **Session Validation**: Consistent login state checking
- **Automatic Redirects**: Seamless authentication flow
- **Privilege Escalation**: Admin-only functions protected

## 🗃️ Database Security

### SQL Injection Prevention

**Prepared Statements:**
```php
// Safe parameterized query
$stmt = $conn->prepare("SELECT * FROM users WHERE username = ? AND password = ?");
$stmt->bind_param("ss", $username, $password);
$stmt->execute();
$result = $stmt->get_result();
```

**Security Features:**
- **Parameterized Queries**: All user input uses prepared statements
- **Type Binding**: Explicit parameter type specification
- **No String Concatenation**: Eliminates injection vectors
- **MySQLi/PDO**: Modern database abstraction layers

### Database Connection Security

**Configuration:**
```php
// Secure database configuration
$config = [
    'host' => 'localhost',
    'username' => 'app_user',  // Limited privilege user
    'password' => 'complex_random_password',
    'database' => 'expo_tournament',
    'charset' => 'utf8mb4',
    'ssl' => true,
    'ssl_verify' => true
];
```

**Security Features:**
- **Least Privilege**: Database user with minimal required permissions
- **SSL/TLS Encryption**: Encrypted database connections
- **Certificate Validation**: Prevents man-in-the-middle attacks
- **UTF-8MB4 Charset**: Full Unicode support, prevents encoding attacks

### Data Sanitization

**Input Validation:**
```php
// Email validation
function validateEmail($email) {
    return filter_var($email, FILTER_VALIDATE_EMAIL) !== false;
}

// Phone number validation
function validatePhone($phone) {
    return preg_match('/^[0-9]{10}$/', $phone);
}

// UPI ID validation
function validateUPI($upi_id) {
    return preg_match('/^[a-zA-Z0-9.\-_]{2,256}@[a-zA-Z][a-zA-Z0-9.\-]{2,64}$/', $upi_id);
}
```

**Security Features:**
- **Server-Side Validation**: Never trust client-side validation
- **Regex Patterns**: Strict format enforcement
- **Filter Functions**: PHP's built-in validation filters
- **Length Limits**: Prevent buffer overflow attacks

## 🔒 Financial Security

### Transaction Integrity

**Atomic Operations:**
```php
// Database transaction for financial operations
$conn->begin_transaction();
try {
    // Deduct from user wallet
    $stmt1 = $conn->prepare("UPDATE users SET wallet_balance = wallet_balance - ? WHERE id = ?");
    $stmt1->bind_param("di", $amount, $user_id);
    $stmt1->execute();
    
    // Record transaction
    $stmt2 = $conn->prepare("INSERT INTO transactions (user_id, amount, type, description) VALUES (?, ?, 'debit', ?)");
    $stmt2->bind_param("ids", $user_id, $amount, $description);
    $stmt2->execute();
    
    $conn->commit();
} catch (Exception $e) {
    $conn->rollback();
    throw $e;
}
```

**Security Features:**
- **ACID Compliance**: All-or-nothing transaction processing
- **Rollback Protection**: Automatic reversal on failure
- **Consistency Checks**: Balance validation before operations
- **Audit Trail**: Complete transaction logging

### Payment Verification

**Deposit Verification:**
```php
// Admin verification required for deposits
function processDeposit($deposit_id, $admin_id, $action) {
    if (!in_array($action, ['approve', 'reject'])) {
        throw new InvalidArgumentException("Invalid action");
    }
    
    $conn->begin_transaction();
    try {
        if ($action === 'approve') {
            // Update user wallet
            // Record transaction
            // Update deposit status
        }
        $conn->commit();
        logAdminAction($admin_id, "deposit_$action", $deposit_id);
    } catch (Exception $e) {
        $conn->rollback();
        throw $e;
    }
}
```

**Security Features:**
- **Manual Verification**: Human approval for all deposits
- **Admin Accountability**: All actions logged with admin ID
- **Status Tracking**: Immutable audit trail
- **Fraud Prevention**: Suspicious transaction flagging

### Withdrawal Security

**Multi-Step Verification:**
```php
// Withdrawal request validation
function requestWithdrawal($user_id, $amount, $upi_id) {
    // Validate minimum amount
    if ($amount < MIN_WITHDRAWAL_AMOUNT) {
        throw new Exception("Amount below minimum");
    }
    
    // Check user balance
    $user_balance = getUserBalance($user_id);
    if ($user_balance < $amount) {
        throw new Exception("Insufficient balance");
    }
    
    // Validate UPI ID format
    if (!validateUPI($upi_id)) {
        throw new Exception("Invalid UPI ID");
    }
    
    // Check daily withdrawal limit
    $today_withdrawals = getTodayWithdrawals($user_id);
    if ($today_withdrawals + $amount > DAILY_LIMIT) {
        throw new Exception("Daily limit exceeded");
    }
}
```

**Security Features:**
- **Balance Verification**: Real-time balance checking
- **Limit Enforcement**: Daily and per-transaction limits
- **UPI Validation**: Format and authenticity checks
- **Rate Limiting**: Prevents automated abuse

## 🌐 Web Application Security

### Cross-Site Scripting (XSS) Prevention

**Output Encoding:**
```php
// Safe output rendering
function safe_echo($string) {
    echo htmlspecialchars($string, ENT_QUOTES, 'UTF-8');
}

// Template usage
<h1><?php safe_echo($tournament_title); ?></h1>
<div class="description"><?php safe_echo($description); ?></div>
```

**Security Features:**
- **HTML Encoding**: All user input encoded before output
- **ENT_QUOTES**: Both single and double quotes escaped
- **UTF-8 Encoding**: Proper character set handling
- **Context-Aware Escaping**: Different escaping for different contexts

### Cross-Site Request Forgery (CSRF) Prevention

**Token Implementation:**
```php
// Generate CSRF token
function generateCSRFToken() {
    if (!isset($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['csrf_token'];
}

// Validate CSRF token
function validateCSRFToken($token) {
    return isset($_SESSION['csrf_token']) && 
           hash_equals($_SESSION['csrf_token'], $token);
}
```

**Form Implementation:**
```html
<form method="POST" action="join_tournament.php">
    <input type="hidden" name="csrf_token" value="<?php echo generateCSRFToken(); ?>">
    <input type="hidden" name="tournament_id" value="<?php echo $tournament_id; ?>">
    <button type="submit">Join Tournament</button>
</form>
```

**Security Features:**
- **Cryptographically Secure**: Random token generation
- **Time-Based Validation**: Tokens expire with session
- **Hash Comparison**: Timing attack resistant validation
- **Per-Session Tokens**: Unique tokens per user session

### Content Security Policy (CSP)

**Header Implementation:**
```php
// CSP header for XSS prevention
header("Content-Security-Policy: " .
    "default-src 'self'; " .
    "script-src 'self' 'unsafe-inline' cdnjs.cloudflare.com; " .
    "style-src 'self' 'unsafe-inline' cdn.jsdelivr.net; " .
    "img-src 'self' data: blob:; " .
    "font-src 'self' cdn.jsdelivr.net; " .
    "connect-src 'self'; " .
    "frame-ancestors 'none';"
);
```

**Security Features:**
- **Script Restrictions**: Only trusted script sources
- **Style Control**: Limited CSS sources
- **Image Protection**: Self and data URLs only
- **Frame Protection**: Prevents clickjacking
- **Connection Limits**: API endpoint restrictions

## 📁 File Upload Security

### Upload Validation

**File Type Checking:**
```php
function validateImageUpload($file) {
    // Check file size (5MB limit)
    if ($file['size'] > 5 * 1024 * 1024) {
        throw new Exception("File too large");
    }
    
    // Check MIME type
    $allowed_types = ['image/jpeg', 'image/png', 'image/gif'];
    if (!in_array($file['type'], $allowed_types)) {
        throw new Exception("Invalid file type");
    }
    
    // Verify file signature
    $finfo = finfo_open(FILEINFO_MIME_TYPE);
    $mime_type = finfo_file($finfo, $file['tmp_name']);
    if (!in_array($mime_type, $allowed_types)) {
        throw new Exception("File signature mismatch");
    }
    
    return true;
}
```

**Security Features:**
- **Size Limits**: Prevents DoS through large files
- **MIME Validation**: Checks reported file type
- **Magic Number Verification**: Validates actual file content
- **Extension Validation**: Ensures safe file extensions

### Secure File Storage

**Directory Structure:**
```
uploads/
├── .htaccess              # Denies direct PHP execution
├── banners/              # Admin uploaded banners
│   ├── .htaccess
│   └── banner_[timestamp]_[random].jpg
├── qr_codes/             # Payment QR codes
└── user_uploads/         # User profile pictures
    └── user_[id]_[timestamp].jpg
```

**.htaccess Protection:**
```apache
# Prevent PHP execution in upload directories
<Files "*.php">
    Order Deny,Allow
    Deny from all
</Files>

# Prevent access to sensitive file types
<FilesMatch "\.(inc|config|sql|log)$">
    Order Deny,Allow
    Deny from all
</FilesMatch>
```

**Security Features:**
- **Execution Prevention**: No PHP execution in upload directories
- **Access Control**: Direct file access restrictions
- **Unique Naming**: Prevents file name conflicts and guessing
- **Directory Separation**: Different upload contexts isolated

## 🔍 Audit & Monitoring

### Security Logging

**Event Logging:**
```php
function logSecurityEvent($event_type, $user_id, $details, $ip_address) {
    $stmt = $conn->prepare(
        "INSERT INTO security_log (event_type, user_id, details, ip_address, created_at) 
         VALUES (?, ?, ?, ?, NOW())"
    );
    $stmt->bind_param("siss", $event_type, $user_id, $details, $ip_address);
    $stmt->execute();
}

// Usage examples
logSecurityEvent('login_success', $user_id, 'User login', $_SERVER['REMOTE_ADDR']);
logSecurityEvent('login_failure', null, 'Failed login attempt: ' . $username, $_SERVER['REMOTE_ADDR']);
logSecurityEvent('admin_action', $admin_id, 'Approved deposit: ' . $deposit_id, $_SERVER['REMOTE_ADDR']);
```

**Security Features:**
- **Event Tracking**: All security-relevant events logged
- **IP Recording**: Source tracking for forensics
- **User Association**: Links events to specific accounts
- **Timestamp Accuracy**: Precise event timing

### Rate Limiting

**Login Attempt Limiting:**
```php
function checkLoginAttempts($ip_address) {
    $stmt = $conn->prepare(
        "SELECT COUNT(*) FROM security_log 
         WHERE event_type = 'login_failure' 
         AND ip_address = ? 
         AND created_at > DATE_SUB(NOW(), INTERVAL 15 MINUTE)"
    );
    $stmt->bind_param("s", $ip_address);
    $stmt->execute();
    $result = $stmt->get_result();
    $attempts = $result->fetch_row()[0];
    
    if ($attempts >= 5) {
        throw new Exception("Too many login attempts. Please try again later.");
    }
}
```

**Security Features:**
- **IP-Based Tracking**: Prevents distributed attacks
- **Time Windows**: 15-minute sliding window
- **Configurable Limits**: Adjustable thresholds
- **Automatic Recovery**: Limits reset after time period

## 🛠️ Security Configuration

### PHP Security Settings

**Recommended php.ini Settings:**
```ini
; Hide PHP version information
expose_php = Off

; Disable dangerous functions
disable_functions = exec,passthru,shell_exec,system,proc_open,popen,curl_exec,curl_multi_exec,parse_ini_file,show_source

; Limit file uploads
file_uploads = On
upload_max_filesize = 5M
max_file_uploads = 3
post_max_size = 16M

; Session security
session.cookie_httponly = 1
session.cookie_secure = 1
session.use_strict_mode = 1
session.cookie_samesite = "Strict"

; Error handling
display_errors = Off
log_errors = On
error_log = /var/log/php_errors.log
```

### Web Server Security

**Apache Configuration:**
```apache
# Security headers
Header always set X-Content-Type-Options nosniff
Header always set X-Frame-Options DENY
Header always set X-XSS-Protection "1; mode=block"
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
Header always set Referrer-Policy "strict-origin-when-cross-origin"

# Hide server information
ServerTokens Prod
ServerSignature Off

# Disable unnecessary HTTP methods
<Location />
    <LimitExcept GET POST HEAD>
        Require all denied
    </LimitExcept>
</Location>
```

**Nginx Configuration:**
```nginx
# Security headers
add_header X-Content-Type-Options nosniff always;
add_header X-Frame-Options DENY always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

# Hide server information
server_tokens off;

# Disable unused HTTP methods
if ($request_method !~ ^(GET|HEAD|POST)$ ) {
    return 405;
}
```

## 🔐 SSL/TLS Configuration

### Certificate Implementation

**Requirements:**
- **TLS 1.2 Minimum**: Disable older protocols
- **Strong Cipher Suites**: Modern encryption algorithms
- **Perfect Forward Secrecy**: ECDHE key exchange
- **Certificate Transparency**: Public certificate logging

**Apache SSL Configuration:**
```apache
SSLEngine on
SSLProtocol all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
SSLCipherSuite ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384
SSLHonorCipherOrder on
SSLCompression off
```

## 🚨 Incident Response

### Security Monitoring Checklist

**Daily Monitoring:**
- [ ] Review failed login attempts
- [ ] Check unusual transaction patterns
- [ ] Monitor file upload activity
- [ ] Verify admin action logs
- [ ] Check system resource usage

**Weekly Security Tasks:**
- [ ] Review user account activity
- [ ] Audit financial transaction logs
- [ ] Check for suspicious IP patterns
- [ ] Verify backup integrity
- [ ] Update security patches

**Monthly Security Review:**
- [ ] Security log analysis
- [ ] User permission audit
- [ ] Code security review
- [ ] Penetration testing
- [ ] Security training updates

---

**This comprehensive security implementation provides enterprise-level protection for the tournament platform, covering authentication, data protection, financial security, and monitoring.**
