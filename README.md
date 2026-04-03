# 🧪 ICT Construction – Lab Management & Tender Aggregation API

## 📌 Overview

This project is a **Spring Boot–based backend application** designed for **Lab Management and Tender Aggregation**.

It serves as a centralized system to:

* Manage lab-related operations
* Collect and display **government tenders**
* Provide APIs for frontend applications (Angular portal)

---

## 🚀 Key Features

### 🔬 Lab Management Module

* Manage lab-related data and operations
* Scalable backend architecture
* RESTful API design

---

### 📢 Tender Aggregation System (Core Feature)

* Automated **tender scraping** from multiple government websites
* Uses Selenium-based web scraping
* Centralized tender listing API

---

### 🤖 Web Scraping (Selenium Integration)

* Integrated **Selenium Scraper** to fetch real-time tender data
* Handles dynamic websites (JavaScript-rendered pages)
* Scheduled or manual scraping support

---

### 🌐 API Integration

* Designed to work with Angular frontend (hosted on Vercel)
* Provides clean REST APIs for:

  * Tenders
  * Lab data
  * Contact/lead management

---

## 🏗️ Tech Stack

* **Backend:** Java, Spring Boot
* **Web Scraping:** Selenium WebDriver
* **Database:** PostgreSQL / MySQL (configurable)
* **Build Tool:** Maven
* **API Style:** REST

---

## 📂 Project Structure

```bash
src/
 ├── controller/     # REST Controllers
 ├── service/        # Business Logic
 ├── repository/     # Database Layer
 ├── model/          # Entity Classes
 ├── scraper/        # Selenium Scraper Logic
 └── config/         # Configuration Files
```

---

## 🔗 API Endpoints (Sample)

### 📢 Tender APIs

```http
GET /api/tenders
```

Fetch all available tenders

```http
POST /api/tenders
```

Add new tender (admin use)

---

### 📩 Contact API

```http
POST /api/contact
```

Submit inquiry/lead form

---

## ⚙️ Setup & Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/thedev356-webdev/SpringBootAPI.git
cd SpringBootAPI
```

### 2. Configure Database

Update `application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/your_db
spring.datasource.username=your_username
spring.datasource.password=your_password
```

---

### 3. Build the project

```bash
mvn clean install
```

---

### 4. Run the application

```bash
mvn spring-boot:run
```

---

## 🌍 Deployment

* Backend can be deployed on:

  * Render (Free Tier)
  * Railway
* Frontend (Angular) hosted on Vercel

---

## 📈 Future Enhancements

* Admin dashboard for tender management
* Scheduled scraping (cron jobs)
* Authentication & role-based access
* Email/WhatsApp notifications for new tenders

---

## 👨‍💻 Author

**Krishna Murari**

* Full Stack Developer (Java + Angular)
* Designed & Developed ICT Construction Platform

---

## 📜 License

This project is licensed for educational and demonstration purposes.

---

## © 2026 ICT Construction

All Rights Reserved.
