🍽️ MealShare
Smart Food Management & Redistribution System

MealShare is a smart hostel food management and redistribution platform designed to reduce food waste and improve meal planning. The system helps manage daily meals, track food surplus, monitor ingredient inventory, allow meal bookings, and connect surplus food with NGOs.

The project also uses Machine Learning to predict food demand, helping hostels prepare a more accurate quantity of food and reduce unnecessary waste.

🌟 Features
👤 User Management
User registration and login
Secure token-based authentication
Role-based access and access control
🍛 Meal Management
Log and manage daily meals
Track different meal types
Maintain meal records
♻️ Surplus Food Management
Display available surplus food
Allow users or organizations to claim surplus food
Help redistribute food instead of wasting it
🤖 ML-Based Food Demand Prediction
Predict food demand using historical data
Help estimate the required quantity of food
Reduce food overproduction and wastage
Uses a Linear Regression Machine Learning model
📊 Food Waste Analytics
Track food waste statistics
Analyze meal and waste data
Visualize important data through charts and dashboards
🥬 Inventory Management
Manage ingredient inventory
Monitor available stock
Get low-stock alerts
📅 Meal Booking
Allow users to book meals in advance
Help the kitchen estimate the expected number of meals
🤝 NGO Connection
Maintain NGO contact information
Support food redistribution to organizations when surplus food is available
🌙 Modern User Interface
Responsive and user-friendly design
Dark mode support
Interactive dashboards and charts
🛠️ Tech Stack
Frontend
React.js
Vite
Tailwind CSS
React Router
Axios
Recharts
Lucide React
Backend
Python
Django
Django REST Framework
Django CORS Headers
Database
PostgreSQL
Machine Learning
Scikit-learn
NumPy
Joblib
Linear Regression
Deployment
Render
Vercel
PostgreSQL Cloud Database
📁 Project Structure
MealShare/
│
├── backend/
│   ├── food/                  # Main application
│   │   ├── migrations/        # Database migrations
│   │   ├── management/        # Custom management commands
│   │   ├── models.py          # Database models
│   │   ├── views.py           # API views
│   │   ├── serializers.py     # API serializers
│   │   ├── urls.py            # Application routes
│   │   ├── ml_model.py        # ML prediction logic
│   │   ├── train_model.py     # ML model training
│   │   └── model.pkl          # Trained ML model
│   │
│   ├── mealshare/             # Django project configuration
│   ├── manage.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/                   # React source code
│   ├── public/                # Public files
│   ├── package.json
│   └── vite.config.js
│
├── DEPLOYMENT.md
└── README.md
🚀 Installation & Setup
Prerequisites

Make sure you have installed:

Python 3.10+
Node.js and npm
PostgreSQL
Git
⚙️ Backend Setup
1. Navigate to the backend folder
cd backend
2. Create a virtual environment
python -m venv venv
3. Activate the virtual environment

Windows:

venv\Scripts\activate

Mac/Linux:

source venv/bin/activate
4. Install dependencies
pip install -r requirements.txt
5. Create the environment file

Copy .env.example and create a .env file.

Add your database configuration and Django settings.

6. Run database migrations
python manage.py migrate
7. Create an admin user
python manage.py createsuperuser
8. Train the ML model
cd food
python train_model.py
cd ..
9. Start the backend server
python manage.py runserver

The backend will run on:

http://127.0.0.1:8000/
💻 Frontend Setup
1. Open a new terminal and navigate to the frontend folder
cd frontend
2. Install dependencies
npm install
3. Configure environment variables

Copy .env.example and create a .env file.

Example:

VITE_API_BASE_URL=http://127.0.0.1:8000/api
4. Start the development server
npm run dev

The frontend will usually run on:

http://localhost:5173/
🔌 API Endpoints
Method	Endpoint	Description
POST	/api/auth/register/	Register a new user
POST	/api/auth/login/	User login
GET	/api/meals/	Get meal logs
POST	/api/meals/	Add a meal log
GET	/api/surplus/	View surplus food
POST	/api/surplus/<id>/claim/	Claim surplus food
GET	/api/predict/?meal_type=Lunch	Predict food demand
GET	/api/waste-report/	View food waste statistics
GET	/api/ingredients/	View ingredient inventory
GET	/api/ingredients/low-stock/	Get low-stock alerts
GET	/api/bookings/	View meal bookings
POST	/api/bookings/	Create a meal booking
GET	/api/ngo/	View NGO contacts
🧠 Machine Learning

MealShare uses Scikit-learn's Linear Regression model to predict food demand.

The prediction system can help answer questions such as:

How much food should be prepared for the next meal?

By analyzing historical meal-related data, the system can assist in reducing:

Food overproduction
Food wastage
Unnecessary expenses
🎯 Project Objective

The main objective of MealShare is to create a smart solution for the problem of food wastage in hostels and similar institutions.

The system aims to:

🍽️ Improve meal planning
📉 Reduce food waste
♻️ Redistribute surplus food
🤝 Connect food donors with NGOs
📊 Provide useful analytics
🤖 Use Machine Learning for demand prediction
🌍 Promote a more sustainable food management system
📸 Screenshots

You can add your project screenshots here.

📁 screenshots/
   ├── login.png
   ├── dashboard.png
   ├── surplus-food.png
   ├── prediction.png
   └── analytics.png

Example:

![Dashboard](screenshots/dashboard.png)
🔮 Future Enhancements
Real-time notifications
Mobile application
Advanced ML prediction models
Food pickup scheduling
Google Maps integration for NGO locations
QR-based meal verification
Email notifications
Advanced analytics and reports
👩‍💻 Author

Charmi Vaddoriya

Computer Engineering Student
Passionate about Full Stack Development, Python, Machine Learning, and building real-world solutions. 🚀

⭐ Support

If you like this project, please consider giving it a ⭐ Star on GitHub!

Together, let's reduce food waste and make food sharing smarter! 🌍♻️
