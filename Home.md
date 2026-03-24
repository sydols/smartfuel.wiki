**Project name**: SmartFuel

**Purpose**: To help drivers easily locate and navigate to gas stations around them and along their routes, eliminating the need to detour or search blindly while on the road. The objective is to provide a seamless, interactive experience that bridges the gap between route planning and real-time point-of-interest selection.

**Brief description**: SmartFuel is a dynamic mobile application that allows users to input their location and find the nearest gas stations in their area as well as input their destination to generate a custom travel route. The app then automatically identifies and plots gas stations along that specific path. Users can interact with a split-screen interface featuring a live map and a synchronized list of station cards. Users can seamlessly launch native turn-by-turn navigation to their chosen gas stop along the way to their final destination.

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
