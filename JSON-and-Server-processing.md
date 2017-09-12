When loading data, Zoia is sending the following parameters to the server:

* **limit**: items per page to show
* **skip**: how many items should be skipped from the beginning
* **sortField**: field name to sort
* **sortDirection**: sort direction (either asc or desc)
* **search**: value to search for

Server should return the valid JSON which contains the following data:

```javascript
{
    "total": 18, // total items found in database
    "items": [
    {
        "_id": "1", // unique ID
        "name": "Vassily Demyan", // field and value
        "email": "demo1@example.com" // field and value
    },
    ...
    ]
}
```