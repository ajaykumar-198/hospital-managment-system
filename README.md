# Hospital Management System

A comprehensive Flask-based web application for managing hospital operations including patients, doctors, appointments, medical records, billing, pharmacy, and laboratory tests.

## Features

✅ **Patient Management**
- Register and manage patient records
- Track patient details (contact, medical history, allergies, blood group)
- View patient appointments and medical history

✅ **Doctor Management**
- Register doctors with specializations
- Manage doctor profiles and availability
- Track doctor's license and experience

✅ **Appointments**
- Schedule appointments between patients and doctors
- Track appointment status (pending, confirmed, completed, cancelled)
- Manage appointment notes and follow-ups

✅ **Medical Records**
- Maintain comprehensive medical records
- Document diagnosis, treatment, and medications
- Link records to patients and doctors

✅ **Billing System**
- Generate invoices for patients
- Track payment status (unpaid, partial, paid)
- Manage billing with due dates

✅ **Pharmacy Management**
- Manage medicine inventory
- Track stock levels and expiry dates
- Monitor low stock medicines

✅ **Lab Tests**
- Register and manage lab tests for patients
- Track test status and results
- Maintain test history

## Project Structure

```
hospital_management_system/
├── app/
│   ├── __init__.py                 # Flask app initialization
│   ├── models.py                   # Database models
│   ├── routes/                     # Route blueprints
│   │   ├── auth.py                # Authentication routes
│   │   ├── patients.py            # Patient management routes
│   │   ├── doctors.py             # Doctor management routes
│   │   ├── appointments.py        # Appointment routes
│   │   ├── medical_records.py     # Medical records routes
│   │   ├── billing.py             # Billing routes
│   │   ├── pharmacy.py            # Pharmacy routes
│   │   └── lab.py                 # Lab test routes
│   ├── templates/                  # HTML templates
│   │   ├── base.html              # Base template
│   │   ├── index.html             # Dashboard
│   │   ├── auth/                  # Authentication templates
│   │   ├── patients/              # Patient templates
│   │   ├── doctors/               # Doctor templates
│   │   ├── appointments/          # Appointment templates
│   │   ├── medical_records/       # Medical records templates
│   │   ├── billing/               # Billing templates
│   │   ├── pharmacy/              # Pharmacy templates
│   │   └── lab/                   # Lab test templates
│   └── static/                     # Static files (CSS, JS)
├── run.py                          # Application entry point
├── requirements.txt                # Python dependencies
└── README.md                       # This file
```

## Installation & Setup

### 1. Clone/Navigate to Project Directory
```bash
cd "HOSPITAL MANAGEMENT SYSTEM"
```

### 2. Create Virtual Environment
**On Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**On Mac/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the Application
```bash
python run.py
```

The application will be available at: **http://localhost:5000**

## First Time Usage

### Default Credentials
The system uses user authentication. Create your first account:

1. Go to **http://localhost:5000/auth/register**
2. Create a new account with username, email, password, and select a role
3. Log in with your credentials

### Sample Roles
- **Admin**: Full system access
- **Doctor**: Can view/add appointments and medical records
- **Staff**: Can manage patients and appointments
- **Receptionist**: Can schedule appointments

## Database

The application uses **SQLite** database (`hospital.db`) which is automatically created on first run.

### Database Models
- **User**: Authentication and role management
- **Patient**: Patient information and contact details
- **Doctor**: Doctor profiles and specializations
- **Appointment**: Appointment scheduling
- **MedicalRecord**: Patient medical history
- **LabTest**: Laboratory test tracking
- **Medicine**: Pharmacy inventory
- **Billing**: Invoice and payment tracking

## Technologies Used

- **Backend**: Flask (Python web framework)
- **Database**: SQLite with SQLAlchemy ORM
- **Frontend**: HTML5, Bootstrap 5, Responsive Design
- **Authentication**: Flask-Login with password hashing
- **Server**: Flask development server (use production server like Gunicorn for deployment)

## Usage Guide

### Managing Patients
1. Navigate to **Patients** → **List All**
2. Click **Add New Patient** to register a new patient
3. Fill in all required patient information
4. Click **Save Patient**

### Scheduling Appointments
1. Go to **Appointments** → **Schedule New**
2. Select patient and doctor
3. Choose appointment date and time
4. Enter reason for appointment
5. Click **Schedule Appointment**

### Medical Records
1. Navigate to **Medical Records**
2. Click **Add Record**
3. Select patient and doctor
4. Document diagnosis, treatment, and medications
5. Save the record

### Billing
1. Go to **Billing**
2. Click **Create Bill**
3. Select patient and enter bill details
4. Set amount and status
5. Save bill

### Pharmacy
1. Navigate to **Pharmacy Management**
2. Add medicines with price and stock information
3. Monitor expiry dates and low stock levels
4. Edit/delete medicines as needed

### Lab Tests
1. Go to **Lab Tests**
2. Add new test for a patient
3. Select test type (Blood, Urine, X-Ray, etc.)
4. Update test status and results once completed

## Configuration

Edit `app/__init__.py` to customize:
- `SECRET_KEY`: Change the secret key for production
- `SQLALCHEMY_DATABASE_URI`: Modify database location
- `SQLALCHEMY_TRACK_MODIFICATIONS`: Database tracking option

## Troubleshooting

### Port Already in Use
```bash
# Change port in run.py
if __name__ == '__main__':
    app.run(debug=True, port=5001)  # Change 5000 to 5001
```

### Database Issues
```bash
# Delete the old database and recreate
rm hospital.db
python run.py
```

### Import Errors
```bash
# Reinstall dependencies
pip install --upgrade -r requirements.txt
```

## Future Enhancements

- Email notifications for appointments
- SMS reminders
- Advanced reporting and analytics
- Multi-hospital support
- Mobile app integration
- Payment gateway integration
- Prescription management
- Patient self-service portal

## License

This project is open source and available for educational and commercial use.

## Support

For issues or questions, please check the code comments or contact the development team.

---

**Built with ❤️ for better hospital management**
