
# 📚 EBookShelf

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=spring-security&logoColor=white" alt="Spring Security" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/REST_APIs-009688?style=for-the-badge&logo=api&logoColor=white" alt="REST APIs" />
</p>

A secure, robust **Digital Library Ecosystem** built using Java and Spring Boot. **EBookShelf** is designed to provide users with a seamless, immersive digital reading experience while entirely protecting authors' intellectual property by restricting book downloads and modifications. It empowers administrators with full content management and analytical insights.

---

## 🚀 Key Features

### 👤 User Module
* **🔐 Secure Access:** Seamless user registration and login powered by **Spring Security**.
* **📖 Immersive Reading:** Read ebooks directly through the integrated web interface.
* **🚫 Digital Rights Protection:** Strict constraints preventing users from downloading or modifying books to ensure absolute content security.
* **💬 Book Feedback:** Leave detailed reviews and ratings on finished books to build community interaction.
* **✉️ Author Connect:** Send direct queries, appreciation, or inquiries to book authors.

### 👑 Admin Module
* **⚙️ Book CRUD Operations:** Complete control over managing the book catalog (Create, Read, Update, Delete).
* **📊 Usage Analytics:** Real-time metrics dashboard to analyze application traffic, active readers, and popular genres.
* **👥 User Management:** Visual tracking of new registrations and user activity logs.
* **📈 Insights Engine:** Monitor total view counts, specific book impressions, and aggregated user feedback.

### 🔮 Future Roadmap
* **💳 Paid Monetization:** Integration of a secure payment gateway (Stripe/Razorpay) allowing users to purchase books securely.

---

## 🛠️ Technology Stack

* **Backend Framework:** Spring Boot 3.x
* **Language:** Java 17+
* **Security Layer:** Spring Security (JWT Based Auth)
* **Database:** MySQL
* **ORM / Data Access:** Spring Data JPA
* **Architecture:** RESTful Web APIs

---

## 🏗️ Architecture & Core Rules

To protect author intellectual property and ensure complete platform tracking, the application enforces the following strict business constraints at the REST controller and service layer:

1. **Read-Only Access:** Users are explicitly blocked from executing any `POST`, `PUT`, or `DELETE` methods on book content.
2. **Download Prevention:** The APIs stream book content directly to the browser view pane without exposing direct static download links or binary download streams to the end-user.

---

## 🔌 API Endpoints (Quick Reference)

### Authentication
* `POST /api/v1/auth/register` - Create a new reader profile
* `POST /api/v1/auth/login` - Authenticate and retrieve JWT token

### User Portal
* `GET /api/v1/books` - Browse all available books
* `GET /api/v1/books/{id}/read` - Read a specific book (Streams to viewer)
* `POST /api/v1/books/{id}/feedback` - Submit ratings and text reviews
* `POST /api/v1/books/{id}/contact-author` - Send message directly to author

### Admin Dashboard
* `POST /api/v1/admin/books` - Add a new ebook to the shelf
* `PUT /api/v1/admin/books/{id}` - Update book metadata
* `DELETE /api/v1/admin/books/{id}` - Remove a book from the platform
* `GET /api/v1/admin/analytics/users` - View registration tracking data
* `GET /api/v1/admin/analytics/views` - View total reading statistics and book hits

---

## ⚙️ Getting Started

### Prerequisites
* JDK 17 or higher
* Maven 3.8+
* MySQL Server 8.0+

### Build and run with Maven
* mvn clean install
* mvn spring-boot:run

### Database Configuration
Create a database named `ebookshelf` in your MySQL server. Update your `src/main/resources/application.properties` with your credentials:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/ebookshelf?useSSL=false&serverTimezone=UTC
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
