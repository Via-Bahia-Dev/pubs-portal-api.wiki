# API
### Table of Contents
* [Logging in](#logging-in)
      * [Request](#request)
      * [Parameters](#parameters)
      * [Responses](#responses)
* [Users](#users)
  * [Index](#index)
      * [Request](#request-1)
      * [Responses](#responses-1)
  * [Show](#show)
      * [Request](#request-2)
      * [Parameters](#parameters-1)
      * [Responses](#responses-2)
  * [Create](#create)
      * [Request](#request-3)
      * [Parameters](#parameters-2)
      * [Responses](#responses-3)
* [Publication Requests](#publication-requests)
  * [Create:](#create-1)
  * [Update:](#update)
  * [Delete:](#delete)
* [Comments](#comments)
  * [Create:](#create-2)
* [Creating a template](#creating-a-template)


## Logging in ##
##### Request
```json
POST /sign_in
{
    "user": {
        "email": "test1@test.com",
        "password": "asdfasdf"
    }
}
```
##### Parameters
> email=[string] _required_

> password=[string] _required_

##### Responses
```json
Status: 200 OK
{
    "user_email": "test1@test.com",
    "auth_token": "iFLjqRtP4LUvZBMr8rVVSWKH"
}
```

## Users ##
### Index
Lists all users
##### Request
```
 GET /users
```
##### Responses
```json
Status: 200 OK
[
     {
        "id": 123,
        "first_name": "Steve",
        "last_name": "Smith",
        "email": "ssmith@gmail.com",
        "created_at": "2015-12-08T06:10:04.244Z",
        "updated_at": "2015-12-08T06:10:04.244Z",
        "roles_mask": 9
    },
    {
        "id": 456,
        "first_name": "Second",
        "last_name": "User",
        "email": "suser@gmail.com",
        "created_at": "2015-12-08T06:10:04.244Z",
        "updated_at": "2015-12-08T06:10:04.244Z",
        "roles_mask": 8
    }
]
```
### Show
Fetch a specific user
##### Request
```
GET /users/:id
```
##### Parameters
> id=[integer] _required_

##### Responses
```json
Status: 200 OK
{
    "id": 123,
    "first_name": "Steve",
    "last_name": "Smith",
    "email": "ssmith@gmail.com",
    "created_at": "2015-12-08T06:10:04.244Z",
    "updated_at": "2015-12-08T06:10:04.244Z",
    "roles_mask": 9
}
```
Example:<br>
```
```
### Create
Creates a new user
##### Request
```json
POST /users
{
    "user": {
        "email": "ssmith@gmail.com",
        "password": "Password1",
        "first_name": "Steve",
        "last_name": "Smith",
    }
}
```
##### Parameters

> email=[string] _required_

> password=[string] _required_

> first_name=[string] _required_

> last_name=[string] _required_

##### Responses
```json
Status 201 Created
{
    "id": 7,
    "first_name": "Steve",
    "last_name": "Smith",
    "email": "ssmith@gmail.com",
    "created_at": "2015-12-18T01:21:08.998Z",
    "updated_at": "2015-12-18T01:21:08.998Z",
    "password_digest": "$2a$10$CcVwPqpEBJ4U8Ne.gWXEme2T.i8IM.AIWqS.QkfWHi5jitbeNTQQe",
    "roles_mask": 8
}
```
## Publication Requests ##

###Create:###

Request:<br>
```json
{
    "publication_request": {
        "event": "NSWN 2015",
        "description": "flyer for A2F",
        "rough_date": "Mon, 17 Dec 2012 00:00:00 +0000",
        "due_date": "Mon, 17 Dec 2012 00:00:00 +0000",
        "event_date": "Mon, 17 Dec 2012 00:00:00 +0000",
        "dimensions": "half sheet",
        "user_id": "1"
    }
}
```
Response:<br>
```
```
Example:<br>
```
```
###Update:###
Request:<br>
```
```
Response:<br>
```
```
Example:<br>
```
```
###Delete:###
Request:<br>
```
```
Response:<br>
```
```
Example:<br>
```
```
## Comments ##
###Create:###
Request:<br>
```
{
    "comment": {
        "user_id": 1,
        "publication_request_id": 1,
        "content": "this is the comment hehehe",
        "date": "october 22, 2020"
    }
}
```

## Creating a template ##
Request:<br>
```
{  
   "template":{  
      "name":"2015 NSWN Flyer",
      "user_id":1,
      "dimensions":"5x7"
   }
}
```
Response:<br>
```
{  
   "data":{  
      "id":1,
      "name":"2015 NSWN Flyer",
      "user_id":1,
      "dimensions":"5x7",
      "created_at":"2015-10-27T20:00:47.309Z",
      "updated_at":"2015-10-27T20:00:47.309Z"
   }
}
```
Example:<br>
```
```
    