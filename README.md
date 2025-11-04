# FluentX - Sociofitt

## Introduction

Welcome to FluentX! This project is designed to provide a seamless user experience across both mobile and web platforms. Leveraging a modern tech stack, our application ensures high performance, scalability, and maintainability. Whether you are accessing our services through a mobile device or a web browser, you will experience a smooth and responsive interface.

Our mobile app, built using Flutter/React Native, offers a native-like experience on both iOS and Android devices. The web application, developed with Next.js and React (TypeScript), is fast, responsive, and optimized for SEO. The backend is powered by Django, a high-level Python web framework that encourages rapid development and clean, pragmatic design. We also use Redis for secure authentication sessions and PostgreSQL for robust data storage.

## Features

- **Cross-Platform Mobile App**: Built using Flutter/React Native, the mobile app offers a native-like experience on both iOS and Android devices.
- **Responsive Web Application**: Developed with Next.js and React (TypeScript), the web app is fast, responsive, and SEO-friendly.
- **Fast and Scalable Backend**: The backend is powered by Django, a high-level Python web framework that ensures rapid development and clean design.
- **Secure Authentication**: Redis is used for handling authentication sessions, providing fast and secure access management.
- **Robust Database**: PostgreSQL is used as the primary database, ensuring reliable and efficient data storage and retrieval.
- **Efficient Proxy Server**: Nginx serves as a reverse proxy server, enhancing security, load balancing, and static content management.

## Architecture

The architecture of the application is designed to ensure a clear separation of concerns, scalability, and efficient handling of requests and data. Below is a high-level overview of the architecture:

![Architecture Diagram](./Documentations/Architecture/Architecture.jpg)

## DB Design
![DB Design](./Documentations/DB%20Design/DB%20Design.png)

### Components

1. **Client**

   - **Mobile App (Flutter/React Native)**: Users interact with the mobile application.
   - **Website (Next.js, React with TypeScript)**: Users interact with the web application.
2. **Proxy Server**

   - **Nginx**: Acts as a reverse proxy server that forwards client requests to the backend server. It helps in load balancing, security, and managing static content.
3. **Backend**

   - **Django**: The main backend server written in Python, which handles API requests, business logic, and integrates with other backend services.
   - **Authentication (Redis)**: Used for handling authentication sessions, caching, and other in-memory data storage needs.
   - **Database (Postgres)**: The primary database where persistent data is stored and managed.

### Data Flow

1. Users interact with the Mobile App or Website.
2. The Mobile App and Website send HTTP requests to the Nginx proxy server.
3. Nginx forwards these requests to the Django backend server.
4. Django processes the requests, interacts with Redis for authentication, and queries the Postgres database as needed.
5. Responses are sent back through the same path to the client.

## More Notes to developers

Gym Finder
Google Maps API, Google Serp API and alternatives which is more accurate and cheaper to be researched by us.
To be retrieved - Name, Ratings, Reviews (10) - Search top 10 results should be printed JSON/Dictionary

Competition registration
Federation (Stakeholders) Owners Access - Get, Post, Update, Delete

Name, Prize Money (1st, 2nd, 3rd), Categories, Federation Name, Created/Updated By, Location, Timing, Users Registered (Incremented), Banner Photo (from frontend/postman for testing), Phone Number, QR Generation (Enable/Disable), Created At

Social Media
Get, Post, Update, Delete

Account Name, Photo/Video with limit, Book a session - redirection (Optional), Join a Gym (Optional)

Freelancers Module

Workshop registration

Notes:
Currently No Auth

Everything Should be in JSON (Dictionary)

After 3 Features in backend
How many level access required -
Like Pure Admin, Federation/Stakeholders, Gym Owners, Users, Freelancers
Questions to research:
- [ ] Which is better sending encoded image from frontend or send full image to backend and decode here

When Auth Happens:
OAuth 2.0, JWT using Keycloak - Admin (Can do everything with Competition Registration), User (only post and view data)

## Getting Started

### Prerequisites

- **Node.js**: Required for building the web application.
- **Python 3.7+**: Required for running the Django backend.
- **PostgreSQL**: Required for the database.
- **Redis**: Required for authentication sessions.
- **Flutter/React Native**: Required for building the mobile application.
- **Nginx**: Required for setting up the proxy server.

### Installation

1. **Clone the Repository**

   ```bash
   git clone https://github.com/fluentxtech/product-1.git
   cd product-1
   ```
2. **Set Up the Backend**

   ```bash
   cd backend
   pip install -r requirements.txt
   python manage.py runserver
   ```
3. **Set Up the Web Application**

   ```bash
   cd web
   npm install
   npm run dev
   ```
### Open the link for more [Commands](./Documentations/commands.md)


## Founders

- **Founder**: Mohammed Razeen
- **Co-Founder**: N Lirajkhanna