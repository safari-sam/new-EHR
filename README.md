  German-Tailored Electronic Health Record (EHR) System

A modern, full-stack Electronic Health Record (EHR) system engineered specifically for German medical practices (Arztpraxen). 
This solution optimizes clinical workflows (Hausärzte/Fachärzte) while ensuring compliance with German healthcare standards, 
including GKV/PKV insurance handling and GDPR (DSGVO) regulations. 

Key Features 
- Localized Patient Management: Handles German address formats, "Divers" gender (M/F/D),
  and specific insurance data (GKV vs. PKV, Krankenversichertennummer).
- Clinical Documentation: Streamlined workflows for Beratungsanlass, Anamnese, vital signs, and diagnosis (ICD-10 support).
- Prescription & Orders: Digital prescription management (E-Rezept ready), lab orders, and radiology requests.
- Appointment & Queue: Integrated scheduling system with daily waiting room queue management.
- Role-Based Access (RBAC): Distinct secure environments for Doctors (full clinical access) and Medical Assistants (MFA - administrative access).
  
Technology Stack
Designed for performance and maintainability with zero frontend dependencies.
  Component                Tech                      Details
- Frontend        -      HTML5, CSS3, Vanilla JS -   Lightweight, fast, no build process required.
- Backend         -      Node.js, Express.js     -   RESTful API architecture.
- Database        -      MySQL 8.0               -   Relational data storage with mysql2 connection pooling.
- Security        -      JWT, bcrypt, dotenv     -   Secure session management & password hashing.


System Architecture
The application follows a strict Three-Tier Architecture:
1. Presentation Layer: Vanilla JavaScript handles UI logic and API fetch requests.
2. Application Layer: Node.js/Express server manages routing, business logic, authentication middleware, and input validation.
3. Data Layer: MySQL database stores relational data using optimized queries and foreign key constraints.
  

Database Schema Overview
The database is normalized to 3NF to ensure data integrity:
- users: System access (Doctors/MFAs) with LANR support.
- patients ➔ visits (1:N): Central clinical encounters.
- visits ➔ prescriptions / lab_orders / radiology_orders (1:N): Clinical outputs linked to specific visits.
- appointments: Scheduling linked to patient master data.


Compliance & Security
- German Standards: Supports LANR (Lebenslange Arztnummer), German-specific medication dosing, and consultation workflows.
- Data Protection: Fully GDPR/DSGVO compliant via encrypted passwords (bcrypt), sanitized inputs, and secure headers.

Quick Start
Prerequisites: Node.js (v18+), MySQL (v8.0+).
1. Clone Repo
git clone https://github.com/yourusername/german-ehr-system.git
2. Install Dependencies
cd server && npm install
3. Setup Database
Import the provided schema into MySQL
mysql -u root -p ehr_app < database/schema.sql
4. Configure .env and Start
npm start
Server runs on http://localhost:5000


Created for the Health Informatics program at Deggendorf Institute of Technology.
