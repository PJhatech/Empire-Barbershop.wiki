# Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

-  Request: endpoints that require authentication
-  Error Response: Require authentication

   -  Status Code: 401
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"message": "Authentication required",
      	"statusCode": 401
      }
      ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

-  Request: endpoints that require proper authorization
-  Error Response: Require proper authorization

   -  Status Code: 403
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"message": "Forbidden",
      	"statusCode": 403
      }
      ```

## USER

Creates a new barber/client, logs them in as the current barber/client, and returns the current barber/client's information.


### Get Current User


-  Successful Response when there is no logged in user

   -  Status Code: 200
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"user": null
      }
      ```

### Log In

-  Successful Response

   -  Status Code: 200
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"user": {
      		"firstname": "Derek",
      		"lastname": "Ranch",
      		"email": "derek.chavez@gmail.com",
      		"username": "iget2Fresh"
      		"token": ""
      	}
      }
      ```

-  Error Response: Invalid credentials

   -  Status Code: 401
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"message": "Invalid credentials",
      	"statusCode": 401
      }
      ```

-  Error response: Body validation errors

   -  Status Code: 400
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"message": "Validation error",
      	"statusCode": 400,
      	"errors": ["Email or username is required", "Password is required"]
      }
      ```

### Log Out

-  Method: DELETE
-  URL: /api/session
-  Body: none

-  Successful Response

   -  Status Code: 200
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"message": "Successfully Logged Out",
      	"statusCode": 200
      }
      ```
### Sign Up - Barber


-  Successful Response

   -  Status Code: 200
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"barber": {
      		"id": 1,
      		"firstname": "Derek",
      		"lastname": "Ranch",
      		"email": "derek.chavez@gmail.com",
      		"username": "iget2Fresh"
      	}
      }
      ```

-  Error response: Barber already exists with the specified email

   -  Status Code: 403
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"message": "Barber already exists",
      	"statusCode": 403,
      	"errors": ["Barber with that email already exists"]
      }
      ```

-  Error response: Barber already exists with the specified username

   -  Status Code: 403
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"message": "Barber already exists",
      	"statusCode": 403,
      	"errors": ["Barber with that username already exists"]
      }
      ```

-  Error response: Body validation errors

   -  Status Code: 400
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"message": "Validation error",
      	"statusCode": 400,
      	"errors": [
      		"Invalid email",
      		"Username is required",
      		"First Name is required",
      		"Last Name is required"
      	]
      }
      ```

### Sign Up - Client

-  Successful Response

   -  Status Code: 200
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"client": {
      		"id": 1,
      		"firstname": "jha",
      		"lastname": "ramento",
      		"email": "jha.cent@gmail.com",
      		"username": "jha123"
      	}
      }
      ```

-  Error response: Client already exists with the specified email

   -  Status Code: 403
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"message": "Client already exists",
      	"statusCode": 403,
      	"errors": ["Client with that email already exists"]
      }
      ```

-  Error response: Client already exists with the specified username

   -  Status Code: 403
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"message": "Client already exists",
      	"statusCode": 403,
      	"errors": ["Client with that username already exists"]
      }
      ```

-  Error response: Body validation errors

   -  Status Code: 400
   -  Headers:
      -  Content-Type: application/json
   -  Body:

      ```json
      {
      	"message": "Validation error",
      	"statusCode": 400,
      	"errors": [
      		"Invalid email",
      		"Username is required",
      		"First Name is required",
      		"Last Name is required"
      	]
      }
      ```



## Appointment

### GET ALL - Current Appointment's

-  Successful Response
   -  Status Code: 200
   -  Headers:
      -  Content-Type: application/json
   -  Body:
   ```json
   {
   	"Appointments": [
         {
   		    "id": 1,
             "client_id": 2,
             "barber_id": 3,
             "Date": "May 6, 2023",
             "Time": 10:45,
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
