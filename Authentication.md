### Who can generate a token
The API supports multiple roles and permissions. However, users with `Admin` and `Account Api User` can generate a token and communicate with the API. Other roles are reserved for the future. 

The admin role is designed to manage all the API endpoints except the account's reserved endpoints. 

### Generating a token
Only users assigned to the Account API User or Admin role can generate API tokens. These roles have distinct permissions, allowing for granular control over token usage.

```
curl --request POST \
  --url https://{API_URL}/api/token \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/9.1.1' \
  --data '{
	"email":"admin@example.com",
	"password": "password"
}
```

### Expiring a token
Currently, the bearer tokens will not expire. 

