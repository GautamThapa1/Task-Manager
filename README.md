# Task Manager App

A full-stack task manager built using React, Express, and Supabase.

## Tech Stack
- React (Frontend)
- Express.js (Backend API)
- Supabase (Database)

## Features
- Fetch tasks from database
- Filter completed tasks
- REST API with Express
- React frontend consuming API

## Project Structure

client/ - React frontend  
server/ - Express backend  

## Setup

### 1. Clone the repository

git clone https://github.com/GautamThapa1/Task-Manager

### 2. Install dependencies

Server:
cd server
npm install

Client:
cd client
npm install

### 3. Add environment variables

Create a `.env` file inside the **server** folder and add your Supabase credentials.

### 4. Start backend server

npm run dev

Production mode:

npm start

### 5. Start frontend

cd client
npm run dev