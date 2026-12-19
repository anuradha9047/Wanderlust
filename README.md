# Wanderlust – Property Rental & Listing Platform

Wanderlust is a full-stack property listing and rental web application inspired by Airbnb. It provides a platform where users can explore property listings, create and manage their own listings, and share experiences through reviews.

The application is developed using Node.js, Express.js, MongoDB, and EJS, following the Model-View-Controller (MVC) architectural pattern.

The project focuses on implementing core web development concepts, including authentication, authorization, database management, CRUD operations, session handling, and server-side rendering.

**Live Demo:** [Wanderlust](https://listing-gd7y.onrender.com)

**GitHub Repository:** [Wanderlust Repository](https://github.com/anuradha9047/Wanderlust)

---

## Project Overview

Finding and managing property listings online requires an organized platform with reliable user authentication, listing management, and review functionality.

Wanderlust addresses these requirements by providing an interactive web application where authenticated users can manage property listings while other users can explore available properties and share feedback.

The application demonstrates the implementation of a complete backend-driven web application using the MVC architecture.

---

## Key Features

### 1. User Authentication
- User registration and login functionality.
- Secure password-based authentication using Passport.js.
- Session-based authentication.
- Logout functionality.
- Flash messages for user feedback.

### 2. Property Listing Management
- Create new property listings.
- View available property listings.
- Edit existing listings.
- Delete property listings.
- Store property information in MongoDB.
- Manage listing ownership.

### 3. Authorization
- Restrict listing modifications to authorized users.
- Ensure only listing owners can edit or delete their listings.
- Protect application routes using authentication and authorization middleware.

### 4. Review & Rating System
- Allow authenticated users to submit property reviews.
- Display reviews associated with individual listings.
- Manage review creation and deletion.
- Associate reviews with users and their respective listings.

### 5. Search & Filtering
- Search property listings by title and location.
- Filter listings based on available categories.
- Browse properties through an organized listing interface.

### 6. Interactive Maps
- Map integration for displaying property locations.
- Location-based visualization of listings.

### 7. Responsive User Interface
- Dynamic server-side rendering using EJS.
- Bootstrap-based responsive layouts.
- Organized navigation and user-friendly interface.
- Flash messages for application feedback.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime environment |
| Express.js | Backend framework and routing |
| MongoDB | NoSQL database |
| Mongoose | MongoDB object data modeling |
| EJS | Dynamic server-side rendering |
| JavaScript | Application functionality |
| HTML5 | Web page structure |
| CSS3 | Styling and layouts |
| Bootstrap | Responsive UI development |
| Passport.js | User authentication |
| Passport Local Mongoose | Local authentication integration |
| Express Session | Session management |
| Connect-Mongo | MongoDB-based session storage |
| Mapbox | Map and location integration |
| Render | Application deployment |

---

## Application Architecture

Wanderlust follows the **Model-View-Controller (MVC)** architectural pattern to maintain a structured and organized codebase.

### Model
Responsible for database structure and data management using Mongoose schemas.

### View
EJS templates are used to render dynamic web pages and display application data.

### Controller
Handles application logic, processes user requests, and coordinates interactions between models and views.

### Middleware
Handles authentication, authorization, validation, and other request-processing operations.

This separation improves code organization, maintainability, and scalability.

---


## Installation & Setup

Follow these instructions to run Wanderlust locally.

### Prerequisites

- Node.js
- MongoDB
- Git
- Visual Studio Code or another code editor

### 1. Clone the Repository

```bash
git clone https://github.com/anuradha9047/Wanderlust.git
```

### 2. Navigate to the Project Directory

```bash
cd Wanderlust
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory.

```env
ATLASDB_URL=your_mongodb_connection_string
SECRET=your_session_secret
MAP_TOKEN=your_mapbox_access_token
```

Use the exact environment variable names expected by your application configuration.

### 5. Start the Application

```bash
node app.js
```

If your project has a configured start script, you can also use:

```bash
npm start
```

Open your browser and visit:

```text
http://localhost:8080
```

---

## Database Design

Wanderlust uses MongoDB to manage application data.

The main data models include:

- **User:** Stores registered user information and authentication details.
- **Listing:** Stores property information, descriptions, locations, prices, and ownership details.
- **Review:** Stores user-submitted ratings and feedback associated with property listings.

Mongoose is used to define schemas, manage relationships, and interact with the database.

---

## Deployment

The application is deployed using Render.

**Live Application:** https://listing-gd7y.onrender.com

The deployed application allows users to explore the platform without setting up the project locally.

---

## Future Enhancements

Potential improvements for future versions include:

- Advanced property search and filtering.
- Booking and reservation functionality.
- Payment gateway integration.
- Improved map-based property discovery.
- User profile management.
- Enhanced property recommendations.

---

## Learning Outcomes

Developing Wanderlust provided practical experience in:

- Building backend applications using Node.js and Express.js.
- Implementing MVC architecture.
- Designing MongoDB schemas and managing database relationships.
- Developing RESTful routes and CRUD operations.
- Implementing authentication and authorization.
- Managing sessions and application middleware.
- Integrating third-party services and APIs.
- Deploying full-stack web applications.

---

## Developer

**Anuradha Barman**

B.Tech – Computer Science and Engineering

GitHub: [anuradha9047](https://github.com/anuradha9047)

---

If you find this project useful or interesting, consider starring the repository.
