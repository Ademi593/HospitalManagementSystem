# Hospital Management System

Console Java application in the `hospital` package demonstrating OOP principles: encapsulation, data validation, inheritance (`Person` -> `Patient`, `Doctor`), `Billable` interface, polymorphism, association, aggregation (`Department`), and composition (`Appointment` -> `AppointmentDetails`).

## Project Structure
- `src/hospital/Billable.java`
- `src/hospital/Person.java`
- `src/hospital/Patient.java`
- `src/hospital/Doctor.java`
- `src/hospital/Department.java`
- `src/hospital/AppointmentDetails.java`
- `src/hospital/Appointment.java`
- `src/hospital/Main.java`
- `docs/` — UML class diagram (PNG or PDF)

## How to Run
1. Open `HospitalManagementSystem` in IntelliJ IDEA (JDK 17 or 21).
2. Open `src/hospital/Main.java`.
3. Run `main` and select menu options `1–8` or `0` in the console.

## Test Scenarios

| Test scenario | Input | Expected result | Actual result |
| --- | --- | --- | --- |
| Create patient and doctor objects | Default and parameterized constructors for `Patient` and `Doctor` | Unique IDs across both subclasses | Unique IDs assigned across `Patient` and `Doctor` |
| Invalid name, age or salary | Blank/null name, age `-1` or `150`, salary `-100` or `NaN` | Safe constructor default or unchanged existing value | Safe defaults or prior state kept |
| Charge 2000 to balance 5000 | Balance `5000.0`, choice `6`, amount `2000` | Balance becomes 7000 | Balance updated to `7000.0` |
| Pay 3000 from balance 7000 | Balance `7000.0`, choice `7`, amount `3000` | Balance becomes 4000 | Balance updated to `4000.0` |
| Pay 5000 from balance 4000 | Balance `4000.0`, choice `7`, amount `5000` | Rejected; balance unchanged | Rejected; balance remained `4000.0` |
| Zero, negative or nonfinite amount | `0`, `-500`, `Infinity`, or `NaN` in charge/payment | Rejected; balance unchanged | Rejected; balance remained unchanged |
| Update a doctor specialization | Choice `8`, existing doctor ID, new specialization | Appointment displays updated value | Specialization updated and shown in appointment output |
| Display department / appointment | Choices `3` and `4` | Correct linked objects and owned details | Departments with doctors and appointments with details displayed |
| Unknown ID or invalid menu input | Nonexistent ID (e.g. `999`) or letter `a` in menu | Error message; menu continues | Error message shown; menu continued running |
| Select Exit | Choice `0` | Application terminates normally | Application terminated normally# HospitalManagementSystem
# HospitalManagementSystem
# HospitalManagementSystem
# HospitalManagementSystem
# HospitalManagementSystem
