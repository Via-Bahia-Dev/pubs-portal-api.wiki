## Logging in ##
Request:<br>
```
{
    "user": {
        "email": "test1@test.com",
        "password": "asdfasdf"
    }
}
```
Response:<br>
```
```
Example:<br>
```
```

## Creating a user ##
Request:<br>
```
```
Response:<br>
```
```
Example:<br>
```
```

## Publication Requests ##

###Create:###

Request:<br>
```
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
    