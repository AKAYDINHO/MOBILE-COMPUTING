# MediQuick Hospital Management System - Requirements Document

## 1. Problem Statement
Many local clinics in the community still use paper-based systems for patient registration, appointment scheduling, and medical record management. This leads to:
- Long waiting times for patients.
- Difficulty in retrieving patient history.
- Misplaced or damaged physical records.
- Lack of a platform for patients to communicate with doctors remotely.

## 2. Solution
MediQuick is a mobile-responsive application designed to digitize the clinic workflow. It provides a platform for both patients and healthcare providers to manage medical interactions efficiently.

## 3. Targeted Client
**Community Health Clinic / Small Private Hospital**

## 4. User Roles & Features

### A. Patient
- **Registration & Login:** Secure access to their profile.
- **Book Appointment:** Choose a doctor and time slot.
- **View Medical History:** Access past prescriptions and diagnosis.
- **Notifications:** Reminders for upcoming appointments.

### B. Doctor / Admin
- **Manage Appointments:** View, approve, or reschedule patient bookings.
- **Digital Prescriptions:** Create and store patient records digitally.
- **Patient Dashboard:** View patient demographics and medical history at a glance.

## 5. Technology Stack (2026 Standard)
- **Frontend:** Mobile-responsive HTML5/CSS3 (simulating mobile UI).
- **Backend:** Python (Flask/FastAPI).
- **Database:** SQLite (Local storage as per Week 2 Task).
- **Deployment:** Prototype for local testing.

## 6. Business Workflow
1. Patient registers on the app.
2. Patient logs in and searches for available doctors.
3. Patient selects a slot and books an appointment.
4. Doctor receives a notification and reviews the appointment.
5. During the visit, the doctor updates the patient's medical record in the app.
6. Patient can view the prescription immediately after the session.
