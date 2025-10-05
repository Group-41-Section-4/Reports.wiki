# List of all BQ implemented

In our development the efforts in this sprint were guided by a set of business questions aimed at validating core application functionalities and understanding user behavior. The following is a list of the BQs that have been implemented, either fully or partially.

**Type 1: App Telemetry**
- What is the failure rate of the NFC tap when unlocking an umbrella?
  - _Status_: Partially Implemented.
  - _Description_: The application's rental module is designed to handle NFC interactions. While a dedicated metrics dashboard has not been built, the system currently logs platform-level exceptions and errors that occur during an NFC tap attempt, such as timeouts or hardware unavailability. This foundational error logging provides the raw data necessary to calculate the failure rate in a future analytics phase.

**Type 2: Direct User Experience**
- How many umbrellas are currently available at the station nearest to the user?
  - _Status_: Implemented.
  - _Description_: This feature is fully functional. The application obtains the user's real-time location, sends a request to the backend API, and receives a list of nearby stations. The data, which includes the number of available umbrellas, is then rendered as interactive markers on the home screen's map, providing immediate value to the user.

- Is it likely to rain in the user’s current location within the next hour?
  - _Status_: Implemented.
  - _Rationale_: The notification system is successfully integrated with the OpenWeather API. When the user visits the notifications screen, the app fetches a local forecast. If the probability of rain exceeds a predefined threshold (30%), a notification is dynamically generated and displayed to the user, fulfilling the proactive alert requirement.

**Type 3: Features Analytics Insights**
- Which feature are users using more for renting: NFC or QR code?
  - _Status_: Implemented.
  - _Rationale_: The backend architecture was designed to support this question from the start. Each rental transaction record in the database includes an auth_type field, which stores whether the rental was initiated via 'nfc' or 'qr'. This allows for direct aggregation and analysis through simple database queries.

**Type 4: Benefits from Data**
- What is the frequency of booking at the same place?
  - _Status_: Partially Implemented.
  - _Rationale_: The data required to answer this question is being collected. Every rental transaction logs the station_start_id. By analyzing the rental history of a specific user, we can group the records by station ID to determine the frequency of rentals at the same location. The data is available, pending the implementation of an analytics query.

**Type 5: Mixed Value**
- What periods of time have the most umbrella loans?
  - _Status_: Partially Implemented.
  - _Rationale_: The Rental entity in our database stores a precise start_time and end_time for every completed rental. This data provides a solid foundation for analyzing usage patterns, allowing us to identify peak rental hours by aggregating transactions over different time intervals (hourly, daily, etc.).

---

# Analytics Pipeline

---

# Architectural Design
### Class diagram
<img width="1031" height="706" alt="Sombri_ya-Diagrama de Clases drawio" src="https://github.com/user-attachments/assets/26246545-3077-4b27-8542-f96ab162acaf" />

### Components diagram
<img width="1031" height="706" alt="Sombri_ya-Diagrama de Clases drawio" src="https://github.com/user-attachments/assets/0a8c84f5-6c3e-40b9-96dc-0b1e5a1f7036" />

### Deployment diagram
<img width="1191" height="721" alt="Sombri_ya-Digrama de despliegue drawio" src="https://github.com/user-attachments/assets/297af1f8-85a6-4e65-924e-56a6d24e35dc" />

### General Rationale 
--- 

# List of all implemented features

---

# Video