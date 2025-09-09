# Troubleshooting

Common issues and solutions for Expo Tournament platform.

## 🚨 Common Issues

### Installation Problems

#### Database Connection Failed

**Error Message:**
```
Fatal error: Uncaught mysqli_sql_exception: Access denied for user 'username'@'localhost'
```

**Solutions:**

1. **Check Database Credentials** (Most Common)
   ```php
   // Verify config.php credentials
   $host = 'localhost';  // Correct host
   $username = 'your_db_user';  // Valid username
   $password = 'your_db_password';  // Correct password
   $database = 'expo_tournament';  // Existing database
   ```

2. **Test Database Connection**
   ```bash
   # Test MySQL connection manually
   mysql -u your_db_user -p -h localhost
   
   # Show available databases
   SHOW DATABASES;
   
   # Verify user permissions
   SHOW GRANTS FOR 'your_db_user'@'localhost';
   ```

3. **Grant Proper Permissions**
   ```sql
   -- Create user and grant permissions
   CREATE USER 'expo_user'@'localhost' IDENTIFIED BY 'secure_password';
   GRANT ALL PRIVILEGES ON expo_tournament.* TO 'expo_user'@'localhost';
   FLUSH PRIVILEGES;
   ```

---

#### Apache/Nginx Not Starting

**Apache Issues:**

1. **Port 80 Already in Use**
   ```bash
   # Check what's using port 80
   netstat -tulpn | grep :80
   
   # Stop conflicting service
   sudo service nginx stop  # If nginx is running
   sudo service apache2 start
   ```

2. **Configuration Errors**
   ```bash
   # Test Apache configuration
   sudo apache2ctl configtest
   
   # Check error logs
   sudo tail -f /var/log/apache2/error.log
   ```

3. **Enable Required Modules**
   ```bash
   # Enable PHP module
   sudo a2enmod php8.1
   
   # Enable rewrite module
   sudo a2enmod rewrite
   
   # Restart Apache
   sudo service apache2 restart
   ```

**Nginx Issues:**

1. **Configuration Test**
   ```bash
   # Test nginx configuration
   sudo nginx -t
   
   # Reload configuration
   sudo nginx -s reload
   ```

2. **PHP-FPM Not Running**
   ```bash
   # Start PHP-FPM
   sudo service php8.1-fpm start
   
   # Check status
   sudo service php8.1-fpm status
   ```

---

#### File Permission Errors

**Error Message:**
```
Warning: file_put_contents(uploads/banner.jpg): failed to open stream: Permission denied
```

**Solutions:**

1. **Set Correct Permissions**
   ```bash
   # Set ownership to web server user
   sudo chown -R www-data:www-data /var/www/html/tournament/
   
   # Set directory permissions
   sudo find /var/www/html/tournament/ -type d -exec chmod 755 {} \;
   
   # Set file permissions
   sudo find /var/www/html/tournament/ -type f -exec chmod 644 {} \;
   
   # Make uploads directory writable
   sudo chmod 775 /var/www/html/tournament/uploads/
   sudo chmod 775 /var/www/html/tournament/uploads/banners/
   ```

2. **SELinux Issues (CentOS/RHEL)**
   ```bash
   # Check SELinux status
   sestatus
   
   # Set proper context for web files
   sudo setsebool -P httpd_can_network_connect 1
   sudo setsebool -P httpd_unified 1
   
   # Restore file contexts
   sudo restorecon -R /var/www/html/tournament/
   ```

---

### Authentication Issues

#### Session Not Working

**Symptoms:**
- Users get logged out immediately
- Login page redirects in loop
- Session variables not persisting

**Solutions:**

1. **Check Session Configuration**
   ```php
   // Add to config.php
   ini_set('session.cookie_lifetime', 86400);  // 24 hours
   ini_set('session.gc_maxlifetime', 86400);
   ini_set('session.cookie_httponly', 1);
   ini_set('session.cookie_secure', 0);  // Set to 1 for HTTPS only
   
   session_start();
   ```

2. **Verify Session Directory Permissions**
   ```bash
   # Check session directory
   php -r "echo session_save_path();"
   
   # Usually /tmp or /var/lib/php/sessions
   sudo chmod 1733 /tmp
   # or
   sudo chmod 733 /var/lib/php/sessions
   sudo chown www-data:www-data /var/lib/php/sessions
   ```

3. **Debug Session Issues**
   ```php
   // Add debug code to login.php
   error_reporting(E_ALL);
   ini_set('display_errors', 1);
   
   session_start();
   echo "Session ID: " . session_id() . "<br>";
   echo "Session Status: " . session_status() . "<br>";
   var_dump($_SESSION);
   ```

---

#### Password Hash Verification Fails

**Symptoms:**
- Correct passwords rejected
- Users cannot login with valid credentials

**Solutions:**

1. **Check Password Hashing Method**
   ```php
   // Verify current hash method
   $password = 'user_password';
   $hash = password_hash($password, PASSWORD_DEFAULT);
   echo "Hash: " . $hash . "<br>";
   
   // Test verification
   if (password_verify($password, $hash)) {
       echo "Password verification works";
   } else {
       echo "Password verification failed";
   }
   ```

2. **Migration from MD5/SHA1**
   ```php
   // If upgrading from old hash method
   function migratePassword($user_id, $plain_password, $old_hash) {
       if (md5($plain_password) === $old_hash || sha1($plain_password) === $old_hash) {
           // Old hash matches, update to bcrypt
           $new_hash = password_hash($plain_password, PASSWORD_DEFAULT);
           $stmt = $conn->prepare("UPDATE users SET password = ? WHERE id = ?");
           $stmt->bind_param("si", $new_hash, $user_id);
           $stmt->execute();
           return true;
       }
       return false;
   }
   ```

---

### Financial System Issues

#### Transaction Failures

**Error Message:**
```
Error: Duplicate entry for key 'transaction_id'
```

**Solutions:**

1. **Ensure Unique Transaction IDs**
   ```php
   function generateTransactionId() {
       return 'TXN_' . time() . '_' . mt_rand(1000, 9999);
   }
   
   // Check for duplicates before inserting
   function isTransactionIdUnique($transaction_id) {
       global $conn;
       $stmt = $conn->prepare("SELECT id FROM deposits WHERE transaction_id = ?");
       $stmt->bind_param("s", $transaction_id);
       $stmt->execute();
       $result = $stmt->get_result();
       return $result->num_rows === 0;
   }
   ```

2. **Handle Race Conditions**
   ```php
   $conn->begin_transaction();
   try {
       // Lock user record for update
       $stmt = $conn->prepare("SELECT wallet_balance FROM users WHERE id = ? FOR UPDATE");
       $stmt->bind_param("i", $user_id);
       $stmt->execute();
       
       // Perform transaction
       // ...
       
       $conn->commit();
   } catch (Exception $e) {
       $conn->rollback();
       throw $e;
   }
   ```

---

#### Wallet Balance Inconsistency

**Symptoms:**
- User balance doesn't match transaction history
- Negative wallet balances

**Solutions:**

1. **Audit Wallet Balances**
   ```sql
   -- Check balance consistency
   SELECT 
       u.id,
       u.username,
       u.wallet_balance as stored_balance,
       COALESCE(SUM(CASE WHEN t.type = 'credit' THEN t.amount ELSE -t.amount END), 0) as calculated_balance,
       (u.wallet_balance - COALESCE(SUM(CASE WHEN t.type = 'credit' THEN t.amount ELSE -t.amount END), 0)) as difference
   FROM users u
   LEFT JOIN transactions t ON u.id = t.user_id
   GROUP BY u.id, u.username, u.wallet_balance
   HAVING ABS(difference) > 0.01;
   ```

2. **Recalculate Balances**
   ```php
   function recalculateUserBalance($user_id) {
       global $conn;
       
       $conn->begin_transaction();
       try {
           // Calculate balance from transactions
           $stmt = $conn->prepare("
               SELECT 
                   COALESCE(SUM(CASE WHEN type = 'credit' THEN amount ELSE -amount END), 0) as balance
               FROM transactions 
               WHERE user_id = ?
           ");
           $stmt->bind_param("i", $user_id);
           $stmt->execute();
           $result = $stmt->get_result();
           $calculated_balance = $result->fetch_assoc()['balance'];
           
           // Update user balance
           $stmt = $conn->prepare("UPDATE users SET wallet_balance = ? WHERE id = ?");
           $stmt->bind_param("di", $calculated_balance, $user_id);
           $stmt->execute();
           
           $conn->commit();
           return $calculated_balance;
       } catch (Exception $e) {
           $conn->rollback();
           throw $e;
       }
   }
   ```

---

### Tournament Management Issues

#### Tournament Status Not Updating

**Symptoms:**
- Tournaments stuck in "Upcoming" status
- Winners not declared properly

**Solutions:**

1. **Manual Status Update**
   ```php
   // Create status update script
   function updateTournamentStatuses() {
       global $conn;
       
       // Update to Live
       $stmt = $conn->prepare("
           UPDATE tournaments 
           SET status = 'Live' 
           WHERE status = 'Upcoming' 
           AND match_time <= NOW() 
           AND match_time > DATE_SUB(NOW(), INTERVAL 2 HOUR)
       ");
       $stmt->execute();
       
       // Update to Completed (tournaments older than 2 hours)
       $stmt = $conn->prepare("
           UPDATE tournaments 
           SET status = 'Completed' 
           WHERE status = 'Live' 
           AND match_time < DATE_SUB(NOW(), INTERVAL 2 HOUR)
       ");
       $stmt->execute();
   }
   ```

2. **Set Up Cron Job**
   ```bash
   # Add to crontab (every 5 minutes)
   */5 * * * * /usr/bin/php /var/www/html/tournament/scripts/update_tournaments.php
   ```

---

#### Participant Limit Issues

**Error Message:**
```
Error: Tournament is full
```

**Solutions:**

1. **Check Participant Count**
   ```sql
   -- Verify participant counts
   SELECT 
       t.id,
       t.title,
       t.max_participants,
       COUNT(p.id) as current_participants
   FROM tournaments t
   LEFT JOIN participants p ON t.id = p.tournament_id
   GROUP BY t.id, t.title, t.max_participants;
   ```

2. **Fix Participant Limits**
   ```php
   function checkTournamentCapacity($tournament_id) {
       global $conn;
       
       $stmt = $conn->prepare("
           SELECT 
               t.max_participants,
               COUNT(p.id) as current_participants
           FROM tournaments t
           LEFT JOIN participants p ON t.id = p.tournament_id
           WHERE t.id = ?
           GROUP BY t.id, t.max_participants
       ");
       $stmt->bind_param("i", $tournament_id);
       $stmt->execute();
       $result = $stmt->get_result();
       $data = $result->fetch_assoc();
       
       return $data['current_participants'] < $data['max_participants'];
   }
   ```

---

### File Upload Issues

#### Upload Size Limit Exceeded

**Error Message:**
```
Warning: POST Content-Length of X bytes exceeds the limit
```

**Solutions:**

1. **Increase PHP Limits**
   ```ini
   ; In php.ini
   upload_max_filesize = 10M
   post_max_size = 12M
   max_execution_time = 300
   max_input_time = 300
   memory_limit = 256M
   ```

2. **Check Web Server Limits**
   
   **Apache (.htaccess):**
   ```apache
   LimitRequestBody 10485760  # 10MB
   ```
   
   **Nginx:**
   ```nginx
   client_max_body_size 10M;
   ```

---

#### File Type Validation Fails

**Symptoms:**
- Valid images rejected
- Invalid files accepted

**Solutions:**

1. **Proper MIME Type Checking**
   ```php
   function validateImageUpload($file) {
       // Check file size
       if ($file['size'] > 5 * 1024 * 1024) {
           throw new Exception("File too large (max 5MB)");
       }
       
       // Check upload error
       if ($file['error'] !== UPLOAD_ERR_OK) {
           throw new Exception("Upload error: " . $file['error']);
       }
       
       // Verify MIME type
       $allowed_types = ['image/jpeg', 'image/png', 'image/gif'];
       $finfo = finfo_open(FILEINFO_MIME_TYPE);
       $mime_type = finfo_file($finfo, $file['tmp_name']);
       finfo_close($finfo);
       
       if (!in_array($mime_type, $allowed_types)) {
           throw new Exception("Invalid file type: " . $mime_type);
       }
       
       // Additional security: check file signature
       $file_content = file_get_contents($file['tmp_name'], false, null, 0, 12);
       $signatures = [
           'image/jpeg' => ["\xFF\xD8\xFF"],
           'image/png' => ["\x89\x50\x4E\x47"],
           'image/gif' => ["\x47\x49\x46\x38"]
       ];
       
       $valid_signature = false;
       foreach ($signatures[$mime_type] as $signature) {
           if (strpos($file_content, $signature) === 0) {
               $valid_signature = true;
               break;
           }
       }
       
       if (!$valid_signature) {
           throw new Exception("File signature validation failed");
       }
       
       return true;
   }
   ```

---

### Performance Issues

#### Slow Page Loading

**Symptoms:**
- Pages take more than 3 seconds to load
- Database queries timing out

**Solutions:**

1. **Optimize Database Queries**
   ```sql
   -- Add missing indexes
   CREATE INDEX idx_tournaments_status_time ON tournaments (status, match_time);
   CREATE INDEX idx_transactions_user_date ON transactions (user_id, created_at);
   CREATE INDEX idx_participants_tournament ON participants (tournament_id);
   
   -- Analyze slow queries
   SET GLOBAL slow_query_log = 'ON';
   SET GLOBAL long_query_time = 2;
   ```

2. **Enable Query Caching**
   ```php
   // Simple query caching
   class QueryCache {
       private static $cache = [];
       
       public static function get($key) {
           return isset(self::$cache[$key]) ? self::$cache[$key] : null;
       }
       
       public static function set($key, $value, $ttl = 300) {
           self::$cache[$key] = [
               'data' => $value,
               'expires' => time() + $ttl
           ];
       }
       
       public static function isValid($key) {
           return isset(self::$cache[$key]) && 
                  self::$cache[$key]['expires'] > time();
       }
   }
   ```

3. **Optimize Images**
   ```bash
   # Install image optimization tools
   sudo apt-get install jpegoptim optipng
   
   # Optimize uploaded images
   jpegoptim --max=80 uploads/banners/*.jpg
   optipng uploads/banners/*.png
   ```

---

#### High Memory Usage

**Solutions:**

1. **Optimize PHP Memory Usage**
   ```php
   // Process large datasets in chunks
   function processUsersInBatches($batch_size = 1000) {
       $offset = 0;
       
       do {
           $stmt = $conn->prepare("SELECT * FROM users LIMIT ? OFFSET ?");
           $stmt->bind_param("ii", $batch_size, $offset);
           $stmt->execute();
           $result = $stmt->get_result();
           
           $users = $result->fetch_all(MYSQLI_ASSOC);
           
           foreach ($users as $user) {
               // Process user
               processUser($user);
           }
           
           $offset += $batch_size;
           
           // Free memory
           unset($users);
           gc_collect_cycles();
           
       } while (count($users) === $batch_size);
   }
   ```

2. **Database Connection Pooling**
   ```php
   class DatabasePool {
       private static $connections = [];
       private static $max_connections = 10;
       
       public static function getConnection() {
           if (count(self::$connections) < self::$max_connections) {
               $conn = new mysqli($host, $username, $password, $database);
               self::$connections[] = $conn;
               return $conn;
           }
           
           // Reuse existing connection
           return self::$connections[array_rand(self::$connections)];
       }
   }
   ```

---

## 🔍 Debugging Tools

### Error Logging

**Enable Comprehensive Logging:**
```php
// Error logging configuration
error_reporting(E_ALL);
ini_set('log_errors', 1);
ini_set('error_log', '/var/log/php/tournament_errors.log');

// Custom error handler
function customErrorHandler($severity, $message, $file, $line) {
    $log_message = date('Y-m-d H:i:s') . " [$severity] $message in $file on line $line\n";
    error_log($log_message, 3, '/var/log/php/tournament_errors.log');
}
set_error_handler('customErrorHandler');

// Exception handler
function customExceptionHandler($exception) {
    $log_message = date('Y-m-d H:i:s') . " Uncaught exception: " . $exception->getMessage() . 
                   " in " . $exception->getFile() . " on line " . $exception->getLine() . "\n";
    error_log($log_message, 3, '/var/log/php/tournament_errors.log');
}
set_exception_handler('customExceptionHandler');
```

### Database Query Debugging

**Query Performance Monitor:**
```php
class QueryDebugger {
    private static $queries = [];
    
    public static function logQuery($query, $execution_time, $rows_affected = 0) {
        self::$queries[] = [
            'query' => $query,
            'time' => $execution_time,
            'rows' => $rows_affected,
            'timestamp' => microtime(true)
        ];
    }
    
    public static function getSlowQueries($threshold = 1.0) {
        return array_filter(self::$queries, function($q) use ($threshold) {
            return $q['time'] > $threshold;
        });
    }
    
    public static function getTotalTime() {
        return array_sum(array_column(self::$queries, 'time'));
    }
}

// Usage in database operations
$start_time = microtime(true);
$result = $stmt->execute();
$execution_time = microtime(true) - $start_time;
QueryDebugger::logQuery($query, $execution_time, $stmt->affected_rows);
```

### Network Debugging

**Check Connectivity Issues:**
```bash
# Test database connection
telnet localhost 3306

# Check web server response
curl -I http://localhost/tournament/

# Test DNS resolution
nslookup your-domain.com

# Check firewall rules
sudo iptables -L
sudo ufw status
```

---

## 📋 Maintenance Checklist

### Daily Tasks
- [ ] Check error logs for new issues
- [ ] Verify database backups completed
- [ ] Monitor disk space usage
- [ ] Check recent user registrations for anomalies
- [ ] Review failed login attempts

### Weekly Tasks  
- [ ] Update system packages
- [ ] Analyze slow query log
- [ ] Check file upload directory sizes
- [ ] Review financial transaction logs
- [ ] Test backup restoration process

### Monthly Tasks
- [ ] Full security audit
- [ ] Performance optimization review
- [ ] Database optimization (OPTIMIZE TABLE)
- [ ] Clean up old log files
- [ ] Review and update documentation

---

**This troubleshooting guide covers the most common issues encountered with the tournament platform and provides systematic solutions for each problem.**
