# Clinic-Appointment-and-Diagnostics-Platform
This project is a related to database design Clinic Appointment and Diagnostics Platform
# Overview
This project is a database design The goal is to design an Entity-Relationship Diagram (ERD) for a modern clinic system that manages doctors, patients, appointments, consultations, diagnostic tests, reports, and payments.

The system focuses on clinic-level operations (not full hospital management) and ensures scalability and clarity.

# Objectives
The ERD should answer key business questions such as:

Who are the doctors and what are their specialties?

Which patient booked which appointment?

What was the appointment status?

Did the appointment result in a consultation?

Were any diagnostic tests prescribed?

What reports were generated?

How are payments connected to visits or appointments?

# Entities
Patients

Doctors

Appointments

Consultations

Diagnostic Tests

Reports

Payments

# Relationships
Patients ↔ Appointments (One-to-Many)

Doctors ↔ Appointments (One-to-Many)

Appointments ↔ Consultations (One-to-One, optional)

Consultations ↔ Diagnostic Tests (One-to-Many)

Diagnostic Tests ↔ Reports (One-to-One)

Payments ↔ Appointments/Consultations (One-to-One or One-to-Many depending on 
