## GET ALL DATA
### GET
`api/regulation/get?offset=0&per_page=10&query=test`
## INSERT
### POST
* URL
> `api/regulation/insert`
* Payload : 
> `[{
"code": "kode",
"name": "nama",
"files": "file.pdf",
}]`
## UPDATE
### PUT
* URL
> `api/regulation/update`
* Payload : 
> `[{
"id": 1,
"code": "kode",
"name": "nama",
"files": "file.pdf",
}]`
## DELETE
### DELETE
* URL
> `api/regulation/delete`
* Payload : 
> `[{
"id": 1
}]`