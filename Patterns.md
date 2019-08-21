QBO includes patterns across many of our modules, including:

|Pattern|Description|
|-|-|
|Naming|Standard naming patterns and terminology.|
|GenericObject|Class that can be bound to any parent.|
|Template|A template describes how an instance should behave.|
|Subscription|A subscription is an external key uniquely representing an instance (row of data)|
|User Interface|Common patterns used when implementing the user interface.|

## Naming

First, some terminology:

|Term|Definition|
|-|-|
|Table|A table persisted in a database. E.g. the `Message` table stores messages.|
|Module|An application tier **class**, written in C#, that uses a Table as a backing store. E.g. the `Message` module handles reading and writing data from the `Message` table. Modules are also referenced as `{ClassName}`.|
|Operation|A method, service, or statement executed by a Module. E.g. the `Save` method of the `Message` module saves message data to the `Message` table.|
|Method|An operation implemented in a module (C# code). E.g. `Message/Send` emails a message.|
|Service|An operation implemented in a plugin (.NET code). E.g. `Attachment/ToPdf` converts a document to PDF.|
|Statement|A database query. E.g. the `Insert` statement of the `Message` module inserts a row into the `Message` table.|
|Method Signature|The combination of a module and operation. E.g. `Message/Save`.|
|ID|Identifier for a row in a table. ID can be used interchangeably with {Table}ID; that is `Contact/Select?ID=1` is the same as `Contact/Select?ContactID=`.|

## GenericObject

Core QBO classes such as `Attachment`, `Contact`, `Decision`, `Ledger`, `Message`, etc., can be bound to any parent object using 'soft' keys comprising a pair of attributes: `Object` and `ObjectID`.

For example:

```
// Bind a message to Contact 1
Message/Save?Subject=Foo&Object=Contact&ObjectID=1 

// Bind a message to Ledger 17
Message/Save?Subject=Bar&Object=Ledger&ObjectID=17

// Bind a message to Attachment 22
Message/Save?Subject=Bar&Object=Attachment&ObjectID=22
```

QBO usage of the `Object` / `ObjectID` attributes is pervasive.

## Template

Templates are used to drive the behavior of instances, with a template row paired with instance row. 

|Template|Instance|Description|
|-|-|-|
|AttachmentTemplate|Attachment|A document template determines how to perform a mail merge, what `IFileObject` repository to store the document in, when to archive and expire the document.|

The `ITemplate` interface provides functionality for templated classes, such as `ProcessTemplate`, `ImportFormTemplate`, `AttachmentTemplate`, and DecisionTemplate. Each of these classes determines the behavior of an instance class (Process, ImportForm, Attachment, Decision, etc.).  

All template classes implement the `ITemplate` interface, defining:

|Attribute|Description|
|-|-|
|AppliesTo|Name of the parent object the template applies to (e.g. a workflow may apply to a Loan).|
|Repeatable|Defines how often an instance may occur per parent (repeatability).|
|CustomStatusList|Defines whether an instance has a template-driven status list.|
|CustomTypeList| defines whether an instance has a template-driven type list.|
|ExtranetEnabled|Determines if an instance requires need dedicated access control, or inherits from it's parent record.|

### Repeatability

The `ITemplate.Repeatable` attribute defines how often an instance may occur per parent:

- Once: only one instance per parent is allowed
- One active: only one active instance per parent is allowed
- Many: may instances per parent are allowed|

When the `GenericObject.SetProperties` sees parameters including `Object`, `ObjectID` and `Template`, a `SelectByTemplate` statement is called, and these statements are designed to pay attention to the template table's `Repeatable` column and the instance table's 'active' column(s).  For instance, `ImportForm/SelectByTemplate` works as follows:

- `ImportFormTemplate.Repeatable` = 0: if an `ImportForm` row based on the template exists, it is selected ("reused")
- `ImportFormTemplate.Repeatable` = 1: if an `ImportForm` row based on the template and with no `ActualCompletion` date exists, it is selected ("reused")
- `ImportFormTemplate.Repeatable` = 2: no existing `ImportForm` row will be selected, effectively creating a new row

## User Interface

The QBO UI leverages API calls using a standard `Javascript` library. For any given module, we typically implement the following UI components:

|Operation|Description|
|-|-|
|Home|A home page used to search for or otherwise manage all rows of a table. E.g. `Message/Home` manages all messages, `Attachment/Home` manages all documents, etc.|
|Summary|A page used to manage a single row of data, it's ancestors and descendants. E.g. `Loan/Summary?ID=1` display a `Loan`, it's parent `Property`, and children such as `Borrowers`, `Messages`, `Attachments`, `Processes` and more. The summary page controls what panels are displayed for a given record, including a 'main' panel that calls the Select UI.|
|Select|A panel used to display a single instance of a module. E.g. `Contact/Select?ID=1` displays the `Contact` properties for the row where `ContactID=1`.|
|Edit|A panel used to edit a single instance of a module. E.g. `Contact/Edit?ID=1` enables updating of the `Contact` properties for the row where `ContactID=1`. `Contact/Edit` (without any ID) enabled creating a new `Contact` row.|
|Search|A panel used to display multiple rows of data from a table.|
|Dashboard|A panel used to display roll-up statistics of data in a table, such as a chart or a pivot table.|



