# Installation

## Composer

Run composer command in your terminal.

    composer require zgabievi/sms

## Laravel

Open `config/app.php` and find the `providers` key. Add `SMSServiceProvider` to the array.

```php
'providers' => [
    // ...
    Gabievi\SMS\SMSServiceProvider::class,
],
```

Find the `aliases` key and add `Facade` to the array. 

```php
'aliases' => [
    // ...
    'SMS' => Gabievi\SMS\SMSFacade::class,
],
```