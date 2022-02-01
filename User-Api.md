## GET ALL DATA
### GET
`api/user/get?offset=0&per_page=10&query=test`
## INSERT
### POST
* URL
> `api/user/insert`
* Payload : 
> `[{
"name": "abadi",
"email": "email@gmail.com",
"no_telepon":"081456543322",
"nip": "1234567898877",
"username": "sukmo",
}]`
## UPDATE
### PUT
* URL
> `api/user/update`
* Payload : 
> `[{
"id": 1,
"name": "abadi",
"email": "email@gmail.com",
"no_telepon":"081456543322",
"nip": "1234567898877",
"username": "sukmo",
}]`
## DELETE
### DELETE
* URL
> `api/user/delete`
* Payload : 
> `[{
"id": 1
}]`