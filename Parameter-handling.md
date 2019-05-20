> This article contains development features that are not yet available in the `master` branch. Some information may still change or can't be found in this article at all.

## Description

Usually parameters are manually parsed and validated, just to be later put together to an string that contains the URL with query parameters. With this library everything regarding the setting of parameters is abstracted into own functions.

## Implementation

For each query parameter there are setters and adders. Setters will override any existing values and "adders" are arrays that can have multiple values, where adding multiple values, will not override any existing ones.  
For example adding the parameter `attrib` multiple times will result in a query like `?attrib[specials][0]=Sales&attrib[cat][0]=Women`.  
All available Setters/Adders can be [found below](#available-settersadders).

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

## Available Setters/Adders

### `setShopkey($value)`

* **Required for:** *none*[*](#notes)
* **Parameters:**
  * `$value: string` String containing a valid shopkey, uppercased.
* **Available for:**
  * SearchRequestBuilder
  * NavigationRequestBuilder
  * SuggestionRequestBuilder
* **Description:** Sets the `shopkey` param. It is used to determine the service. The shopkey param is set by default (from the provided config). Only override this param if you are 100% sure you know what you're doing.
* [FINDOLOGIC Documentation](https://docs.findologic.com/doku.php?id=integration_documentation:request#required_parameters) for this parameter.

#### Usage

```php
//  ...initialization...

$searchRequest = new SearchRequestBuilder();
$searchRequest->setShopkey('AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA');
// Results in https://service.findologic.com/?shopkey=AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA

// ...send request...
```

### `setShopUrl($value)`

* **Required for:**
  * SearchRequestBuilder
  * NavigationRequestBuilder
  * SuggestionRequestBuilder
* **Parameters:**
  * `$value: string` String containing the shop's URL.
* **Available for:**
  * SearchRequestBuilder
  * NavigationRequestBuilder
  * SuggestionRequestBuilder
* **Description:** Sets the `shopurl` param. It is used to determine the service's url.
* [FINDOLOGIC Documentation](https://docs.findologic.com/doku.php?id=integration_documentation:request#required_parameters) for this parameter.

#### Usage

```php
//  ...initialization...

$searchRequest = new SearchRequestBuilder();
$searchRequest->setShopUrl('www.shop.blubbergurken.io/');
// Results in https://service.findologic.com/?shopurl=www.shop.blubbergurken.io%2F

// ...send request...
```

### `setQuery($value)`

* **Required for:**
  * SuggestionRequestBuilder
* **Parameters:**
  * `$value: string` String containing the user's query.
* **Available for:**
  * SearchRequestBuilder
  * NavigationRequestBuilder
  * SuggestionRequestBuilder
* **Description:** Sets the `query` param. It is used as search query.
* [FINDOLOGIC Documentation](https://docs.findologic.com/doku.php?id=integration_documentation:request#search_parameter) for this parameter.

#### Usage

```php
//  ...initialization...

$suggestionRequest = new SuggestRequestBuilder();
$suggestionRequest->setQuery('oberlenker');
// Results in https://service.findologic.com/?query=oberlenker

// ...send request...
```

### `setCount($value)`

* **Required for:** *none*
* **Parameters:**
  * `$value: int` Integer containing the count.
* **Available for:**
  * SearchRequestBuilder
  * NavigationRequestBuilder
  * SuggestionRequestBuilder
* **Description:** Sets the `count` param. It is used to set the number of products that should be displayed.
* [FINDOLOGIC Documentation](https://docs.findologic.com/doku.php?id=integration_documentation:request#limiting_paging_parameters) for this parameter.

#### Usage

```php
//  ...initialization...

$suggestionRequest = new SuggestRequestBuilder();
$suggestionRequest->setCount(21);
// Results in https://service.findologic.com/?count=21

// ...send request...
```

### `addGroup($value)`

* **Required for:** *none*
* **Parameters:**
  * `$value: string` String containing the user's group (not usergroup).
* **Available for:**
  * SearchRequestBuilder
  * NavigationRequestBuilder
  * SuggestionRequestBuilder
* **Description:** Adds the `group` param. It is used to show only products for one or more specific groups.
* FINDOLOGIC Documentation
  * [Search/Navigation](https://docs.findologic.com/doku.php?id=integration_documentation:request#limiting_paging_parameters)
  * [Suggestion](https://docs.findologic.com/doku.php?id=smart_suggest_new#request)

#### Usage

```php
//  ...initialization...

$suggestionRequest = new SuggestRequestBuilder();
$suggestionRequest->addGroup('Foo')->addGroup('Bar');
// Results in https://service.findologic.com/?group[0]=Foo&group[1]=Bar

// ...send request...
```

#### Notes
* **[ * ]** Is set automatically by the config, but would otherwise be a required value.