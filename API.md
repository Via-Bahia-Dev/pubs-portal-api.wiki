### Logging in ###
Request:<br>
```curl -H "Content-Type: application/json" -X POST -d ' {"user": {"email":"test1@test.com",     "password":"asdfasdf"}}' http://localhost:3001/sign_in```<br>

Response:<br>

### Publication Requests ###
Creating new publication request:<br>
```curl -H "Content-Type: application/json" -H "X-User-Email:test1@test.com" -H "X-Auth-Token:mbBQktndfS6sgxdizsNiUhjE" -X POST -d '{"publication_request": {"event":"NSWN 2015","description":"flyer for A2F","rough_date":"Mon, 17 Dec 2012 00:00:00 +0000","due_date":"Mon, 17 Dec 2012 00:00:00 +0000","event_date":"Mon, 17 Dec 2012 00:00:00 +0000","dimensions":"half sheet", "user_id":"1"}}' http://localhost:3001/new_request```<br>
    