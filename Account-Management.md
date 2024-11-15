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

### Managing the users

### Roles

### Account Product Pricing
