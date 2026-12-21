# MyShop - E-Commerce Web Application (Java Full Stack)

A full stack shopping website built with Spring Boot, Spring Security, Thymeleaf and MySQL.

## Features
**User**
- Register and login (passwords encrypted with BCrypt)
- Browse products and search by name
- Add to cart and remove from cart
- Place order (Cash on Delivery) and view order history

**Admin**
- Add, edit and delete products
- View all orders and update order status (PLACED, SHIPPED, DELIVERED)

## Tech Stack
Java 17, Spring Boot, Spring Security (USER and ADMIN roles), Spring Data JPA / Hibernate, MySQL, Thymeleaf, HTML, CSS (animations), Maven, Git

## Project Highlights
- Role-based access control with Spring Security
- Layered architecture: Controller, Service, Repository, Model
- Stock updates automatically when an order is placed (transactional)
- Session-based shopping cart
- Responsive UI with CSS animations

## How to Run
1. Install JDK 17 and MySQL.
2. Clone this repo.
3. Copy `src/main/resources/application.properties.example` to `application.properties` and add your MySQL password.
4. Run `EcommerceApplication.java`.
5. Open http://localhost:8080
6. To make an admin, register a user, then run: `UPDATE users SET role='ROLE_ADMIN' WHERE email='your@email.com';`

## Author
Aayush Mali | B.Tech IT | aayushmali224@@email.com
