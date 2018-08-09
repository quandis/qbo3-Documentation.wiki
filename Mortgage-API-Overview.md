The QBO Mortgage module manages mortgage-specific data, comprising:

|ClassName|Description|
|--|--|
|[Loan](https://github.com/quandis/qbo3-Documentation/wiki/Loan-Class)|Manage loan data. Child of Property. Based on the MISMO standard.|
|[Property](https://github.com/quandis/qbo3-Documentation/wiki/Property-Class)|Manage property data. Based on the MISMO standard.|
|[Borrower](https://github.com/quandis/qbo3-Documentation/wiki/Borrower-Class)|Manage borrower data. Derives from [Contact](https://github.com/quandis/qbo3-Documentation/wiki/contacts-api).|
|[ArmTerm](https://github.com/quandis/qbo3-Documentation/wiki/ArmTerm-Class)|Manage interest rate adjustment data.|
|[Auction](https://github.com/quandis/qbo3-Documentation/wiki/Auction-Class)|Manage foreclosure auctions. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/process-apies).|
|[Bankruptcy](https://github.com/quandis/qbo3-Documentation/wiki/Bankruptcy-Class)|Manage bankruptcy data. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/process-apies).|
|[BidAtSale](https://github.com/quandis/qbo3-Documentation/wiki/BidAtSale-Class)|Manage bids at foreclosure sale. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/process-apies).|
|[CashForKeys](https://github.com/quandis/qbo3-Documentation/wiki/CashForKeys-Class)|Manage cash for keys processes. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/process-apies).|
|[Closing](https://github.com/quandis/qbo3-Documentation/wiki/Closing-Class)|Manage real estate closing processes. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/process-apies).|
|[Deficiency](https://github.com/quandis/qbo3-Documentation/wiki/Deficiency-Class)|Manage deficiency judgement processes. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/process-apies).|
|[Eviction](https://github.com/quandis/qbo3-Documentation/wiki/Eviction-Class)|Manage eviction processes. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/process-apies).|
|[Foreclosure](https://github.com/quandis/qbo3-Documentation/wiki/Foreclosure-Class)|Manage foreclosure data. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/process-apies).|
|[Listing](https://github.com/quandis/qbo3-Documentation/wiki/Listing-Class)|Manage listing (MLS) data.|
|[Litigation](https://github.com/quandis/qbo3-Documentation/wiki/Litigation-Class)|Manage litigation data. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/process-apies).|
|[LoanTransaction](https://github.com/quandis/qbo3-Documentation/wiki/LoanTransaction-Class)|Manage mortgage chain of assignment data.|
|[Offer](https://github.com/quandis/qbo3-Documentation/wiki/Offer-Class)|Manage offer/counter-offer data.|
|[PublicRecord](https://github.com/quandis/qbo3-Documentation/wiki/PublicRecord-Class)|Manage public record data, including liens, deed and other such ownership information.|
|[REO](https://github.com/quandis/qbo3-Documentation/wiki/Reo-Class)|Manage real estate owned data. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/process-apies).|
|[Title](https://github.com/quandis/qbo3-Documentation/wiki/Title-Class)|Manage title data. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/process-apies).|
|[Valuation](https://github.com/quandis/qbo3-Documentation/wiki/Valuation-Class)|Manage valuation data. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/process-apies).|
|[ValuationComparable](https://github.com/quandis/qbo3-Documentation/wiki/ValuationComparable-Class)|Manage valuation comparable data.|
|[ValuationProjection](https://github.com/quandis/qbo3-Documentation/wiki/ValuationProjection-Class)|Manage calculated valuation data.|

There are several concepts that users of large servicing systems should be aware of when considering using QBO:

* QBO typically tracks over 10,000 data points for a complex loan. Servicing systems usually track less than 1,000.
* Multiple processes can occur simultaneously
  * A `DeedInLieu` and `Foreclosure` process can run in parallel ("carrot and the stick")
  * Multiple bankruptcies can be active simultaneously (a formerly married couple files bankruptcy separately)
* Each process can have it's own status, workflow, notes, work lists, tasks, etc.
  * No need to limit a Loan's status to 3 possible values; if you have 17 processes, they can each have a status contributing to the loan
* Workflow from one process can affect another process. For example, an `MFR Granted` step in a `Bankruptcy` can trigger a `Foreclosure` to come off hold.

## Servicing System Integration

QBO is typically configured to cache data in the QBO database, rather than reading from a servicing system in real time. Such integration typically involves 4 layers:

1. A nightly batch transfer of servicing system data from a corporate data warehouse to QBO for ingestion
2. A real-time read of servicing system data for time-critical tasks (e.g. viewing posted payments)
3. A real-time write of servicing system data for time-critical tasks (e.g. activating a foreclosure)
4. A batch transfer of QBO data to a corporate data warehouse, and possible servicing system






