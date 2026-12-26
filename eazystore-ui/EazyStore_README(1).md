# 🛍️ EazyStore

EazyStore is a full-stack e-commerce web application for browsing products, managing a shopping cart, placing orders, and making secure online payments.

## ✨ Features

- User registration and login
- JWT-based authentication and authorization
- Browse and search products
- View product details
- Add, update, and remove cart items
- Manage user profile and address
- Secure checkout with Stripe
- Place and view orders
- Admin order management
- Admin contact/message management
- Responsive UI with light/dark mode

## 🛠️ Tech Stack

### Frontend
- React
- Vite
- Redux Toolkit
- React Router
- Axios
- Tailwind CSS
- Stripe

### Backend
- Java 21
- Spring Boot
- Spring Security
- JWT
- Spring Data JPA / Hibernate
- MySQL
- Stripe API
- Maven

## 📁 Project Structure

```text
EazyStore/
│
├── eazystore/          # Spring Boot backend
│   ├── src/
│   └── pom.xml
│
└── eazystore-ui/       # React frontend
    ├── src/
    ├── public/
    └── package.json
```

## ⚙️ Requirements

Make sure you have installed:

- Java 21
- Maven
- Node.js and npm
- MySQL
- Git

## 🚀 Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd EazyStore
```

### 2. Create MySQL Database

```sql
CREATE DATABASE eazystore;
```

Configure your database credentials in the backend environment/configuration.

### 3. Configure Backend

Set the required environment variables:

```text
DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_NAME=eazystore
DATABASE_USERNAME=your_username
DATABASE_PASSWORD=your_password
STRIPE_API_KEY=your_stripe_secret_key
```

> Never commit real database passwords or Stripe secret keys to GitHub.

### 4. Run Backend

```bash
cd eazystore
mvn clean install
mvn spring-boot:run
```

Backend:

```text
http://localhost:8080
```

### 5. Run Frontend

Open another terminal:

```bash
cd eazystore-ui
npm install
npm run dev
```

Frontend:

```text
http://localhost:5173
```

The frontend uses the backend API:

```text
http://localhost:8080/api/v1
```

## 🔐 Authentication

EazyStore uses **Spring Security and JWT** for authentication.

```text
Register → Login → JWT Token → Authenticated API Requests
```

Different roles are used to control access to customer and admin functionality.

## 💳 Payment

Stripe is integrated for online payments.

```text
Cart → Checkout → Stripe Payment → Order Creation
```

Use Stripe test mode and test credentials while developing.

## 📸 Screenshots

Add screenshots of the following here:

- Home page
- Product page
- Cart
- Checkout
- Login/Register
- Orders
- Admin dashboard

## 🔮 Future Improvements

- Product management for admins
- Inventory management
- Order tracking
- Email notifications
- Password reset
- Payment webhooks
- Automated testing
- Docker deployment
- CI/CD pipeline

## 👨‍💻 Author

**Hemanth**

B.Tech CSE | Java Full-Stack Developer
