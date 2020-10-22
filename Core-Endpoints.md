Below are the currently supported core endpoints.

## Brands

`GET /core/brand`

```php
$brands = $api->getBrands();
```

`GET /core/brand/{id}`

```php
$brands = $api->getBrand($id);
```

## General Settings

`GET /core/settings`

```php
$settings = $api->getCoreSettings();
```