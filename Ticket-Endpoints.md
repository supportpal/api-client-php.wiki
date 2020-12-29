Below are the currently supported ticket endpoints.

## Attachments

#### `GET /ticket/attachment`

```php
$attachments = $api->getTicketApi()->getAttachments();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#ticket-attachment-get

```php
$attachments = $api->getTicketApi()->getAttachments(['ticket_id' => 1]);
```

#### `GET /ticket/attachment/{id}`

```php
$attachment = $api->getTicketApi()->getAttachment(1);
```

#### `GET /ticket/attachment/{id}/download`

```php
$api->getTicketApi()->downloadAttachment(1);
```

## Channel Settings

#### `GET /ticket/channel/{channel}/settings`

Requires a valid channel name.

```php
$webSettings = $api->getTicketApi()->getChannelSettings('web');
```

## Custom Fields

#### `GET /ticket/customfield`

```php
$customfields = $api->getTicketApi()->getCustomFields();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#ticket-custom-field-get

```php
$customfields = $api->getTicketApi()->getCustomFields(['department_id' => 1]);
```

#### `GET /ticket/customfield/{id}`

```php
$customfield = $api->getTicketApi()->getCustomField(1);
```

## Departments

#### `GET /ticket/department`

```php
$departments = $api->getTicketApi()->getDepartments();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#ticket-department-get

```php
$departments = $api->getTicketApi()->getDepartments(['department_id' => 1, 'public' => 1]);
```

#### `GET /ticket/department/{id}`

```php
$department = $api->getTicketApi()->getDepartment(1);
```
