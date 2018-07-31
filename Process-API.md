The process module manages business processes, which can share several characteristics:

* It tends to be active for more than a day
* It tends to require workflow(s) to be launched as part of execution
* It can be active simultaneously with other business processes

Process is a generic concept that applies to business processes as diverse as mortgage foreclosures, bankruptcies, insurance claims or health care visits.

The process module is comprised of:

|Class|Description|
|--|--|
|Contract|Manage contractual relationships with organizations that perform work on processes.|
|ContractProduct|Define which ProcessTemplates a contract applied to.|
|Process|Store and track data associated with an instance of a business process.|
|ProcessTemplate|Template the behavior of a process, including creation of workflows, ledgers and scores.|

Key properties of the Process class (and all classes that derive from Process) include:

* **Date Opened**: the date the process was opened
* **Opened Reason**: the reason the process was opened
* **Date Closed**: the date the process was closed
* **Closed Reason**: the reason the process was closed
* **Assigned Person**: user managing the process
* **Assigned Organization**: vendor the process is outsourced to
* **Current Decision**: the workflow launched by the process
* **Current Score**: the score used to measure the ROI of the process
* **Current Ledger**: the ledger being used to track the costs associated with the process

The Process module may be extended with Siblings, which are classes that extend the Process module. For example, the Mortgage module includes Process-based modules including Foreclosure, Bankruptcy, ShortSale, Eviction, BidAtSale, and more.

## Processes and Workflows

When a Process is created, it will create **child objects**, potentially including a [workflow](https://github.com/quandis/qbo3-Documentation/wiki/workflow-api). When defining a **Process Template**, one can pick a **Decision Template** that defines which workflow to launch when the process is created. For more complicated situations, a [matrix](https://github.com/quandis/qbo3-Documentation/wiki/rules-api) can be used to determine which workflow to launch. 

To create a Process:

```
-- Create a Contract Negotiation process for OrganiztaionID 1
Process/Save?Object=Organization&ObjectID=1&Template=Contract Negotiation
-- Generic signature
Process/Save?Object={Parent Class}&ObjectID={Parent ID}&Template={Process Template name}
```

## Restarting a Process

Restarting a process will do the following:

* Cancel the current workflow (`Process.CurrentDecisionI`D)
* Create a new workflow, with the `ActualStart` date specified
* Add a message (subject '{Process} Restarted', with a body 'Foo'), bound to the process

```
Process/Restart?ActualStart=1/1/2017&BodyText=Foo
```

