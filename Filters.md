The following filters are accessible via `add_filter()`. Included are sample closures, with comments

## Within Walker Class

Configuration and HTML construction outside of the actual WordPress Menu.

### Menu: Append Numeric?
When merging `$args` and `$this->cfg`, append (true) or overwrite (false) array values which have a numeric key?
```php
add_filter( 'flexwalker_menu_numeric', function( $bool ) {
    return $bool;
}, 10, 1 );
```


### Javascript Localization
Filter the array of data which is being made available to `flexwalker.js`. Note that arbitrarily changing the structure or keys will probably break things.
```php
/* 
 * $array contains the contents of $this->cfg['display'] as modified by the 
 * passed arguments when flexwalker( $args ). $this->cfg['display'] is initially
 * the contents of display.json
 */
add_filter( 'flexwalker_localize', function( $array ) {

    // turn off resize hiding
    $array['resizehide']['use'] = false;

    return $array;
}, 10, 1 );
```