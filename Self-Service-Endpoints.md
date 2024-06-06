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
$article = $api->getSelfServiceApi()->getArticle($id);
```

Additional query parameters are available. For a full list of supported filtering options, see https://api.supportpal.com/api.html#self-service-article-get-1

```php
$article = $api->getSelfServiceApi()->getArticle($id, ['type_id' => 1, 'increment_views' => 1]);
```

#### `GET /selfservice/article/search`

```php
$articles = $api->getSelfServiceApi()->getArticlesByTerm($term = 'foo');
```

Additional filtering options are available. For a full list of supported filtering options, see https://api.supportpal.com/api.html#self-service-article-get-2

```php
$articles = $api->getSelfServiceApi()->getArticlesByTerm($term = 'foo', ['type_id' => 1]);
```

#### `GET /selfservice/article/related`

```php
$articles = $api->getSelfServiceApi()->getRelatedArticles($typeId = 1, $term = 'foo');
```

Additional filtering options are available. For a full list of supported filtering options, see https://api.supportpal.com/api.html#self-service-article-get-3

```php
$articles = $api->getSelfServiceApi()->getRelatedArticles($typeId = 1, $term = 'foo', ['protected' => 1]);
```

#### `POST /selfservice/article`

```php
$createArticle = new \SupportPal\ApiClient\Model\SelfService\Request\CreateArticle([
    'author_id' => 1,
    'title'     => 'Article title',
    'text'      => 'Article text',
    'category'  => [1],
]);
$article = $api->getSelfServiceApi()->createArticle($createArticle);
```

For a full list of parameters, see https://api.supportpal.com/api.html#self-service-article-post

#### `PUT /selfservice/article/{id}`

```php
$updateArticle = new \SupportPal\ApiClient\Model\SelfService\Request\UpdateArticle(['published' => 1]);
$article = $api->getSelfServiceApi()->updateArticle($id, $updateOperator);
```

For a full list of parameters, see https://api.supportpal.com/api.html#self-service-article-put

#### `DELETE /selfservice/article/{id}`

```php
$api->getSelfServiceApi()->deleteArticle($id);
```

## Article Attachments

#### `GET /selfservice/attachment`

```php
$attachments = $api->getSelfServiceApi()->getAttachments();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#self-service-article-attachment-get

```php
$attachments = $api->getSelfServiceApi()->getAttachments(['article_id' => 1]);
```

#### `GET /selfservice/attachment/{id}`

```php
$attachment = $api->getSelfServiceApi()->getAttachment(1);
```

#### `GET /selfservice/attachment/{id}/download`

```php
$stream = $api->getSelfServiceApi()->downloadAttachment(1);
```

A [StreamInterface](https://github.com/php-fig/http-message/blob/master/src/StreamInterface.php) is returned.

#### `POST /selfservice/attachment`

```php
$createAttachment = new \SupportPal\ApiClient\Model\SelfService\Request\CreateAttachment([
    'article_id' => 1,
    'filename'   => 'filename.txt',
    'contents'   => base64_encode(file_get_contents($path)),
]);
$article = $api->getSelfServiceApi()->createAttachment($createAttachment);
```

For a full list of parameters, see https://api.supportpal.com/api.html#self-service-article-attachment-post

#### `DELETE /selfservice/attachment/{id}`

```php
$api->getSelfServiceApi()->deleteAttachment($id);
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
$category = $api->getSelfServiceApi()->getCategory($id);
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
$createComment = new \SupportPal\ApiClient\Model\SelfService\Request\CreateComment([
    'text'         => 'foo',
    'article_id'   => 3,
    'type_id'      => 1,
    'parent_id'    => 1,
    'status'       => 3,
    'notify_reply' => 0
]);
$api->getSelfServiceApi()->createComment($createComment);
```

For a full list of parameters, see https://api.supportpal.com/api.html#self-service-comment-post

## Settings

#### `GET /selfservice/settings`

```php
$settings = $api->getSelfServiceApi()->getSettings();
```

## Tags

#### `GET /selfservice/tag`

```php
$tags = $api->getSelfServiceApi()->getTags();
```

Additional filtering options are available. For a full list of filtering options, see https://api.supportpal.com/api.html#self-service-tag-get

```php
$tags = $api->getSelfServiceApi()->getTags(['order_column' => 'name]);
```

#### `GET /selfservice/tag/{id}`

```php
$tag = $api->getSelfServiceApi()->getTag($id);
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

#### `GET /selfservice/type/{id}`

```php
$type = $api->getSelfServiceApi()->getType($id);
```