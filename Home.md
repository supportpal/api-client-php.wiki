Welcome to SupportPal PHP API Client Wiki.

In this wiki, we will cover installing and using the client, all endpoints available including samples, and advanced settings.

## Requirements

The API client has the following system requirements:
- PHP 7.2.5+

## Getting Started

### Installation

The API client can be installed using <a href="https://packagist.org/packages/supportpal/api-client-php">Composer</a>:

```
composer require supportpal/api-client-php
```

### Configuration

Use of this library requires two components:
* The base URL of your help desk, for example `https://www.example.com/support` or `https://support.example.com`
* An [API token](https://docs.supportpal.com/current/API+Tokens)

You can initialise the API client by creating an `ApiContext`.

```php
$hostname = 'example.com';
$apiToken = 'JF9veGtKLw&8lVddyL9z14n&E3Y9JA65';

$apiContext = new \SupportPal\ApiClient\Model\ApiContext($hostname, $apiToken);
$sp = new \SupportPal\ApiClient\SupportPal($apiContext);
```

#### Additional Configuration Options

##### Installations from sub-directories:

If your help desk runs from a sub directory, for example `https://example.com/support`, you can initialise the client like so:

```php
$apiContext = new \SupportPal\ApiClient\Model\ApiContext($hostname, $apiToken);
$apiContext->setPath('support');
```

##### Insecure connections:

By default the API client uses `https`. If you haven't setup an SSL certificate for your help desk you can switch to `http`:

```php
$apiContext = new \SupportPal\ApiClient\Model\ApiContext($hostname, $apiToken);
$apiContext->setScheme('http')->setPort(80);
```

##### Disable SSL vertification:

If you're using a self-signed certificate, you will need to disable SSL verification:

```php
$apiContext = new \SupportPal\ApiClient\Model\ApiContext($hostname, $apiToken);
$requestDefaults = new \SupportPal\ApiClient\Model\RequestDefaults;
$requestDefaults->disableSsl();
$sp = new \SupportPal\ApiClient\SupportPal($apiContext, $requestDefaults);
```

## Usage

The library's core class `\SupportPal\ApiClient\SupportPal` exposes an end point for each section of the API:
* `getCoreApi`
* `getSelfserviceApi`
* `getTicketApi`
* `getUserApi`

For example:
```php
use SupportPal\ApiClient\Model\ApiContext;
use SupportPal\ApiClient\SupportPal;

$api = new SupportPal(new ApiContext('example.com', 'foo'));
$settings = $api->getCoreApi()->getSettings();
echo $api->getCoreApi()->getSettings()->getSetting('admin_folder'); // "admin"
```

Find all the supported endpoints under the Reference section in the Wiki sidebar.