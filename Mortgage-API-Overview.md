The QBO Mortgage module manages mortgage-specific data, comprising:

|ClassName|Description|
|--|--|
|Loan|Manage loan data. Child of Property. Based on the MISMO standard.|
|Property|Manage property data. Based on the MISMO standard.|
|Borrower|Manage borrower data. Derives from [Contact](https://github.com/quandis/qbo3-Documentation/wiki/API-Contact).|
|ArmTerm|Manage interest rate adjustment data.|
|Auction|Manage foreclosure auctions. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/API-Processes).|
|Bankruptcy|Manage bankruptcy data. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/API-Processes).|
|BidAtSale|Manage bids at foreclosure sale. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/API-Processes).|
|CashForKeys|Manage cash for keys processes. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/API-Processes).|
|Closing|Manage real estate closing processes. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/API-Processes).|
|Foreclosure|Manage foreclosure data. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/API-Processes).|
|Listing|Manage listing (MLS) data.|
|Litigation|Manage litigation data. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/API-Processes).|
|LoanTransaction|Manage mortgage chain of assignment data.|
|Offer|Manage offer/counter-offer data.|
|PublicRecord|Manage public record data, including liens, deed and other such ownership information.|
|REO|Manage real estate owned data. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/API-Processes).|
|Title|Manage title data. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/API-Processes).|
|Valuation|Manage valuation data. Derives from [Process](https://github.com/quandis/qbo3-Documentation/wiki/API-Processes).|
|ValuationComparable|Manage valuation comparable data.|
|ValuationProjection|Manage calculated valuation data.|

There are several concepts that users of large servicing systems should be aware of when considering using QBO:

* QBO typically tracks over 10,000 data points for a complex loan. Servicing systems usually track less than 1,000.
* Multiple processes can occur simultaneously
  * A DeedInLieu and Foreclosure process can run in parallel ("carrot and the stick")
  * Multiple bankruptcies can be active simultaneously (a formerly married couple files BK separately)
* Each process can have it's own status, workflow, notes, work lists, tasks, etc.
  * No need to limit a Loan's status to 3 possible values; if you have 17 processes, they can each have a status contributing to the loan





