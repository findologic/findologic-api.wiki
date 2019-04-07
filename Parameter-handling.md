## Description

Usually parameters are manually parsed and validated, just to be later put together to an string that contains the URL with query parameters. With this library everything regarding the setting of parameters is abstracted into own functions.

## Implementation

For each parameter there are setters and adders. Setters will override any existing values and "adders" are arrays that can have multiple values, where adding multiple values, will not override any existing ones.  
For example adding the parameter `attrib` multiple times will result in a query like `?attrib[specials][0]=Sales&attrib[cat][0]=Women`.

## Examples

```php
//  ...initialization...

$searchRequest = new SearchRequestBuilder();
$searchRequest
    ->setQuery('shirt')
    ->addAttribute('Color', 'Blue')
    ->addAttribute('Size', 'XL')

// ...send request...
```