## GET ALL DATA
### GET
* URL
> `api/occupation/get?offset=0&per_page=10&query=informasi`
## INSERT
### POST
* URL
> `api/occupation/insert`
* Payload : 
> `[{
"code":"1",
"name": "nama"
}]`
## UPDATE
### PUT
* URL
> `api/occupation/update`
* Payload : 
> `[{
"id": 1,
"code":"1",
"name": "nama"
}]`
## DELETE
### DELETE
* URL
> `api/occupation/delete`
* Payload : 
> `[{
"id": 1
}]`