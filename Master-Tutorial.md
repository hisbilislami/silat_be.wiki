## GET ALL DATA
### GET
`api/tutorial/get?offset=0&per_page=10&query=test`
## INSERT
### POST
* URL
> `api/tutorial/insert`
* Payload : 
> `[{
"code": "kode",
"name": "nama",
"type": "video",
"files": "file.pdf",
}]`
## UPDATE
### PUT
* URL
> `api/tutorial/update`
* Payload : 
> `[{
"id": 1,
"code": "kode",
"name": "nama",
"type": "text",
"files": "file.pdf",
}]`
## DELETE
### DELETE
* URL
> `api/tutorial/delete`
* Payload : 
> `[{
"id": 1
}]`