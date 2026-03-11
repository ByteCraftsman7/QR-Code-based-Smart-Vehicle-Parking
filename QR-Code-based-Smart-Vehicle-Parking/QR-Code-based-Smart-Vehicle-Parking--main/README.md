# QR Code-based Smart Vehicle Parking Management System 🚗

The **QR Code-based Smart Vehicle Parking Management System** is designed to automate and simplify parking management in urban environments. Built using **Java** and **MySQL**, the system uses **QR code technology** to manage vehicle entry and exit while maintaining accurate records of parking slots and vehicle data.

The system improves parking efficiency by automatically allocating slots, tracking real-time availability, and securely storing parking information. It reduces manual work, minimizes congestion, and improves the overall parking experience.

---

## ⚙️ Working Process

### 1. Vehicle Entry
- When a vehicle arrives at the parking area, the system registers the vehicle entry.
- A **unique QR code ticket** is generated for the vehicle.
- The QR code contains details such as:
  - Vehicle ID
  - Entry time
  - Allocated parking slot

### 2. QR Code Generation
- The system generates a QR code using the **ZXing library**.
- The QR code is printed or displayed to the user as a parking ticket.

### 3. Automatic Slot Allocation
- The system checks the database for **available parking slots**.
- An available slot is automatically assigned to the vehicle.
- The slot information is stored in the **MySQL database**.

### 4. Real-Time Slot Tracking
- The database continuously tracks:
  - Occupied slots
  - Available slots
- This enables real-time monitoring of parking capacity.

### 5. Vehicle Exit
- When the vehicle exits, the QR code is **scanned at the exit gate**.
- The system retrieves the parking record from the database.

### 6. Parking Time Calculation
- The system calculates the total parking duration using:
  - Entry time
  - Exit time

### 7. Slot Release
- Once the vehicle exits:
  - The parking slot is marked as **available**.
  - The system updates the database.

---

## 🛠️ Technologies Used

- **Java**
- **MySQL**
- **JDBC**
- **ZXing Library** for QR code generation and scanning