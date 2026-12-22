
Filter the Able Player JS URL.

## Auto-generated Example

```php
add_filter(
   'able_player_js',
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

- *`string`* `$url` Default URL to Able Player JS file.
- *`bool`* `$debug` True if environment is in debugging.

## Returns

`string` 

## Files

- [src/ableplayer.php:104](https://github.com/ableplayer/ableplayer-wordpress/blob/main/src/ableplayer.php#L104)
```php
apply_filters( 'able_player_js', plugins_url( 'node_modules/ableplayer/build', __FILE__ ) . '/' . $js_file, $debug )
```

- [src/inc/block.php:41](https://github.com/ableplayer/ableplayer-wordpress/blob/main/src/inc/block.php#L41)
```php
apply_filters( 'able_player_js', plugins_url( 'node_modules/ableplayer/build/' . $player_js, $base ), $debug )
```



[← All Hooks](Hooks)
