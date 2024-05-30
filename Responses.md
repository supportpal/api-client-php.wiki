For successful calls, depending on the function called, the response from the client will either be a single model (extending `\SupportPal\ApiClient\Model\Model`) or a `\SupportPal\ApiClient\Model\Collection` object, which is a collection of models.

## Models

If we fetch a single user, our response will be a [User](https://github.com/supportpal/api-client-php/blob/master/src/Model/User/User.php) model:

```php
$user = $api->getUser(123);
```

Model data can be accessed as attributes on the model.

```php
$firstname = $user->firstname; // 'John'
$lastname = $user->lastname; // 'Doe'

$formattedName = $user->formatted_name; // 'John Doe'

$active = $user->active; // 1
```

To retrieve all attributes on the model, you can call the `toArray()` function.

```php
$data = $user->toArray();
```

## Collections

If we fetch multiple users, our response will be a collection which contains an array of [User](https://github.com/supportpal/api-client-php/blob/master/src/Model/User/User.php) models:

```php
$users = $api->getUsers();

// Direct usage of collection
foreach ($users as $user) {
   ...
}

// Converting to an array first
$usersArray = $users->all();
```

Each model in the collection can be handled in the same way as described above.

There are two important counts available on the collection:

```php
// The total number of records that were found for this endpoint, not considering 
// the `limit` or `start` options. Useful for pagination.
$totalCount = $users->totalCount(); // 1000

// The total number of models included in the response data.
$count = $users->count(); // 50
```

The collection class extends [Laravel's `Illuminate\Support\Collection` class](https://laravel.com/docs/11.x/collections), thus giving access to all the same methods available such as `map` and `filter`.

## Exception Handling

For API calls that fail or error for some reason, a `\SupportPal\ApiClient\Exception\HttpResponseException` exception is raised. The exception message will contain the error message delivered from the API.