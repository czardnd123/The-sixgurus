SUBJECT: BU-209 ASSIGNMENT

Architecture Decisions

Project: Babcock UMIS App

1. System Shape and Reason

For our Babcock UMIS App, we decided to use a three-tier modular monolith architecture. We chose this because it is easier to develop, manage, and maintain, especially for our project team.

The system will have three main parts:

* Frontend: This is what students and staff will interact with.
* Backend: This handles the system’s operations and processes requests.
* Database: This stores information such as student records, courses, and results.

1. Database Decision and Hosting

We decided to use PostgreSQL as our database because it is reliable and can handle related information such as student details, course registration, and academic records.

We plan to host the database using Supabase because it provides an easy way to manage an online database without having to maintain our own server.

1. What to Buy and What to Build

For this project, we will use existing services and tools where necessary instead of building everything from scratch.

What we will use:

* Supabase for database hosting.
* Existing libraries and tools to make development easier.
* A hosting service for the application.

What we will build ourselves:

* Student and staff profiles.
* Course registration features.
* Result checking system.
* User login and account management.
* Dashboards and other features needed for the UMIS App.

Conclusion

We chose this approach because it will make the Babcock UMIS App easier to develop, manage, and improve in the future. It will also help us save time while focusing on the main features students and staff need.
