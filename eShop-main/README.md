# Online Bookstore Management System

A Spring Boot + Thymeleaf e-commerce web application for an online bookstore. Users can browse books, manage a cart, place orders, and admins can manage the catalog.

## ✨ Features
- User signup, login, logout with Spring Security
- Browse books by category, search, and filter
- Shopping cart with add/update/remove items
- Place orders and view order history
- Admin dashboard to Add, Edit, Delete books
- Responsive UI using Thymeleaf + Bootstrap

## 🛠️ Tech Stack
| Layer | Technology |
| --- | --- |
| Backend | Spring Boot, Spring MVC, Spring Data JPA, Spring Security |
| Frontend | Thymeleaf, HTML5, CSS3, Bootstrap 5, JavaScript |
| Database | MySQL / H2 |
| Build Tool | Maven |
| Java Version | 17+ |

## 🚀 Run Locally
```bash
# 1. Clone the project
git clone https://github.com/Jessena19/online-bookstore-management-system.git
cd online-bookstore-management-system

# 2. Update DB credentials in src/main/resources/application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/eshopdb
spring.datasource.username=root
spring.datasource.password=yourpassword

# 3. Run the application
mvn spring-boot:run
Open http://localhost:8080 in your browser.📁 Folder StructurejavascripteShop-main/
├── src/main/java/com/eshop        # Controllers, Services, Entities, Repositories
├── src/main/resources/
│   ├── templates/                 # .html Thymeleaf pages
│   ├── static/css/                # Stylesheets
│   ├── static/js/                 # Scripts
│   ├── static/img/                # Images
│   └── application.properties
└── pom.xml
