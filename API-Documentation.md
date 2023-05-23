# API Routes

## USER

Creates a new barber/client, logs them in as the current barber/client, and returns the current barber/client's information.


### GET Current User

Returns the information about the current user that is logged in.

-  Require Authentication: true
-  Request

   -  Method: GET
   -  URL: /api/session
   -  Body: none

-  Successful Response when there is a logged in user

   -  Status Code: 200
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"user": {
      		"firstName": "Derek",
      		"lastName": "Ranch",
      		"email": "derek.chavez@gmail.com",
      		"username": "iget2Fresh"
      	}
      }
      ```

### Log In

Logs in a current user with valid credentials and returns the current user's
information.

-  Require Authentication: false
-  Request

   -  Method: POST
   -  URL: /api/session
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"credential": "derek.chavez@gmail.com",,
      	"password": "password"
      }
      ```

### Log Out

-  Method: DELETE
-  URL: /api/session
-  Body: none

### Sign Up - Barber

-  Method: POST
-  URL: /api/users/barber
-  Headers:
   -  Content-Type: application/json
-  Body:

   ```json
   {
   	"firstname": "Derek",
   	"lastname": "Ranch",
   	"email": "derek.chavez@gmail.com",
   	"username": "iget2Fresh",
   	"password": "password"
   }
   ```

### Sign Up - Client

-  Method: POST
-  URL: /api/users/client
-  Headers:
   -  Content-Type: application/json
-  Body:

   ```json
   {
   	"firstName": "jha",
   	"lastName": "ramento",
   	"email": "jha.cent@gmail.com",
   	"username": "jha123",
   	"password": "password"
   }
   ```

## APPOINTMENT

### GET ALL - Current User Appointment's

Return all the bookings that the current user has made.

-  Require Authentication: true
-  Request

   -  Method: GET
   -  URL: /api/appointments/current
   -  Body: none

### GET Appointment's - Client id

-  Require Authentication: true

-  Method: GET
-  URL: /api/appointments/:clientId
-  Body: none

### GET Appointment's - Barber id

-  Require Authentication: true

-  Method: GET
-  URL: /api/appointments/:barberId
-  Body: none

### Create Appointment by current User - Barber/Client

-  Require Authentication: true

-  Method: POST
-  URL: /api/appointments/current
-  Body:
   ```json
   {
   	"Appointments": [
         {
   		    "id": 1,
             "client_id": 2,
             "barber_id": 3,
             "date": "May 6, 2023",
             "time": 10:45,
             "service_id": {
                "service_name": "Specialty Cut",
                "price": 50,
                "time_frame": "45 mins",
                "repeat": null
             },
             "createdAt": "2021-11-19 20:39:36",
             "updatedAt": "2021-11-19 20:39:36"
         }
   	]
   }
   ```

### UPDATE Appointment

Update and return an existing booking.

-  Require Authentication: true

-  Require proper authorization: Booking must belong to the current user

- Method: PATCH
- URL: /api/appointments/:id
- Headers:
  - Content-Type: application/json
- Body:

```json
    {
       "date": "May 5, 2023",
       "time": 10:30,
    }
```


### DELETE Appointment

Delete existing appointment

-  Require Authentication: true

-  Require proper authorization: Booking must belong to the current user

- Method: DELETE
- URL: /api/appointments/:id
- Body: none


## SERVICE

### GET all Service's

Get all Service's

- Require Authentication: false

- Method: GET
- URL: /api/services
- Body: none


### GET all Service's - Barber Id

Get service's that the barber provides's

- Require Authentication: false

- Method: GET
- URL: /api/services/:barberId


### POST new Service's

Get service's that the barber provides's

-  Require Authentication: true

-  Require proper authorization: Current Barber is authorize to edit

- Method: POST
- URL: /api/services/
- Body:
```json
    {
       "service_name": "Empire Experience",
       "price": 100,
       "time_frame": 60,
    }
```


### PUT a Service

Get service's that the barber provides's

-  Require Authentication: true

-  Require proper authorization: Current Barber is authorize to edit


- Method: PUT
- URL: /api/services/:id
- Body:
```json
    {
       "service_name": "Empire Experience",
       "price": 150,
       "time_frame": 80,
    }
```

### DELETE a Service

Delete existing Service

-  Require Authentication: true

-  Require proper authorization: Current Barber is authorize to edit

- Method: DELETE
- URL: /api/service/:id
- Body: none
