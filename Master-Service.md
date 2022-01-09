## GET ALL DATA
### GET
`api/master-service/get?offset=0&per_page=10&query=test`
## INSERT
### POST
* URL
> `api/master-service/insert`
* Payload : 
> `[{
"code": "kode",
"name": "nama",
}]`
## UPDATE
### PUT
* URL
> `api/master-service/update`
* Payload : 
> `[{
"id": 1,
"code": "kode",
"name": "nama",
}]`
## DELETE
### DELETE
* URL
> `api/master-service/delete`
* Payload : 
> `[{
"id": 1
}]`