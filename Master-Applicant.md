## GET ALL DATA
### GET
`api/applicant/get?offset=0&per_page=10&query=test`
## INSERT
### POST
* URL
> `api/applicant/insert`
* Payload : 
> `[{
"nik": "1234567898877",
"name": "abadi",
"no_telepon":"081456543322"
}]`
## UPDATE
### PUT
* URL
> `api/applicant/update`
* Payload : 
> `[{
"id": 1,
"nik": "1234567898877",
"name": "sukmo",
"no_telepon":"081456543322"
}]`
## DELETE
### DELETE
* URL
> `api/applicant/delete`
* Payload : 
> `[{
"id": 1
}]`