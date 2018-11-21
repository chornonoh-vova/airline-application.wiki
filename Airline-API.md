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
`GET /routes/<routeId>`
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
|`departureAirport`|`string`|**Required** Route departure airport|
|`destinationAirport`|`string`|**Required** Route arrival airport|
|`price`|`double`|**Required** Ticket price on this route(in dollars)|
|`duration`|`string` in format `HH:MM:SS`|**Required** Duration of the flight on this route|

Example
```json
{
    "departureAirport": "Kyiv Boryspil International Airport",
    "destinationAirport": "Antwerp Airport",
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
        "routeId": 15467
    }
}
```

#### Edit a route _Administrator only_
`PUT /routes/<routeId>`<br>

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
        "routeId": 15467
    }
}
```

### Flights
#### List all flights
`GET /flights`
#### Get flight with specific id
`GET /frights/<flightId>`
#### Search flights
`GET /search/flights`<br>

Query parameters<br>

|__Name__|__Type__|__Description__|
|--------|--------|---------------|
|`from`|`string` in format `HH:MM:SS`|Departure time.|
|`to`|`string` in format `HH:MM:SS`|Arrival time.|
|`sort`|`string`|The sort field, one of: `to`, `from`, `none`. Default: `none`|
|`order`|`string`|The sort order if `sort` parameter is provided. One of `asc` or `desc`. Default: `desc`| 

#### Create a flight _Administrator only_
`POST /flights/add`

Parameters<br>

|__Name__|__Type__|__Description__|
|--------|--------|---------------|
|`departureTime`|`string` in format `HH:MM:SS`|**Required** Departure time of the flight|
|`arrivalTime`|`string` in format `HH:MM:SS`|**Required** Arrival time of the flight|
|`routeId`|`int`|**Required** Route of the flight|
|`pilotId`|`int`|**Required** Captain of the flight|
|`airplaneId`|`int`|**Required** Airplane of the flight|

Example
```json
{
    "departureTime": "05:30:00",
    "arrivalTime": "11:00:00",
    "routeId": 15467,
    "pilotId": 25,
    "airplaneId": 157
}
```
Respone<br>
`Status 201 created`
```json
{
    "status": "success",
    "data": {
        "flightId": 14898
    }
}
```
#### Cancel a flight _Administrator only_
`DELETE /flights/<flightId>`<br>

**WARNING: this action cannot be undone, and email for all passengers will be sent**

### Tickets
This actions only for authorized user
#### List tickets of user
`GET /tickets`
#### Get ticket with specific id
`GET /tickets/<ticketId>`
#### Buy a ticket
`POST /tickets/<flightId>`

Parameters<br>

|__Name__|__Type__|__Description__|
|--------|--------|---------------|
|`seat`|`string`|**Required** Seat identifier|

### Authentification
#### Obtain session key for user
`POST /login`

Parameters<br>

|__Name__|__Type__|__Description__|
|--------|--------|---------------|
|`email`|`string`|**Required** User email|
|`password`|`string`|**Required** Users password(SHA-256 encoded)|

#### Register new user
`POST /register`

Parameters<br>

|__Name__|__Type__|__Description__|
|--------|--------|---------------|
|`email`|`string`|**Required** User email|
|`password`|`string`|**Required** Users password(SHA-256 encoded)|

#### User's logout
`POST /logout`

Parameters<br>

|__Name__|__Type__|__Description__|
|--------|--------|---------------|
|`sessionKey`|`string`|**Required** Session key to release|

#### Add or update passenger info for user
`POST /users/<userId>/passengerInfo`

Parameters<br>

|__Name__|__Type__|__Description__|
|--------|--------|---------------|
|`lastName`|`string`|**Required** Last name|
|`firstName`|`string`|**Required** First name|
|`address`|`string`|**Required** Address|
|`phoneNumber`|`string`|**Required** Phone number|
