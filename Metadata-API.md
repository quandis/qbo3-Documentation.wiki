QBO supports several technique for tracking metadata associated with relational tables.

## Labels

Labels allow users to add zero or more labels to any QBO object.

> Labels grew out of need to categorize `Organization` records as client, vendor, title company, insurance provider, etc., and realizing that frequently organizations fit **multiple** categories.

## Search Indexes: Key-value Pairs

The `SearchIndex` table is used to store string-based key-value pair

To add metadata leveraging the `SearchIndex` table:

``` http
// Pattern
{ClassName}/Save?{Parameters}&SearchIndexes_{Key}={Value}
// Associate a name with an Attachment
Attachment/Save?ID=1&SearchIndexes_FirstName=John&SearchIndexes_LastName=Doe
// Associate a lockbox code with a Property
Property/Save?ID=1&SearchIndex_LockBoxCode=12345
```

Given know `SearchIndex` keys, one can quickly query them:

``` http
Attachment/Search?SearchIndex=LastName&Value=Doe
Property/Search?SearchIndex=LockBoxCode&Value=12345
```

Lastly, the standard `Select` and `Summary` operations will include `SearchIndexes` in the XML or JSON results:

``` json
{
  "PropertyID": 1,
  ...
  "SearchIndexes": [{
    "SearchIndexID": 1,
    "Attribute": "LockboxCode",
    "Value": "12345",
    "Object": "Property",
    "ObjectID": 1
    ...
  }]
}
```