# GET /api/v1/sample
Returns a list of all samples in the db along with some properties
### Request
`GET /api/v1/sample`
### Parameter description
No parameters
### Response
```
HTTP/1.1 200 OK
Content-Type: application/json

[
  {
    "id": 1,
    "name": "sample.exe",
    "md5": "9551ff314306e062e21535ce99073883",
    "sha1": "507055a04151fa843eee67f85cdbe12fca5d0868",
    "sha256": "5427922f4f730f185a5e739a5a50b00e8f40241c739cf898a74c15b047d63b8d",
    "size": "537043",
    "start_date": "Mon Jul  8 13:42:45 2019",
    "end_date": "Mon Jul  8 13:46:46 2019"
  },
  ...
]
```
### Error codes
**400 Bad Request**

Response
```
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "error": "invalid sample id"
}
```
# POST /api/v1/sample
This endpoint is used to upload a new sample to the system. 
### Request
```
POST /api/upload

```
**URI Parameters**
### Response
```
{
	"id": INT,
	"hashes": {
		"md5": STRING,
		"sha1": STRING,
		"sha256": STRING
	},
	"file": {
		"name": STRING,
		"size": INT,
	}
}
```
The `id` field represents the id of the corresponding report and can be used to query the results via the /api/report endpoint.
# GET /api/search

# GET /api/report