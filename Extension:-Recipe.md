The Recipe plugin allows power users to chain multiple QBO method calls into a single transaction.

Use case - chaining multiple calls to retrieve data from MSP and post a payment.
*  LoanSelect call to MSP to gather up to date info
*  Post payments to approved payment gateway provider
*  Generate a message on the loan indicating that a payment was made

The results from each QBO call are used for subsequent calls thus allowing you to chain your QBO methods without the overhead of a workflow.

A recipe can be configured using a Service entry whereby each step is a QBO method.  Each step can be setup to return a DataSet, DataReader, XmlReader or an Object.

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




