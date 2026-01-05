# 🏥 SenseCare

> Vital signs monitoring and alert management platform for nursing teams.

## 🎯 Product Vision

> **FOR** on-duty nurses  
> **WHO** need to monitor multiple patients simultaneously without being physically in the room.  
> **THE** SenseCare  
> **IS A** fully integrated monitoring platform (Wearable + Web)  
> **THAT** sends direct vibration alerts to the nurse’s wrist in case of vital sign anomalies or scheduled medication times.  
> **UNLIKE** traditional audible room call bells or periodic manual checks,  
> **OUR PRODUCT** ensures immediate and targeted response, reducing the risk of patient deterioration, delayed medication, or death.

---

## 👥 Persona & Context

**Profile:** Nurse (Smartwatch / Central Dashboard User)

### 🔴 The Pain (Problem)
> *“I’m bathing the patient in room 3 and a call bell rings in the hallway. I don’t know if it’s serious (room 5 having a heart attack) or simple (room 2 asking for water). I have to stop everything to check.”*

### 🟢 SenseCare Solution
The system identifies the alert’s severity and notifies:  
**“Room 5 – Blood Pressure 180/100 – Critical”**.  
The nurse immediately knows that urgent action is required.

---

## 🛠 System Features

### 1. Patient Management
- **Admission:** Register patients (Name, Bed).
- **Edit:** Update patient information.
- **IoT Binding:** Link wearable bracelet ID to the patient.
- **Listing:** View all admitted patients.

### 2. Nursing Staff Management
- **Registration:** Register nurses.
- **Edit:** Update nurse information.
- **Assignment:** Assign patients to responsible nurses.
- **Login:** Access via CPF (Brazilian ID) and password.

### 3. Monitoring & Alerts (Core Feature)
- **Health Data Records:** Basic patient history.
- **Individual Vital Thresholds:**
  - *Example:* “For Mr. José, alert if blood pressure exceeds 140/90.”
  - *Example:* “For Mrs. Maria, alert if blood pressure exceeds 160/100.”
- **Medication Scheduling:** Medication reminder system (“alarm clock” for meds).

### 4. Simulator (Testing Environment)
- **Alert Simulation:** Panic button on the web interface to test the notification flow (e.g., simulate high blood pressure).

### 5. Monitoring Dashboard (Command Center)
- **Card-Based View:** Displays all admitted patients (ideal for TV screens at the nursing station).
- **Visual Alerts:** Card color changes based on patient status (Green = OK, Red = Critical).
- **Response Action:** Alert button to “Acknowledge” (indicates that a nurse is on the way).

---

## 🚀 Prioritization (MVP)

Development focus follows this priority order (Lean Inception):

### 🔥 High Priority (Mandatory for MVP)
- Patient Registration (Admission).
- **Monitoring Dashboard:** Color-coded cards reacting to patient status.
- **Simulator:** Button to simulate high blood pressure and trigger visual alerts.

### ⚠️ Medium Priority
- Login Screen (Can be simplified initially).
- Nurse Registration (Can start with a single/fixed user).

### 🧊 Low Priority (Future / Out of MVP Scope)
- Full patient data editing.
- Alert history.
- Clinical evolution charts.

---

## 💻 How to Run the Project

*(To be defined…)*

1. Clone the repository  
2. Install dependencies: `npm install`  
3. Configure the database  
4. Run the project: `npm start`  
