## GET ALL DATA
### GET
`api/events/get?offset=0&per_page=10&query=nama`
## INSERT
### POST
* URL
> `api/events/insert`
* Payload : 
> `[{
"name": "nama",
"content": "isi",
"picture": "gambar.png",
}]`
## UPDATE
### PUT
* URL
> `api/events/update`
* Payload : 
> `[{
"id": 1,
"name": "nama",
"content": "isi",
"picture": "gambar.png",
}]`
## DELETE
### DELETE
* URL
> `api/events/delete`
* Payload : 
> `[{
"id": 1
}]`