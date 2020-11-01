Below are the currently supported core endpoints.

## Brands

#### `GET /core/brand`

```php
$brands = $api->getCoreApi()->getBrands();
```

You can filter the results as shown below. For a full list of supported filtering options, see https://api.supportpal.com/api.html#core-brand-get

```php
$brands = $api->getCoreApi()->getBrands(['enabled' => 1]);
```

#### `GET /core/brand/{id}`

```php
$brands = $api->getCoreApi()->getBrand($id);
```

## General Settings

#### `GET /core/settings`

```php
$settings = $api->getCoreApi()->getSettings();
```