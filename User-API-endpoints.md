# User api endpoints

Note that the module exports an Express Router object so you can prefix the API endpoints by whatever you want. So this doc will only give you the end of the URL as the rest is up to you.

## Create a user
URL suffix: /

Method: POST

Request body example:

`
{
	"data":{
		"login":"userTest",
		"password":"test",
		"email":"mail@test.fr"
	}
}
`

Response example:

`
{
    "result": {
        "login": "userTest",
        "password": "test",
        "email": "mail@test.fr"
    },
    "success": true
}
`
