The QBO Tasks module ncompasses creation, management and completion of tasks.
Features include:

* Creation of forms (from simple to very complex) for users to complete
* Management of work lists, including load balancing, automated assignment, and performance tracking
* Auditing work performed

The task module is comprised of the following classes:

|Class|Description|
|--|--|
|ImportForm|Used to track an individual **task**, including values of user-defined fields.|
|ImportFormTemplate|Template table used to define the behavior of tasks, including the definition of user-defined fields and how to render the GUI for a task.|
|ImportFormQuestion|Defines the behavior of a user-defined field|
|SmartWorklistTemplate|Template table used to defined the behavior of worklists and worklist items.|
|SmartWorklist|A group of related work items|
|SmartWorklistMember|An instance of a **work item**|

## Tasks

A task as a web form (a checklist, perhaps?) that must be completed by one or more users. If a task can be completed by just one person, then the task will have precisely one work items. If a task must be completed by multiple people, there will be a work item for each person that must contribute toward the completion of the task.

### Define a task template

```
/Decision/ImportFormTemplate.ashx/Save?ImportFormTemplate=Task A&AppliesTo=Organization
```

> Not all tasks should be children of all objects. A 'Vendor Review' task may apply to an `Organization`, while a 'Loan Review' task may apply to a `Loan`. When defining templates, developers should consider what sort of parent objects a task instance should be bound to.

### Add a task

Add a task to Organization where the OrganizationID=27. The response will include the newly created ImportFormID.

```
/Decision/ImportForm.ashx/Save?Object=Organization&ObjectID=27&Template=Task A
```

> Note: when adding generic objects like tasks, workflow, messages, documents, etc., the method signature follows the pattern `Object={ClassName}&ObjectID={Identity}&Template={Template}`.

### Complete a task

```
/Decision/ImportForm.ashx/Save?ID=699&ActualCompletion=1/1/2017
```

### Complete a task with user-defined fields

```
/Decision/ImportForm.ashx/Save?ID=699&ActualCompletion=1/1/2017&FieldA=Foo&FieldB=Bar
```

> Note that any form parameters not recognized by QBO will be automatically saved to the `ImportForm.XmlData` column as part of an XML fragment.

### Create tasks from spreadsheets

The `TaskEngine` IImportEngine will create task templates and tasks on demand. For example, importing a spreadsheet using the `TaskEngine` like this:

|Template|Loan|FieldA|DateB|
|--|--|--|--|
|My Sample Task|12345|Here|1/1/2001|
|My Sample Task|23456|There|2/1/2001|
|My Sample Task|34567|Everywhere|3/1/2001|

Will result in:

* Creation of a template (`ImportFormTemplate`) named 'My Sample Task'
* Creation of two questions (`ImportFormQuestion`'):
  * FieldA: string
  * DateB: datetime
* Ensuring 3 loans (12345, 23456, and 34567) exist (they will be created if needed)
* Creation of 3 tasks
* Creation of a `SmartWorklistTemplate` (also named 'My Sample Task')
* Creation of a `SmartWorklist` (current worklist of `My Sample Task` items)
* Creation of 3 `SmartWorklistMember` rows: 1 for each task created

## Smart Worklists

Every form you create will automatically have a Smart Worklist created in conjunction with it (though not all Smart Worklists need to be forms-based).

Features include:

* Matrix assignment of Team, Person and Priority enabled you to control load balancing
* Users can be preassigned work, or assigned work as they complete items
* Managers can change priorities, teams or users assigned to item individually or in bulk
* Dashboards show throughput and completion rates by team, individual and worklist

When a form is created (by a user, by a workflow, or by an API call), a work item is queued, with the team, person and priority optionally determined by a Matrix.

## Auditing

Any worklist can be audited to verify compliance with your internal policies and procedures.

For example, you may take an existing worklist, and create an auditing rules like:

* have a supervisor team audit 10% of the forms completed as part of Document Review
* have a training team audit 25% of the forms completed by employees who have been on the job for less than 6 months
* have a financial specialist team audit 50% of accounts over M, 25% of account between 50K-M, and 5% of all others

When an auditor drills down into an audit work item, they see the form they are auditing with a floating window asking them to 'score' the work done. These scores are created by power users.

## Status Based Routing

A common use case is to submit a task for review and approval. Implied in such a use case is the possibility of rejection, or requiring a submitter to re-work the task to provide amplifying information. Thus, a single form may appear to multiple work lists, for multiple people, as it transitions between statuses.

Implementing this requirement in QBO is best done by:

* Create a series of custom statuses for the task, representing the possible ‘flow’ of the task
  * e.g. Processor Review, Supervisor Review, Manager Review, Rejected, Accepted
* Create a series of state transitions, representing what role is allowed to transition from one status to the next
  * Processor Review => Supervisor Review // submit for approval
  * Processor Review => Rejected // anyone can reject a task
  * Supervisor Review => Processor Review // supervisors can kick a task back to a processors
  * Supervisor Review => Manager Review // supervisors can submit a task for manager approval, but processors cannot
  * Supervisor Review => Rejected // anyone can reject a task
  * Manager Review => Accepted // only managers can accept
  * Manager Review => Rejected // anyone can reject a task
  * Manager Review => Supervisor Review // managers can kick a task back to supervisors
* Adding a call to `RenderStatusButtons` template
  * This will render ‘save’ buttons labelled for each transition currently allowed, based on the current status and the user’s role

When an Import Form record is updated, QBO will:

* Raise an error if the transition is not allowed (e.g. Process Review => Approved)
* Complete any Smart Worklist Members bound to the task matching the old status
* Insert a new Smart Worklist Member bound to the task matching the new status