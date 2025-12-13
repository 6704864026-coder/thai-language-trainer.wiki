Thai Language Trainer (Class 3-E Edition)
The Thai Language Trainer is a full-stack web application designed to facilitate the memorization of the 44 Thai Consonants. The primary objective of this project is to create an engaging, gamified platform that addresses the specific challenges of learning the Thai writing system—most notably, the distinction between High, Mid, and Low consonant classes.

Project Scope
The project was developed over a 10-week schedule, encompassing planning, prototype development, implementation, and testing. It features:

Complete Database: Coverage of all 44 Thai consonants with their phonetic sounds and definitions.

Linguistic Logic: A dedicated system for categorizing and displaying consonant classes (High/Mid/Low).

Modern Web Architecture: Unlike legacy desktop applications, this tool is built as a responsive web application (Java Backend + HTML Frontend), making it accessible via any modern browser.

Core Functionality
Gamified Progression: Users unlock "targets" in a grid as they progress, with the ability to review previous cards.

Mastery Tracking: A "Mark as Learned" function that saves the user's mastered consonants to local storage, highlighting them in gold on the dashboard to visualize long-term retention.

Smart Randomization: A server-side algorithm ensures a unique study sequence for every session.

Secure Access: A themed authentication system restricts access to authorized users only.

Technologies Used
Backend (Server-Side)
Java: The core programming language, utilizing Object-Oriented Programming (OOP) principles such as Inheritance (extending Flashcard classes) and Encapsulation.

Spark Java: A lightweight web micro-framework used to set up the server, handle HTTP requests, and manage API routes.

GSON: Google's library used to serialize Java objects into JSON format for data transfer to the frontend.

Frontend (Client-Side)
HTML5: Provides the structural foundation for the "Assassination Classroom" themed interface.

Tailwind CSS: A utility-first CSS framework used for responsive layout, styling, and animations (e.g., 3D card flips).

JavaScript (ES6+): Handles dynamic game logic, the review system, and asynchronous communication (Fetch API) with the Java backend.

Architecture & Tools
RESTful API: The communication architecture connecting the Java backend logic with the web-based frontend.

Git & GitHub: Used for version control and collaborative group development.