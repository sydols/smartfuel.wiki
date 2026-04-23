**Purpose**: Document the Web APIs utilized by SmartFuel to handle geolocation, route generation, and point-of-interest (gas station and EV charger) retrieval, including endpoints, request methods, and data formats.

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
The API returns a JSON object containing an array of results.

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
* `$.results[0].geometry.location.lat`: Extracts the latitude to be stored in the app's coordinate state.
* `$.results[0].geometry.location.lng`: Extracts the longitude to be stored in the app's coordinate state.
* `$.results[0].formatted_address`: Extracts the standardized human-readable address for UI display.

2. ## Google Places API
**Base URL**:
`https://maps.googleapis.com`

**Endpoint**:
`/v1/places:searchNearby`

**Full Path**:
`https://places.googleapis.com/v1/places:searchNearby`

**Request Method**:
`POST`

**Purpose**:
This endpoint retrieves a list of gas stations and EV charging stations relative to the coordinates along the commuter's generated route. This data populates the finalStationsList JSON array used to build the dynamic ListView cards and the map pins.

**Request Format**
* **Headers**:
* * `Content-Type: application/json`: 
* * `X-Goog-Api-Key`
* * `X-Goog-FieldMask: places.displayName,places.formattedAddress`(Restricts the response to only necessary data to save bandwidth).
* **Parameters**:
* * `lat`: The latitude around which to retrieve place information.
* * `lng`: The longitude around which to retrieve place information.
* * `radius`: Distance (in meters) within which to return results.
* * `type`: Array containing strings like `gas_station` or `electric_vehicle_charging_station` to filter the points of interest.
* * `resultCount`: Integer limiting the maximum number of stations returned.
**Response Format**
* **Body**:
The API returns a JSON object with a places array containing station details.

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
* `$.places[:].formattedAddress`: The physical address string of the station.
* `$.places[:].displayName.text`: The name or brand of the station (e.g., "ChargePoint Charging Station").
* `$.places`: The root array used to generate the list of stations.

3. ## Google Maps Route API
**Base URL**:
`https://maps.googleapis.com`

**Endpoint**:
`/directions/v2:computeRoutes`

**Full Path**:
`https://routes.googleapis.com/directions/v2:computeRoutes`

**Request Method**:
`POST`

**Purpose**:
This endpoint calculates the most efficient driving path between the user's origin and destination. It returns distance, estimated travel time, and the encoded polyline string required to draw the visual route line on the Google Map widget.

**Request Format**
* **Headers**:
* * `Content-Type: application/json`
* * `X-Goog-Api-Key`
* * `X-Goog-FieldMask: routes.duration,routes.distanceMeters,routes.polyline.encodedPolyline`
* **Parameters**:
* * `originLat`/`originLng`: The exact starting coordinates.
* * `destLat`/`destLng`: The exact destination coordinates.

**Response Format**
* **Body**:
The API returns a JSON object containing an array of calculated routes.

``{
  "routes": [
    {
      "distanceMeters": 771,
      "duration": "139s",
      "polyline": {
        "encodedPolyline": "kpkcFhichV`O@lA?JGDoBFk@Bo@CYZwM}E?"
      }
    }
  ]
}``

**JSON Paths**
* `$.routes`: The main array of calculated route options.
* `$.routes[:].distanceMeters`: The total driving distance in meters (used to calculate trip logic).
* `$.routes[:].duration`: The estimated travel time factoring in traffic.
* `$.routes[:].polyline.encodedPolyline`: The complex string parsed by the Google Maps widget to draw the route path.

4. ## Gas Station API
**Base URL**:
`https://sheetdb.io/api`

**Endpoint**:
`/v1/c7guhz7axvu87`

**Full Path**:
`https://sheetdb.io/api/v1/c7guhz7axvu87`

**Request Method**:
`GET`

**Purpose**:
This endpoint retrieves real-time and historical pricing data for gas stations and EV chargers. It acts as SmartFuel's pricing database, allowing the app to detect price changes and display accurate fuel costs (Regular, Midgrade, Premium, Diesel, or kWh rates) to the user.

**Request Format**
* **Headers**: None Required
* **Parameters**: None Required

**Response Format**
* **Body**:
The API returns a JSON array of objects representing individual stations and their current metrics:

`[
  {
    "station": "Kingston Convenience Mart",
    "address": "2360 Kingstown Rd",
    "city": "Kingston",
    "state": "RI",
    "postalCode": "02881",
    "regularPrice": "3.89",
    "midgradePrce": "4.09",
    "premiumPrice": "4.49",
    "dieselPrice": "5.79",
    "previousRegularPrice": "3.89"
  },
  {
    "station": "Mobil",
    "address": "3411 Kingstown Rd",
    "city": "West Kingston",
    "state": "RI",
    "postalCode": "02892",
    "regularPrice": "3.79",
    "midgradePrce": "3.99",
    "premiumPrice": "4.39",
    "dieselPrice": "5.69",
    "previousRegularPrice": "3.79"
  },
  {
    "station": "Mobil",
    "address": "227 Old Tower Hill Rd",
    "city": "Wakefield",
    "state": "RI",
    "postalCode": "02879",
    "regularPrice": "3.89",
    "midgradePrce": "4.39",
    "premiumPrice": "4.89",
    "dieselPrice": "5.59",
    "previousRegularPrice": "3.89"
  },
  {
    "station": "Alltown",
    "address": "3079 Tower Hill Rd",
    "city": "South Kingstown",
    "state": "RI",
    "postalCode": "02879",
    "regularPrice": "3.85",
    "midgradePrce": "4.35",
    "premiumPrice": "4.85",
    "dieselPrice": "5.49",
    "previousRegularPrice": "3.85"
  },
  {
    "station": "CITGO",
    "address": "171 Old Tower Hill Rd",
    "city": "Wakefield",
    "state": "RI",
    "postalCode": "02879",
    "regularPrice": "3.94",
    "midgradePrce": "4.74",
    "premiumPrice": "4.94",
    "dieselPrice": "5.89",
    "previousRegularPrice": "3.94"
  },
  {
    "station": "Wakefield Service",
    "address": "186 Main St",
    "city": "Wakefield",
    "state": "RI",
    "postalCode": "02879",
    "regularPrice": "3.99",
    "midgradePrce": "4.49",
    "premiumPrice": "4.89",
    "dieselPrice": "5.49",
    "previousRegularPrice": "3.99"
  },
  {
    "station": "Shell",
    "address": "88 Point Judith Rd",
    "city": "Narragansett",
    "state": "RI",
    "postalCode": "02882",
    "regularPrice": "3.75",
    "midgradePrce": "4.02",
    "premiumPrice": "4.88",
    "dieselPrice": "5.55",
    "previousRegularPrice": "3.75"
  },
  {
    "station": "Cumberland Farms",
    "address": "865 Point Judith Rd",
    "city": "Narragansett",
    "state": "RI",
    "postalCode": "02882",
    "regularPrice": "3.72",
    "midgradePrce": "4.25",
    "premiumPrice": "4.81",
    "dieselPrice": "5.45",
    "previousRegularPrice": "3.72"
  },
  {
    "station": "Speedway",
    "address": "1820 Boston Neck Rd",
    "city": "North Kingstown",
    "state": "RI",
    "postalCode": "02874",
    "regularPrice": "3.74",
    "midgradePrce": "4.39",
    "premiumPrice": "4.74",
    "dieselPrice": "5.39",
    "previousRegularPrice": "3.74"
  },
  {
    "station": "One Energy",
    "address": "2949 Tower Hill Rd",
    "city": "Wakefield",
    "state": "RI",
    "postalCode": "02879",
    "regularPrice": "3.86",
    "midgradePrce": "4.36",
    "premiumPrice": "4.91",
    "dieselPrice": "5.63",
    "previousRegularPrice": "3.86"
  },
  {
    "station": "ChargePoint Charging Station",
    "address": "36 W Alumni Ave",
    "city": "Kingston",
    "state": "RI",
    "postalCode": "02881",
    "regularPrice": "0.28",
    "midgradePrce": "",
    "premiumPrice": "",
    "dieselPrice": "",
    "previousRegularPrice": "0.28"
  },
  {
    "station": "ChargePoint Charging Station",
    "address": "35 Campus Ave",
    "city": "Kingston",
    "state": "RI",
    "postalCode": "02881",
    "regularPrice": "0.28",
    "midgradePrce": "",
    "premiumPrice": "",
    "dieselPrice": "",
    "previousRegularPrice": "0.28"
  },
  {
    "station": "ChargePoint Charging Station",
    "address": "Cooperative Extension Education Center, E Alumni Ave",
    "city": "Kingston",
    "state": "RI",
    "postalCode": "02881",
    "regularPrice": "0.28",
    "midgradePrce": "",
    "premiumPrice": "",
    "dieselPrice": "",
    "previousRegularPrice": "0.28"
  },
  {
    "station": "ChargePoint Charging Station",
    "address": "75 Briar Ln",
    "city": "Kingston",
    "state": "RI",
    "postalCode": "02881",
    "regularPrice": "0.28",
    "midgradePrce": "",
    "premiumPrice": "",
    "dieselPrice": "",
    "previousRegularPrice": "0.28"
  },
  {
    "station": "EV Connect Charging Station",
    "address": "2909 Tower Hill Rd",
    "city": "Saunderstown",
    "state": "RI",
    "postalCode": "02874",
    "regularPrice": "0.39",
    "midgradePrce": "",
    "premiumPrice": "",
    "dieselPrice": "",
    "previousRegularPrice": "0.39"
  },
  {
    "station": "EV Connect Charging Station",
    "address": "399 Main St",
    "city": "Wakefield",
    "state": "RI",
    "postalCode": "02879",
    "regularPrice": "0.39",
    "midgradePrce": "",
    "premiumPrice": "",
    "dieselPrice": "",
    "previousRegularPrice": "0.39"
  },
  {
    "station": "ChargePoint Charging Station",
    "address": "315 Main St",
    "city": "South Kingstown",
    "state": "RI",
    "postalCode": "02879",
    "regularPrice": "0.39",
    "midgradePrce": "",
    "premiumPrice": "",
    "dieselPrice": "",
    "previousRegularPrice": "0.39"
  },
  {
    "station": "ChargePoint Charging Station",
    "address": "870 Ocean Rd",
    "city": "Narragansett",
    "state": "RI",
    "postalCode": "02882",
    "regularPrice": "0.39",
    "midgradePrce": "",
    "premiumPrice": "",
    "dieselPrice": "",
    "previousRegularPrice": "0.39"
  }
]`

**JSON Paths**
* `$[:].station`: The brand or name of the station.
* `$[:].address`,`$[:].city`,`$[:].state`,`$[:].postalCode`: Location identifiers used to match prices to the Places API results.
* `$[:].regularPrice`: Current cost of regular gasoline.
* `$[:].midgradePrice`: Current cost of midgrade gasoline.
* `$[:].premiumPrice`: Current cost of premium gasoline.
* `$[:].diselPrice`: Current cost of diesel fuel.
* `$[:].previousRegularPrice`: Historical price data used by the app to log and display recent price fluctuations.

5. ## Google Gemini API
**Base URL**:
`https://generativelanguage.googleapis.com`

**Endpoint**:
`/v1beta/models/gemini-2.5-flash:generateContent`

**Full Path**:
`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent`

**Request Method**:
`POST`

**Purpose**:
This endpoint utilizes Google's Gemini 2.5 Flash model to generate dynamic, generative text responses based on a provided prompt. Within SmartFuel, this can be leveraged to power an AI chat assistant, summarize route details, or provide intelligent, context-aware driving and vehicle tips based on the user's current context.

**Request Format**
* **Headers**: 
* * `Content-Type: application/json`
* **Parameters**:
* * `key`: Google Cloud API Key (passed as a URL parameter to authenticate the request).
* **Body**:
The API expects a JSON object containing a `contents` array, which holds the structure of the prompt. The user's input is passed into the `text` field via the `prompt` variable.

`{
  "contents": [
    {
      "parts": [
        {
          "text": "<prompt>"
        }
      ]
    }
  ]
}`

**Response Format**
* **Body**:
The API returns a JSON object containing a `candidates` array, which includes the model's generated response and role.

`{
  "candidates": [
    {
      "content": {
        "parts": [
          {
            "text": "Here is the AI-generated response based on your prompt..."
          }
        ],
        "role": "model"
      },
      "index": 0
    }
  ]
}`

**JSON Paths**
* `$.candidates[0].content.parts[0].text`: Extracts the direct text string generated by the Gemini model so it can be stored in a Page State variable or displayed directly in the app's UI.

## Request and Response Formats Summary
* **Request Headers**: Google's newer APIs (Places API v1 and Routes API v2) mandate `POST` requests and heavily rely on `X-Goog-FieldMask` headers to selectively return data.
* **Request Bodies**: Dynamic variables (like coordinates and user-selected types) are injected into structured JSON bodies before being sent to Google and SheetDB endpoints.
* **Response Bodies**: All APIs return structured JSON. FlutterFlow's native JSON Path extraction is used extensively to map specific nodes (like `$.routes[:].polyline`) directly to Page States and UI elements.

## Authentication
**Google Maps APIs (Geocoding, Places, Routes):**
Authentication is handled via a Google Cloud API Key. For `GET` requests, it is passed as a URL parameter (`?key=YOUR_API_KEY`). For `POST` requests, it is passed in the header (`X-Goog-Api-Key`).
* **Security Management**: In production, these API keys are strictly restricted within the Google Cloud Console. Restrictions are applied by application type (e.g., Android package name and SHA-1 certificate fingerprint, or iOS Bundle ID) to prevent unauthorized quota usage or theft of the key by third parties.

**SheetDB API**:
Currently accessed as a public read-only endpoint for prototype data retrieval.

**Firebase Auth (Backend)**:
While not an endpoint called manually via JSON, user authentication within the app is managed by the standard Firebase Auth SDK. Read/write operations to the Firestore database (like updating a user's `login_count` or saving favorite stations) are secured via Firestore Security Rules, requiring a valid authenticated session token.

