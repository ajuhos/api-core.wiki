You can use `curl` or Postman to test your API.

### 1. Create entries ###

```bash
 $ curl --request POST \
 $      --url http://localhost/users \
 $      --header 'accept: application/json' \
 $      --header 'content-type: application/json' \
 $     { "name": "Test 1" }
```