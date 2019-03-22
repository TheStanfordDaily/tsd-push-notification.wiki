### Set user info
Set the information (subscription list) of the user (based on token).

* **URL:** `/push-notification/users/:token`
* **Method:** `PUT`
* **URL Params:** `token=[string]`
* **Data Params:** (json)

```
{
	"subscribing": {
		"list": [...],
		"category_ids": [...],
		"author_ids": [...],
		"location_ids": [...]
	}
}
```

* **Example:**
```
curl -H "Content-Type: application/json" -X PUT -g 'https://example.com/wp-json/tsd/v1/push-notification/users/ExponentPushToken[xxxxxxxxxxxxxxxxxxxxxx]' -d '{
	"subscribing": {
		"list": ["daily", "breaking"],
		"category_ids": [2429],
		"author_ids": [239, 1002026],
		"location_ids": [9, 10, 11]
	}
}'
```