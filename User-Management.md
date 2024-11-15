### Managing the users

Request for Account API User

```
curl --request POST \
  --url https://api.test/api/users \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/9.1.1' \
  --data '{
	"name":"Madeline Christiansen",
	"email": "Kenton_Osinski@example.net",
	"password": "password",
	"password_confirm": "password", 
	"role": "Account User"
}'
```


Request for Admin
Admin can also pass the account id, so an admin can create a user for all accounts. This is important while creating an account. Because when a new account is created at least one Api user must be created for the new account


```
curl --request POST \
  --url https://api.test/api/users \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/9.1.1' \
  --data '{
	"name":"Megan Reichert",
	"email": "Monica.Gerhold65@example.com",
	"password": "password",
	"password_confirm": "password", 
	"role": "Account User",
	"account_id": 5
}'
```


Response
```
{
	"data": {
		"type": "user",
		"id": 11,
		"attributes": {
			"name": "Peter Fay",
			"email": "Porter_McCullough54@example.net"
		},
		"relationships": {
			"roles": {
				"data": {
					"type": "roles",
					"name": "Account User"
				}
			}
		}
	}
}
```


Updating a user

```
curl --request PUT \
  --url https://api.test/api/users/1 \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/9.1.1' \
  --data '{
	"name":"Edward Waters",
	"email": "Rigoberto94@example.org",
	"password": "password",
	"password_confirm": "password", 
	"role": "Account User"
}'
```

Response
```
{
	"data": {
		"type": "user",
		"id": 1,
		"attributes": {
			"name": "Cory Pfannerstill",
			"email": "Kassandra.Sporer29@example.net"
		},
		"relationships": {
			"roles": {
				"data": {
					"type": "roles",
					"name": "Account Admin"
				}
			}
		}
	}
}
```

Listing all users
```
curl --request GET \
  --url 'https://api.test/api/users?filter%5Brole%5D=Account%20Api%20User' \
  --header 'Accept: application/json' \
  --header 'Authorization: Bearer 5BH4X08VkA5S1XLMXgbNaSkL4SOgLvdW9qtMXrLI9aac486d' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/10.0.0'
```

Response
```
{
	"data": [
		{
			"type": "user",
			"id": 1,
			"attributes": {
				"name": "Cory Pfannerstill",
				"email": "Kassandra.Sporer29@example.net"
			},
			"relationships": {
				"roles": {
					"data": {
						"type": "roles",
						"name": "Account Admin"
					}
				}
			}
		},
...
		{
			"type": "user",
			"id": 11,
			"attributes": {
				"name": "Peter Fay",
				"email": "Porter_McCullough54@example.net"
			},
			"relationships": {
				"roles": {
					"data": {
						"type": "roles",
						"name": "Account User"
					}
				}
			}
		}
	],
	"links": {
		"first": "https:\/\/api.test\/api\/users?page=1",
		"last": "https:\/\/api.test\/api\/users?page=1",
		"prev": null,
		"next": null
	},
	"meta": {
		"current_page": 1,
		"from": 1,
		"last_page": 1,
		"links": [
			{
				"url": null,
				"label": "&laquo; Previous",
				"active": false
			},
			{
				"url": "https:\/\/api.test\/api\/users?page=1",
				"label": "1",
				"active": true
			},
			{
				"url": null,
				"label": "Next &raquo;",
				"active": false
			}
		],
		"path": "https:\/\/api.test\/api\/users",
		"per_page": 15,
		"to": 11,
		"total": 11
	}
}
```



### Roles

The users with a role

```
curl --request GET \
  --url 'https://api.test/api/users?filter%5Brole%5D=Account%20Api%20User' \
  --header 'Accept: application/json' \
  --header 'Authorization: Bearer 5BH4X08VkA5S1XLMXgbNaSkL4SOgLvdW9qtMXrLI9aac486d' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/10.0.0'
```

Response
```
{
	"data": [
		{
			"type": "user",
			"id": 9,
			"attributes": {
				"name": "Test User",
				"email": "test@example.com"
			},
			"relationships": {
				"roles": {
					"data": {
						"type": "roles",
						"name": "Account Api User"
					}
				}
			}
		}
	],
	"links": {
		"first": "https:\/\/api.test\/api\/users?page=1",
		"last": "https:\/\/api.test\/api\/users?page=1",
		"prev": null,
		"next": null
	},
	"meta": {
		"current_page": 1,
		"from": 1,
		"last_page": 1,
		"links": [
			{
				"url": null,
				"label": "&laquo; Previous",
				"active": false
			},
			{
				"url": "https:\/\/api.test\/api\/users?page=1",
				"label": "1",
				"active": true
			},
			{
				"url": null,
				"label": "Next &raquo;",
				"active": false
			}
		],
		"path": "https:\/\/api.test\/api\/users",
		"per_page": 15,
		"to": 1,
		"total": 1
	}
}
```


Showing a user

```
curl --request GET \
  --url https://api.test/api/users/4 \
  --header 'Accept: application/json' \
  --header 'Authorization: Bearer 5BH4X08VkA5S1XLMXgbNaSkL4SOgLvdW9qtMXrLI9aac486d' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/10.0.0'
```


Response
```
{
	"data": {
		"type": "user",
		"id": 4,
		"attributes": {
			"name": "Dr. Casimir Ernser",
			"email": "katrina38@example.org"
		},
		"relationships": {
			"roles": {
				"data": {
					"type": "roles",
					"name": "Account Admin"
				}
			}
		}
	}
}
```

Showing a user with Account

```
curl --request GET \
  --url 'https://api.test/api/users/17?include=account' \
  --header 'Accept: application/json' \
  --header 'Authorization: Bearer 5BH4X08VkA5S1XLMXgbNaSkL4SOgLvdW9qtMXrLI9aac486d' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/10.0.0'
```

Response
```
{
	"data": {
		"type": "user",
		"id": 3,
		"attributes": {
			"name": "Mr. Rex Kessler I",
			"email": "evert.mills@example.org"
		},
		"relationships": {
			"roles": {
				"data": {
					"type": "roles",
					"name": "Account Admin"
				}
			}
		},
		"includes": {
			"type": "account",
			"id": 3,
			"attributes": {
				"name": "Kling, Hilpert and Keeling",
				"account_number": "43155",
				"status": "pending"
			}
		}
	}
}
```

Showing your data

```
curl --request GET \
  --url https://api.test/api/me \
  --header 'Accept: application/json' \
  --header 'Authorization: Bearer 5BH4X08VkA5S1XLMXgbNaSkL4SOgLvdW9qtMXrLI9aac486d' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/10.0.0'
```

Response

```
{
	"data": {
		"type": "user",
		"id": 10,
		"attributes": {
			"name": "Admin User",
			"email": "admin@example.com"
		},
		"relationships": {
			"roles": {
				"data": {
					"type": "roles",
					"name": "Admin"
				}
			}
		},
		"includes": {
			"type": "account",
			"id": 6,
			"attributes": {
				"name": "Bogisich, Schamberger and Haley",
				"account_number": "54202",
				"status": "pending"
			}
		}
	}
}
```
