---

# 1. Introduction

**Paws\&Walks** is a web platform that securely and reliably connects pet owners with verified walkers and caregivers, offering a comprehensive experience that covers searching, booking, payment, and service tracking.

The system covers the entire interaction cycle: user registration, pet management, service request posting, schedule assignment, real-time tracking, and service evaluation.

Development will be carried out using **Django** as the main framework, ensuring a robust, scalable, and secure architecture, with an efficient backend and a responsive frontend adaptable to different devices.

---

## 1.1 Product Perspective

**Paws\&Walks** is a standalone product with potential integration to external services such as:

* Payment gateways: PayU, Stripe
* Geolocation: Google Maps API
* Instant messaging: WebSockets

The system will act as a digital intermediary between pet owners and walkers, centralizing the entire process in a single environment.

### System Interfaces

* **System interfaces:** Integration with map, payment, and authentication APIs (Google/Facebook login).
* **User interfaces:** Responsive, intuitive web interface optimized for mobile devices.
* **Hardware interfaces:** Compatible with modern desktop and mobile browsers; no special hardware required.
* **Software interfaces:** Connection to payment services, GPS, and cloud storage.
* **Communications interfaces:** Use of HTTPS for security and WebSockets for real-time updates.
* **Memory:** Data stored in PostgreSQL database.
* **Operations:** CRUD operations for users, pets, services, schedules, and ratings.
* **Site adaptation requirements:** Deployment on cloud servers (Heroku, AWS) with configurations for development, testing, and production.

---

## 1.2 Product Functions

The system will offer:

1. Secure registration and authentication with differentiated roles (owner/walker).
2. Profile management and identity verification.
3. Pet information management.
4. Service request posting and control.
5. Schedule and availability management.
6. Service-based pricing configuration.
7. Reservation status confirmation and tracking.
8. Real-time monitoring of walks.
9. Detailed service history.
10. User ratings and reviews.
11. Average rating displayed on walker’s profile.
12. Secure internal chat.

---

## 1.3 User Characteristics

The system is aimed at:

* **Pet owners:** People who require safe and reliable walks for their dogs. Medium digital literacy, frequent smartphone use.
* **Caregivers:** People offering pet care services with internet access, who need tools to manage bookings, payments, and reputation.

Both profiles should have basic knowledge of web navigation and form usage. The interface will be designed to minimize technological barriers and avoid unnecessarily complex elements.

---

## 1.4 Constraints

* **Regulatory:** Compliance with Colombian Law 1581 of 2012 on personal data protection and responsible data usage.
* **Technical:** Internet connection required for all functionalities.
* **Initial coverage:** Limited initially to urban areas of Colombia, with plans for expansion.
* **Hardware:** Guaranteed functionality only on devices with modern browsers compatible with HTML5 and CSS3.

---

## 1.5 Context Diagram

The system follows a **client–server** model:
Users interact through browsers on mobile or desktop devices, while the **Django** backend connects to a PostgreSQL database and external APIs for geolocation, payments, and notifications.

### Textual Description

* **Pet owner:** Registers profile, adds pets, requests services, makes payments, and leaves ratings.
* **Walker:** Sets up profile, defines availability and rates, accepts requests, and receives payments.
* **Paws\&Walks (Django):** Processes requests, manages data, and coordinates external integrations.
* **PostgreSQL database:** Stores users, pets, requests, rates, ratings, and schedules.
* **Payment gateway:** Processes secure transactions.
* **Map service:** Enables GPS tracking and walker location.

### Simplified Diagram

```
[Pet Owner] <---> [Paws&Walks - Django] <---> [PostgreSQL Database]
     ↑                    ↑                           ↑
     |                    |                           |
[Payment Gateway]   [Google Maps API]         [Messaging System]
     ↑
  [Walker]
```

---

## 1.6 Actor Description

### Primary Actor: Pet Owner

* **Role:** Client who books walks.
* **Responsibilities:**

  * Create profile and register pets.
  * Post service requests.
  * Make payments and rate services.

### Primary Actor: Walker

* **Role:** Service provider.
* **Responsibilities:**

  * Set up profile, rates, and availability.
  * Accept or reject service requests.
  * Complete services and receive ratings.

### Support Actor: System Administrator

* **Role:** Manages technical and operational aspects.
* **Responsibilities:**

  * Verify user identity.
  * Handle reports and disputes.
  * Oversee system performance.

### External Actors

* **Payment gateway:** Processes secure transactions and payouts.
* **Geolocation API:** Provides location and routes for real-time tracking.

---
