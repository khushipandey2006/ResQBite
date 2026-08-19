# 🍽️ ResQBite

### From Extra Plates to Empty Stomachs.

ResQBite is a smart food waste reduction platform that connects **restaurants, NGOs, and volunteers** to streamline the process of donating surplus food to people and communities in need.

The platform allows restaurants to list excess food, NGOs to discover and accept available donations, and volunteers to coordinate pickups and deliveries.

---

## 🌱 Problem Statement

Large quantities of edible food are wasted every day while many communities continue to face food insecurity.

The donation process is often fragmented — restaurants may not have a reliable way to find organizations that can accept surplus food, while NGOs and volunteers have limited visibility into available donations.

**ResQBite aims to bridge this gap through a centralized digital platform.**

---

## 💡 Solution

ResQBite provides a role-based platform with three primary users:

### 🏪 Donor / Restaurant

* Create surplus food donations
* Specify food type and quantity
* Set pickup and expiry times
* Add pickup location
* Upload food images
* Track donation status

### 🤝 NGO

* View available food donations
* Review donation details
* Accept suitable donations
* Coordinate the donation process

### 🚚 Volunteer

* View available pickup tasks
* Accept or reject tasks
* Manage current tasks
* Track pickup locations
* Navigate to locations using maps

---

## ✨ Key Features

* 🔐 Role-based authentication
* 🏪 Restaurant donation management
* 🤝 NGO donation acceptance
* 🚚 Volunteer pickup management
* 📍 Location and map integration
* 🗺️ Pickup tracking and navigation
* 📷 Food image upload
* ⏰ Pickup and expiry time management
* 📊 Role-specific dashboards
* ☁️ Cloud-based image storage
* 🔄 Backend API integration
* 🗄️ MongoDB-based data persistence

---

## 🛠️ Tech Stack

### Frontend

* React Native
* Expo
* Expo Router
* TypeScript
* React Native Maps

### Backend

* Node.js
* Express.js
* Mongoose

### Database

* MongoDB Atlas

### Cloud Services & APIs

* Cloudinary — image storage
* Google Maps API — maps and navigation

### Development Tools

* Git & GitHub
* VS Code
* Postman
* Figma
* Expo Go

---

## 🏗️ System Architecture

```text
                    ┌─────────────────────┐
                    │   React Native App  │
                    │      (Expo)         │
                    └──────────┬──────────┘
                               │
                               │ REST API
                               ▼
                    ┌─────────────────────┐
                    │   Node.js + Express │
                    │       Backend       │
                    └──────────┬──────────┘
                               │
                 ┌─────────────┴─────────────┐
                 │                           │
                 ▼                           ▼
        ┌─────────────────┐        ┌─────────────────┐
        │  MongoDB Atlas  │        │    Cloudinary   │
        │    Database     │        │  Image Storage  │
        └─────────────────┘        └─────────────────┘
                              
                    ┌─────────────────────┐
                    │   Google Maps API   │
                    │ Location & Routing  │
                    └─────────────────────┘
```

---

## 📱 Application Flow

```text
                    User
                     │
                     ▼
               Authentication
                     │
                     ▼
                Role Selection
                     │
          ┌──────────┼──────────┐
          ▼          ▼          ▼
       Donor        NGO      Volunteer
          │          │          │
          ▼          ▼          ▼
      Donation    Browse      Pickup
       Creation  Donations     Tasks
          │          │          │
          └──────────┼──────────┘
                     ▼
              Food Donation
                 Delivered
```

---

## 📂 Project Structure

```text
ResQBite/
│
├── app/                 # React Native application screens
├── assets/              # Images and application assets
├── components/          # Reusable UI components
├── services/            # API and service integrations
├── utils/               # Utility functions
│
├── backend/
│   ├── config/          # Database configuration
│   ├── controllers/     # Request controllers
│   ├── middleware/      # Backend middleware
│   ├── models/          # Mongoose models
│   ├── routes/          # API routes
│   └── server.js        # Express server
│
├── package.json
└── README.md
```

---

## 🔄 Donation Workflow

```text
Restaurant
    │
    │ Creates surplus food donation
    ▼
ResQBite Platform
    │
    │ Donation becomes available
    ▼
NGO
    │
    │ Accepts donation
    ▼
Volunteer
    │
    │ Accepts pickup task
    ▼
Food Pickup & Delivery
```

---

## 🔐 Security & Configuration

Sensitive configuration values such as:

* MongoDB connection strings
* JWT secrets
* Cloudinary credentials
* API keys

are stored in environment variables and are **not included in the repository**.

Create the required `.env` files locally before running the application.

---

## 🚀 Running the Project Locally

### 1. Clone the repository

```bash
git clone https://github.com/khushipandey2006/ResQBite.git
cd ResQBite
```

### 2. Install frontend dependencies

```bash
npm install
```

### 3. Install backend dependencies

```bash
cd backend
npm install
```

### 4. Configure environment variables

Create the required environment files locally and add your own credentials.

### 5. Start the backend

```bash
npm start
```

The backend runs on:

```text
http://localhost:5000
```

### 6. Start the Expo application

From the project root:

```bash
npm start
```

Then open the application using **Expo Go** or an available emulator.

---

## 👩‍💻 My Contributions

* **Authentication & Onboarding:** Implemented the Login, Signup, Splash Screen, and Role Selection flows.
* **Cross-Role Dashboard Integration:** Integrated the Donor, NGO, and Volunteer dashboards to work together with synchronized data and updated donation statuses across roles.
* **Cloudinary Integration:** Integrated Cloudinary for food donation image uploads in the Donor module.
* **Maps & Location:** Implemented map functionality in the NGO module and improved location-based interactions.
* **Empty-State Handling:** Designed and implemented meaningful empty states across Donor, NGO, and Volunteer screens, replacing blank screens with informative user feedback when no data or active tasks are available.
* **UI & Functional Improvements:** Made UI and functional improvements across multiple screens to improve consistency and user experience.

---

## 🎯 Future Improvements

* Real-time notifications across all user roles
* Improved real-time donation status synchronization
* Push notifications for pickup assignments
* Advanced donation analytics
* Improved NGO and restaurant matching
* Deployment of the backend and mobile application
* Enhanced authentication and authorization
* Production-ready monitoring and logging

---

## 🌍 Impact

ResQBite aims to make surplus food redistribution more **organized, traceable, and accessible** by connecting the people who have excess food with organizations and volunteers who can help deliver it where it is needed.

### From Extra Plates to Empty Stomachs. ❤️

---

## 📌 Project Status

**Actively being improved and maintained.**
