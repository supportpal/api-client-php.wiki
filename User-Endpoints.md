Below are the currently supported user endpoints.

## Operators

#### `GET /user/operator`

```php
$operators = $api->getUserApi()->getOperators();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#user-operator-get

```php
$operators = $api->getUserApi()->getOperators(['active' => 1]);
```

#### `GET /user/operator/{id}`

```php
$operator = $api->getUserApi()->getOperator(1);
```

#### `POST /user/operator`

```php
$createOperator = new \SupportPal\ApiClient\Model\User\Request\CreateOperator([
    'firstname' => 'Joe',
    'lastname'  => 'Bloggs',
    'email'     => 'email@email.com',
])
    ->addToGroup(1);

$operator = $api->getUserApi()->createOperator($createOperator);
```

For a full list of parameters, see https://api.supportpal.com/api.html#user-operator-post

#### `PUT /user/operator/{id}`

```php
$updateOperator = new \SupportPal\ApiClient\Model\User\Request\UpdateOperator(['email' => 'newemail@email.com']);
$operator = $api->getUserApi()->updateOperator($id, $updateOperator);
```

For a full list of parameters, see https://api.supportpal.com/api.html#user-operator-put

#### `DELETE /user/operator/{id}`

```php
$api->getUserApi()->deleteOperator($id);
```

## Organisations

#### `GET /user/organisation`

```php
$organisations = $api->getUserApi()->getOrganisations();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#user-organisation-get

```php
$organisations = $api->getUserApi()->getOrganisations(['brand_id' => 1]);
```

#### `GET /user/organisation/{id}`

```php
$organisation = $api->getUserApi()->getOrganisation(1);
```

#### `POST /user/organisation`

```php
$createOrganisation = new \SupportPal\ApiClient\Model\User\Request\CreateOrganisation(['name' => 'Company Name'])
    ->addUser($userId = 1, $accessLevel = 0);

$organisation = $api->getUserApi()->createOrganisation($createOrganisation);
```

For a full list of parameters, see https://api.supportpal.com/api.html#user-organisation-post

#### `PUT /user/organisation/{id}`

```php
$updateOrganisation = new \SupportPal\ApiClient\Model\User\Request\UpdateOrganisation(['name' => 'New Company Name']);
$organisation = $api->getUserApi()->updateOrganisation($id, $updateOrganisation);
```

For a full list of parameters, see https://api.supportpal.com/api.html#user-organisation-put

#### `DELETE /user/organisation/{id}`

```php
$api->getUserApi()->deleteOrganisation($id);
```

## Operator Groups

#### `GET /user/operatorgroup`

```php
$groups = $api->getUserApi()->getOperatorGroups();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#user-operator-group-get

```php
$groups = $api->getUserApi()->getOperatorGroups(['order_column' => 'name']);
```

#### `GET /user/operatorgroup/{id}`

```php
$group = $api->getUserApi()->getOperatorGroup(1);
```

## Organisation Custom Fields

#### `GET /user/organisationcustomfield`

```php
$customfields = $api->getUserApi()->getOrganisationCustomFields();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#user-organisation-custom-field-get

```php
$customfields = $api->getUserApi()->getOrganisationCustomFields(['brand_id' => 1]);
```

#### `GET /user/organisationcustomfield/{id}`

```php
$customfield = $api->getUserApi()->getOrganisationCustomField(1);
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

## User Custom Fields

#### `GET /user/customfield`

```php
$customfields = $api->getUserApi()->getUserCustomFields();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#user-custom-field-get

```php
$customfields = $api->getUserApi()->getUserCustomFields(['brand_id' => 1]);
```

#### `GET /user/customfield/{id}`

```php
$customfield = $api->getUserApi()->getUserCustomField(1);
```

## User Groups

#### `GET /user/usergroup`

```php
$groups = $api->getUserApi()->getUserGroups();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#user-user-group-get

```php
$groups = $api->getUserApi()->getUserGroups(['order_column' => 'name']);
```

#### `GET /user/usergroup/{id}`

```php
$group = $api->getUserApi()->getUserGroup(1);
```