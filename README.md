# CookMate
- Recipe Sharing Mobile App
A full-stack recipe sharing mobile application built with React Native (Expo) and Node.js. Users can create, share, and discover recipes, search by ingredients, and manage their personal recipe collections.

# Features
User Authentication - Register, login
Recipe Management - Create and view recipes
Search by Ingredients - Find recipes based on available ingredients 
Recipe Discovery - Browse and explore community recipes
Like System - Like and save favorite recipes
Image Upload - Add photos to recipes
Responsive Design - Works seamlessly on iOS and Android

# Tech Stack
_Frontend (Mobile App)_
React Native with Expo
React Navigation for navigation
React Native Paper for UI components
Axios for API calls
Expo Image Picker for photo uploads

_Backend (API Server)_

Node.js with Express.js
MongoDB with Mongoose ODM
JWT for authentication
Bcrypt for password hashing
Multer for file uploads
CORS for cross-origin requests

# Project Structure

CookMate/
├── cookmate-frontend/          # React Native (Expo) mobile app
│   ├── src/
│   │   ├── components/         # Reusable UI components
│   │   ├── screens/           # App screens
│   │   ├── services/          # API calls and utilities
│   │   ├── navigation/        # Navigation configuration
│   │   ├── styles/           
│   │   └── utils/            # Helper functions and constants
│   ├── assets/              
│   ├── App.js               # App entry point
│   └── package.json
│
├── cookmate-backend/           
│   ├── src/
│   │   ├── controllers/       # Request handlers
│   │   ├── models/           # Database models
│   │   ├── routes/           
│   │   ├── middleware/       # Custom middleware
│   │   └── app.js           
│   ├── uploads/              
│   ├── server.js            
│   └── package.json
│
└── README.md


# Getting Started

_Prerequisites_

Make sure you have the following installed:

Node.js (v14 or higher)
npm or yarn
MongoDB (local installation or MongoDB Atlas)
Expo CLI (npm install -g expo-cli)
ngrok for tunneling (Download here)
Expo Go app on your mobile device


**Installation & Setup**
_1.Clone the Repository_
     git clone <your-repo-url>
     cd CookMate
   
_2.Backend Setup_
     # Navigate to backend directory
    cd cookmate-backend
    
    # Install dependencies
    npm install
    
    # Create environment file
    cp .env.example .env

Configure your .env file:
      PORT=5000
      MONGODB_URI=mongodb://localhost:27017/cookmate
      JWT_SECRET=your-super-secret-jwt-key
      NODE_ENV=development

Start MongoDB:

  If using local MongoDB: mongod
  If using MongoDB Atlas: Update the MONGODB_URI with your Atlas connection string

Start the backend server:
    npm run dev
    # or
    node server.js
You should see:
Connected to MongoDB
Server running on port 5000


_3. Frontend Setup_
Open a new terminal and navigate to the frontend:
  # Navigate to frontend directory
  cd cookmate-frontend
  
  # Install dependencies
  npm install
  
_4. Set up ngrok for API Access_
Open a new terminal and start ngrok:
  # Start ngrok tunnel to backend port
  C:\ngrok\ngrok.exe http 5000 

Copy the HTTPS URL from ngrok (e.g., https://abc123.ngrok-free.app)

Update API Configuration:
Edit cookmate-frontend/src/utils/constants.js:
  // Replace with your ngrok URL (include /api)
  export const API_BASE_URL = 'https://your-ngrok-url.ngrok-free.app/api';
  
  export const RECIPE_CATEGORIES = [
    'Breakfast',
    'Lunch', 
    'Dinner',
    'Snack',
    'Dessert',
    'Appetizer',
    'Beverage'
  ];
  
  export const DIFFICULTY_LEVELS = ['Easy', 'Medium', 'Hard'];


_5. Start the Mobile App_
# In the cookmate-frontend directory
  npx expo start --clear --tunnel

This will open the Expo Dev Tools in your browser.


_6. Run on Your Device_
Install Expo Go from App Store (iOS) or Google Play Store (Android)
Scan the QR code from Expo Dev Tools with your device
The app will load on your mobile device



🔧 Development Workflow
Running the Complete Stack
You need 3 terminal windows running simultaneously:

Backend Server:
cd cookmate-backend
npm start

ngrok Tunnel:
ngrok http 5000

Frontend App:
cd cookmate-frontend
expo start


Making Changes

Backend Changes: The server will restart automatically if you use nodemon
Frontend Changes: The Expo app will reload automatically when you save files
API URL Changes: If you restart ngrok, update the constants.js file with the new URL

📡 API Endpoints
Authentication

POST /api/auth/register - Register a new user
POST /api/auth/login - User login
GET /api/auth/profile - Get user profile (authenticated)

Recipes

GET /api/recipes - Get all recipes (with pagination)
POST /api/recipes - Create a new recipe (authenticated)
GET /api/recipes/:id - Get recipe by ID
GET /api/recipes/search-by-ingredients - Search recipes by ingredients
POST /api/recipes/:id/like - Like/unlike a recipe (authenticated)

Health Check

GET /api/health - Server health check

🗄️ Database Schema
User Model
javascript{
  username: String (required, unique),
  email: String (required, unique),
  password: String (required, hashed),
  profileImage: String,
  createdAt: Date,
  updatedAt: Date
}
Recipe Model
javascript{
  title: String (required),
  description: String (required),
  ingredients: [{ name: String, quantity: String, unit: String }],
  steps: [{ stepNumber: Number, instruction: String }],
  cookingTime: Number (minutes),
  difficulty: String (Easy/Medium/Hard),
  category: String,
  tags: [String],
  image: String,
  author: ObjectId (ref: User),
  likes: [ObjectId] (ref: User),
  createdAt: Date,
  updatedAt: Date
}
🔐 Authentication
The app uses JWT (JSON Web Tokens) for authentication:

Tokens are stored securely using Expo SecureStore
All authenticated routes require a valid JWT in the Authorization header
Tokens expire after 7 days

📱 App Screens

Authentication

Login Screen
Register Screen


Main App

Home Screen (Recipe feed)
Search by Ingredients
Add Recipe Screen
Recipe Detail Screen
Profile Screen



🚧 Troubleshooting
Common Issues
1. "Cannot connect to server" Error:

Ensure backend server is running on port 5000
Check if ngrok is active and forwarding correctly
Verify the API_BASE_URL in constants.js matches your ngrok URL

2. "404 Not Found" on API calls:

Make sure your API_BASE_URL includes /api at the end
Example: https://abc123.ngrok-free.app/api

3. MongoDB Connection Error:

Ensure MongoDB is running locally or check Atlas connection string
Verify the MONGODB_URI in your .env file

4. Image Upload Issues:

Check that the /uploads directory exists in the backend
Ensure proper file permissions

5. Expo App Won't Load:

Make sure your mobile device and computer are on the same network
Try restarting the Expo development server

Testing API Endpoints
You can test the API using curl:
Health check
curl https://your-ngrok-url.ngrok-free.app/api/health

# Test login
curl -X POST https://your-ngrok-url.ngrok-free.app/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'
🔄 Environment Variables
Backend (.env)
envPORT=5000
MONGODB_URI=mongodb://localhost:27017/cookmate
JWT_SECRET=your-super-secret-jwt-key-make-it-long-and-random
NODE_ENV=development
Frontend (constants.js)
javascriptexport const API_BASE_URL = 'https://your-ngrok-url.ngrok-free.app/api';

