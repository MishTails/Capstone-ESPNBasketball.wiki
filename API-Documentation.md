## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /users/:userId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /login
  * Headers:
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /signup
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```
League:
### Get all Leagues

* Require Authentication: true
* Request
  * Method: GET
  * URL: /leagues
  * Body: None

* Successful Response
  * Status Code: 200
  * Body:

     ```json
    {
      "League": [
      {
        "id": "1"
        "league_name": "My Cool League"
        "size": "10"
        "occupancy": "7"
        "description": "A league for nice casual players who wanna enjoy the NBA"
        "draftDate": "3/21/2023"
      }
      {
        "id": "2",
        "league_name": "Ball or Nothing",
        "size": "12"
        "occupancy": "3"
        "description": "Win or go home"
        "draftDate": "4/21/2023"
      }
      ]
    ```

### Get One League

* Require Authentication: true
* Request
  * Method: GET
  * URL: /leagues/:leagueId
  * Body: None

* Successful Response
  * Status Code: 200
  * Body:

     ```json
    {
      "League":  
      {
        "id": "1"
        "league_name": "My Cool League"
        "size": "10"
        "description": "A league for nice casual players who wanna enjoy the NBA"
        "draftDate": "3/21/2023"
      }
    ```

## Teams
### Get all Teams

* Require Authentication: true
* Request
  * Method: GET
  * URL: /teams
  * Body: None

* Successful Response
  * Status Code: 200
  * Body:

     ```json
    {
      "Teams": [
      {
        "id": "1"
        "name": "My Killer Team"
        "logo": "image.url"
        "team_size": "13"
        "draft_pick": "2"
        "user_id": "1"
        "league_id": "1"
      }
      {
        "id": "2",
        "name": "Mean Green Machine"
        "logo": "image.url"
        "team_size": "13"
        "draft_pick": "2"
        "user_id": "2"
        "league_id": "1"
      }
      ]
    ```

### Get One Team

* Require Authentication: true
* Request
  * Method: GET
  * URL: /teams/:teamId
  * Body: None

* Successful Response
  * Status Code: 200
  * Body:

     ```json
     "Teams": 
      {
        "id": "1"
        "name": "My Killer Team"
        "logo": "image.url"
        "team_size": "13"
        "draft_pick": "2"
        "user_id": "1"
        "league_id": "1"
      }
    ```

## Rosters
### Get Roster of one Team

* Require Authentication: true
* Request
  * Method: GET
  * URL: /teams/:teamId/roster
  * Body: None

* Successful Response
  * Status Code: 200
  * Body:

     ```json
     "Roster": 
      {
        "id": "1"
        "Players: {
          "PG": "Steph Curry"
          "SG": "Klay Thompson
          "G": "Jordan Poole"
          "SF": "Andrew Wiggins"
          "PF": "Draymond Green"
          "F": "Jonathan Kuminga"
          "C": "Kevon Looney"
          "Flex1": "Donte DiVincenzo"
          "Flex2": "Moses Moody"
          "Flex3": "James Wiseman"
        }
      }
    ```

## Rosters
### Get Roster of one Team

* Require Authentication: true
* Request
  * Method: GET
  * URL: /teams/:teamId/roster
  * Body: None

* Successful Response
  * Status Code: 200
  * Body:

     ```json
     "Roster": 
      {
        "id": "1"
        "Players: {
          "PG": "Steph Curry"
          "SG": "Klay Thompson
          "G": "Jordan Poole"
          "SF": "Andrew Wiggins"
          "PF": "Draymond Green"
          "F": "Jonathan Kuminga"
          "C": "Kevon Looney"
          "Flex1": "Donte DiVincenzo"
          "Flex2": "Moses Moody"
          "Flex3": "James Wiseman"
        }
      }
    ```

## Mock Drafts
### Get All Mock Drafts

* Require Authentication: true
* Request
  * Method: GET
  * URL: /teams/:teamId/mockdrafts
  * Body: None

* Successful Response
  * Status Code: 200
  * Body:

     ```json
     "Roster": 
      {
        "id": "1"
        "mockdraft_id": 1
        "PG": "Steph Curry"
        "SG": "Klay Thompson
        "G": "Jordan Poole"
        "SF": "Andrew Wiggins"
        "PF": "Draymond Green"
        "F": "Jonathan Kuminga"
        "C": "Kevon Looney"
        "Flex1": "Donte DiVincenzo"
        "Flex2": "Moses Moody"
        "Flex3": "James Wiseman"
        "Bench1: "Anthony Lamb"
        "Bench2": "JaMycheal Green"
        "Bench3": "Andre Iguodala"
      }
    ```

## Player Search

### Search for Players

Gets the queried result for players by name

* Require Authentication: false
* Request
  * Method: GET
  * URL: /search/:name
  * Body: None

* Successful Response
  * Status Code: 200
  * Body: **pulls up results of all players like the name entered.
     
     
* Error Response
  * Status Code: 404
  * Body:

     ```json
    {
      "message": "Stock not Found",
      "statusCode": "404",
    }
    ```

TO DO (Detailed)
League

* C - create league 
* R - get all leagues (Done)
* R - get one league (Done)
* U - update league settings
* D - delete league

Team

* C - create team
* R - view all teams (Done)
* R - view one team (Done)
* U - update teams settings
* D - delete team (Leave league)

Rosters
* C - Add player to team (no drop)

* R - View Rosters (Done)



Mock Drafts
* R - View all mockdrafts
* D - Drop a player

Search for Players
* R - Search Query (Done)

Mock Draft (mock draft will temporarily lead to your team roster)
* C - Create Mock Draft
* R - Get Mock Draft
* D - Delete Mock Draft


### Buy Stock

Purchase stock to add to portfolio watchlist

* Require Authentication: true
* Request
  * Method: POST
  * URL: /stocks/:symbol
  * Body: 

     ```json
     {
      "id": "1",
      "user_id": "1",
      "stock_id": "1" OR "AAPL",
      "num_shares": "20"
      "price": "123.45"
      }
    ```

* Successful Response
  * Status Code: 200
  * Body:

     ```json
     {
      "id": "1",
      "user_id": "1",
      "stock_id": "1" OR "AAPL",
      "num_shares": "20"
      }
    ```
* Error Response
  * Status Code: 404
  * Body:

     ```json
    {
      "message": "Insufficient funds",
      "statusCode": "400",
    }
    ```
