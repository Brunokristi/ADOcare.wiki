# tsp_solver

# Documentation

## tsp_solver:

`tsp_solver` - singleton class for resolving **tsp** problems. Mast be created once and receive config file, and after that can easy return his instance using empty constructor:

```python
tsp_solver(Config("path/to/config")) # first creation

instance = tsp_solver() # second creation (get instance of object)
```

> Note:
Importantly, it depends on the working server ors. If the server is not yet running, using he methods of this object will return an ApiError exception.
> 

## Exceptions

When using the methods of this class, you can get the following types of exceptions:

- `ApiError` - means that the client was **unable to access** the ors server or the **data sent was incorrect** and the server returned a code **other than 0**. Detailed information will be provided in the error message.
- `TypeError` - this error may be sent at the time of receipt instance of the object if this **object is not initialized** yet sending config object. Or if data transmitted to one of the functions is incorrect, [[see using of methods](https://www.notion.so/tsp_solver-2a0fa8a017dd8054b031fef056819fb0?pvs=21)](https://www.notion.so/tsp_solver-2a0fa8a017dd8054b031fef056819fb0?pvs=21).
- `PathNotFoundException` - this exception mean that ors server can not fount path through passed locations. Can be received using one of methods of instance.
- `SizeMissMathException` - this exception mean that size of transmitted list in **calculate_path_with_time_management** have different size, [[see calculate_path_with_time_management method](https://www.notion.so/tsp_solver-2a0fa8a017dd8054b031fef056819fb0?pvs=21)](https://www.notion.so/tsp_solver-2a0fa8a017dd8054b031fef056819fb0?pvs=21).

## Config settings

This class requires following config parameters for work:

- **"open route", "link"** - link for open route service endpoint.
- **"open route", "optimization time limit"** - max amount of time **in seconds** which optimization algorithm can use for searching for best path.

## Methods

### calculate_part

Calculates the optimal route between geographical coordinates using the ORS server.

### Input parameters:

```python
solver = tsp_solver()     # get class instance
data = solver.calculate_part(
		start_location: List[float],
		points_locations: List[List[float]],
		end_location: List[float] = None
)
```

- start_location [longitude, latitude]
- points_locations [[longitude, latitude],
                            [longitude, latitude],
                            [longitude, latitude]]
- end_location - [longitude, latitude], can not be passed, in this situation for end location will be used start location.

### Output parameters:

Return list following look:

```json
[
	{
		'start': [19.9137069, 48.2327923],
		'end': [19.9636879, 48.2486354],
		'duration': 395.44,
		'length': 4980.94
	},
	{
		'start': [19.9636879, 48.2486354],
		'end': [19.8450171, 48.2927241],
		'duration': 1111.37,
		'length': 16708.27
	},
	{
		'start': [19.8450171, 48.2927241],
		'end': [19.8247967, 48.2744425],
		'duration': 376.45,
		'length': 3700.88
	},
	{
		'start': [20.2065288, 48.3410265],
		'end': [20.2084066, 48.3383451],
		'duration': 35.04,
		'length': 340.24
	}
]
```

Each element of this list represent every transition from point `'start'` to point `'end'`. `Duration` - time **(in seconds)** of traveling from point **'start'** to point **'end'**, same for `'length'` **(in meters)**.

First element of the list is transition from **start** point and last element is transition **to last** point.

### Example:

Next example will work after firs first initialization of object.

```python
solver = tsp_solver()     # get class instance

data = solver.calculate_part(
	start_location=[19.9137069, 48.2327923],
	end_location=[20.2084066, 48.3383451],
	points_locations=[[19.9636879, 48.2486354],
										[19.9859917, 48.4100169],
										[20.2066587, 48.3439522]]
)
```

### calculate_path_with_time_management

Calculates the optimal route between geographical coordinates using the ORS server, and also calculate time spent in each points.

### Input parameters:

```python
solver = tsp_solver()     # get class instance
data = solver.calculate_path_with_time_management(
		start_time: int,
		timeSpending: List[int],
		start_location: List[float],
		points_locations: List[List[float]],
		end_location: List[float] = None
)
```

- start_time - Unix time in seconds.
- timeSpending [timeDelta1,
timeDelta2,
timeDelta3]
    
    time delta **(in seconds)** spent in each location sent in **points_locations**. Size of **timeSpending** and **points_locations** must be equal.
    
- start_location [longitude, latitude]
- points_locations [[longitude, latitude],
                            [longitude, latitude],
                            [longitude, latitude]]
- end_location - [longitude, latitude], can not be passed, in this situation for end location will be used start location.

### Output parameters:

Return list following look:

```json
[
	{
		'start': [19.9137069, 48.2327923],
		'end': [19.9636879, 48.2486354],
		'duration': 395.44,
		'length': 4980.94,
		'timestamps':
		{
			'leave_start_point': 1762193626,
			'arrive_end_point': 1762194021,
			'leave_end_point': 1762199852
		}
	},
	{
		'start': [19.9636879, 48.2486354],
		'end': [19.9859917, 48.4100169],
		'duration': 2347.47,
		'length': 31567.83,
		'timestamps':
		{
			'leave_start_point': 1762199852,
			'arrive_end_point': 1762202199,
			'leave_end_point': 1762208030
		}
	},
	{
		'start': [19.9859917, 48.4100169],
		'end': [20.2066587, 48.3439522],
		'duration': 1708.69,
		'length': 22295.49,
		'timestamps':
		{
			'leave_start_point': 1762208030,
			'arrive_end_point': 1762209738,
			'leave_end_point': 1762215569
		}
	},
	{
		'start': [20.2066587, 48.3439522],
		'end': [20.2084066, 48.3383451],
		'duration': 142.91,
		'length': 789.74,
		'timestamps':
		{
			'leave_start_point': 1762215569,
			'arrive_end_point': 1762215711,
			'leave_end_point': 1762221542
		}
	}
]
```

Each element of this list represent every transition from point `'start'` to point `'end'`. `Duration` - time **(in seconds)** of traveling from point **'start'** to point **'end'**, same for `'length'` **(in meters)**.
`'timestamps'` - represents key timestamps in **UnixTime**.

First element of the list is transition from **start** point and last element is transition **to last** point.

### Example:

Next example will work after firs first initialization of object.
```python
solver = tsp_solver()      # get instance of object

data = solver.calculate_path_with_time_management(
	start_time=int(time.time()),
	timeSpending= [5831,
							   3366,
							   2833],
	start_location=[19.9137069, 48.2327923],
	end_location=[20.2084066, 48.3383451],
	points_locations=[[19.9636879, 48.2486354],
									  [19.9859917, 48.4100169],
									  [20.2066587, 48.3439522]]
)
```