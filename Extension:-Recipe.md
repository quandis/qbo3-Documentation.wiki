The Recipe plugin allows power users to chain multiple QBO method calls into a single transaction.

Use case - chaining multiple calls to retrieve data from MSP and post a payment.
*  LoanSelect call to MSP to gather up to date info
*  Post payments to approved payment gateway provider
*  Generate a message on the loan indicating that a payment was made

The results from each QBO call are used for subsequent calls thus allowing you to chain your QBO methods without the overhead of a workflow.

A recipe can be configured using a Service entry whereby each step is a QBO method.

The following example chains the method 
Person/Select?ID={PersonID} 

and then creates a message using the person’s name 

Message/Save?ObjectID={PersonID}&amp;Object=Person&amp;Message=Hello {Person}

