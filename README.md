# Inventory Management App

This project is an Android mobile application developed for CS 360.

## Features
- User login and account creation
- SQLite database for inventory storage
- Add, update, and delete inventory items
- RecyclerView grid display
- SMS notification for low stock items

## Technologies Used
- Java
- Android Studio
- SQLite Database

## Author
Dickie Gibbs

CS 360 Module Eight Journal Reflection
1. App Requirements and User Needs

The application was designed as an inventory management system to help users track items and monitor stock levels. The main goal was to allow users to log in securely, store inventory data in a local database, and manage items through adding, updating, and deleting entries. The app also includes SMS notifications to alert users when inventory levels are low. This supports users who need a simple and efficient way to manage physical or digital inventory.

2. UI Screens and User-Centered Design

The application includes a login screen, a main menu screen, an inventory data screen, and an SMS permission screen. These screens were designed to follow a logical flow that supports user tasks. The login screen ensures secure access, while the data screen provides a clear RecyclerView grid for managing items. Buttons and input fields are placed in an intuitive layout to make navigation simple. The design focuses on usability and clarity, ensuring users can complete tasks without confusion.

3. Coding Approach and Strategy

The app was developed using a modular approach, separating functionality into activities, adapters, and a database helper class. This made the code easier to manage and debug. Object-oriented programming principles were used to structure the app logically. In the future, this approach can be applied to larger applications by maintaining separation of concerns and reusable components.

4. Testing and Debugging Process

Testing was performed using the Android Emulator. The app was repeatedly run to check database operations, UI behavior, and SMS permission handling. Breakpoints and Toast messages were used to verify that data was being stored and retrieved correctly. This process was important because it helped identify logic issues and ensured that the app behaved as expected under different conditions.

5. Challenges and Problem Solving

One challenge during development was ensuring that database updates correctly reflected in the RecyclerView and that SMS notifications triggered only under specific conditions. This required adjusting database queries and refining conditional logic. Debugging these issues helped improve understanding of how Android components interact with SQLite and system services.

6. Most Successful Component

The most successful part of the application was the integration of the SQLite database with the RecyclerView interface. This allowed real-time display and manipulation of stored inventory data. Additionally, implementing SMS alerts for low stock levels demonstrated the ability to integrate system permissions and device features into a functional application.
