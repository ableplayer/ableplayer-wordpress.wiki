
Filter the default values, options, and descriptions for all Able Player shortcode parameters. Not used at this time.


attribute as a key with array of `default` value, `description`, available `options`,
(                       and alternate `parameter` name if the output isn't `data-{key}`.

## Auto-generated Example

```php
add_filter(
   'ableplayer_default_parameters',
    function( array $params ) {
        // Your code here.
        return $params;
    }
);
```

## Parameters

- *`array`* `$params` Array of default parameters. The array is a multidimensional array with the shortcode

## Returns

`array` Array of parameters.

## Files

- [src/ableplayer.php:396](https://github.com/ableplayer/ableplayer-wordpress/blob/main/src/ableplayer.php#L396)
```php
apply_filters( 'ableplayer_default_parameters', $params )
```



[← All Hooks](Hooks)
