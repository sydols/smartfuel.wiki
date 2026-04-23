# UX Flow

### Purpose
The purpose of the UX Flow section is to provide a clear, structured outline of how drivers will interact with the SmartFuel app. This document details the sequence of actions a user takes—from authentication to launching turn-by-turn navigation—ensuring a seamless and intuitive experience. By outlining the navigation paths, edge cases (such as the Firebase Authentication redirect), and screen transitions, this UX flow bridges the gap between the UI design in FlutterFlow and the complex API data merges happening in the background.

---

### Wireframes & App Screens
**Wireframe**

<img width="1932" height="1527" alt="Smart Fuel E" src="https://github.com/user-attachments/assets/a11cc52a-41a2-4022-98ec-f2345dfb900e" />

**Sign-Up Screen**

<img width="193" height="429" alt="Screenshot 2026-04-16 at 11 57 51 AM" src="https://github.com/user-attachments/assets/65230aec-91df-497c-946d-99d0346e8b76" />

**Login Screen**

<img width="194" height="430" alt="Screenshot 2026-04-16 at 11 58 06 AM" src="https://github.com/user-attachments/assets/1a053eb7-fac1-474b-89d2-9c0672eaa57e" />

**NPS Screen**

<img width="166" height="168" alt="Screenshot 2026-04-16 at 11 58 18 AM" src="https://github.com/user-attachments/assets/6091f5f3-dbb3-4b2f-9c54-61e45f9f48b1" />

**About You Screen**

<img width="188" height="394" alt="Screenshot 2026-04-16 at 11 58 31 AM" src="https://github.com/user-attachments/assets/246870f5-2641-4883-9571-91ac68b7dff2" />

**Map View Screen**

<img width="185" height="397" alt="Screenshot 2026-04-16 at 11 58 48 AM" src="https://github.com/user-attachments/assets/266cd116-094f-4220-a996-8c59d3d8981a" />

**List View Screen**

<img width="192" height="426" alt="Screenshot 2026-04-16 at 11 59 59 AM" src="https://github.com/user-attachments/assets/95b3504d-0471-4892-835a-58d8990eb623" />

**Route View Screen**

<img width="189" height="398" alt="Screenshot 2026-04-16 at 12 00 09 PM" src="https://github.com/user-attachments/assets/9badbade-f1b8-4535-8b01-b54d5b4566c8" />

**Settings Screen**

<img width="186" height="393" alt="Screenshot 2026-04-16 at 12 00 20 PM" src="https://github.com/user-attachments/assets/45128a4f-6476-4059-b980-6f51a1c355a4" />

**AI Chatbot Screen**

<img width="187" height="398" alt="Screenshot 2026-04-16 at 12 00 32 PM" src="https://github.com/user-attachments/assets/4eaa125a-cf04-4e9d-a9e7-0c8abcc0884e" />

**Authentication Flow**
* **Login Screen:** Default entry point for unauthenticated users.
* **Sign Up Screen:** Secure account creation via email and password.
* **Vehicle Preference / Onboarding:** Quick selection for Fuel Type (Gasoline, EV, or Hybrid) to tailor search results.

**Core Navigation**
* **Home / Nearby Search Screen:** The default landing page post-login. Features a synchronized split-screen view with a dynamic Google Map on top and a ListView of station cards (within a 10-mile radius) below.
* **Route Planning Screen:** Input interface for users to define "Start" and "Destination" waypoints for custom trips.
* **On-Route Results Screen:** Similar split-screen to the Home page, but the map viewport automatically bounds to the generated route polyline, and the ListView strictly displays stations falling along that specific path.

**Settings & Extras**
* **Account / Settings Page:** User profile management, password resets, and updating default vehicle/energy preferences.
* **Feedback Modal:** Post-login conditional popup asking users to rate their app experience.

---

### Navigation Structure

**Primary Navigation (Bottom NavBar)**
1. **Nearby (Home):** Instant 10-mile radius search.
2. **Trip Route:** Custom start/end point routing.
3. **Account:** Profile and vehicle preferences.

**Session Flow (User Journey)**
* **Start** → Auth Check (Redirect to **Login** if logged out)
* **Login / Sign Up** → **Home (Nearby Search)**
* **Home** → Toggle EV/Gas filters → Tap Station Card → Launch OS Turn-by-Turn Navigation
* **Home** → Tap 'Trip Route' → **Route Planning Screen**
* **Route Planning** → Enter Waypoints → **On-Route Results Screen**
* **On-Route Results** → Scroll ListView (Map pans to selected station) → Tap Station Card → Launch OS Turn-by-Turn Navigation

---

### Component Integration & Interaction Flow

**1. Authentication Flow**
* **User Action:** Enters credentials on Login/Sign Up.
* **Integration:** Firebase Authentication verifies the user. Cloud Firestore creates a new user document (if signing up) and updates the `login_count` tracker.
* **Transition:** Redirects to the Home Screen.

**2. Nearby Search Flow (Default Dashboard)**
* **User Action:** Opens the app / navigates to Home.
* **Integration:** * App requests device GPS location.
  * Google Places API `searchNearby` is called using coordinates and a 10-mile radius limitation.
  * SheetDB API is called for real-time pricing.
  * Dart Custom Function (`buildStationJson`) merges the data and normalizes addresses.
* **Transition:** Split-screen UI populates with distance-sorted station cards and mapped pins.

**3. Custom Route Flow**
* **User Action:** Enters a destination on the Route Planning screen.
* **Integration:** * Google Geocoding API converts text addresses to coordinates.
  * Google Routes API (v2) calculates the polyline path and travel time.
  * Google Places & SheetDB APIs fetch stations precisely along that polyline.
* **Transition:** Map viewport dynamically zooms to fit the entire route, and the ListView populates with on-route station cards.

**4. One-Tap Navigation Trigger**
* **User Action:** Taps a specific gas or charging station card in the ListView.
* **Integration:** FlutterFlow native `Launch URL` action formats a dynamic Apple Maps or Google Maps deep link using the station's exact latitude and longitude.
* **Transition:** SmartFuel minimizes, and the device's native GPS application opens with turn-by-turn directions initiated.

---
### App Screen Flowchart
<img width="534" height="480" alt="Screenshot 2026-04-16 at 11 52 12 AM" src="https://github.com/user-attachments/assets/80e8bc21-ff02-45b1-a406-5255fdf2aeee" />