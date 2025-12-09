Project: Class 3-E Thai Language Trainer
"Target: A+ — Don't let the grade escape!"

Project Overview
The Thai Language Trainer is a gamified web application designed to help students memorize the 44 Thai Consonants. Inspired by the anime Assassination Classroom, the application treats every alphabet character as a "Target" that must be identified and mastered.

Schedule
Week 5: Project Setup, Directory Structure, and Git Initialization.

Week 6: Core Coding (Java Backend, API implementation, Frontend UI design).

Week 7: System Testing, Bug Fixes (Thai font rendering), and Final Presentation.

🛠️ Tech Stack & Techniques
This project utilizes a Client-Server architecture, moving beyond traditional Desktop GUIs to a modern Web-based interface.

Backend: Java (JDK 17+)

Framework: Spark Java (Micro-framework for web routing).

Data Handling: GSON (Google's library for JSON parsing).

Concepts: Object-Oriented Programming (Inheritance, Polymorphism), RESTful API design, In-Memory Data Structures (ArrayList).

Frontend:

Structure: HTML5.

Styling: Tailwind CSS (via CDN) + Custom CSS Animations.

Logic: JavaScript (Async/Await, Fetch API for communicating with Java).

Version Control: Git & GitHub.

 Key Features
Secure Login Portal: A themed login gateway requiring specific agent credentials.

Gamified Dashboard:

Progress Tracking: Visual grid showing unlocked "targets" vs. locked ones.

Review System: Users can click on any previously unlocked number in the grid to revisit and study past cards without losing their current progress.

No Repeats: Implements a shuffling algorithm to ensure the user encounters new cards in a random order until the deck is complete.

Interactive Flashcards: 3D-flip animations for revealing answers, including the Thai character, its name, definition, and consonant class (Mid, High, Low).

Unicode Support: Fully configured to handle Thai characters (UTF-8) across the server and browser.
How to Run
1. Compilation Because the project contains Thai characters

Bash

Windows: .\mvnw clean package
Apple: bash mvnw clean package

2. Execution Run the server pointing to the libraries and binary folder:

Bash

java -jar target/spark-hello-1.0-SNAPSHOT-jar-with-dependencies.jar

3. Access Open your browser to: http://localhost:8080

Username: Alice

Password: Secret

Class Structure (OOP)
Flashcard (Parent): Base class holding front and back data.

ThaiConsonantFlashcard (Child): Extends Flashcard to add specific Thai language attributes like classGroup (High/Mid/Low) and details.

Server: Handles HTTP requests, serves static files, and manages the game logic.