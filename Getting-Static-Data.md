We've created several endpoints that allow retrieving static data from the MySQL database, for example to use it in the front-end.
The endpoints are accessible through `http://18.216.203.6:5000`. The possible endpoints are:
* `get-stops`, to get a list of one or more stops and their information.
* `get-lines`, to get information about one or more lines.
* `get-line-stops`, to get a list of stops a line passes through.

## `get-stops`

### Parameters
* `stop_code` (string): The internal stop code of a stop. Multiple stop codes are comma-separated.
* `lat` (string): The latitude of a stop. Multiple latitudes are comma-separated.
* `lon` (string): The longitude of a stop. Multiple longitudes are comma-separated.
* `town` (string): The town in which a stop is located. Multiple cities are comma-separated.
* `area_code` (string): The area code of a stop. Multiple area codes are comma-separated (NB not every stop has an area code!).
* `wheelchair` (boolean): Whether the stop(s) is/are wheelchair accessible.
* `visual` (boolean): Whether the stop(s) is/are visually accessible.

#### Examples
* `http://18.216.203.6:5000/get-stops?town=amsterdam` to get all stops in Amsterdam.
* `http://18.216.203.6:5000/get-stops?town=amsterdam,weesp,diemen` to get all stops in Amsterdam, Weesp and Diemen.
* `http://18.216.203.6:5000/get-stops?town=amsterdam&wheelchair=true` to get all stops in Amsterdam that are wheelchair accessible.

### Returns
A list containing one or more stops.

#### Example output
```json
[
    {
        "town": "Amsterdam",
        "stop_code": 30000001,
        "lon": "4.9328747",
        "area_code": "00001",
        "access": {
            "wheelchair": 1,
            "visual": 1
        },
        "lat": "52.36133",
        "name": "Muiderpoortstation"
    }
]
```

### Further Improvements
We are looking into the possibility to get stops based on their name.

## `get-lines`

### Parameters
* `operator` (string): The operator of that line. Multiple operators are comma-separated.
* `internal_id` (string): The ID the operator uses for a line. Multiple IDs are comma-separated.
* `public_id` (string): The public ID of a line. Multiple IDs are comma-separated.
* `direction` (int): The direction of a line. `1` means the line goes to the direction following the `name` in the response, `2` means it goes in the opposite direction. Default is `1`.
* `transport_type` (string): The transport type of a line. This is either `BUS`, `TRAM`, `METRO` or `BOAT`. Multiple transport types are comma-separated.
* `total_stops` (int): The total number of stops a line makes.

#### Examples
* `http://18.216.203.6:5000/get-stops?town=amsterdam` to get all stops in Amsterdam.
* `http://18.216.203.6:5000/get-stops?town=amsterdam,weesp,diemen` to get all stops in Amsterdam, Weesp and Diemen.
* `http://18.216.203.6:5000/get-stops?town=amsterdam&wheelchair=true` to get all stops in Amsterdam that are wheelchair accessible.

### Returns
A list containing one or more lines.

#### Example output
```json
[
    {
        "public_id": "22",
        "name": "Station Sloterdijk - Muiderpoortstation",
        "internal_id": "22",
        "operator": "GVB",
        "transport_type": "BUS",
        "destination_name": "Muiderpoortstation",
        "total_stops": 24,
        "direction_name": 1
    }
]
```

### Further Improvements
We are looking into the possibility to get lines based on their name and destination name.