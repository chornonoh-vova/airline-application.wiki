## Introduction
* API server listens on `http://airline_api:8080` inside of the airline stack's network. 8080 port also exposed to external network.
* The API tends to be REST. So, addition commands must be sent via PUT, deletions via DELETE and so on.
* Some of the methods don't require authorization, but others do. API uses HTTP basic authorization via header: `Authorization: basic <session id>`
* Response uses [JSEND](https://labs.omniti.com/labs/jsend) for status indication.

## Endpoints

### Routes
#### List all avalaible routes
`GET /routes`
#### Get route with specific ID
`GET /routes/<route_id>`
#### Search routes
`GET /search/routes`<br>

Query parameters<br>

|__Name__|__Type__|__Description__|
|--------|--------|---------------|
|`from`|`string`|Departure airport.|
|`to`|`string`|Destination airport.|
|`sort`|`string`|The sort field, one of: `price`, `duration`, `none`. Default: `none`|
|`order`|`string`|The sort order if `sort` parameter is provided. One of `asc` or `desc`. Default: `desc`| 

#### Create route _Administrator only_
`POST /routes/add`<br>

Parameters<br>

|__Name__|__Type__|__Description__|
|--------|--------|---------------|
|`departure_airport`|`string`|**Required** Route departure airport|
|`destination_airport`|`string`|**Required** Route arrival airport|
|`price`|`double`|**Required** Ticket price on this route(in dollars)|
|`duration`|`string` in format `HH:MM:SS`|**Required** Duration of the flight on this route|

Example
```json
{
    "departure_airport": "Kyiv Boryspil International Airport",
    "destination_airport": "Antwerp Airport",
    "price": 500,
    "duration": "05:30:00"
}
```
Response<br>
`Status 201 created`
```json
{
    "status": "success",
    "data": {
        "route_id": 15467
    }
}
```

#### Edit a route _Administrator only_
`PUT /routes/<route_id>`<br>

Example
```json
{
    "departure_airport": "Kyiv Boryspil International Airport"
}
```
Response<br>
`Status 200 ok`
```json
{
    "status": "success",
    "data": {
        "route_id": 15467
    }
}
```

### Flights
#### List all flights
`GET /flights`
#### Get flight with specific id
`GET /frights/<flight_id>`
#### Search flights
`GET /search/flights`<br>

Query parameters<br>

|__Name__|__Type__|__Description__|
|--------|--------|---------------|
|`from`|`string`|Departure airport.|
|`to`|`string`|Destination airport.|
|`departure_time`|`string` in format `HH:MM:SS`|Departure time.|
|`arrival_time`|`string` in format `HH:MM:SS`|Arrival time.|

#### Create a flight _Administrator only_
`POST /flights/add`

Parameters<br>

|__Name__|__Type__|__Description__|
|--------|--------|---------------|
|`departure_time`|`string` in format `HH:MM:SS`|**Required** Departure time of the flight|
|`arrival_time`|`string` in format `HH:MM:SS`|**Required** Arrival time of the flight|
|`route_id`|`int`|**Required** Route of the flight|
|`pilot_id`|`int`|**Required** Captain of the flight|
|`airplane_id`|`int`|**Required** Airplane of the flight|

Example
```json
{
    "departure_time": "05:30:00",
    "arrival_time": "11:00:00",
    "route_id": 15467,
    "pilot_id": 25,
    "airplane_id": 157
}
```
Respone<br>
`Status 201 created`
```json
{
    "status": "success",
    "data": {
        "flight_id": 14898
    }
}
```
#### Cancel a flight _Administrator only_
`DELETE /flights/<flight_id>`<br>

**WARNING: this action cannot be undone, and email for all passengers will be sent**

### Tickets
This actions only for authorized user
#### List tickets of user
`GET /tickets`
#### Get ticket with specific id
`GET /tickets/<ticket_id>` 
#### Buy a ticket
`POST /tickets/<flight_id>`

Parameters<br>

|__Name__|__Type__|__Description__|
|--------|--------|---------------|
|`seat`|`string`|**Required** Seat identifier|