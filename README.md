🏠 StayNest – Smart PG & Hostel Finder Platform

Find your perfect stay near SGGS Nanded.

StayNest is a MERN Stack-based accommodation discovery platform designed specifically for students of Shri Guru Gobind Singhji Institute of Engineering and Technology (SGGS), Nanded.

Finding safe, affordable and reliable accommodation near college can be challenging for students, especially those coming from different cities. StayNest aims to solve this problem by creating a centralized platform that connects students with landlords and provides college administrators with tools to monitor and manage off-campus accommodation.

The platform creates a trusted ecosystem where students can discover PGs and hostels, landlords can manage their properties, and administrators can verify listings and maintain platform safety.

🎯 Problem Statement

Students searching for accommodation near SGGS Nanded often face several challenges:

Difficulty finding reliable and verified PGs and hostels.
Lack of transparent information about rent, facilities and location.
Difficulty comparing accommodation options.
Limited information about distance and routes from college.
Safety concerns when choosing accommodation in unfamiliar areas.
Lack of a centralized platform connecting students and property owners.

StayNest addresses these challenges by bringing accommodation discovery, property management, location-based services and student safety features into one platform.

✨ Key Features
🎓 1. Student Module

Designed specifically for SGGS students to make accommodation discovery easier and safer.

Student Registration & Login: Secure authentication for students.
SGGS Email Verification: Student verification using official @sggs.ac.in email addresses.
PG & Hostel Discovery: Browse available and verified accommodation near SGGS.
Smart Search: Search for PGs and hostels based on preferences.
Property Details: Explore room information, rent, facilities, images and availability.
Google Maps Integration: View property locations and directions from SGGS.
Distance & Travel Time: Understand the distance and estimated walking time from college.
Safety Score: AI-assisted location safety assessment.
Reviews & Ratings: Share accommodation experiences and evaluate properties.
🏠 2. Landlord Module

Provides landlords with tools to manage their accommodation listings and booking activities.

Landlord Registration: Create and manage landlord accounts.
Property Management: Add, update and manage PG and hostel listings.
Property Images: Upload accommodation photographs.
Interactive Map Location: Pin property locations using map integration.
Booking Management: View, accept or reject student booking requests.
Dashboard: Monitor property listings, bookings and earnings.
Property Verification: Submit property information for administrator verification.
🛡️ 3. Admin Module

Designed to maintain platform reliability, property authenticity and student safety.

Admin Dashboard: Centralized management of platform activities.
Landlord Verification: Review and verify landlord accounts.
Property Verification: Approve or reject property listings.
Safety Dashboard: Monitor accommodation-related safety information.
Emergency Alerts: Provide an emergency alert mechanism.
Platform Analytics: Monitor users, properties and booking statistics.
Dispute Resolution: Manage reported issues between students and landlords.
🤖 AI-Powered Features

StayNest aims to integrate intelligent features to improve accommodation discovery and decision-making.

AI Feature	Description
Safety Score	Assists students in evaluating accommodation location safety using available location information.
Route Finder	Helps students understand routes, distance and estimated travel time from SGGS.
Review Summarizer	Generates concise summaries of student reviews.
Price Predictor	Estimates reasonable rental prices using relevant property information.
Roommate Matcher	Helps students identify compatible roommates based on preferences.

Note: AI-powered features should be considered implemented only where the corresponding AI service and functionality are actually integrated and tested.

🗺️ Location-Based Services

Location intelligence is an important part of StayNest.

The platform uses Google Maps services to help students understand where accommodation properties are located relative to SGGS Nanded.

Key capabilities include:

Property location visualization.
Interactive map-based property selection.
Directions from SGGS College to accommodation.
Estimated travel distance.
Estimated walking duration.
Geographical information to support accommodation decisions.
🛠️ Technology Stack

StayNest follows the MERN Stack architecture.

Frontend
React.js – Building interactive user interfaces.
Vite – Frontend development and build tooling.
Tailwind CSS – Responsive UI styling.
React Router – Client-side navigation.
Axios – Communication with backend APIs.
Heroicons – UI icons.
Backend
Node.js – JavaScript runtime environment.
Express.js – REST API development.
JWT – Authentication and authorization.
Nodemailer – Email-based OTP verification.
Multer – Property image upload handling.
Database
MongoDB Atlas – Cloud database.
Mongoose – MongoDB object modeling (if used in the implementation).
External APIs & Services
Google Maps JavaScript API.
Google Directions API.
Google Places API.
Google Geocoding API.
Additional Integration
Razorpay – Planned payment integration.
🏗️ Application Architecture

StayNest follows a client-server architecture.

text
                STUDENTS / LANDLORDS / ADMIN
                            |
                            |
                     React Frontend
                       (Vite)
                            |
                       Axios API
                            |
                            |
                  Node.js + Express.js
                            |
              ---------------------------
              |            |            |
          Controllers    Middleware    Routes
              |            |            |
              ---------------------------
                            |
                      Mongoose ODM
                            |
                      MongoDB Atlas
                            |
                 External API Services
                            |
                     Google Maps APIs

Architecture Explanation
Frontend Layer: React manages pages, components, navigation and user interactions.
API Layer: Express.js provides RESTful endpoints for frontend communication.
Controller Layer: Handles application logic and request processing.
Middleware Layer: Handles authentication, authorization and file uploads.
Database Layer: MongoDB stores users, properties, bookings, reviews and payment-related records.
External Services: Google Maps APIs provide geographical information and navigation-related functionality.
📁 Project Structure
text
staynest/
│
├── backend/
│   ├── config/
│   │   ├── db.js
│   │   └── razorpay.js
│   │
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── propertyController.js
│   │   ├── bookingController.js
│   │   ├── reviewController.js
│   │   └── adminController.js
│   │
│   ├── middleware/
│   │   ├── auth.js
│   │   └── upload.js
│   │
│   ├── models/
│   │   ├── User.js
│   │   ├── Property.js
│   │   ├── Booking.js
│   │   ├── Review.js
│   │   └── Payment.js
│   │
│   ├── routes/
│   │   ├── auth.js
│   │   ├── properties.js
│   │   ├── bookings.js
│   │   ├── reviews.js
│   │   └── admin.js
│   │
│   ├── utils/
│   │   ├── sendEmail.js
│   │   ├── generateOTP.js
│   │   └── apiResponse.js
│   │
│   ├── uploads/
│   ├── .env.example
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   ├── student/
│   │   │   ├── landlord/
│   │   │   └── admin/
│   │   │
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Properties.jsx
│   │   │   ├── PropertyDetail.jsx
│   │   │   └── Dashboard.jsx
│   │   │
│   │   ├── services/
│   │   │   └── api.js
│   │   │
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── .env.example
│   ├── package.json
│   └── vite.config.js
│
├── .gitignore
├── .gitattributes
└── README.md


The structure above represents the documented project architecture. Adjust filenames and folders to match the actual repository.

🚀 Installation & Setup
Prerequisites

Make sure you have installed:

Node.js (v18 or later).
npm.
MongoDB Atlas account or local MongoDB installation.
Google Maps API key (for map-related functionality).
Git.
1. Clone the Repository
bash
git clone https://github.com/YOUR_USERNAME/staynest.git

cd staynest

2. Backend Setup
bash
cd backend

npm install


Create a .env file inside the backend directory.

Example configuration:

env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret


Add other environment variables required by your application, such as email and Google Maps credentials.

Start the backend:

bash
npm run dev

3. Frontend Setup

Open another terminal:

bash
cd frontend

npm install


Create a .env file using the environment variable names expected by your frontend code.

For example:

env
VITE_API_URL=http://localhost:5000/api
VITE_GOOGLE_MAPS_API_KEY=your_google_maps_api_key


Start the frontend:

bash
npm run dev

4. Open the Application

Open the local development URL displayed by Vite, usually:

text
http://localhost:5173

🔐 Security & Validation

Security is an important consideration for a platform handling student and landlord information.

The application architecture includes:

JWT-based authentication.
Role-based access control for different user types.
SGGS email verification.
Protected backend routes.
Environment variables for sensitive configuration.
Input validation for application requests.
Controlled file uploads.

Only describe security mechanisms as implemented after verifying them in the source code.

🧪 Testing & Debugging

The application should be tested across its major workflows.

Test Area	What to Verify
Authentication	Registration, login and OTP verification
Student Module	Property browsing and details
Landlord Module	Property creation and management
Booking	Booking request and status updates
Admin Module	Property and landlord verification
Database	MongoDB read/write operations
APIs	Valid responses and error handling
Maps	Property location and route functionality
🤖 AI Development Experience – Code0

During the development of StayNest, I used the Code0 VS Code Extension as an AI-assisted development tool.

Code0 helped support development activities, improve code understanding and assist with debugging and implementation.

Development Activities Using Code0

1. Understanding Project Architecture

Used Code0 to assist in understanding the existing MERN project structure.
Explored frontend components, backend routes and database models.
Independently reviewed the application flow and relationships between modules.

2. React Component Development

Used Code0 to assist with React component development and UI improvements.
Reviewed component organization and code readability.
Independently verified component rendering and frontend functionality.

3. Backend API Development

Used Code0 for assistance with Express.js route and controller implementation.
Reviewed API request handling and response structure.
Independently tested API endpoints and their responses.

4. MongoDB Integration

Used Code0 to assist with MongoDB database operations and model-related implementation.
Reviewed database schemas and application data flow.
Independently verified database connectivity and data operations.

5. Debugging and Code Refactoring

Used Code0 to help identify errors and improve existing code.
Reviewed suggested changes before applying them.
Tested affected workflows to ensure existing functionality remained intact.

Independent Verification: AI-generated suggestions were treated as development assistance. Implementation decisions, code review and functional verification were performed independently.

The activities above should be retained only if they accurately describe your actual Code0 usage.

Code0 Extension: https://marketplace.visualstudio.com/items?itemName=frigga.code0

📸 Screenshots

Add actual screenshots of your application here.

Suggested screenshots:

Homepage and navigation.
Student registration and login.
PG and hostel listing page.
Property details page.
Google Maps integration.
Student, landlord or admin dashboard.

Example:

markdown
![StayNest Homepage](screenshots/home.png)

![Property Listings](screenshots/listings.png)

![Property Details](screenshots/property-details.png)

🔮 Future Enhancements

StayNest can be extended with the following features:

Online booking and payment integration using Razorpay.
Advanced accommodation recommendations.
AI-powered roommate compatibility matching.
Intelligent rental price prediction.
AI-based review summarization.
Emergency contact and notification integration.
More advanced property search and filtering.
Real-time booking notifications.
🎯 Project Goal

The goal of StayNest is to simplify accommodation discovery for students near SGGS Nanded by providing a centralized, accessible and student-focused platform.

By connecting students, landlords and college administrators, StayNest aims to make finding accommodation more transparent, convenient and reliable.

👨‍💻 Developer

Developed as a full-stack MERN Stack project focused on solving a real-world accommodation discovery problem for students near SGGS Nanded.

Project: StayNest – PG & Hostel Finder Platform
Institution: SGGS Nanded
Technology: MongoDB, Express.js, React.js, Node.js

⭐ If you find this project interesting, consider giving the repository a star!
