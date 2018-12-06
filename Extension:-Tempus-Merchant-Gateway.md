The Tempus Merchant Gateway plugin enables credit, debit and ACH transactions via QBO.

## Payment-specific endpoints include:

|Service|Endpoint|Description|
|-|-|-|
|CCAuthorization|`Payment/CCAuthorization`|Calls the Tempus `CCUATH` or `CCCEDIT` service.|
|CCReverse|`Payment/CCReverse`|Calls the Tempus `CCREVERSE` service to reverse a transaction.|
|CCVoid|`Payment/CCVoid`|Calls the Tempus `CCVOID` service to void a transaction.|
|CCReceipt|`Payment/CCReceipt`|Call the Tempus `CCRECEIPTRETRIEVE` to fetch a transaction receipt.|

## PaymentMethod-specific endpoints include:

|Service|Endpoint|Description|
|-|-|-|
|CCSave|`PaymentMethod/CCSave`|Calls Tempus' `PPCUSTADDPAYMENTCARD`, and binds the `REPTOKEN` to a QBO `PaymentMethod` for future transactions.|
|CCDelete|`PaymentMethod/CCDelete`|Calls Tempus' `PPDELETEPAYMENTMETHOD`, and binds the `REPTOKEN` to a QBO `PaymentMethod` for future transactions.|

> `PaymentMethods` must be bound to a `Contact`-derived class (`Contact`, `Organization`, etc.) for these endpoints to work properly. This enables QBO to sync a QBO `Contact` record with a Tempus `Customer` records, so that QBO `PaymentMethod` records correlate to Tempus `Customer Payment Method` records.


## Analysis of all four API documents
The Repository API is mostly deals with payment method persistence, with the addition of being able to auth a card/check. All would live in qbo.PaymentMethod with their guid REPTOKEN received when a card/check is added.

It looks as if the functionality in the Payment Portal API is mostly geared towards housing their own CRM piece, starting with creating new Customers, and including functionality like  emailing a user after a payment, requesting a payment from the user, authorizing their login (that lives on their system) etc. It appears to wrap the Repository API, mostly seen in how their samples to “add a payment method for a customer” mostly mimic the Repository API sample, and importantly return REPTOKEN.

The Card (Credit/Debit/AVS) API document details three new additions to the previous two. One, extra fields and instructions on different types of cards (such as debt auth). Two, the idea of a TRANIDENTGUID (qbo.Payment) we can pass in to keep track of transactions. Three, the use of Tempus tokens; REPTOKEN is one version, but there is another seemingly more secure version called TransArmor tokens. For now, I will assume REPTOKEN is fine, and mention the other when appropriate with everyone.

The JSEncryption API has to do with a JavaScript piece provided by Tempus that encrypts everything from the front end. This document is very small, and therefore I can’t really deduce more than this. I’m sure if the requirement surfaces after everything we will get more info.

Therefore it boils down to the question, do we want to add the functionality to match our qbo.Contacts with their Payment Portal customer piece? The repository and keeping track of transactions are implementable without it especially with our PaymentMethod and related tables etc. There also exists an idea even further with customers, being able to add a PaymentSchedule.

And therefore, for whichever we decide, make a method/endpoint for each transaction type?

## Terminology Mapping

|QBO|Tempus|Comments|
|-|-|-|
|Payment|Transaction|This includes Tempus' `CCAuth`, `CCCredit`, `CCReverse` and related transactions.|
|PaymentMethod|PaymentMethod|QBO uses Tempus to store credit card numbers, and retains a token (`REPTOKEN`) in the QBO's `PaymentMethod.AccountNumberEncrypted` property.|
|Contact|Customer|`PaymentMethods` are bound to a parent record in both systems. Tempus' `REPCUSTIDENT` identifier will be bound to QBO's `Contact` record via a [`SubscriberID`](https://github.com/quandis/qbo3-Documentation/wiki/API-Overview#subscriberid-pattern).|

## Key Mappings

|Tempus Term|QBO Mapping|
|-|-|
|REPTOKEN|When calling `PaymentMethod/TempusSave`, QBO will accept credit or debit card information, pass it to Tempus' `REPADDDATA` service, and store the corresponding `REPTOKEN` in PaymentMethod.AccountNumberEncrypted.  Technically, this is not an encrypted account number, but the token returned by Tempus so that QBO may remain PCI compliant.|
|REPCUSTIDENT|When calling `Contact/TempusSave`, QBO will call Tempus' `PPCUSTADDUPDATE` service, essentially copying QBO `Contact` data to Tempus.|
|TRANIDENTGUID|When calling `Payment/TempusSave`, QBO will generate a GUID to pass to Tempus' TRANIDENTGUID,and persist that same GUID to an object subscription row associated with the Payment, using the pattern `www.tempusapi.com-Payment-{Guid}`. This enables reconciling any payment transactions made in Tempus as a result of QBO API calls.|

## Repository API

Each can do either Check or Credit for each endpoint. Basic persistence endpoints.
Repadddata - pass check/card info and REPCUSTIDENT, get REPTOKEN and REPCUSTIDENT

Replookup - pass REPTOKEN or REPCUSTIDENT, get card/check info and REPTOKEN

Repdelete - pass REPTOKEN, get success/fail

Ccauth/Tcauth - pass REPTOKEN and amount, get success/fail

Key Fields
REPCUSTIDENT - Customer account number. Should be customer generated number unique to this card. A-Z; 0-9; .-_:/& 

REPTOKEN - Used as a token lookup value. Interchangeable with REPCUSTIDENT. This is the value that is returned in a REPADDDATA



## Payment Portal API

Customers can have child customers.
Customers can have child payment methods. Payment methods seem to return REPTOKEN
A particular Customer/Child/Payment method can have a child of Payment Schedule.

Payment method query, pass CUSTGUID get PAYMENTGUID/REPTOKEN set

Able to Authenticate User using username/password. There are more endpoints that seem related to a front end directly connected to our integration, such as session getters, requesting payment etc.

Key Fields
CUSTGUID - Guid to represent the parent record of the account.
PPCUSTIDENT -  Merchant provided identifier to reference the account. May be used interchangeably with CUSTGUID
CHILDGUID - Unique identifier for child provided by Tempus. Include this in the request to update a child record instead of create a new child record.
CCACCOUNT - Stored in Tempus Technologies Credit Card Repository. Required if payment method is card.
EMAIL/PASSWORD - why does this exist?
TRANIDENT - Passthrough value to be tied to the transaction
CUSTIDENT - Passthrough value to be tied to the transaction and customer
EXTERNALCUSTIDENT - Customer identifier from third party system



Card (Credit/Debit/AVS) API

Transaction types used with a REPTOKEN, paymentguid tied to customer or the card info itself. 

