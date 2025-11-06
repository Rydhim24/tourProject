# Tour Project

A Node.js application for managing tours and user bookings. This project is built using Express.js and MongoDB.

## Features

- User authentication and authorization
- Tour management system
- Booking system
- User profile management
- Email notifications
- Interactive tour maps
- Payment integration

## Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- Pug Templates
- JSON Web Tokens (JWT)
- Stripe (for payments)

## Installation

1. Clone the repository
```bash
git clone https://github.com/Rydhim24/tourProject.git
```

2. Install dependencies
```bash
npm install
```

3. Create a config.env file in the root directory and add your environment variables:
```env
NODE_ENV=development
PORT=3000
DATABASE=your_mongodb_connection_string
DATABASE_PASSWORD=your_database_password
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=90d
JWT_COOKIE_EXPIRES_IN=90
```

4. Start the development server
```bash
npm start
```

## Project Structure

- `controllers/` - Application controllers
- `models/` - Database models
- `routes/` - API routes
- `public/` - Static files
- `views/` - Pug templates
- `utils/` - Utility functions

## API Endpoints

- `/api/v1/tours` - Tour routes
- `/api/v1/users` - User routes
- `/api/v1/bookings` - Booking routes

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## License

[MIT](https://choosealicense.com/licenses/mit/)