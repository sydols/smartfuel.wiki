### A. Overview

**Project name:** SmartFuel

**Purpose:** * **Goal:** SmartFuel aims to help drivers (including gasoline, electric, and hybrid vehicle owners) easily locate and navigate to the most optimal refueling and charging stations nearby or directly along their specific travel routes. 
* **Objectives:** The objective of SmartFuel is to eliminate the need to detour or search blindly while on the road, reduce EV range anxiety, and provide a seamless, interactive experience that bridges the gap between trip planning and real-time point-of-interest selection to maximize time and cost savings.

**Brief description:** SmartFuel is a dynamic mobile application that empowers users to make informed travel decisions effortlessly. Users can find the nearest energy stations within a 10-mile radius of their location, or generate custom travel routes with relevant stations plotted directly along their path. By supporting both traditional gas stations and EV charging stations in a unified, synchronized interface, the app allows commuters to compare real-time prices, check charger types, and launch turn-by-turn navigation to their chosen stop with a single tap.

**Main features:**

* **Search & Routing Engine**
  * *Multi-Energy Support:* Unified search and dynamic UI filtering for gas stations, EV charging stations, or both simultaneously (Hybrid mode).
  * *Nearby Search:* Automatically generates list and map views displaying strictly proximity-sorted stations within a 10-mile radius of the user's location.
  * *Custom Route Mapping:* Users can define specific start and end waypoints to generate an accurate travel path with relevant on-route stations plotted.
* **Interactive Spatial UI**
  * *Split-Screen Synchronization:* A dynamic design featuring a Google Map and a custom ListView of station cards that update and synchronize perfectly.
  * *Smart Map Viewport:* The map automatically calculates geographic bounds and dynamic zoom levels based on route coordinates to perfectly frame the user's journey.
  * *Dynamic Station Cards:* Displays live fuel prices, EV charger speeds, and conditional icons utilizing custom data tagging and fuzzy string matching.
* **Navigation & User Experience**
  * *One-Tap Navigation:* Station cards generate dynamic URLs to instantly launch native turn-by-turn directions in Google Maps or Apple Maps.
  * *User Management:* Secure authentication with custom post-login logic (e.g., app rating prompts, profile creation tracking).

**Technologies used:**

* **Frontend & Architecture**
  * *FlutterFlow:* Visual builder utilized for UI layout, responsive design, and local state management.
  * *Dart:* Custom functions built to handle complex JSON data parsing, string normalization, station tagging, and UI conditional logic.
* **Backend & Data Management**
  * *Firebase Authentication:* Secure user account creation, login, and session management.
  * *Cloud Firestore:* NoSQL backend storage for user credentials, profiles, and relevant app information.
* **APIs & External Integrations**
  * *Google Maps Platform:* Utilization of Geocoding, Places (v1), and Routes (v2) APIs for coordinate extraction, spatial mapping, and interactive markers.
  * *SheetDB API:* Real-time and historical pricing database integration for retrieving accurate gas and EV rates.