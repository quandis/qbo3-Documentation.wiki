The Workflow module handles the coordinate of activity in a system, executing of a flow chart of steps. Power users implement a flow chart as a `DecisionTemplate`, after which individual workflows can be created based on the template for specific work. Real-world examples of workflows implemented include:

* Foreclosure timeline tracking used by Freddie Mac
* Foreclosure management used by trustees (including generation of NOD/NOS, pub and post integrations, mailings, etc.)
* Equity analysis for both senior and subordinate mortgages (including pulling AVMs, credit reports, and property inspection data)
* Loan Modification analysis and execution (including servicing system integration to execute term changes)
* Short sale processing
* Bankruptcy processing
* Debt collections (credit card, auto) processing

## What Can a Workflow Do?

A workflow can orchestrate the executing anything QBO can do. When creating a workflow, many power users start with a flow chart representing their current workflows. Given a flow chart, a rule of thumb is:

* Each flow chart is a "Decision Template"
* Each shape on the flow chart is a "Step" in the workflow
* Each line on the flow chart is a "Dependency" in the workflow

Workflow steps are powerful. Examples includes:

* Creating a task: tasks are human-based steps, and cause users to be assigned to complete them
* Generate a document: mail merge a document, and deliver the document to imaging, a print vendor, or a third party
* If/Then statement: evaluate data to arrive at a true or false condition, on which other steps can depend
* Polling step: cause the workflow to wait for some data condition
* Launch a workflow: one workflow can launch a child workflow, and wait for the child to complete
* Step: catch-all functionality to call any QBO method signature

