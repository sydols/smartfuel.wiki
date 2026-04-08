# Metrics

### Metrics Description - HEART Framework

The **HEART** framework is a set of metrics designed to measure user experience (UX) and the overall success of a product. It provides structure and clarity for evaluating both qualitative and quantitative aspects of product usage. For SmartFuel, the framework focuses on five key areas: Happiness, Engagement, Adoption, Retention, and Task Success.

---

### Happiness
[cite_start]Measures user satisfaction, attitudes, and perceived value of the product, specifically focusing on whether users report accurate location searching for the shortest distance to a gas station[cite: 363].

**Key Metrics:**
* [cite_start]**Net Promoter Score (NPS):** How likely users are to recommend the app to others[cite: 363].
* [cite_start]**Customer Satisfaction Rating:** How satisfied users are with their overall experience based on reviews and feedback[cite: 363].

**Metrics Collection:**
* **NPS:** Implemented by embedding a survey from the FlutterFlow marketplace into SmartFuel. A custom Dart function prompts the user to answer the survey after their third login. The resulting data is embedded directly into the user's database document to gauge overall satisfaction.

### Engagement
[cite_start]Measures how frequently and intensely users interact with the product, ensuring users continue to engage with the app for the purpose of locating the closest gas stations[cite: 363].

**Key Metrics:**
* **Daily Active Users (DAU):** The number of unique users who open and use the SmartFuel app each day.
* **Click-Through Rate (CTR):** The percentage of users interacting with the core map generation feature.
* **Average Routes Planned:** The frequency at which users utilize the custom trip routing feature.
* [cite_start]**Average Session Length / Frequency:** Tracking the time spent viewing different stations and engaging in searches[cite: 363].

**Metrics Collection:**
* **DAU:** Accessed by opening the Firebase Console, navigating to Analytics → Dashboard, and viewing Daily Active Users under the Engagement metrics.
* **CTR:** A custom Firebase Analytics event triggers when users search for gas nearby. It is calculated by dividing the number of users who click the "Generate Map" action button by the total number of users who view the screen.
* **Routes Planned:** A custom Firebase Analytics event triggers whenever a user successfully plans a route or trip.

### Adoption
[cite_start]Tracks how many new users start using the product, ensuring new users immediately understand the purpose of finding the closest gas station according to their location and consistently use key features[cite: 363].

**Key Metrics:**
* **First Open:** Tracks when a user opens the app for the very first time.
* [cite_start]**Registration Rate:** The percentage of users downloading the app who actually complete account creation[cite: 363].
* [cite_start]**Feature Adoption Rate:** Tracking usage of new features and updates[cite: 363].

**Metrics Collection:**
* **First_Open:** Collected via a built-in event in Firebase. Accessed by opening the Firebase Console, going to Analytics → Events, and filtering for the `first_open` event.

### Retention
[cite_start]Measures how well the product keeps users over time, specifically tracking if users are coming back to saved gas stations, frequently opening the app, and enabling notifications for real-time updates[cite: 363].

**Key Metrics:**
* **User Retention (Day 1, 7, 30):** Measures the percentage of users who return to the app after their first visit.
* [cite_start]**App Opens Per Month:** Tracking the frequency of return visits[cite: 363].
* [cite_start]**Saved Routes / Stations:** Tracking how often users utilize saving mechanics to store regular routes[cite: 363].

**Metrics Collection:**
* **User_Retention:** Measured automatically by Firebase. Accessed via Firebase Console by clicking Analytics → Retention, which displays standard Day 1, Day 7, and Day 30 retention cohorts.

### Task Success
[cite_start]Measures how well users are able to complete tasks, specifically evaluating if the user successfully finds cheap, close gas to them and actually arrives at that station[cite: 363].

**Key Metrics:**
* [cite_start]**Search Exit Rate:** How often users abandon a search before launching navigation[cite: 363].
* **Crash Rate:** Ensuring the app remains stable during navigation and map generation[cite: 363].
* [cite_start]**Average Savings:** Tracking the cost disparity between selected stations to prove app value[cite: 363].

**Metrics Collection:**
* **Crash & Exit Rates:** Tracked via standard Firebase Crashlytics and Firebase Analytics page-view dropout funnels.