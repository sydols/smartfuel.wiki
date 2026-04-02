**Project name**: SmartFuel

**Goal**: SmartFuel aims to help drivers—including gasoline, electric, and hybrid vehicle owners—easily locate and navigate to the most optimal refueling and charging stations nearby or directly along their specific travel routes.

**Objectives:** The objective of SmartFuel is to eliminate the need to detour or search blindly while on the road, reduce EV range anxiety, and provide a seamless, interactive experience that bridges the gap between trip planning and real-time point-of-interest selection to maximize savings.

**Description**: SmartFuel is a dynamic mobile application that empowers users to make informed travel decisions effortlessly. Users can find the nearest energy stations within a 10-mile radius of their location, or generate custom travel routes with relevant stations plotted directly along their path. By supporting both traditional gas stations and EV charging stations in a unified, synchronized interface, the app allows commuters to compare prices, check charger types, and launch turn-by-turn navigation to their chosen stop with a single tap.

**Main features**:
* Nearby Search: A list and map view are generated displaying gas stations in a ten mile radius of the user's current location.
* Custom Route Mapping: Users can define specific start and end waypoints to generate an accurate travel path.
* Interactive Spatial UI: A split-screen design featuring a dynamic Google Map and a custom ListView of station cards that synchronize perfectly.
* Smart Map Viewport: The map automatically calculates geographic bounds and dynamic zoom levels based on route coordinates to perfectly frame the user's journey.
* One-Tap Navigation: Station cards generate dynamic Google Maps URLs to instantly launch native turn-by-turn directions.
* User Management: Secure user authentication with Firebase, including custom logic for post-login events (like prompting for app ratings).

**Technologies used**:
* FlutterFlow (Visual Builder & State Management)
* Firebase Authentication & Cloud Firestore
* Google Maps API (Mapping & Interactive Markers)
* Geocoding / Places API (Coordinate extraction and route resolution)
