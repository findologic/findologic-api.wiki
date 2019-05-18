> This article contains development features and is still work in progress. Some information may be missing.

## Description

We also support Smart Did-You-Mean functionality out of the box, with some neat helper functions. If you do not know what Smart Did-You-Mean is or how it works, please refer to the [FINDOLOGIC Documentation about Smart Did-You-Mean](https://docs.findologic.com/doku.php?id=integration_documentation:response_xml#additional_information_for_users_of_smart_did-you-mean).

## Implementation

To implement Smart Did-You-Mean, you only need the tirade of functions.

* `getType()`: Returns the type of the query. Either improved or corrected.
* `getOriginalQuery()`: The original query from the XML response.
* `getAlternativeQuery()`: If it was a did you mean suggestion use the didYouMeanQuery, otherwise take the queryString.