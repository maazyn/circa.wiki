Welcome to the circa wiki!

# Circa Application

## Database Schema
<img width="720" alt="Circa DB" src="https://github.com/user-attachments/assets/0d785654-bb5b-48a8-8957-58ab70cf0da7">




## API Documentation

## USER AUTHENTICATION/ AUTHORIZATION


### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/auth/
  - Body: none

- Successful Response when there is a logged in user

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "johnsmith",
        "profileImageUrl": "",
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-19 20:39:36"
      }
    }
    ```

- Successful Response when there is no logged in user

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/auth/login
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request", // (or "Validation error")
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/auth/signup
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "password",
      "profileImageUrl": "",
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: 500
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: User already exists with the specified username

  - Status Code: 500
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request", // (or "Validation error")
      "errors": {
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
        "email": "Invalid email",
        "username": "Username is required",
      }
    }
    ```


## Locations
### Get all Locations Saved by a User
Returns all locations saved by the current user

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/collections/locations
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

 ```json 
     {
       "Locations": [
         {
           "id": 1,
           "title": "Zion National Park",
           "userId": 1,
           "googleId": "12dn39d",
           "collectionId": 1,
           "lat": 50.4444,
           "lng": -50.4444,
           "type": "national park",
           "continent": "North America",
           "country": "US",
           "regionState": "Utah",
           "city": "",
           "createdAt": "2024-10-20 14:25:36",
           "updatedAt": "2024-10-20 14:25:36"
           "visitedAt": "2024-05-20"
         }, 
         {
           "id": 1,
           "title": "Paris",
           "userId": 1,
           "googleId": "1a5n399z",
           "collectionId": 1,
           "lat": 50.4444,
           "lng": -50.4444,
           "type": "city",
           "continent": "Europe",
           "country": "France",
           "regionState": "",
           "city": "Paris",
           "createdAt": "2024-10-20 14:25:36",
           "updatedAt": "2024-10-20 14:25:36"
           "visitedAt": "2024-08-20"
         }, 
       ]
     }
    ```

### Get all Locations for a Collection
Returns all locations in a collection by collection id

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/collections/:collectionId/locations
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

 ```json 
     {
       "Locations": [
         {
           "id": 1,
           "title": "Zion National Park",
           "userId": 1,
           "collectionId": 1,
           "googleId": "12dn39d",
           "lat": 50.4444,
           "lng": -50.4444,
           "type": "national park",
           "continent": "North America",
           "country": "US",
           "regionState": "Utah",
           "city": "",
           "createdAt": "2024-10-20 14:25:36",
           "updatedAt": "2024-10-20 14:25:36"
           "visitedAt": "2024-05-20"
         }, 
         {
           "id": 1,
           "title": "Paris",
           "userId": 1,
           "googleId": "1a5n399z",
           "collectionId": 1,
           "lat": 50.4444,
           "lng": -50.4444,
           "type": "city",
           "continent": "Europe",
           "country": "France",
           "regionState": "",
           "city": "Paris",
           "createdAt": "2024-10-20 14:25:36",
           "updatedAt": "2024-10-20 14:25:36"
           "visitedAt": "2024-08-20"
         }, 
       ]
     }
    ```

### Returns the details of a location
Returns details for a saved location by location id

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/locations/:locationId
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

 ```json 
     {
       "id": 1,
       "title": "Zion National Park",
       "userId": 1,
       "collectionId": 1,
       "googleId": "12dn39d",
       "lat": 50.4444,
       "lng": -50.4444,
       "type": "national park",
       "continent": "North America",
       "country": "US",
       "regionState": "Utah",
       "city": "",
       "createdAt": "2024-10-20 14:25:36",
       "updatedAt": "2024-10-20 14:25:36"
       "visitedAt": "2024-05-20"
     }
    ```

### Create a Location
Creates and returns a new location 

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/locations
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json 
   {
       "title": "Zion National Park",
       "collectionId": 1,
       "googleId": "12dn39d",
       "lat": 50.4444,
       "lng": -50.4444,
       "type": "national park",
       "continent": "North America",
       "country": "US",
       "regionState": "Utah",
       "city": "",
       "visitedAt": "2024-05-20"
   }
  ```

- Successful Response
  - Status Code: 201
  - Body:
  ```json 
   {
     "id": 1,
     "title": "Zion National Park",
     "userId": 1,
     "collectionId": 1,
     "googleId": "12dn39d",
     "lat": 50.4444,
     "lng": -50.4444,
     "type": "national park",
     "continent": "North America",
     "country": "US",
     "regionState": "Utah",
     "city": "",
     "createdAt": "2024-10-20 14:25:36",
     "updatedAt": "2024-10-20 14:25:36"
     "visitedAt": "2024-05-20"
   }
  ```

### Edit a Location
Creates and returns a new location 

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/locations
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json 
   {
       "title": "Zion National Park",
       "collectionId": 1,
       "googleId": "12dn39d",
       "lat": 50.4444,
       "lng": -50.4444,
       "type": "national park",
       "continent": "North America",
       "country": "US",
       "regionState": "Utah",
       "city": "",
       "visitedAt": "2024-05-25"
   }
  ```

- Successful Response
  - Status Code: 201
  - Body:
  ```json 
   {
     "id": 1,
     "title": "Zion National Park",
     "userId": 1,
     "collectionId": 1,
     "googleId": "12dn39d",
     "lat": 50.4444,
     "lng": -50.4444,
     "type": "national park",
     "continent": "North America",
     "country": "US",
     "regionState": "Utah",
     "city": "",
     "createdAt": "2024-10-20 14:25:36",
     "updatedAt": "2024-10-28 13:29:02"
     "visitedAt": "2024-05-25"
   }
  ```

### Add a Location to a Collection 

### Delete a Location
Deletes an existing location.

- Require Authentication: true
- Require proper authorization: collection must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/locations
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

- Error response: Couldn't find a album with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "location couldn't be found in your saved list"
    }
    ```


## Collection

### Get all Collections owned by the Current User
Returns all the collections created by the current user

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/collections
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json 
     {
       "Collections": [
         {
           "id": 1,
           "userId": 1,
           "name": "First Collection",
           "description": "Places I want to visit",
           "createdAt": "2024-10-20 14:25:36",
           "updatedAt": "2024-10-20 14:25:36"
         }, 
         {
           "id": 2,
           "userId": 1,
           "name": "Dream Trip",
           "description": "",
           "createdAt": "2024-10-20 14:25:36",
           "updatedAt": "2024-10-20 14:25:36"
         }, 
         {
           "id": 3,
           "userId": 2,
           "name": "South America Trip",
           "description": "April 2025 Trip",
           "createdAt": "2024-10-20 14:25:36",
           "updatedAt": "2024-10-20 14:25:36"
         }, 
       ]
     }
    ```


### Get details of a Collection from an id
Returns the details of a collection specified by its id.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/collections/:collectionId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json 
     {
       "id": 1,
       "userId": 1,
       "name": "First Collection",
       "description": "Places I want to visit",
       "createdAt": "2024-10-20 14:25:36",
       "updatedAt": "2024-10-20 14:25:36",
       "Locations": [
         {
           "id": 1,
           "name": "Zion National Park",
           "lat": 84.4444,
           "lng": 5.4444,
           "continent": "North America",
           "region/state": "Utah"
           "city": "",
           "country": "US",
         },
         {
           "id": 2,
           "name": "Paris",
           "lat": 70.4444,
           "lng": 3.4444,
           "continent": "France",
           "region/state": ""
           "city": "Paris",
           "country": "US",
         }
       ]  
     }
    ```

### Create a Collection
Creates and returns a new collection 

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/collections
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json 
   {
     "name": "New Travel Collection",
     "description": "Places I want to visit"
   }
  ```

- Successful Response
  - Status Code: 201
  - Body:
  ```json 
   {
     "id": 4,
     "userId": 2,
     "name": "New Travel Collection",
     "description": "Places I want to visit",
     "createdAt": "2024-10-20 14:25:36",
     "updatedAt": "2024-10-20 14:25:36"
   }
  ```


### Edit a Collection
Updates and returns an existing collection 

- Require Authentication: true
- Request

  - Method: PUT
  - URL: /api/collections/:collectionId
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json 
   {
     "name": "New Travel Collection",
     "description": "Places I want to visit"
   }
  ```

- Successful Response
  - Status Code: 201
  - Body:
  ```json 
   {
     "id": 4,
     "userId": 2,
     "name": "New Travel Collection",
     "description": "Places I want to visit",
     "createdAt": "2024-08-20 14:25:36",
     "updatedAt": "2024-08-20 14:25:36"
   } 
  ```

### Delete a Collection
Deletes an existing collection.

- Require Authentication: true
- Require proper authorization: collection must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/collections/:collectionId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

- Error response: Couldn't find a album with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "collection couldn't be found"
    }
    ```