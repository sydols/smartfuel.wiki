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
The API returns a JSON object containing an array of results. Below is a partial example focusing on the specific geometry data extracted by the app's apiResultLatLng logic:

`{
  "results": [
    {
      "address_components": [
        {
          "long_name": "45",
          "short_name": "45",
          "types": [
            "street_number"
          ]
        },
        {
          "long_name": "Upper College Road",
          "short_name": "Upper College Rd",
          "types": [
            "route"
          ]
        },
        {
          "long_name": "Kingston",
          "short_name": "Kingston",
          "types": [
            "neighborhood",
            "political"
          ]
        },
        {
          "long_name": "South Kingstown",
          "short_name": "South Kingstown",
          "types": [
            "locality",
            "political"
          ]
        },
        {
          "long_name": "Washington County",
          "short_name": "Washington County",
          "types": [
            "administrative_area_level_2",
            "political"
          ]
        },
        {
          "long_name": "Rhode Island",
          "short_name": "RI",
          "types": [
            "administrative_area_level_1",
            "political"
          ]
        },
        {
          "long_name": "United States",
          "short_name": "US",
          "types": [
            "country",
            "political"
          ]
        },
        {
          "long_name": "02881",
          "short_name": "02881",
          "types": [
            "postal_code"
          ]
        }
      ],
      "formatted_address": "45 Upper College Rd, Kingston, RI 02881, USA",
      "geometry": {
        "bounds": {
          "northeast": {
            "lat": 41.483949,
            "lng": -71.52532819999999
          },
          "southwest": {
            "lat": 41.4835559,
            "lng": -71.5256812
          }
        },
        "location": {
          "lat": 41.4837602,
          "lng": -71.5255154
        },
        "location_type": "ROOFTOP",
        "viewport": {
          "northeast": {
            "lat": 41.48510143029149,
            "lng": -71.52426601970849
          },
          "southwest": {
            "lat": 41.48240346970849,
            "lng": -71.5269639802915
          }
        }
      },
      "navigation_points": [
        {
          "location": {
            "latitude": 41.4836941,
            "longitude": -71.5258177
          }
        }
      ],
      "place_id": "ChIJ371hJU245YkRQoQiFFCGdfw",
      "types": [
        "premise",
        "street_address"
      ]
    }
  ],
  "status": "OK"
}`

**JSON Paths**
* `$.results[0].geometry.location.lat`: TBD
* `$.results[0].geometry.location.lng`: TBD
* `$.results[0].formatted_address`: TBD

2. ## Google Places API
**Base URL**:
`https://maps.googleapis.com`

**Endpoint**:
`/v1/places:searchNearby`

**Full Path**:
`https://places.googleapis.com/v1/places:searchNearby`

**Request Method**:
`GET`

**Purpose**:
This endpoint retrieves a list of gas stations relative to the coordinates along the commuter's generated route. This data populates the finalStationsList JSON array used to build the dynamic ListView cards and the map pins.

**Request Format**
* **Parameters**:
* * `lat`: The latitude around which to retrieve place information.
* * `lng`: The longitude around which to retrieve place information.
* * `radius`: Distance (in meters) within which to return results.
* * `type`: Set to gas_station to filter the points of interest.
* * `resultCount`:

**Response Format**
* **Body**:
The API returns a JSON object with a results array containing station details. Below is an example of the data parsed by the app to create the UI cards:

`{
  "places": [
    {
      "formattedAddress": "350 Pacific Ave, San Francisco, CA 94111, USA",
      "displayName": {
        "text": "EVgo Charging Station",
        "languageCode": "en"
      }
    },
    {
      "formattedAddress": "115 Battery St, San Francisco, CA 94111, USA",
      "displayName": {
        "text": "Tesla Destination Charger",
        "languageCode": "en"
      }
    },
    {
      "formattedAddress": "733 Kearny St, San Francisco, CA 94108, USA",
      "displayName": {
        "text": "ChargePoint Charging Station",
        "languageCode": "en"
      }
    },
    {
      "formattedAddress": "147 Minna St, San Francisco, CA 94105, USA",
      "displayName": {
        "text": "Blink Charging Station",
        "languageCode": "en"
      }
    },
    {
      "formattedAddress": "16 Front St, San Francisco, CA 94111, USA",
      "displayName": {
        "text": "ChargePoint Charging Station",
        "languageCode": "en"
      }
    },
    {
      "formattedAddress": "750 Kearny St, San Francisco, CA 94108, USA",
      "displayName": {
        "text": "Tesla Destination Charger",
        "languageCode": "en"
      }
    },
    {
      "formattedAddress": "50 3rd St, San Francisco, CA 94103, USA",
      "displayName": {
        "text": "Tesla Destination Charger",
        "languageCode": "en"
      }
    },
    {
      "formattedAddress": "303 2nd St, San Francisco, CA 94107, USA",
      "displayName": {
        "text": "ChargePoint Charging Station",
        "languageCode": "en"
      }
    },
    {
      "formattedAddress": "50 Front St, San Francisco, CA 94111, USA",
      "displayName": {
        "text": "ChargePoint Charging Station",
        "languageCode": "en"
      }
    },
    {
      "formattedAddress": "444 Stockton St, San Francisco, CA 94108, USA",
      "displayName": {
        "text": "ChargePoint Charging Station",
        "languageCode": "en"
      }
    }
  ]
}`

**JSON Paths**
* `$.places[:].formattedAddress`: TBD
* `$.places[:].displayName.text`: TBD
* `$.places`: TBD

1. ## Google Maps Route API
**Base URL**:
`https://maps.googleapis.com`

**Endpoint**:
`/directions/v2:computeRoutes`

**Full Path**:
`https://routes.googleapis.com/directions/v2:computeRoutes`

**Request Method**:
`POST`

**Purpose**:
This endpoint converts user-provided addresses or PlacePicker selections (e.g., starting point and destination) into exact geographic coordinates (Latitude and Longitude). This data is essential for plotting the initial route boundaries and setting the camera viewport.

**Request Format**
* **Parameters**:
* * `originLat`: TBD
* * `originLng`: TBD
* * `destLat`: TBD
* * `destLng`: TBD

**Body**

`
{
  "origin":{
    "location":{
      "latLng":{
        "latitude": <originLat>,
        "longitude": <originLng>
      }
    }
  },
  "destination":{
    "location":{
      "latLng":{
        "latitude": <destLat>,
        "longitude": <destLng>
      }
    }
  },
  "travelMode": "DRIVE",
  "routingPreference": "TRAFFIC_AWARE",
  "computeAlternativeRoutes": false,
  "routeModifiers": {
    "avoidTolls": false,
    "avoidHighways": false,
    "avoidFerries": false
  },
  "languageCode": "en-US",
  "units": "METRIC"
}
`

**Response Format**
* **Body**:
The API returns a JSON object containing an array of results. Below is a partial example focusing on the specific geometry data extracted by the app's apiResultLatLng logic:

`{
  "routes": [
    {
      "distanceMeters": 771,
      "duration": "139s",
      "polyline": {
        "encodedPolyline": "kpkcFhichV`O@lA?JGDoBFk@Bo@CYZwM}E?"
      }
    }
  ]
}`

**JSON Paths**
* `$.routes`: TBD
* `$.routes[:].distanceMeters`: TBD
* `$.routes[:].duration`: TBD
* `$.routes[:].polyline`: TBD
* `$.routes[:].polyline.encodedPolyline`: TBD

1. ## Gas Station API
**Base URL**:
`https://sheetdb.io/api/v1/c7guhz7axvu87`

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
The API returns a JSON object containing an array of results. Below is a partial example focusing on the specific geometry data extracted by the app's apiResultLatLng logic:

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

## Authentication
**Google Maps APIs**
Authentication is handled via a Google Cloud API Key passed as a URL parameter (`?key=YOUR_API_KEY`).
* **Security Management**: In production, these API keys are restricted within the Google Cloud Console. Restrictions are applied by application type (e.g., Android package name and SHA-1 certificate fingerprint, or iOS Bundle ID) to prevent unauthorized quota usage or theft of the key by third parties.

**Firebase Auth (Backend)**:
While not an endpoint called manually via JSON, user authentication within the app is managed by the standard Firebase Auth SDK. Read/write operations to the Firestore database (like updating a user's `login_count`) are secured via Firestore Security Rules, requiring a valid authenticated session token.

