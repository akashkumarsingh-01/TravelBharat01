# 🇮🇳 TravelBharat – Explore Incredible India

**TravelBharat** is a tourism information website designed to help users explore India's beautiful tourist destinations, states, cities, historical places, religious sites, beaches, and natural attractions.

The platform provides organized tourism information through a user-friendly web interface with a backend login API and database integration.

## 🌟 Features

- 🏠 Home page with tourism information.
- 🗺️ State-wise and city-wise tourist destinations.
- 🏛️ Historical and religious places information.
- 🌴 Nature, beaches, and adventure destinations.
- 🔐 User Login System.
- 📩 Contact Page.
- 🔎 Destination browsing and category filtering.
- 🌐 Multiple destination detail pages.
- ⚙️ Backend API integration.
- 🗄️ MongoDB database integration.

## 🛠️ Technologies Used

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas

### API Testing
- Postman

### Version Control
- Git
- GitHub

## 📂 Project Structure

```text
TravelBharat01/
│
├── backend/
│   ├── server.js
│   ├── routes/
│   │   └── auth.js
│   ├── models/
│   │   └── user.js
│   ├── package.json
│   └── .env
│
├── index.html
├── login.html
├── contact.html
├── assam.html
├── bihar.html
├── delhi.html
├── goa.html
├── gujarat.html
├── himachal.html
├── jaipur.html
├── jammukashmir.html
├── karnataka.html
├── kerala.html
├── maharashtra.html
├── rammandir.html
├── sikkim.html
├── tamilnadu.html
└── westbengal.html
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/akashkumarsingh-01/TravelBharat01.git
```

### 2. Open the Project

```bash
cd TravelBharat01
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the backend folder and add your MongoDB connection string and required environment settings.

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
```

Never upload real database credentials or secrets to GitHub.

### 5. Start the Backend Server

```bash
node server.js
```

### 6. Run the Frontend

Open `index.html` using VS Code Live Server or your browser.

## 🔌 API Testing

The login API can be tested using Postman.

**Login Endpoint**

```http
POST http://localhost:5000/api/auth/login
```

**Example Request Body**

```json
{
  "name": "Your Name",
  "email": "your@email.com",
  "password": "your_password"
}
```

## 🎯 Project Objective

The main objective of TravelBharat is to provide a centralized platform where users can discover and explore tourist destinations across India.

It aims to make tourism information accessible and organized in one place.

## 🚀 Future Improvements

- Admin Dashboard
- Advanced Search Functionality
- Google Maps Integration
- User Registration and Profile Management
- Improved Responsive Design
- Cloud Deployment
- More Indian Tourist Destinations

## 👨‍💻 Developer

**Akash Kumar Singh**

GitHub: [akashkumarsingh-01](https://github.com/akashkumarsingh-01)

Project Repository: [TravelBharat01](https://github.com/akashkumarsingh-01/TravelBharat01)

---

⭐ If you like this project, consider giving it a star!

**Made with ❤️ in India | TravelBharat – Explore Incredible India 🇮🇳**
