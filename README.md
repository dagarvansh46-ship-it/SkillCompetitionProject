# Incredible India - Full Stack Application

A comprehensive web application showcasing India's heritage monuments with virtual tours, user authentication, and admin management.

## Features

### Frontend
- **Main Site**: Interactive monument tours with detailed information
- **Categories**: Organized monument categories (Historical, Religious, Natural, etc.)
- **Responsive Design**: Dark theme with modern UI
- **Virtual Tours**: Step-by-step guided tours for each monument

### Backend
- **Express.js Server**: RESTful API with session management
- **MongoDB Database**: User, Monument, and Category data storage
- **Authentication**: JWT and session-based login system
- **Admin Panel**: Full CRUD operations for content management

### Admin Panel
- **Dashboard**: Statistics and overview
- **User Management**: Create, edit, delete users and manage roles
- **Monument Management**: Add/edit monument details and tours
- **Category Management**: Organize monuments by categories

## Tech Stack

- **Frontend**: EJS templates, CSS3, JavaScript
- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: bcryptjs, express-session
- **Other**: CORS, dotenv

## Installation & Setup

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or cloud instance)
- npm or yarn

### 1. Install Dependencies
```bash
npm install
```

### 2. Environment Setup
Create a `.env` file in the root directory:
```env
MONGODB_URI=mongodb://localhost:27017/incredible-india
SESSION_SECRET=your-secret-key-here
PORT=3000
```

### 3. Start MongoDB
Make sure MongoDB is running on your system:
```bash
# For local MongoDB
mongod
```

### 4. Run the Application
```bash
npm start
# or
node server.js
```

### 5. Access the Application
- **Main Site**: http://localhost:3000
- **Login**: http://localhost:3000/login
- **Admin Panel**: http://localhost:3000/admin

## Default Admin Credentials

- **Email**: admin@incredibleindia.com
- **Password**: admin123

## Project Structure

```
incredible-india/
├── models/                 # MongoDB schemas
│   ├── User.js
│   ├── Monument.js
│   └── Category.js
├── routes/                 # API endpoints
│   ├── auth.js
│   ├── monuments.js
│   ├── categories.js
│   └── admin.js
├── views/                  # EJS templates
│   ├── index.ejs          # Main site
│   ├── login.ejs          # Login page
│   ├── admin.ejs          # Admin panel
│   └── 403.ejs            # Access denied
├── middleware/
│   └── auth.js            # Authentication middleware
├── public/                # Static assets (CSS, JS, images)
├── package.json
├── server.js              # Main server file
└── README.md
```

## API Endpoints

### Authentication
- `POST /api/auth/web-login` - User login
- `POST /api/auth/logout` - User logout
- `POST /api/auth/register` - User registration

### Monuments
- `GET /api/monuments` - Get all monuments
- `GET /api/monuments/:id` - Get monument by ID
- `POST /api/monuments` - Create monument (admin)
- `PUT /api/monuments/:id` - Update monument (admin)
- `DELETE /api/monuments/:id` - Delete monument (admin)

### Categories
- `GET /api/categories` - Get all categories
- `GET /api/categories/:id` - Get category by ID
- `POST /api/categories` - Create category (admin)
- `PUT /api/categories/:id` - Update category (admin)
- `DELETE /api/categories/:id` - Delete category (admin)

### Admin
- `GET /api/admin/dashboard` - Dashboard statistics
- `GET /api/admin/users` - Get all users
- `POST /api/admin/users` - Create user
- `PUT /api/admin/users/:id` - Update user
- `DELETE /api/admin/users/:id` - Delete user
- `PUT /api/admin/users/:id/role` - Change user role

## Features Overview

### Virtual Tours
Each monument includes:
- Historical background
- Visit information (time, fees, best season)
- Step-by-step virtual tour guide
- Interactive modal displays

### User Management
- Role-based access (User/Admin)
- Session-based authentication
- Secure password hashing

### Admin Features
- Real-time statistics dashboard
- CRUD operations for all content
- User role management
- Modal-based editing interface

## Development

### Adding New Monuments
1. Access admin panel
2. Navigate to "Monuments" section
3. Click "Add Monument"
4. Fill in details: title, location, history, visit info, category
5. Save to database

### Customizing Categories
1. Go to admin panel
2. Use "Categories" section
3. Add/edit category names and descriptions
4. Assign monuments to categories

## Troubleshooting

### Common Issues
1. **MongoDB Connection Error**: Ensure MongoDB is running and URI is correct
2. **Port Already in Use**: Change PORT in .env file
3. **Session Issues**: Clear browser cookies and try again

### Node.js Installation Issues
If you encounter problems installing Node.js:
1. Download from https://nodejs.org/
2. Run the installer as administrator
3. Restart your terminal/command prompt
4. Verify with `node --version` and `npm --version`

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the MIT License.
