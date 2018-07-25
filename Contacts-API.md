The Contact modules comprises the following classes:

|Class|Description|
|-----|-----------|
|Contact|Used to track an individual and/or address. Includes latitude and longitude for geocoding purposes.|
|ContactMethod|Stored email, phone, fax, website, instant message or other methods of communicating with a contact. Child of Contact.|
|ContactTemplate|Template table optionally used to classify contacts. Offers ability to secure access to contacts by limiting what contact templates a user has access to.|
|Organization|Used to track a company. Derives from Contact, so every Organization has Contact fields as well.|
|Court|Tracks courts (federal, state or county).|
|Geography|Defines geographic regions that apply to a parent entity. For example, define the country, state, city, zip code or geographic radius that an Organization is qualified to perform work in.|
|ProfessionalLicense|Stores licensing information associated with a contact, such as driver's license, passport, attorney bar numbers, real estate broker license, etc.|
|State|Drive drop down lists of US states.|
|Collection|Represents a 'label' that can be applied to any object.|
|CollectionMember|Maps an object to a Collection, indicating membership in the collection. For example, a Person may be labeled as part of a Document Prep team and a Call Center operator team.|
|CollectionTemplate|Template table optionally used to classify collections. Offers ability to secure access to collections by limiting what collection templates a user has access to.|

