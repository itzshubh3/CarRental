# 🚗 Car Rental Platform (MERN Stack)

A full-stack **self-drive car rental web application** that allows users to browse cars, make bookings, and manage rentals through a secure and scalable backend system.

This project models a real-world car rental service where customers can book vehicles online and owners can manage their fleet digitally.

---

## 🎯 Project Overview

Ride-hailing services focus on short trips, but self-drive rentals are better for long-duration travel. This platform was built to digitize the traditional car rental process by providing:

- Real-time car browsing  
- Online booking system  
- Owner-side car management  
- Secure authentication and authorization  

---

## 🧠 My Contribution

I was primarily responsible for **backend development and database design**, along with supporting frontend integration.

**Key contributions include:**

- Designed and implemented the **complete backend architecture** using Node.js and Express  
- Built and structured **MongoDB database schemas** using Mongoose  
- Developed **RESTful APIs** for users, cars, and bookings  
- Implemented **JWT-based authentication and role-based authorization**  
- Built booking logic including **date validation and availability checks**  
- Created secure API response handling and centralized error management  
- Assisted in integrating backend APIs with the frontend UI  

---

## 🛠 Tech Stack

**Frontend**  
React.js / Next.js  

**Backend**  
Node.js, Express.js  

**Database**  
MongoDB with Mongoose  

**Authentication & Security**  
JWT Authentication  
Password Hashing (bcrypt)  
Protected Routes & Role-Based Access  

**File Handling**  
Multer (for car image uploads)

---

## 🔑 Core Features

### 👤 User Authentication
- Secure signup and login system  
- JWT-based session handling  
- Role system for **users** and **car owners**

### 🚘 Car Management (Owner)
- Add, update, and delete cars  
- Toggle car availability  
- Upload car images  

### 📅 Booking System
- Users can book cars for specific dates  
- Backend validates booking date ranges  
- Prevents **overlapping bookings** for the same vehicle  
- Users can view their booking history  
- Owners can manage booking status  

### 📡 RESTful API Design
- Organized routes: `/api/user`, `/api/owner`, `/api/bookings`
- Clean separation of **routes → controllers → models**
- JSON request/response structure for frontend integration

---

## 🗄 Database Design

The system uses MongoDB collections for:

- **User** – Stores customer and owner data with role flags  
- **Car** – Vehicle details, pricing, and availability  
- **Booking** – Links users, cars, and rental periods  

The schema design is flexible, allowing future features such as payments, reviews, and tracking without major restructuring.

---

## 🔒 Security Implementation

- JWT middleware to protect sensitive routes  
- Passwords stored as hashed values  
- Role-based authorization for owners vs users  
- Input validation before database operations  
- Unauthorized requests blocked before reaching business logic  

---

## ⚙️ Backend Design Principles

- Stateless backend (JWT-based auth)  
- RESTful API structure  
- Modular code organization  
- Centralized error handling  
- Business rules enforced at controller level  

---

## 🚀 What This Project Demonstrates

- Building a production-style backend with Node.js & Express  
- Designing scalable MongoDB data models  
- Implementing secure authentication and authorization  
- Handling complex booking logic and validations  
- Structuring APIs for real-world business workflows  

---

## 👥 Team Project

This project was developed collaboratively. While the system is full stack, my primary focus was on **backend engineering, database design, and API development**, along with contributing to frontend integration.
