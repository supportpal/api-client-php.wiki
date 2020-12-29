Below are the currently supported self-service endpoints.

## Articles

#### `GET /selfservice/article`

```php
$articles = $api->getSelfServiceApi()->getArticles();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#self-service-article-get

```php
$articles = $api->getSelfServiceApi()->getArticles(['type_id' => 1]);
```

#### `GET /selfservice/article/{id}`

```php
$article = $api->getSelfServiceApi()->getArticle(1);
```

Additional query parameters are available. For a full list of supported filtering options, see https://api.supportpal.com/api.html#self-service-article-get-1

```php
$article = $api->getSelfServiceApi()->getArticle(1, ['type_id' => 1, 'increment_views' => 1]);
```

#### `GET /selfservice/article/search`

```php
$articles = $api->getSelfServiceApi()->getArticlesByTerm('foo');
```

Additional filtering options are available. For a full list of supported filtering options, see https://api.supportpal.com/api.html#self-service-article-get-2

```php
$articles = $api->getSelfServiceApi()->getArticlesByTerm('foo', ['type_id' => 1]);
```

## Categories

#### `GET /selfservice/category`

```php
$categories = $api->getSelfServiceApi()->getCategories();
```

Additional filtering options are available. For a full list of available filtering options, see https://api.supportpal.com/api.html#self-service-category-get

```php
$categories = $api->getSelfServiceApi()->getCategories(['type_id' => 1]);
```

#### `GET /selfservice/category/{id}`

```php
$category = $api->getSelfServiceApi()->getCategory();
```

## Comments

#### `GET /selfservice/comment`

```php
$comments = $api->getSelfServiceApi()->getComments();
```

Additional filtering options are available. For a full list of available filtering options, see https://api.supportpal.com/api.html#self-service-comment-get

```php
$comments = $api->getSelfServiceApi()->getComments(['type_id' => 1]);
```

#### `POST /selfservice/comment`

```php
$comment = new \SupportPal\ApiClient\Model\SelfService\Request\CreateComment;
$comment->fill([
    'text'         => 'foo',
    'article_id'   => 3,
    'type_id'      => 1,
    'parent_id'    => 1,
    'status'       => 3,
    'notify_reply' => 0
]);
$api->getSelfServiceApi()->postComment($comment);
```

## Settings

#### `GET /selfservice/settings`

```php
$settings = $api->getSelfServiceApi()->getSettings();
```

## Tags

#### `GET /selfservice/tag/{id}`

```php
$tag = $api->getSelfServiceApi()->getTag(1);
```

## Types

#### `GET /selfservice/type`

```php
$types = $api->getSelfServiceApi()->getTypes();
```

Additional filtering options are available. For a full list of filtering options, see https://api.supportpal.com/api.html#self-service-type-get

```php
$types = $api->getSelfServiceApi()->getTypes(['brand_id' => 1]);
```