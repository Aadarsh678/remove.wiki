Post Anything / Issue Management System— Project Specification

1. PROJECT OVERVIEW

The Post Management System allows users to submit posts about various concerns, requests, or information.

· Issue – Office furniture is broken

· Complaint – Unhygienic canteen food, bad smell

· Post – Lost and Found, Need Blood

Note: These are just examples; users can post anything.

Admins review and approve posts before they become visible.

Tech Stack:

· Backend: Spring Boot 3 / Spring 6

· Frontend: Angular

· Database: H2 / Any Preferable

· Security: Spring Security 6 (Basic Authentication, optional JWT)

· ORM: Spring Data JPA


2. FUNCTIONAL REQUIREMENTS

· Users can register and log in.

· Users can create posts of different types (lost item, help request, announcement).

· Admins can view all posts, approve or reject them, and assign updates if needed.

· Each post has a status lifecycle: DRAFT → PENDING_APPROVAL → APPROVED → REJECTED → CLOSED.

· Role-based access control (USER vs ADMIN).


3. SYSTEM DESIGN & ARCHITECTURE

Layers:

· Controller: REST endpoints for Posts, Comments, and Authentication.

· Service: Business logic, validation, and workflow handling.

· Repository: JPA repositories for persistence.

· Security: Basic Auth with optional JWT.


4. DATABASE SCHEMA


5. API SPECIFICATIONS


6. POST WORKFLOW

DRAFT → PENDING_APPROVAL → APPROVED → RESOLVED ↘ REJECTED







Roles & Permissions:

Action USER ADMIN

Create Post

Submit Post for Approval -

Approve / Reject Post

Assign / Update Post

Add Comment

View Post (own + all approved) (all)


7. SECURITY FLOW

· Basic Authentication: default; credentials validated via DB .

· JWT (Optional): replace Basic Auth with token-based authentication.

· Access Control: /auth/** public, /api/** protected.



basic auth is used

Problem statement
Objectives
Tools and tech used
Implementation plan
Design and development
Testing and validation
Challenges faced
Learning and improvements
Conclusion
you can improvise the slides covering these major areas plus other relevant areas where possible.
