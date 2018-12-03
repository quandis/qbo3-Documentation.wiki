The `Recipe` plugin allows power users to chain multiple QBO method calls into a single transaction.  The results from each QBO call are used for subsequent calls thus allowing you to chain your QBO methods without the overhead of a workflow.

## Use case
Chaining multiple calls to retrieve data from MSP and post a payment.
*  LoanSelect call to MSP to gather up to date info
*  Post payments to approved payment gateway provider
*  Generate a message on the loan indicating that a payment was made

## Service configuration
To create a `Recipe` create a Service entry whereby each step is a QBO method call you want to make.  The steps can be setup to return DataSet, DataReader, XmlReader or an Object.  The results from each step are used by subsequent calls to perform operations.  The following items are required in your service configuration:

* Name: Name of recipe
* Plugin Type: qbo.Application.Services.Recipe, qbo.Application
* Request Method: QBO method call along with parameters being passed to it
* Return Type: Able to handle DataSet, DataReader, XmlReader or an Object. Void can be used since the plugin reviews the method and invokes the operation accordingly



The following example chains 2 methods to return a person record and then use that information to create a message. 

> `Person/Select?ID={PersonID}`

and then calls

> `Message/Save?ObjectID={PersonID}&Object=Person&Message=Hello {Person}`

The service configuration entry to chain these 2 calls into a single transaction would be:

```
<Service 
	AllowInheritance="True" 
	Repeatable="OneActive" 
	LogData="True" 
	CompleteStep="False" 
	RequireStream="False" 
	Async="False" 
	ReturnType="Void" 
	Type="qbo.Application.Services.Recipe, qbo.Application, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null" 
	Name="ChainMethodSignatures">
	<Steps>
		<Step 
			AllowInheritance="True" 
			Repeatable="OneActive" 
			LogData="True" 
			CompleteStep="False" 
			RequireStream="False" 
			Async="False" 
			ReturnType="Void" 
			Name="SelectPerson" 
			RequestMethod="Person/Select?ID={PersonID}"/>
		<Step 
			AllowInheritance="True" 
			Repeatable="OneActive" 
			LogData="True" 
			CompleteStep="False" 
			RequireStream="False" 
			Async="False" 
			ReturnType="Void" 
			Name="SaveMessage" 
			RequestMethod="Message/Save?ObjectID={PersonID}&amp;Object=Person&amp;Message=Hello {Person}"/>
	</Steps>
</Service>
```




