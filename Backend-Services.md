### Purpose
This document details the configuration and usage of various backend and third-party services integrated into the SmartFuel app. These services handle Authentication, Database Security, Analytics, and the external data APIs necessary for routing and pricing.

---

### Authentication

**Purpose:** Configures and manages the secure authentication system for the app, protecting user data and enabling personalized features (like saving vehicle preferences).

**Authentication Usage:**
Authentication is required to access the core features of the app. It ties a specific user UID to their Firestore document, allowing the app to track their specific `login_count` (used to trigger the NPS survey), their vehicle's `mpg`, and their preferred `vehicle_type` (Gas, EV, or Hybrid).

**Authentication Methods:**
* **Email/Password:** SmartFuel exclusively uses email and password-based authentication via Firebase for user account creation and sign-in. 

**Custom Authentication Rules:**
There are no custom authentication rules beyond the standard Firebase Authentication methods. However, Firebase Auth state is used as a routing precondition in FlutterFlow to force unauthenticated users to the Login screen.

---

### Cloud Functions

**Overview:** Currently, SmartFuel does not rely on Firebase Cloud Functions. 

Because the app's core value relies on merging real-time data from multiple third-party APIs (Google Places and SheetDB), the decision was made to handle data processing on the client side. Heavy lifting—such as fuzzy string matching, JSON parsing, and dynamic list sorting—is handled via **Custom Dart Functions** (`buildStationJson` and `filterAndSortStations`) directly within FlutterFlow. This reduces backend execution costs and minimizes latency for the user.

---

### Database Security

**How/where it is set:** Database security rules are visually configured within FlutterFlow and deployed directly to Firebase Firestore.

**Rules:**
* **Users Collection:** * **Create/Read/Write:** Restricted to authenticated users. Users can only read and write to their *own* specific user document (validated via their Auth UID). This ensures that one user cannot overwrite another user's saved routes or vehicle preferences.
  * **Delete:** Restricted to the specific authenticated user (to delete their own account) or database administrators.

---

### Metrics/Analytics

Metrics are primarily collected using a combination of Firebase Analytics, Firebase Crashlytics, and custom Firestore document updates based on our HEART framework.

* **Metric 1 - Net Promoter Score (NPS):** Collected via an in-app FlutterFlow survey triggered by a custom function after the user's 3rd login. The response is saved directly into the user's Firestore document.
* **Metric 2 - Adoption (first_open):** Automatically tracked via the built-in `first_open` event in Firebase Analytics when a user launches the app for the first time.
* **Metric 3 - Retention (User_retention):** Measured in Firebase Analytics to track Day 1, Day 7, and Day 30 return rates.
* **Metric 4 - Daily Active Users (DAU):** Measured directly in the Firebase Analytics Dashboard under Engagement.
* **Metric 5 - Click Through Rate (CTR):** A custom Firebase Analytics event triggered when users click the "Generate Map" or "Find Stations Nearby" action buttons.
* **Metric 6 - Average Routes Planned:** A custom Firebase Analytics event triggered when a user successfully generates a custom trip route.
* **Metric 7 - Crash Rate:** Monitored using Firebase Crashlytics to track task success and app stability during navigation.

---

### A/B Testing

**Single-Tap Google Sign-Up (Android)**
* **What is being tested:** A cohort of Android users is presented with a native "Sign in with Google" single-tap option during onboarding, rather than the standard email and password manual entry form. The goal is to determine if frictionless authentication improves the initial user funnel.
* **Metrics used to evaluate:** * **Registration Rate (Adoption):** Comparing the percentage of users who successfully create an account in the control group (Email/Password) versus the variant group (Google Single-Tap).
  * **Time to Complete:** Evaluating if the variant significantly reduces the time from `first_open` to reaching the Home Screen.

---

### Remote Configuration & Environments

While traditional Firebase Remote Config is not actively used for live-toggling features, SmartFuel heavily utilizes **FlutterFlow Environment Variables** to maintain strict separation between testing and live data.

* **Configurations Controlled:** Environment variables manage key application states, such as the `appName`. 
* **Typical Instances:** In the Production environment, the app is named "SmartFuel" and points to the live production database. In the Development environment, the variable overrides the name to "SmartFuel-Dev" and connects to a separate, empty Firebase project. This ensures QA testers can safely install both builds on a single device and interact with test data without corrupting real user metrics.

---

### Other Services Integrated

SmartFuel relies heavily on third-party Web APIs to function. These are configured as API Calls in FlutterFlow:

* **Google Maps Geocoding API:** Used to convert user-inputted text addresses into exact geographic coordinates (latitude/longitude) for custom trip start/end points.
* **Google Maps Routes API (v2):** Calculates the optimal driving path, returning the encoded polyline string necessary to draw the route on the frontend map.
* **Google Places API (v1):** Utilizes the `searchNearby` endpoint with a `rankPreference: DISTANCE` parameter to locate gas stations and EV chargers along the user's route or current location.
* **SheetDB API:** Serves as the real-time pricing database, returning current fuel costs and EV charging rates that are merged with the Google Places UI cards.