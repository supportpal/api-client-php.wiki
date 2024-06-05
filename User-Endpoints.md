Below are the currently supported user endpoints.

## Custom Fields

#### `GET /user/customfield`

```php
$customfields = $api->getUserApi()->getCustomFields();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#user-custom-field-get

```php
$customfields = $api->getUserApi()->getCustomFields(['brand_id' => 1]);
```

#### `GET /user/customfield/{id}`

```php
$customfield = $api->getUserApi()->getCustomField(1);
```

## Settings

#### `GET /user/settings`

```php
$settings = $api->getUserApi()->getSettings();
```

## Users

#### `GET /user/user`

```php
$users = $api->getUserApi()->getUsers();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#user-user-get

```php
$users = $api->getUserApi()->getUsers(['active' => 1]);
```

#### `GET /user/user/{id}`

```php
$user = $api->getUserApi()->getUser(1);
```

#### `POST /user/user`

```php
$createUser = new \SupportPal\ApiClient\Model\User\Request\CreateUser([
    'firstname' => 'Joe',
    'lastname'  => 'Bloggs',
    'email'     => 'email@email.com',
]);
$user = $api->getUserApi()->createUser($createUser);
```

#### `PUT /user/user/{id}`

```php
$updateUser = new \SupportPal\ApiClient\Model\User\Request\UpdateUser(['email' => 'newemail@email.com']);
$user = $api->getUserApi()->updateUser($id, $updateUser);
```

#### `DELETE /user/user/{id}`

```php
$api->getUserApi()->deleteUser($id);
```

## User Groups

#### `GET /user/usergroup`

```php
$groups = $api->getUserApi()->getGroups();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#user-user-group-get

```php
$groups = $api->getUserApi()->getGroups(['order_column' => 'name']);
```

#### `GET /user/usergroup/{id}`

```php
$group = $api->getUserApi()->getGroup(1);
```