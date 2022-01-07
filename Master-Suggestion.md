## GET ALL DATA
### GET
* URL
> `api/suggestion/get?offset=0&per_page=10&query=saran`
## INSERT
### POST
* URL
> `api/suggestion/insert`
* Payload : 
> `[{
"suggest": "saran",
"m_departement_id": "1"
}]`
## UPDATE
### PUT
* URL
> `api/suggestion/update`
* Payload : 
> `[{
"id": 1,
"suggest": "saran",
"m_departement_id": "1"
}]`
## DELETE
### DELETE
* URL
> `api/suggestion/delete`
* Payload : 
> `[{
"id": 1
}]`