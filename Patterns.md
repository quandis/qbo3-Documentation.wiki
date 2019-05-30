QBO includes patterns across many of our modules, including:

|Pattern|Description|
|-|-|
|GenericObject|Class that can be bound to any parent.|
|Template|A template describes how an instance should behave.|
|Subscription|A subscription is an external key uniquely representing an instance (row of data)|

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
