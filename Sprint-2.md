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
### 1. Data Source Layer
Data is created from the mobile application. Each user interaction generates raw data such as umbrella rental and return events, station usage and occupancy, weather conditions and user activity. Another source is the backend (NestJS), like rental, stations, and payments in PostgreSQL. The last source are the external APIs such as Maps (Google) and Weather (OpenWeather).
### 2. Ingestion and Integration Layer
This layer reads data from sources and loads it into the processing environment. It is implemented by exposing REST endpoints by the backend for station, rental, and weather data. Then, periodic ingestion scripts export data snapshots, and finally, the integration with Firebase for crash and event logging. With this layer, we are making sure that all data arrives in a consistent format.
### 3. Storage Layer
The storage layer is responsible for saving all ingested data in a structured and persistent format to guarantee long-term access. In our app, the main storage component is a PostgreSQL relational database hosted on Heroku, which holds operational data such as rentals, stations, and user records. Additionally, Firebase can be used to store real-time user logs, offering flexibility for event tracking. This layer ensures ACID properties, data integrity, and consistency, enabling smooth transformations in the following stages of the pipeline. 
### 4. Processing Layer
Here the data that has been collected from different sources is aggregated, combined, and analyzed to generate valuable insights. The main tools used are Python, with libraries such as _Pandas, NumPy,_ and _Matplotlib_) and SQL queries, which support the analysis of KPIs like the number of rentals per station or the average rental duration. Here we can include machine learning models for predictive analytics, such as demand forecasting based on weather patterns. 
### 5. Presentation Layer
Lastly, this layer focuses on delivering insights and visualizing results obtained from the previous stages. Dashboards created in Power BI or Tableau connect directly to the processed dataset to display key metrics such as daily rentals, station occupancy rates, correlations between weather and demands, and average rental durations. Additionally, the system can generate push notifications or alerts when anomalies or trends are detected. With this interactive dashboards and visual reports, the team will be able to make better real-time decisions and montior the performance of the project. 
### Diagram:
<img width="881" height="351" alt="Sombri_ya-Analytics Pipeline drawio" src="https://github.com/user-attachments/assets/1b4deac7-b774-4072-b14e-a879222cb05e" />

---

# Architectural Design
The Sombri-Ya application is built upon a layered architecture designed for modularity, scalability, and maintainability. It separates the client-side presentation logic from the backend business logic and data persistence layers. The following diagrams and explanations detail our key architectural decisions of MVVM and Service Adapter, ensuring low coupling and ease of evolution.

### Class diagram
<img width="1031" height="706" alt="Sombri_ya-Diagrama de Clases drawio" src="https://github.com/user-attachments/assets/26246545-3077-4b27-8542-f96ab162acaf" />

- _**Rationale:**_ The class diagram provides a static blueprint of the system's core entities and their relationships. At the center is the User entity, which acts as the main actor and is linked to key transactional and configuration entities such as Rental, Subscription, and PaymentMethod. The Rental class represents the central transaction, connecting a User with an Umbrella and defining its journey between a start Station and an end Station. This entity-relationship model accurately reflects the business domain, ensuring that our data structure is logical and capable of supporting all required application features. It enforces business rules, such as a user having one active subscription or multiple rental histories.

### Components diagram
<img width="801" height="488" alt="Sombri_ya-Diagrama de Componentes drawio" src="https://github.com/user-attachments/assets/c7afcfbb-3f65-4c9a-82eb-d1e851c81be5" />

- _**Rationale:**_ This diagram illustrates the high-level software components and their dependencies, showcasing the system's modularity. The architecture clearly separates the client-side concerns, managed by the MVVM (Model-View-ViewModel) architectural pattern, from the backend services. On the client, UI components (e.g., UI Home, UI user) are separated from the business logic. A key component is the API REST interface, which acts as a Façade. This pattern provides a simplified, unified entry point to the backend's functionality, hiding the complexity of its internal microservices architecture from the client. The backend itself is composed of distinct logical units for business logic, persistence, and analytics, which in turn communicate with external APIs, effectively encapsulating third-party dependencies.

### Deployment diagram
<img width="1191" height="721" alt="Sombri_ya-Digrama de despliegue drawio" src="https://github.com/user-attachments/assets/297af1f8-85a6-4e65-924e-56a6d24e35dc" />

- _**Rationale:**_ This diagram visualizes the physical deployment of the system's hardware and software components. The user interacts with the application on a mobile Device (iOS/Android), which serves as the execution environment for the Flutter or Android client. All communication between the client and the backend occurs over HTTPS to ensure data security. The backend application, built with Node.js, is deployed on a Heroku Server, which handles all business logic and API requests. For data persistence, a PostgreSQL database is deployed on a separate, dedicated Heroku Server. This separation of the application server and the database server is a standard industry practice that enhances scalability, security, and maintainability. The diagram also shows that all interactions with external services (Maps API, Weather API, etc.) are managed exclusively by the backend, abstracting these dependencies from the client.

### General Rationale 
Our design choices were driven by the need for a scalable, secure, and maintainable system.

- **MVVM Architecture (layers):** The separation of the application into Presentation (UI), Domain (Business Logic), and Data (Services/API) layers is fundamental. This divides the components, allowing changes to be made in one layer without significantly impacting the others. For instance, the UI in home.dart is independent of the data-fetching implementation in stations_service.dart.

- **Service Adapter Pattern:** This pattern is used extensively in the Flutter application (e.g., StationsService, RentalsService). It encapsulates all logic related to network communication with the backend REST API. The UI components are not responsible for making HTTP requests or parsing JSON; they simply call methods on the service adapter, such as getCompletedRentals(). This centralizes data access logic, simplifies UI code, and makes the application easier to test
--- 

# List of all implemented features
The following features were implemented in this sprint, providing a functional core for the Sombri-Ya application:

1. **Real-Time Map with Station Markers:** The home screen now displays a functional Google Map centered on the user's current location. It dynamically fetches and displays markers for nearby umbrella stations from the backend.
2. **Dynamic User Profile Management:** The profile screen is now functional, allowing users to view their information. It includes logic for editing fields (name, email, password) and features confirmation dialogs for deactivating or deleting an account.
3. **Functional Rental History:** The history page was connected to the backend to display a real, scrollable list of a user's past completed rentals, including date and duration.
4. **Live Weather Notifications:** The notification system was integrated with the OpenWeather API to generate real-time alerts for users if there is a high probability of rain in their area.
5. **Rental Reminder Notifications:** The notification system now actively polls the backend to check if a user has an ongoing rental and creates a reminder to return the umbrella, preventing duplicate notifications for the same rental.
6. **Robust Location Handling:** The application now properly requests location permissions and prompts the user to enable their device's GPS if it's turned off, with a mechanism to automatically refresh the location when the user returns to the app.
7. **Vertical Card Carousel:** The UI for payment methods was implemented with a custom, vertically scrollable, stacked card carousel.
8. **Umbrella Rental Flow (QR & NFC):** The app now supports a fully functional rental process, allowing users to rent umbrellas by scanning a station's QR code or tapping an NFC tag. The system starts the rental session, and updates the backend in real time. Once the rental is active, the UI restricts duplicate rentals and guides the user to the return flow. 

---

# Video
Link: https://youtu.be/Kd32D5As-Vw