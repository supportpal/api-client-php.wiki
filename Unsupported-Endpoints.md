## Constructing a request

For unimplemented API endpoints, you can construct a generic request using the request factory.

```php
$request = $api
    ->getRequestFactory()
    ->create($method, $endpoint, $headers = [], $bodyData = []);

$response = $api->sendRequest($request);
```

\* Please send a PR, with tests, if you're using a new API end point!

## Processing a response

The response object implements a PSR-7 response, `Psr\Http\Message\ResponseInterface`, see https://docs.guzzlephp.org/en/stable/quickstart.html#using-responses for more information.

As the SupportPal API returns JSON, you will need to decode the string to be able to use it.

```php
$body = (string) $response->getBody();
$data = json_decode($body, true);
```

## Examples

### Fetching comments

```php
$request = $api
    ->getRequestFactory()
    ->create('GET', 'selfservice/comment');

$api->sendRequest($request);
```

### Fetching comments awaiting moderation

```php
$request = $api
    ->getRequestFactory()
    ->create('GET', 'selfservice/comment', [], ['status' => 0]);

$api->sendRequest($request);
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
$request = $api
    ->getRequestFactory()
    ->create('POST', 'selfservice/comment', [], $data);

$api->sendRequest($request);
```

### Deleting a comment

```php
$request = $api
    ->getRequestFactory()
    ->create('DELETE', 'selfservice/comment/1');

$api->sendRequest($request);
```
