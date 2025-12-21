
# pl-sql-final-exam
Patient Appointment Scheduling &amp; No-Show Tracker


Name: Ukwishaka Sandrine
ID: 27672

Patient Appointment Scheduling &amp; No-Show Tracker



The Patient Appointment Scheduling & No-Show Tracker is a PL/SQL automated system designed to help hospitals and clinics manage patient appointments efficiently.
It automates:

Appointment scheduling

Reminder generation

Doctor availability validation

Missed appointment (no-show) detection

Appointment history reports

Audit and logging

The system demonstrates advanced use of PL/SQL, including packages, triggers, functions, procedures, collections, and analytical SQL queries.

 .Core Features
 
 Appointment Scheduling

Validates patient and doctor records.

Ensures appointment date is valid.

Checks doctor availability (no double-booking).

Automatically sets status if not provided.

. Appointment Reminders

A procedure scans upcoming appointments.

Logs reminder messages for appointments happening tomorrow.

.Automatic No-Show Detection

Identifies appointments where:

Date < SYSDATE

Status = 'Scheduled'

Marks them as Missed

Writes a log entry to appointment_logs.

. Doctor Schedule Validation

Triggers ensure:

No double booking

No past appointments

No weekend appointments

Working hours rules enforced (8 AM – 5 PM)

. Reporting & Analytics (BI Dashboard)

Appointment status breakdown

Missed appointment statistics

Doctor workload

Daily/monthly trends



<img width="2804" height="1924" alt="image" src="https://github.com/user-attachments/assets/d2653613-d768-415d-8d6d-e04900ef6c7f" />


Views for patient history and doctor sched
