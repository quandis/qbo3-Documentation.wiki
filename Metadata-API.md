QBO supports several technique for tracking metadata associated with relational tables.

## Labels

Labels allow users to add zero or more labels to any QBO object.

> Labels grew out of need to categorize `Organization` records as client, vendor, title company, insurance provider, etc., and realizing that frequently organizations fit **multiple** categories.

All QBO modules support labels, which is the ability to tag or categorize records with an unlimited number of attributes. 

Labels examples include:

* Title Companies: a group of Organizations that perform title work
* Foreclosure Attorneys: a group of Organizations that manage foreclosures
* Team: a group of users representing a team
* High Risk Loans: a group of loans that are considered high risk
* Preferred Brokers: a group of real estate brokers that are preferred by a client

Most classes include a `Type` property (e.g. `Loan.LoanType`, `Organization.OrganizationType`, `Contact.ContactType`), any given record may have only one type defined. However, any record may have an unlimited number of tags applied to it. When a search is performed, the following will produce a list of Field Services companies:

```
Organization.ashx/Search?Tag=Field Services
```

Standard search panels support the ability to select multiple records and 'tag' them with an existing or new tag. This action creates a `Collection` (if the label is new), and a `CollectionMember` row for each selected item mapping it to a `Collection`.

Labels comprises the following classes:

|Class|Description|
|-|-|
|Collection|A 'label' or 'tag' representing some sort of collection of items.|
|CollectionMember|Maps an object to a Collection (this is the 'label').|
|CollectionTemplate|Defines the characteristics of a `Collection`.|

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