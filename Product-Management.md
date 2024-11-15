Admin Role:

* Create
* Read
* Update
* Delete

All product actions are accessible to users with the Admin role.

API User Role:

* Read
* List

Users with the API User role can view and list product details.

Pricing:

Product prices will be dynamically adjusted based on the specific account's pricing information.
If no account-specific pricing is available, the product's default price will be displayed.

### Creating a Product 

```
curl --request POST \
  --url https://api.test/api/products \
  --header 'Accept: application/json' \
  --header 'Authorization: Bearer 5BH4X08VkA5S1XLMXgbNaSkL4SOgLvdW9qtMXrLI9aac486d' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/9.1.1' \
  --data '{
	"name": "Small Fresh Chair",
	"sku": "51339",
	"barcode": "5909861735929",
	"publishedAt": "2024-04-12",
	"description": "Descripyion",
	"status": "A",
	"quantity": 101,
	"price": 10.40,
	"category_id": 2
}'
```

Response
```
{
	"data": {
		"type": "product",
		"id": 61,
		"attributes": {
			"name": "Awesome Plastic Car",
			"sku": "33109",
			"barcode": "3951706353198",
			"publishedAt": "2024-11-15T20:25:31.392623Z",
			"status": "A",
			"quantity": 101,
			"price": 10.4
		},
		"links": {
			"self": "https:\/\/api.test\/api\/products\/61"
		}
	}
}
```

### Updating the products

Request
```
curl --request PUT \
  --url https://api.test/api/products/3 \
  --header 'Accept: application/json' \
  --header 'Authorization: Bearer 5BH4X08VkA5S1XLMXgbNaSkL4SOgLvdW9qtMXrLI9aac486d' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: insomnia/9.1.1' \
  --data '{
	"name": "More Product",
	"sku": "HB1098",
	"barcode": "9999999",
	"publishedAt": "2024-04-12",
	"description": "Descripyion",
	"status": "P",
	"quantity": 1111111,
	"price": 10.40,
	"category_id": 2
}'
```

Response
```
{
	"data": {
		"type": "product",
		"id": 3,
		"attributes": {
			"name": "More Product",
			"sku": "HB1098",
			"barcode": "9999999",
			"publishedAt": "2025-03-11T14:22:09.000000Z",
			"status": "P",
			"quantity": 1111111,
			"price": 10.4
		},
		"links": {
			"self": "https:\/\/api.test\/api\/products\/3"
		}
	}
}
```
  
### Filtering the products


Sorting with published at and name

```{{ _.local }}/api/products?sort=-publishedAt,name```



Filtering with category

```{{ _.local }}/api/products?filter[category]=3```


Filtering with status

```{{ _.local }}/api/products?filter[status]=A,X```

Filtering with name

```{{ _.local }}/api/products?filter[name]=%Networked%```

Combining filters

```{{ _.local }}/api/products?filter[status]=A,X&include=category```
