# Architecture

### Purpose
This document provides a comprehensive overview of the architecture of the SmartFuel app, detailing both the frontend and backend components. It highlights the structure, major components, libraries, third-party APIs, and tools used to ensure the app delivers a seamless, synchronized, and efficient navigation experience for commuters.

### Architecture Diagram
*[Insert visual Architecture Diagram here]* *(The diagram should illustrate the flow of data: User inputs origin/destination in the FlutterFlow Frontend → requests are sent to Google Maps Routes/Geocoding APIs to draw the map path → a subsequent request is sent to Google Places API and the SheetDB Pricing API → Dart Custom Functions merge this data → the final mapped data is passed back to the UI's dynamic ListView and Map Pins, while Firebase handles the overarching user authentication and data persistence.)*

---

### Frontend Architecture

The frontend of the SmartFuel app is built primarily using **FlutterFlow**, allowing for rapid, visually consistent UI development, modular component design, and robust local state management. The frontend heavily relies on custom Dart logic to bridge the gap between raw API data and the user interface.

**Major Components**
* **Split-Screen Interactive UI:** The core experience relies on a synchronized layout featuring a dynamic Google Map widget (for visual route plotting and station pins) and a customized ListView (displaying detailed station cards). 
* **State Management:** The app utilizes Page State and App State variables extensively to manage user vehicle preferences (Gas, EV, or Hybrid), store temporary geographic coordinates, and hold the `finalStationsList` JSON arrays that populate the UI.
* **Custom Dart Functions:** To bypass standard UI limitations, custom Dart code is used for heavy data manipulation, including:
  * Fuzzy string matching and string normalization (merging Google Places addresses with SheetDB pricing addresses).
  * JSON parsing and dynamic station tagging (labeling a station as 'Gas' or 'EV' based on Google's raw types array).
* **One-Tap Navigation Engine:** Station cards utilize dynamic URL generation to seamlessly launch native OS turn-by-turn navigation (Google Maps or Apple Maps) using the specific coordinates of the selected station.

**Libraries and Tools**
* **FlutterFlow:** The primary visual development platform for UI construction, widget mapping, and state management.
* **Dart:** The underlying programming language used to write custom functions and complex conditional logic.

---

### Backend Architecture

The backend of SmartFuel is a hybrid architecture. It leverages **Firebase** for secure user management and database persistence, while relying on a suite of **Third-Party Web APIs** to act as the primary data and mapping engine.

**Firebase Services (Core Backend)**
* **Firebase Authentication:** Handles secure user sign-ins, account creation, and session management (primarily utilizing Email/Password authentication).
* **Cloud Firestore:** A NoSQL database utilized for storing user-specific data, including:
  * User profile information and UIDs.
  * Application-specific tracking (e.g., `login_count` to trigger conditional post-login events like app rating prompts).
  * Saved user preferences (e.g., preferred fuel types).

**Third-Party Services (Data & Routing APIs)**
SmartFuel's core value proposition is powered by the orchestrated interaction of external APIs:
* **Google Maps Geocoding API:** Converts user-inputted text addresses into exact geographic coordinates (latitude/longitude) to establish route waypoints.
* **Google Maps Routes API (v2):** Calculates the optimal driving path, returning total distance, estimated travel time, and the encoded polyline string necessary to draw the route path on the frontend map widget.
* **Google Places API (v1):** Utilizes the `searchNearby` endpoint to locate specific points of interest (gas stations and electric vehicle charging stations) along the generated route. Requests are configured with `rankPreference: DISTANCE` to force server-side proximity sorting.
* **SheetDB API:** Serves as the real-time and historical pricing database. It returns current fuel costs (Regular, Midgrade, Premium, Diesel) and EV charging rates (kWh) which the frontend merges with the Google Places data to display accurate costs to the user.

**Interaction with Frontend (Data Flow)**
When a user generates a route, the frontend simultaneously pings the Google APIs for location data and the SheetDB API for pricing data. A frontend Dart function intercepts these separate JSON responses, merges them based on normalized address strings, and outputs a unified `finalStationsList`. This pre-sorted, fully populated data object is then handed back to the FlutterFlow UI, instantly rendering the map markers and pricing cards without further backend processing.