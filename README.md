# 🍽️ Smart Kiosk System

A web-based food ordering kiosk application designed to simplify the food ordering process through a digital self-service interface.

The system allows users to explore food items, manage their cart, proceed through billing, and review their payment history. It combines a responsive frontend with a Java Servlet backend and MySQL database to provide an integrated food ordering experience.

## 🎯 Project Overview

Traditional food ordering can involve manual interaction, waiting time, and repetitive order processing. The Smart Kiosk System provides a digital alternative where customers can interact with a self-service interface to browse food items and manage their orders.

The application brings together frontend interaction, backend processing, and database management in one system.

## ✨ Key Features

- **User Authentication** – Login and registration functionality.
- **Smart Dashboard** – Central interface for accessing application features.
- **Food Menu** – Browse available food items.
- **Shopping Cart** – Add and manage selected items before billing.
- **Billing & Payment** – Proceed through the billing and payment workflow.
- **Payment History** – Review previous payment records.
- **Google Maps Integration** – Access location-related map functionality.
- **Theme Toggle** – Switch the interface theme.
- **Live Clock** – Display the current time.
- **AI Assistant Interface** – An assistant-style interface within the application.

## 🛠️ Technologies Used

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Java Servlets |
| Database | MySQL |
| Development | Java, Web Technologies |

## 🏗️ System Architecture

The application follows a client-server architecture.

1. **Frontend:** HTML, CSS, and JavaScript provide the user interface and handle user interactions.
2. **Backend:** Java Servlets process application requests and handle server-side operations.
3. **Database:** MySQL stores and manages application data.

### Application Flow

```text
       User
        |
        v
  Web Interface
 HTML + CSS + JS
        |
        v
  Java Servlet Backend
        |
        v
     MySQL
        |
        v
  Response to User
```

## 📁 Project Structure

```text
smart-kiosk-system/
│
├── Frontend/
│   └── Frontend application files
│
├── Backend/
│   └── Java Servlet backend files
│
├── Database/
│   └── Database scripts and files
│
├── Screenshots/
│   └── Application screenshots
│
├── README.md
└── run.bat
```

## 🚀 Getting Started

### Prerequisites

- Java Development Kit (JDK)
- Apache Tomcat or the servlet container configured by the project
- MySQL Server
- A web browser

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/mavullagoutham/smart-kiosk-system.git
   ```

2. Open the project in your preferred IDE.

3. Configure the MySQL database using the SQL files available in the `Database` folder.

4. Configure the backend database connection with your local MySQL credentials.

5. Configure and run the Java Servlet application using the required servlet container.

6. Open the frontend through the configured application URL.

> Follow the project's database scripts and server configuration when setting up the application locally.

## 🎓 Project Purpose

This project demonstrates how frontend technologies, Java Servlets, and relational database management can be combined to develop a digital self-service food ordering application.

It provides practical experience with web development, backend request handling, database connectivity, and user interface design.

## 👨‍💻 Author

**Goutham Phanindra Mavulla**

GitHub: https://github.com/mavullagoutham

---

If you find this project useful, consider giving the repository a ⭐.
