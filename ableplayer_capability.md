
Filter the capability required to manage Able Player settings.

## Auto-generated Example

```php
add_filter(
   'ableplayer_capability',
    function( string $capability ) {
        // Your code here.
        return $capability;
    }
);
```

## Parameters

- *`string`* `$capability` The capability string required.

## Files

- [src/inc/settings.php:547](https://github.com/ableplayer/ableplayer-wordpress/blob/main/src/inc/settings.php#L547)
```php
apply_filters( 'ableplayer_capability', 'manage_options' )
```



[← All Hooks](Hooks)
