**Purpose**: Document the Web APIs utilized by SmartFuel to handle geolocation, route generation, and point-of-interest (gas station) retrieval, including endpoints, request methods, and data formats.

1. ## Google Maps Geocoding API
**Base URL**:
`https://maps.googleapis.com`

**Endpoint**:
`/maps/api/geocode/json`

**Full Path**:
`https://maps.googleapis.com/maps/api/geocode/json`

**Request Method**:
`GET`

**Purpose**:
This endpoint converts user-provided addresses or PlacePicker selections (e.g., starting point and destination) into exact geographic coordinates (Latitude and Longitude). This data is essential for plotting the initial route boundaries and setting the camera viewport.

**Request Format**
* **Parameters**:
* * `address`: A string representing the location entered by the user (e.g., "Providence, RI")
* * `key`: Google Cloud API Key

**Response Format**
* **Body**:
> The API returns a JSON object containing an array of results. Below is a partial example focusing on the specific geometry data extracted by the app's apiResultLatLng logic:
`{
  "results": [
    {
      "formatted_address": "Providence, RI, USA",
      "geometry": {
        "location": {
          "lat": 41.8239891,
          "lng": -71.4128343
        },
        "location_type": "APPROXIMATE"
      },
      "place_id": "ChIJ1-PEA2m55DkRCVv3wX48rXU"
    }
  ],
  "status": "OK"
}`

**JSON Paths**
* `$.results[0].geometry.location.lat`: TBD
* `$.results[0].geometry.location.lng`: TBD

2. ## Google Places API
**Base URL**:
`https://maps.googleapis.com`

**Endpoint**:
`/maps/api/place/nearbysearch/json`

**Full Path**:
`https://maps.googleapis.com/maps/api/place/nearbysearch/json`

**Request Method**:
`GET`

**Purpose**:
This endpoint retrieves a list of gas stations relative to the coordinates along the commuter's generated route. This data populates the finalStationsList JSON array used to build the dynamic ListView cards and the map pins.

**Request Format**
* **Parameters**:
* * `location`: The latitude/longitude around which to retrieve place information.
* * `radius`: Distance (in meters) within which to return results.
* * `type`: Set to gas_station to filter the points of interest.
* * `key`: Google Cloud API Key

**Response Format**
* **Body**:
> The API returns a JSON object with a results array containing station details. Below is an example of the data parsed by the app to create the UI cards:
`{
  "results": [
    {
      "business_status": "OPERATIONAL",
      "geometry": {
        "location": {
          "lat": 41.6411629,
          "lng": -71.489123
        }
      },
      "name": "Shell",
      "place_id": "ChIJT_2uH1u45DkR6_oH3_7x0Hw",
      "rating": 4.2,
      "vicinity": "123 Main St, East Greenwich"
    }
  ],
  "status": "OK"
}`

**JSON Paths**
* `$.results[0].geometry.location.lat`: TBD
* `$.results[0].geometry.location.lng`: TBD

## Authentication
**Google Maps APIs**
Authentication is handled via a Google Cloud API Key passed as a URL parameter (`?key=YOUR_API_KEY`).
* **Security Management**: In production, these API keys are restricted within the Google Cloud Console. Restrictions are applied by application type (e.g., Android package name and SHA-1 certificate fingerprint, or iOS Bundle ID) to prevent unauthorized quota usage or theft of the key by third parties.

**Firebase Auth (Backend)**:
While not an endpoint called manually via JSON, user authentication within the app is managed by the standard Firebase Auth SDK. Read/write operations to the Firestore database (like updating a user's `login_count`) are secured via Firestore Security Rules, requiring a valid authenticated session token.

