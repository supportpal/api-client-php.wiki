Below are the currently supported ticket endpoints.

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

## Priorities

#### `GET /ticket/priority`

```php
$priorities = $api->getTicketApi()->getPriorities();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#ticket-priority-get

```php
$priorities = $api->getTicketApi()->getPriorities(['department_id' => 1]);
```

#### `GET /ticket/priority/{id}`

```php
$priority = $api->getTicketApi()->getPriority(1);
```

## Settings

#### `GET /ticket/settings`

```php
$settings = $api->getTicketApi()->getSettings();
```

## Statuses

#### `GET /ticket/status`

```php
$status = $api->getTicketApi()->getStatuses();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#ticket-status-get

```php
$statuses = $api->getTicketApi()->getStatuses(['order_column' => 'name']);
```

#### `GET /ticket/status/{id}`

```php
$status = $api->getTicketApi()->getStatus(1);
```


## Tickets

#### `GET /ticket/ticket`

```php
$tickets = $api->getTicketApi()->getTickets();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#ticket-ticket-get

```php
$tickets = $api->getTicketApi()->getTickets(['status' => '1,3,4']);
```

#### `GET /ticket/ticket/{id}`

```php
$ticket = $api->getTicketApi()->getTicket(1);
```

#### `POST /ticket/ticket`

```php
$createTicket = new \SupportPal\ApiClient\Model\Ticket\Request\CreateTicket([
    'user' => 1,
    'department' => 1,
    'status' => 1,
    'priority' => 1,
    'subject' => 'Subject',
    'text' => 'Message'
]);
$ticket = $api->getTicketApi()->createTicket($createTicket);
```

For a full list of parameters, see https://api.supportpal.com/api.html#ticket-ticket-post

#### `PUT /ticket/ticket/{id}`

```php
$updateTicket = new \SupportPal\ApiClient\Model\Ticket\Request\UpdateTicket(['status' => 2]);
$ticket = $api->getTicketApi()->updateTicket($id, $updateTicket);
```

For a full list of parameters, see https://api.supportpal.com/api.html#ticket-ticket-put

#### `DELETE /ticket/ticket/{id}`

```php
$api->getTicketApi()->deleteTicket($id);
```

## Ticket Attachments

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
$stream = $api->getTicketApi()->downloadAttachment(1);
```

A [StreamInterface](https://github.com/php-fig/http-message/blob/master/src/StreamInterface.php) is returned.

## Ticket Messages

#### `GET /ticket/message`

```php
$messages = $api->getTicketApi()->getMessages();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#ticket-message-get

```php
$messages = $api->getTicketApi()->getMessages(['ticket_id' => 1, 'by' => 0]);
```

#### `GET /ticket/message/{id}`

```php
$message = $api->getTicketApi()->getMessage(1);
```

#### `POST /ticket/message`

```php
$createMessage = new \SupportPal\ApiClient\Model\Ticket\Request\CreateMessage([
    'ticket_id' => 1,
    'user_id'   => 1,
    'text'      => 'Message'
]);
$message = $api->getTicketApi()->createMessage($createMessage);
```

For a full list of parameters, see https://api.supportpal.com/api.html#ticket-message-post

#### `PUT /ticket/message/{id}`

```php
$updateMessage = new \SupportPal\ApiClient\Model\Ticket\Request\UpdateMessage(['text' => 'New Text']);
$message = $api->getTicketApi()->updateMessage($id, $updateMessage);
```

For a full list of parameters, see https://api.supportpal.com/api.html#ticket-message-put

#### `DELETE /ticket/message/{id}`

```php
$api->getTicketApi()->deleteMessage($id);
```