## GET ALL DATA
### GET
* URL
> `api/information/get?offset=0&per_page=10&query=informasi`
## INSERT
### POST
* URL
> `api/information/insert`
* Payload : 
> `[{
"content": "informasi"
}]`
## UPDATE
### PUT
* URL
> `api/information/update`
* Payload : 
> `[{
"id": 1,
"content": "informasi 1"
}]`
## DELETE
### DELETE
* URL
> `api/information/delete`
* Payload : 
> `[{
"id": 1
}]`