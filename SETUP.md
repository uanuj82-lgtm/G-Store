# G-Store Setup Guide

## New Features Added

### 1. **Email Login with OTP Verification**
- Users can now login using their email address
- OTP (One-Time Password) is sent to the registered email
- Secure email verification before access
- Automatic token generation upon successful verification

### 2. **Game Currency Packs System**
- Added 6 different currency pack options:
  - Starter Pack: 50 coins (₹49)
  - Silver Pack: 100 + 10 bonus coins (₹99)
  - Gold Pack: 250 + 25 bonus coins (₹249)
  - Platinum Pack: 500 + 100 bonus coins (₹499)
  - Diamond Pack: 1000 + 300 bonus coins (₹999)
  - Ultimate Pack: 2000 + 700 bonus coins (₹1999)

### 3. **MongoDB Integration**
- All user and order data stored in MongoDB
- Real-time order tracking
- Complete purchase history

### 4. **Logout Functionality**
- Added logout button in navigation menu
- User authentication state management
- Secure session termination

### 5. **Purchase Confirmation Emails**
- Automatic email sent to user after purchase
- Order details included (Order ID, currency amount, price, date)
- Game account information included
- Professional HTML formatted email template

### 6. **Improved Desktop Responsiveness**
- Enhanced layout for large screens (1024px+)
- Better spacing and padding
- Optimized card layouts
- Improved navigation menu
- Better typography scaling

## Installation & Setup

### Backend Setup

1. **Install Dependencies**
```bash
cd backend
npm install
```

2. **Configure Environment Variables**
Edit the `.env` file with your settings:
```env
# Server
PORT=5000
NODE_ENV=development

# Database (Local MongoDB)
MONGODB_URI=mongodb://localhost:27017/gstore

# JWT
JWT_SECRET=your_jwt_secret_key_change_in_production
JWT_EXPIRE=7d

# Email Configuration (Gmail with App Password)
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
EMAIL_FROM=noreply@gstore.com

# OTP Settings
OTP_EXPIRY=10

# Frontend URL
FRONTEND_URL=http://localhost:5173
```

3. **Start MongoDB**
```bash
# If using local MongoDB
mongod
```

4. **Run Backend Server**
```bash
npm run dev
```
Backend will be available at `http://localhost:5000`

### Frontend Setup

1. **Install Dependencies**
```bash
cd frontend
npm install
```

2. **Configure Environment Variables**
The `.env` file is already configured:
```env
VITE_API_URL=http://localhost:5000
```

3. **Start Development Server**
```bash
npm run dev
```
Frontend will be available at `http://localhost:5173`

## Email Configuration

### Gmail Setup (Recommended)

1. Go to [Google Account Security](https://myaccount.google.com/security)
2. Enable "2-Step Verification"
3. Go to "App passwords" and create a new app password for "Mail" on "Windows Computer"
4. Copy the 16-character password
5. Use this password in `EMAIL_PASSWORD` field in `.env`

## API Endpoints

### Authentication
- `POST /api/auth/send-otp` - Send OTP to email
- `POST /api/auth/verify-otp` - Verify OTP and login
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/current-user` - Get current user info

### Orders
- `POST /api/orders/create` - Create a currency pack order
- `GET /api/orders` - Get all orders for user
- `GET /api/orders/:id` - Get specific order details

### Products
- `GET /api/products` - Get all products

## Usage

### User Login Flow
1. Go to `/login` page
2. Enter email and name
3. Click "Send OTP"
4. Check email for OTP
5. Enter OTP
6. Add game username and server ID
7. Click "Verify"
8. User is logged in

### Purchasing Currency
1. Click "Buy Currency" from navigation
2. Select desired currency pack
3. Enter game username and server ID
4. Click "Buy Now"
5. Order confirmation email sent automatically
6. User redirected to home page

### Logout
1. Click on profile area in navigation (desktop)
2. Click "Logout" button
3. User session terminated

## Database Structure

### Users Collection
```javascript
{
  name: String,
  email: String (unique),
  password: String (hashed),
  isVerified: Boolean,
  gameAccount: {
    username: String,
    serverId: String
  },
  otp: {
    code: String,
    expiresAt: Date
  }
}
```

### Orders Collection
```javascript
{
  orderId: String (unique),
  userId: ObjectId (ref: User),
  productName: String,
  quantityPack: {
    name: String,
    amount: Number,
    currency: String,
    price: Number
  },
  amount: Number,
  gameAccount: {
    username: String,
    serverId: String
  },
  status: String (Pending/Processing/Completed/Failed/Cancelled),
  paymentMethod: String,
  transactionId: String,
  createdAt: Date,
  completedAt: Date
}
```

## Features Details

### Security Features
- JWT-based authentication
- Password hashing with bcryptjs
- OTP verification for email
- CORS protection
- Helmet.js for HTTP headers
- Express validator for input validation

### Email Features
- OTP sending
- Order confirmation emails
- Game account details in emails
- Professional HTML templates

### Responsive Design
- Mobile-first approach
- Tailwind CSS for styling
- Works on all screen sizes
- Enhanced desktop experience

## Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running: `mongod`
- Check `MONGODB_URI` in `.env`
- Verify port 27017 is available

### Email Not Sending
- Check email credentials in `.env`
- Verify Gmail app password is set correctly
- Check "Less secure app access" if using older Gmail account
- Check spam/trash folder

### CORS Error
- Ensure `FRONTEND_URL` is correct in backend `.env`
- Frontend and backend should have different ports
- Check CORS configuration in `server.js`

### OTP Not Received
- Check spam/trash folder
- Verify email in `.env` is correct
- Check email service status
- OTP expires in 10 minutes

## Future Enhancements

- Payment gateway integration (Razorpay, Stripe)
- Admin dashboard
- Order management system
- Game account linking
- Referral system
- Support tickets
- Real-time notifications
- Multiple language support

## Support

For issues or questions, contact: support@gstore.com

---

**Last Updated**: 2024
**Version**: 1.0.0
