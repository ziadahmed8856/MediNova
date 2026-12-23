# 🏥 MediNova - Online Clinic Appointment Booking System

## Project Overview
**MediNova** (*Care Made Simple*) is a modern, role-based online clinic appointment booking and healthcare management web platform designed to streamline interactions between **Patients**, **Doctors**, and **Clinic Administrators** through a clean, responsive, and user-friendly interface.

Alongside the interactive web application, this repository includes complete **System Analysis and Design** artifacts—covering Functional and Non-Functional Requirements, Data Flow Diagrams (DFD), Use Case, Class, Sequence, and Activity Diagrams.

This project was developed as part of the **System Analysis and Design – 1 (IS 351)** course.

---

## Features

### General & UI/UX
- Responsive website design across desktop, tablet, and mobile devices
- Modern and accessible interface with **Light & Dark Mode** support
- Role-based user authentication (**Patient**, **Doctor**, and **Administrator**)
- Interactive password visibility toggles, form validation, confirmation modals, and status alerts
- Client-side data persistence powered by `localStorage`

### Patient Features
- Patient account registration and personal/medical profile management
- Browse doctors filtered by medical specialty and view detailed doctor profiles
- Online appointment booking with available date/time slot selection, visit reason, and payment method choice (**Cash** or **Credit/Debit Card**)
- Track appointment statuses (`Pending`, `Confirmed`, `Completed`, `Rejected`, `Cancelled`)
- Reschedule or cancel eligible upcoming appointments
- Rate and review doctors after completed visits

### Doctor Features
- Dedicated Doctor Dashboard with schedule and appointment overview
- View daily and upcoming appointment schedules
- Manage working days, working hours, and appointment slot availability
- Inspect detailed appointment information and visit reasons
- View patient personal, contact, and medical profile details
- Manage and update professional doctor profile information

### Administrator Features
- Centralized Admin Dashboard with clinic-wide statistics
- **Manage Doctors:** Add new doctor accounts, view/update profiles, activate/deactivate, or delete doctor records
- **Manage Specialties:** Add, view, update, activate/deactivate, or delete medical specialties
- **Manage Appointments:** Review pending requests, confirm or reject bookings, and update appointment statuses
- **Manage Patients:** View, update, activate/deactivate, or delete patient accounts

---

## Website Sections

### Public & Authentication
- **Home (`index.html`):** Introduces MediNova, clinic offerings, and verified patient reviews.
- **Login (`R.login.html`):** Unified role-based authentication for Administrators, Doctors, and Patients.
- **Register (`R.register.html`):** Onboarding and account creation for new patients.

### Patient Portal
- **Patient Dashboard (`P.patient-dashboard.html`):** Quick summary of upcoming/completed visits and active specialties.
- **Browse Doctors (`P.doctors.html`):** Explore specialists by department and inspect credentials and consultation fees.
- **Book Appointment (`P.book-appointment.html`):** Step-by-step appointment scheduling and payment method selection.
- **My Appointments (`P.my-appointments.html`):** View, reschedule, cancel appointments, and submit doctor reviews.
- **Patient Profile (`P.profile.html`):** View and update personal details, blood type, and medical notes.

### Doctor Portal
- **Doctor Dashboard (`D.doctor-dashboard.html`):** Overview of assigned appointments and daily activity.
- **Doctor Schedule (`D.doctor-schedule.html`):** View upcoming booked slots and daily calendar.
- **Manage Availability (`D.manage-availability.html`):** Configure working days and consultation hours.
- **Appointments (`D.appointments.html`):** Detailed list of patient bookings and statuses.
- **Patient Profile View (`D.patient-profile.html`):** Access relevant patient contact and medical history.
- **Doctor Profile (`D.doctor-profile.html`):** Manage biography, specialty details, and account info.

### Administrator Portal
- **Admin Dashboard (`A.admin-dashboard.html`):** High-level overview of clinic operations.
- **Manage Doctors (`A.doctors.html`):** Full CRUD and activation control for medical staff.
- **Manage Specialties (`A.specialties.html`):** Organize and maintain clinic medical departments.
- **Manage Appointments (`A.appointments.html`):** Approve, reject, and oversee all patient bookings.
- **Manage Patients (`A.patients.html`):** Manage registered patient accounts and statuses.

---

## System Analysis & Design Artifacts

All system modeling deliverables are organized inside the `Diagrams/` directory:

- **Requirements Specification:**
  - Functional Requirements (`FR01` – `FR17`)
  - Non-Functional Requirements (`NFR01` – `NFR07`)
- **Use Case Diagram:** Captures interactions among Patient, Doctor, and Administrator actors.
- **Data Flow Diagrams (DFD):** Context Diagram (Level 0) and System Overview (Level 1).
- **Class Diagram:** Object-oriented domain architecture, attributes, operations, and multiplicities.
- **Sequence Diagrams:**
  - Book Appointment & Administrator Review
  - View, Reschedule & Cancel Appointment
  - Doctor Schedule & Appointment Management
- **Activity Diagrams:**
  - User Login
  - Browse Doctors by Specialty
  - Book Appointment
  - Cancel Appointment
  - View Doctor Schedule
  - Manage Doctor Availability
  - View Patient Profile
  - Administrator Add Doctor

---

## Technologies Used

### Frontend
- HTML5
- CSS3 (Custom Properties, Flexbox, CSS Grid, Dark Mode, Responsive Design)
- JavaScript (ES6+, DOM Manipulation, `localStorage` State Management)

### System Analysis & Modeling
- UML (Use Case, Class, Sequence, and Activity Diagrams)
- Data Flow Diagrams (DFD / Draw.io)

### Development & Deployment Tools
- Visual Studio Code
- Git & GitHub
- GitHub Actions (Automated GitHub Pages deployment workflow)

---

## Project Structure

```text
MediNova/
│
├── .github/
│   └── workflows/
│       └── deploy.yml              # GitHub Pages automated deployment
│
├── Diagrams/
│   ├── Functional Requirments.pdf
│   ├── Non function.pdf
│   ├── UseCase.pdf
│   ├── DFD.pdf
│   ├── Class Diagram.jpeg
│   ├── Sequence First.png
│   ├── Sequence Second.png
│   ├── Sequence Third.png
│   └── Activity Diagrams (*.pdf)
│
├── Website/
│   ├── assets/                     # Visual assets & hero illustrations
│   ├── index.html                  # Landing page
│   ├── R.login.html                # Role-based login
│   ├── R.register.html             # Patient registration
│   ├── P.*.html                    # Patient portal pages
│   ├── D.*.html                    # Doctor portal pages
│   ├── A.*.html                    # Administrator portal pages
│   ├── style.css                   # Main stylesheet & dark theme variables
│   └── main.js                     # Application logic & localStorage database
│
└── README.md
```

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ziadahmed8856/MediNova.git
   ```
2. **Launch the website:**
   Open `Website/index.html` directly in any modern web browser (or serve it with VS Code **Live Server**).
3. **Default Administrator Access:**
   - **Username:** `admin`
   - **Password:** `admin`
   *(From the Admin portal, you can add medical specialties and doctor accounts, while patients can register directly from the registration page.)*

---

## Objectives

The main objectives of **MediNova** are to:
- Apply structured **System Analysis and Design** methodologies from requirements gathering to UML/DFD modeling and working implementation.
- Digitize and simplify clinic appointment scheduling for patients, doctors, and administrators.
- Reduce clinic waiting times and manual booking conflicts through clear slot availability management.
- Deliver an intuitive, responsive, and accessible healthcare user experience with light and dark themes.

---

## Future Enhancements

- Backend REST API and relational database integration
- Online payment gateway integration
- Automated email and SMS appointment reminders
- Telemedicine and online video consultations
- Electronic prescriptions and medical lab report uploads
- Multi-language support (Arabic & English)
- Advanced analytics and reporting dashboard

---

## Course Information

- **Course:** IS 351 – System Analysis and Design – 1
- **Faculty:** Faculty of Computing & Artificial Intelligence
- **University:** Capital University (Formerly Helwan University)
- **Semester:** Fall 2026

---

## Team Members

- **Ziad Ahmed** — [GitHub](https://github.com/ziadahmed8856)
- **Mohamed Gamal**
- **Judy Islam**
- **Rana Mohamed**
- **Yousef Essa**
- **Malak**
- **Menna Allah Mohamed Farid Abou El-Maaty**
- **Nour Hosny Mohamed Abdel-Tawab**

---

## License

This project was developed for academic and educational purposes.
