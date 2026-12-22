
Filter the Able Player CSS URL.

## Auto-generated Example

```php
add_filter(
   'able_player_css',
    function(
        string $url,
        bool $debug
    ) {
        // Your code here.
        return $url;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$url` Default URL to Able Player CSS file.
- *`bool`* `$debug` True if environment is debugging.

## Returns

`string` 

## Files

- [src/ableplayer.php:115](https://github.com/ableplayer/ableplayer-wordpress/blob/main/src/ableplayer.php#L115)
```php
apply_filters( 'able_player_css', plugins_url( '', __FILE__ ) . '/' . $css_file, $debug )
```

- [src/inc/block.php:42](https://github.com/ableplayer/ableplayer-wordpress/blob/main/src/inc/block.php#L42)
```php
apply_filters( 'able_player_css', plugins_url( $player_css, $base ), $debug )
```



[← All Hooks](Hooks)
