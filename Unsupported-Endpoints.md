For API endpoints unsupported by this library, you can construct a generic request using the request factory.

```php
$request = $supportPal->getRequestFactory()
    ->create($method, $endpoint, $headers = [], $bodyData = []);

$supportPal->sendRequest($request);
```

## Examples

### Fetching comments

```php
$request = $supportPal->getRequestFactory()
    ->create('GET', 'selfservice/comment');

$supportPal->sendRequest($request);
```

### Fetching comments awaiting moderation

```php
$request = $supportPal->getRequestFactory()
    ->create('GET', 'selfservice/comment', [], ['status' => 0]);

$supportPal->sendRequest($request);
```

### Posting a comment

```php
$data = [
    'text'         => 'text',
    'article_id'   => 3,
    'type_id'      => 1,
    'parent_id'    => 1,
    'status'       => 3,
    'notify_reply' => 0,
];
$request = $supportPal->getRequestFactory()
    ->create('POST', 'selfservice/comment', [], $data);

$supportPal->sendRequest($request);
```

### Deleting a comment

```php
$request = $supportPal->getRequestFactory()
    ->create('DELETE', 'selfservice/comment/1');

$supportPal->sendRequest($request);
```
