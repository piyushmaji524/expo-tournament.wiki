# Admin Guide

Comprehensive administration guide for managing the Expo Tournament platform.

## 🔐 Admin Access

### Logging In

1. **Admin Login Page**
   - Navigate to `/admin/login.php`
   - Use your admin credentials
   - Default: username `admin`, password `admin123`

2. **Security Recommendations**
   - Change default password immediately
   - Use strong, unique passwords
   - Enable two-factor authentication if available
   - Log out when finished

### Admin Dashboard Overview

The admin dashboard provides:
- **User Statistics**: Total users, new registrations
- **Tournament Metrics**: Active tournaments, total participants
- **Financial Overview**: Deposit requests, withdrawal requests
- **Quick Actions**: Access to all management functions

## 🏆 Tournament Management

### Creating Tournaments

1. **Navigate to Tournament Management**
   - Go to Admin → Tournaments → Create New

2. **Fill Tournament Details**
   ```
   Title: PUBG Mobile Championship
   Game: PUBG Mobile
   Entry Fee: ₹100.00
   Prize Pool: ₹800.00
   Commission: 20% (your platform fee)
   Match Time: 2025-09-15 18:00:00
   ```

3. **Tournament Settings**
   - **Status**: Automatically set to "Upcoming"
   - **Room ID**: Leave empty (add when tournament goes live)
   - **Room Password**: Leave empty (add when tournament goes live)

### Managing Active Tournaments

#### Tournament States
- **Upcoming**: Players can join, room details not yet available
- **Live**: Tournament in progress, room details visible to participants
- **Completed**: Tournament finished, winner declared

#### Making Tournament Live

1. **Go to Tournament Management**
2. **Select Tournament** → "Manage"
3. **Update Room Details**
   ```
   Room ID: 123456789
   Room Password: EXPO2025
   Status: Live
   ```
4. **Save Changes**

#### Declaring Winners

1. **Select Completed Tournament**
2. **Go to "Manage Tournament"**
3. **Winner Declaration Section**
   - Select winner from participants list
   - Verify prize amount calculation
   - Click "Declare Winner & Distribute Prize"

4. **Automatic Actions**
   - Prize money added to winner's wallet
   - Transaction record created
   - Tournament status set to "Completed"
   - Commission deducted from prize pool

### Tournament Analytics

Track performance with:
- **Participation Rates**: How many users join tournaments
- **Revenue Metrics**: Commission earned per tournament
- **Popular Games**: Which games attract most players
- **Time Analysis**: Best tournament timings

## 👥 User Management

### User Overview Dashboard

Monitor users with:
- **Total Registered Users**
- **Active Users** (logged in recently)
- **New Registrations** (daily/weekly/monthly)
- **User Wallet Balances**

### Individual User Management

#### Viewing User Details

1. **Go to User Management**
2. **Search or Browse Users**
3. **Click on Username** for detailed view

User details include:
- Personal information (username, email, phone)
- Wallet balance and transaction history
- Tournament participation history
- Referral statistics
- Registration date and activity

#### User Actions

**Account Management**
- View complete user profile
- Check transaction history
- See tournament participation
- Monitor referral activities

**Financial Actions**
- Adjust wallet balance (if needed)
- View deposit/withdrawal history
- Handle payment disputes

### User Search and Filtering

Search users by:
- Username
- Email address
- Phone number
- Registration date
- Wallet balance range

## 💰 Financial Management

### Deposit Management

#### Viewing Deposit Requests

1. **Go to Admin → Deposits**
2. **See all pending requests** with:
   - User information
   - Deposit amount
   - Transaction ID provided by user
   - Submission date

#### Processing Deposits

**For Each Request:**
1. **Verify Payment**
   - Check your UPI/bank account
   - Match transaction ID with actual payment
   - Verify amount matches

2. **Approve or Reject**
   ```
   Action: Approve
   Admin Note: "Payment verified - UPI transaction ID confirmed"
   
   OR
   
   Action: Reject
   Admin Note: "Transaction ID not found in payment records"
   ```

3. **Automatic Processing**
   - Approved: Money added to user wallet + transaction record
   - Rejected: User notified, no money added

### Withdrawal Management

#### Processing Withdrawals

1. **Review Withdrawal Requests**
   - Check user's wallet balance
   - Verify UPI ID format
   - Confirm withdrawal amount

2. **Make Payment**
   - Send money to user's UPI ID
   - Note transaction reference

3. **Update Status**
   ```
   Status: Approved
   Admin Note: "Paid via UPI - Ref: TXN123456789"
   
   OR
   
   Status: Rejected
   Admin Note: "Invalid UPI ID format"
   ```

### Financial Reports

Generate reports for:
- **Daily Revenue**: Total commission earned
- **User Deposits**: Money added to platform
- **User Withdrawals**: Money paid out
- **Tournament Revenue**: Commission from tournaments
- **Pending Payments**: Outstanding deposits/withdrawals

## 🖼️ Banner Management

### Creating Promotional Banners

1. **Go to Admin → Banners**
2. **Upload New Banner**
   ```
   Title: "Join Tournament Now!"
   Image: Upload JPG/PNG (recommended: 1200x400px)
   Link URL: (optional - where banner clicks go)
   Display Order: 1 (higher numbers show first)
   Status: Active
   ```

### Managing Existing Banners

- **Reorder**: Change display sequence
- **Activate/Deactivate**: Show/hide banners
- **Update**: Change banner image or text
- **Delete**: Remove banners permanently

### Banner Best Practices

- **Image Size**: 1200x400 pixels for best quality
- **File Format**: JPG or PNG
- **File Size**: Keep under 500KB for fast loading
- **Content**: Clear, engaging tournament promotions

## 📄 Content Management

### Legal Pages

Manage important legal content:

1. **Terms & Conditions**
   - Platform usage rules
   - User responsibilities
   - Tournament guidelines

2. **Privacy Policy**
   - Data collection practices
   - Information usage
   - User privacy rights

3. **Refund Policy**
   - Payment refund conditions
   - Tournament cancellation policies
   - Dispute resolution process

#### Updating Legal Content

1. **Go to Admin → Legal Pages**
2. **Select Page Type**
3. **Edit Content** using rich text editor
4. **Save Changes**

### Platform Settings

#### General Settings

Configure platform-wide settings:
```
Site Name: Expo Tournament
Contact Email: admin@expo-tournament.com
Support Phone: +91-XXXXXXXXXX
Timezone: Asia/Kolkata
```

#### Payment Settings

Configure payment options:
```
Admin UPI ID: admin@paytm
QR Code: Upload payment QR code
Minimum Deposit: ₹50
Minimum Withdrawal: ₹100
```

#### Referral Settings

Set referral rewards:
```
Referrer Reward: ₹50 (person who refers)
Referred Reward: ₹25 (new user)
Maximum Referrals per User: 100
```

## 📊 Analytics and Reporting

### Dashboard Metrics

Monitor key performance indicators:
- **User Growth**: New registrations over time
- **Tournament Participation**: Average participants per tournament
- **Revenue Trends**: Commission earnings
- **User Engagement**: Active users, retention rates

### Generating Reports

**User Reports**
- Registration statistics
- User activity levels
- Geographic distribution
- Device usage (mobile vs desktop)

**Financial Reports**
- Revenue by time period
- Commission earnings
- Deposit/withdrawal volumes
- Outstanding payments

**Tournament Reports**
- Most popular games
- Peak participation times
- Average tournament size
- Win/loss distributions

## 🔧 System Maintenance

### Regular Maintenance Tasks

#### Daily Tasks
- [ ] Review and process deposit requests
- [ ] Check withdrawal requests
- [ ] Monitor tournament activities
- [ ] Respond to user support queries

#### Weekly Tasks
- [ ] Generate financial reports
- [ ] Review user feedback
- [ ] Update tournament schedules
- [ ] Check system performance

#### Monthly Tasks
- [ ] Analyze platform metrics
- [ ] Update legal content if needed
- [ ] Review security settings
- [ ] Plan new features/improvements

### Database Maintenance

**Regular Cleanup**
```sql
-- Archive old transactions (older than 1 year)
-- Clean up expired sessions
-- Optimize database tables
-- Backup important data
```

**Performance Monitoring**
- Check database query performance
- Monitor server resource usage
- Review error logs
- Update PHP/MySQL versions

## 🛡️ Security Management

### Admin Security Best Practices

1. **Account Security**
   - Use strong passwords
   - Enable two-factor authentication
   - Regular password changes
   - Limited admin account sharing

2. **System Security**
   - Keep software updated
   - Monitor login attempts
   - Review access logs
   - Secure file permissions

3. **Data Protection**
   - Regular database backups
   - Encrypt sensitive data
   - Secure payment information
   - Monitor for suspicious activities

### Handling Security Incidents

**If You Suspect a Breach:**
1. Immediately change admin passwords
2. Review recent admin activities
3. Check for unauthorized transactions
4. Contact technical support
5. Document the incident

## 📞 User Support

### Handling User Queries

**Common Support Topics:**
- Deposit approval delays
- Withdrawal processing issues
- Tournament participation problems
- Account access difficulties
- Technical issues

**Support Best Practices:**
1. Respond promptly (within 24 hours)
2. Be professional and helpful
3. Verify user identity before account changes
4. Document all support interactions
5. Escalate complex issues appropriately

### Dispute Resolution

**Payment Disputes:**
1. Gather all relevant information
2. Check transaction records
3. Verify payment proof
4. Make fair decisions
5. Document resolution

**Tournament Disputes:**
1. Review tournament rules
2. Check game evidence if available
3. Consult other participants if needed
4. Make impartial decisions
5. Communicate clearly with all parties

## 🚀 Growth and Optimization

### Platform Growth Strategies

1. **User Acquisition**
   - Referral program optimization
   - Social media promotion
   - Gaming community partnerships
   - Competitive prize pools

2. **User Retention**
   - Regular tournament schedules
   - Diverse game offerings
   - Responsive customer support
   - Fair play enforcement

3. **Revenue Optimization**
   - Balanced commission rates
   - Premium tournament options
   - Sponsorship opportunities
   - Additional revenue streams

### Performance Optimization

**Technical Improvements:**
- Optimize database queries
- Implement caching strategies
- Compress images and assets
- Monitor server performance

**User Experience:**
- Simplify registration process
- Improve mobile responsiveness
- Faster payment processing
- Clear tournament instructions

---

**Master your platform administration and create amazing tournament experiences! 🎮⚡**
