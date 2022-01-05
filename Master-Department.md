## GET ALL DATA
### GET
`api/department/get?offset=0&per_page=10&query=test`
## INSERT
### POST
* URL
> `api/department/insert`
* Payload : 
> `[{
"code": "tst",
"name": "test department",
"letter_code": "ixlaksdf/laksdfjl",
"icon": "test_department.png"
}]`
## UPDATE
### PUT
* URL
> `api/department/update`
* Payload : 
> `[{
"id": 1,
"code": "tst",
"name": "test department",
"letter_code": "ixlaksdf/laksdfjl",
"icon": "test_department.png"
}]`
## DELETE
### DELETE
* URL
> `api/department/delete`
* Payload : 
> `[{
"id": 1
}]`