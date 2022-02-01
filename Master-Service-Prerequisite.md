## GET ALL DATA
### GET
`api/m_service_prerequisite/get?offset=0&per_page=10&query=test`
## INSERT
### POST
* URL
> `api/m_service_prerequisite/insert`
* Payload : 
> `[{
"m_service_id":1,
"m_prerequisite_id":5,
"type":"file"
}]`
## UPDATE
### PUT
* URL
> `api/m_service_prerequisite/update`
* Payload : 
> `[{
"id": 1,
"m_service_id":1,
"m_prerequisite_id":5,
"type":"text"
}]`
## DELETE
### DELETE
* URL
> `api/m_service_prerequisite/delete`
* Payload : 
> `[{
"id": 1
}]`