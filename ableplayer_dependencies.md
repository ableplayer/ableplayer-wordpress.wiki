
Filter the Able Player script dependencies.

## Auto-generated Example

```php
add_filter(
   'ableplayer_dependencies',
    function(
        array $dependencies,
        bool $debug
    ) {
        // Your code here.
        return $dependencies;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$dependencies` Array of scripts required by the main Able Player script.
- *`bool`* `$debug` True if environment is in debugging mode.

## Returns

`array` 

## Files

- [src/ableplayer.php:127](https://github.com/ableplayer/ableplayer-wordpress/blob/main/src/ableplayer.php#L127)
```php
apply_filters( 'ableplayer_dependencies', $dependencies, $debug )
```



[← All Hooks](Hooks)
