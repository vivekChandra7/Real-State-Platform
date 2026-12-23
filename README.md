# Real Estate Platform

A full-stack real estate web application built with React, Vite, Express, Node.js, MongoDB, and Socket.io. It connects buyers, sellers, and administrators through property listings, real-time communication, and role-based access control.

## Key Features

• Property Search & Filtering — browse listings with real-time status updates.

• Real-Time Chat — direct messaging between buyers and sellers, powered by Socket.io.

• Role-Based Authentication — separate access and workflows for Buyers, Sellers, and Admins.

• Property Management — sellers can create, edit, and update listing status (Available/Sold) and manage inquiries.

• Wishlist & Inquiries — save favorite properties and send inquiry messages to owners.

• Admin Dashboard — platform monitoring, seller approvals, and user management.

## Technology Stack

Frontend: React 19, Vite 8, TailwindCSS 4, React Router 7, Axios, React Icons.

Backend: Node.js, Express 5, MongoDB with Mongoose 9, Socket.io 4, Cloudinary & Multer for image uploads, JWT & bcryptjs for authentication.

## Getting Started

Clone the repository and open the project folder. In the backend directory, create a .env file with these variables: PORT, MONGO_URI, JWT_SECRET, CLOUDINARY_CLOUD_NAME, CLOUDINARY_API_KEY, and CLOUDINARY_API_SECRET.

Install and run the backend: from the backend folder, run npm install and then npm run dev.

Install and run the frontend: from the frontend folder, run npm install and then npm run dev.

The application will be available at http://localhost:5173.
