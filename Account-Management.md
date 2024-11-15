### What are the Accounts?
The accounts are the organisations that are expected to use the API. After creating an account you should create at least an Account API User for the account. So The API user can start using the API and create more users. 

### Creating an Account
This is Admin restricted endpoint. Only the user with an Admin role can create an account.


Request:
```
curl --request POST \
  --url https://api.test/api/accounts \
  --header 'Accept: application/json' \
  --header 'Authorization: Bearer 5BH4X08VkA5S1XLMXgbNaSkL4SOgLvdW9qtMXrLI9aac486d' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/10.0.0' \
  --data '{
	"name": "Weber Inc",
	"account_number": "17722",
	"status": "active"
}'
```

Response
```
{
	"data": {
		"type": "account",
		"id": 7,
		"attributes": {
			"name": "Sipes, Roob and Witting",
			"account_number": "74885",
			"status": "active"
		}
	}
}
```

### Managing Account 


Updating the account

Request
```
curl --request PUT \
  --url https://api.test/api/accounts/7 \
  --header 'Accept: application/json' \
  --header 'Authorization: Bearer 5BH4X08VkA5S1XLMXgbNaSkL4SOgLvdW9qtMXrLI9aac486d' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/10.0.0' \
  --data '{
	"name": "Pagac - Kutch",
	"account_number": "24727",
	"status": "active"
}'
```

Response
```
{
	"data": {
		"type": "account",
		"id": 7,
		"attributes": {
			"name": "Monahan - Schimmel",
			"account_number": "24727",
			"status": "active"
		}
	}
}
```

Deleting an Account

Request
```
curl --request DELETE \
  --url https://api.test/api/accounts/10 \
  --header 'Accept: application/json' \
  --header 'Authorization: Bearer 5BH4X08VkA5S1XLMXgbNaSkL4SOgLvdW9qtMXrLI9aac486d' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/10.0.0'
```

The response is null with HTTP Status 200

Deleting the account will also delete associated everything with the account.


Showing an Account

Request
```
curl --request GET \
  --url https://api.test/api/accounts/6 \
  --header 'Accept: application/json' \
  --header 'Authorization: Bearer 5BH4X08VkA5S1XLMXgbNaSkL4SOgLvdW9qtMXrLI9aac486d' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/10.0.0'
```

Response
```
{
	"data": {
		"type": "account",
		"id": 6,
		"attributes": {
			"name": "Bogisich, Schamberger and Haley",
			"account_number": "54202",
			"status": "pending"
		}
	}
}
```

Listing all accounts

```
curl --request GET \
  --url https://api.test/api/accounts \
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
			"type": "account",
			"id": 1,
			"attributes": {
				"name": "Leuschke-Schultz",
				"account_number": "59690",
				"status": "active"
			}
		},
		{
			"type": "account",
			"id": 2,
			"attributes": {
				"name": "Johnson-Rohan",
				"account_number": "49764",
				"status": "active"
			}
		}, ...
	],
	"links": {
		"first": "https:\/\/api.test\/api\/accounts?page=1",
		"last": "https:\/\/api.test\/api\/accounts?page=1",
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
				"url": "https:\/\/api.test\/api\/accounts?page=1",
				"label": "1",
				"active": true
			},
			{
				"url": null,
				"label": "Next &raquo;",
				"active": false
			}
		],
		"path": "https:\/\/api.test\/api\/accounts",
		"per_page": 15,
		"to": 6,
		"total": 6
	}
}```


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

### Account Product Pricing

Admin can update the product price for an account. So you need to pass the account Id and product Id in the URL. If there's no price for the product, the system will create a new price. 

Request
```
curl --request PATCH \
  --url https://api.test/api/accounts/2/price/33 \
  --header 'Accept: application/json' \
  --header 'Authorization: Bearer 5BH4X08VkA5S1XLMXgbNaSkL4SOgLvdW9qtMXrLI9aac486d' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/10.0.0' \
  --data '{
	"price": 108.48
}'
```

Response
```
{
	"data": {
		"type": "product_price",
		"id": 51,
		"attributes": {
			"account_id": 2,
			"product_id": 33,
			"price": 108.48
		},
		"links": {
			"self": "https:\/\/api.test\/api\/products\/33"
		}
	}
}
```