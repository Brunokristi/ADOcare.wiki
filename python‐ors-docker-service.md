Requests to ORS can be executed via the Python container at `127.0.0.1:1515` in the current compose version.

At the moment, 2 endpoints are available:

## GET /direct-ors-request
Executes a request to the ORS server using the provided `json` parameters.  
A Python-based middleware layer can be useful for caching requests to ORS if needed.

#### The request accepts json:
``` json
{
  "endpoint" : "/ors/v2/health",
  "payload" : "",
  "type" : "get"
}
```
+ **"endpoint"** - endpoint of ors request.
+ **"payload"** - some json data for ors.
+ **"type"** - type of or request for ors, currently `get`**/**`post`.

#### JSON response:
``` json
{
  "request": {
    "endpoint": "/ors/v2/health",
    "payload": ""
  },
  "response": {
    "status": "ready"
  }
}
```

+ **"request"** - return all data what python part received from your request.
+ **"response"** - response from ors.


## GET /tsp-solver
Solves the **tsp** problem.

#### The request accepts json:
``` json
{
  "start_location" : [19.9137069, 48.2327923],
  "end_location" : [20.2084066, 48.3383451],
  "points_locations" : [
    [19.9636879, 48.2486354],
    [19.9859917, 48.4100169],
    [20.2066587, 48.3439522]
  ],
  
  "start_time" : 1767434947,
  "timeSpending" : [5831, 3366, 2833],
}
```

###### Required parameters:
+ **"start_location"** — the location where the journey starts, in `longitude,latitude` format.
+ **"end_location"** — the location where the journey ends, in `longitude,latitude` format.
+ **"points_locations"** — all locations that the traveler must visit, in `longitude,latitude` format.

###### Optional Parameters:
+ **"start_time"** — time in `UNIX TIME` format marking the start of the journey.
+ **"timeSpending"** — an array of the number of seconds spent at each location. It must be the same length as the number of visited locations.

#### Response:
``` json
{
  "request": {
    "end_location": [20.2084066, 48.3383451],
    "points_locations": [
      [19.9636879, 48.2486354],
      [19.9859917, 48.4100169],
      [20.2066587, 48.3439522]
    ],
    "start_location": [19.9137069, 48.2327923],

    "start_time": 1767434947,
    "timeSpending": [
      5831,
      3366,
      2833
    ]
  },
  "response": [
    {
      "duration": 395.44,
      "end": [19.9636879, 48.2486354],
      "length": 4980.94,
      "start": [19.9137069, 48.2327923],
      "timestamps": {
        "arrive_end_point": 1767435342,
        "leave_end_point": 1767441173,
        "leave_start_point": 1767434947
      }
    },
    {
      "duration": 2347.47,
      "end": [19.9859917, 48.4100169],
      "length": 31567.79,
      "start": [19.9636879, 48.2486354],
      "timestamps": {
        "arrive_end_point": 1767443520,
        "leave_end_point": 1767449351,
        "leave_start_point": 1767441173
      }
    },
    {
      "duration": 1708.91,
      "end": [20.2066587, 48.3439522],
      "length": 22295.47,
      "start": [19.9859917, 48.4100169],
      "timestamps": {
        "arrive_end_point": 1767451059,
        "leave_end_point": 1767456890,
        "leave_start_point": 1767449351
      }
    },
    {
      "duration": 142.91,
      "end": [20.2084066, 48.3383451],
      "length": 789.74,
      "start": [20.2066587, 48.3439522],
      "timestamps": {
        "arrive_end_point": 1767457032,
        "leave_end_point": 1767462863,
        "leave_start_point": 1767456890
      }
    }
  ]
}
```

+ **"request"** - return all data what python part received from your request.
+ **"response"** - calculated response form algorithm:
	+ **"duration"** - time **(in seconds)** of traveling from point **'start'** to point **'end'**.
	+ **"length"** - distance from start to end in meters.
	+ **"start"** - place from which start local travel
	+ **"end"** - ware we arrived.
	+ **"timestamps"** - response what will be present if optional time parameters was passed:
		+ **"leave_start_point"** - time of leaving previous point, in `UNIX TIME`.
		+ **"arrive_end_point"** - time of arriving to next point, in `UNIX TIME`.
		+ **"leave_start_point"** - time of leaving and going to the next point, `UNIX TIME`.