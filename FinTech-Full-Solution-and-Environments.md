# Updating FinTech Full

* Open qbo3.FinTech.Full solution and pull any pending commits.
* Open 'Manage NuGet Packages for Solution...'
* Change the package source to qbo3.Build
* Click 'Incude prerelease'
* Navigate to the Updates tab
* Type in 'qbo3'
* Select all packages to update, and hit 'update'
* If asked to overwrite a file, select no.
* Ensure that packages pulled did not modify Web.config in any odd way.
* Ensure that the NuGet update process did not modify the project files in an odd way, such as including private package references.
* Commit your changes. A build will trigger to both create a new qbo3.FinTech.Full NuGet, and FinTech Full artifacts for DevOps releases.

You may now use any release definitions that depend on FinTech Full's built artifacts.

# Setup Packages
(Work in progress.)

_Given the following:_

* Deployments should always clean and rebuild.
* XML files are being included in deploys.
* Entity View should always be rebuilt after an app+database deploy.
* Setup packages should in general only be run with a new environment. 

_Then, initializing a new Fintech Full enviornment consists of:_

1) Run Setup.QueueInitialize.xml in order to get the base Queuing configuration set.

2) Run future Setup.FirstDeploy.xml (Instead of to-be deprecated Setup.ContinuousIntegration.xml) which will contain:
* Scratchpad FileObject (Static pointed to C:\Windows\Temp)
* Template FileObject (Static pointed to AmazonS3 FileObject)
* AmazonS3 FileObject (Blank URI to be populated)
* [Amazon]SES MailOutbound (Blank Host to be populated)
* DefaultFileObject SystemDefault (Pointed to AmazonS3)

3) At this point, through automation or manual entries, the following should be added/modified:
* SES Credential, filling in MailOutbound SES's Host to match.
* AmazonS3 credential, filling in FileObject AmazonS3's Uri.
* Adding SystemDefault: qbo.Application.Properties.Settings.BaseUrl such as `https://devqmp.quandis.net`

4) Run Setup.Security.xml to set up the Security Queue, associated user, DefaultQueue setting and associated configuration in order to allow for password resets.

5) After these steps are completed, other setup packages for both core functionality and plugins that come with Fintech Full should be ran (The goal is to say run every other setup package, but this is a work in progress).

## Pending Changes

Setup.ContinousIntegration.xml deprecation -> Setup.FirstDeploy.xml
* Scratchpad FileObject (Static pointed to C:\Windows\Temp)
* Template FileObject (Static pointed to AmazonS3 FileObject)
* AmazonS3 FileObject (Blank URI to be populated)
* [Amazon]SES MailOutbound (Blank Host to be populated)
* DefaultFileObject SystemDefault (Pointed to AmazonS3)

Setup.QueueInitialize.xml
* Shift out Specs queue from ContinuousIntegration to Queue Initialize package.

## Fintech Full Package List

|Package|Description|In QMPDEV/UATAPEX|Notes|Keep In FinTech Full / Vetted?|
|-|-|-|-|-|
|ABCPDF|Base services and generators for ABCPDF|x|Original List||
|Amazon.SES|A few Statements and a User for Amazon.SES|x|||
|AsposeWords|AsposeWords generators and file type conversion services|x|Original List||
|Authorize.Net|From plugin installed on FinTech - AuthorizeNet||||
|Contact|Contact ObjectTypes|x|Original List||
|Continuous Integration|Very Important - See other notes.|x|Original List||
|Credit Report|List of ObjectTypes from CreditWeb|x|||
|Deal Room|Filter/Statements from AttachmentWeb - seem to be a specific usecase.||||
|Documents|Attachment.MimeType ObjectTypes|x|Original List||
|Dot Net Zip|Zip Generator and Services.|x|Original List||
|Excel Engine|From plugin installed on FinTech -Aspose It has no content (empty nodes)....||||
|File Object Samples|Filter/Statements from AttachmentWeb 2 scratchpad fileobjects pointing to localhost 1 Template fileobject pointing to 'AmazonS3' like it is named in ContinuousIntegration. DANGEROUS.||||
|Google Map Generator| From plugin installed on FinTech - Google.Report A custom route. I don't know if charts need this.||||
|Google Visualization|From plugin installed on FinTech - Google.Attachment A generator 'MapGenerator'||||
|Import File Templates|Base IFTs for Batch Import, Task Import and XML Import|x|Original List||
|Import Log|Filters for ImportLog.|x|Original List||
|Label|Base Collection - Ad-Hoc Workflows|x|Original List||
|Main Menu - Fintech Full|Basic menu for Fintech Full installations.|x|||
|OCR|From plugin installed on FinTech - GoogleDrive.Attachment 6 OCR Services|x|||
|PDF Form|From plugin installed on FinTech - Attachment.PDF a 'PDFORM generator||||
|Queue Initialize|Very Important - Base queue configs.|x|Original List||
|Rules Matrix|Base ImportEngines, Matrix Lookup Service, and base IFTs for Bulk and Parallel Lookup.|x|Original List||
|Scoring Excel Engine|From plugin installed on FinTech - Score.AsposeCells A HelpItem and Engine 'ExcelEngine'|x|||
|Security|Very Important - Security Queue, related user and configs.|x|Original List||
|SNS Queue Log|From plugin installed on FinTech - Amazon.Message Quite a lot in this package - and a lot have subscriber ids? - 'UAT SCRA Health Check' in some values..||||
|Standard Workflow|ObjectTypes from DecisionWeb|x|||
|Timesheet|An ObjectType from AccountingWeb|x|||
|Twilio|TwilioService Services and SMS Mailoutbound config (with a blank host).|x|||
