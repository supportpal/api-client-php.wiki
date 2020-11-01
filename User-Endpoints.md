Below are the currently supported user endpoints.

## Users

#### `GET /user/user`

```php
$users = $api->getUserApi()->getUsers();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#user-user-get

```php
$users = $api->getUserApi()->getUsers(['active' => 1]);
```