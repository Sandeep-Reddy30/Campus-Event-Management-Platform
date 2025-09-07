Campus Event Reporting System

Campus Event Reporting System
The project is a prototype of a Campus Event Reporting System intended to track and handle campus events, registrations by students, attendance, and feedback. I created it with Python and the Flask framework as the backend and SQLite for the database to show a light but working solution for the Webknot Technologies assignment. The emphasis was on designing a simple yet usable system model and an operable backend, which was asked for.

How to Execute the Project
The installation is simple. Python 3.8+ should be installed.

Clone the repository: git clone [your_repo_link_here]

Install dependencies: Go to the project directory and execute pip install -r requirements.txt.

Initialize the database: Execute the script to create the database tables: python init_db.py.

Run the application: Execute the Flask server using flask run. The APIs would be accessible at http://127.0.0.1:5000.

Features & Reports
The prototype features a collection of RESTful APIs to manage core features, as well as some bonus features. I have added sample data and images of the reports in the reports/ directory for people to see the potential of the system.

Core Features:
Student Registration: An API for enrolling students in events.

Attendance Tracking: An API for taking attendance of enrolled students.

Feedback Collection: An API for gathering event ratings and comments.

Reports:
Event Popularity: A report that lists events in descending order by number of registrations.

Student Participation: A report that records how many events every student participated in.

Top Students (Bonus): A report that picks the top 3 most active students based on attendance.

Flexible Reports (Bonus): The report endpoints can be filtered by event type (e.g., Workshop, Seminar) in order to give more targeted insights.

My Approach & Challenges
This assignment was a wonderful chance to implement my understanding of system design, database modeling, and API development. I had assumed that the system would have to be scalable to accommodate multiple colleges and thousands of students. In order to do this, I planned a single, centralized database with individual IDs for each college. My primary difficulties involved maintaining data integrity by avoiding duplicate registrations and making the reports comprehensive and efficient. I used an AI tool to brainstorm and outline the initial design, but all the code and final design decisions are my own.