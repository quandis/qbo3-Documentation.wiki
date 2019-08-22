The Message module provides for:

* Adding messages to any object within QBO
* Outbound email processing (SMTP integration)
* Outbound texting (SMS)
* Inbound email processing (POP3 and IMAP)
* Inheritance-based inboxes
* Templates (canned messages)

The Message module comprises the following classes:

|Class|Description|
|--|--|
|Message|A single, note, email, or SMS text message.|
|MessageTemplate|Template table that determines the behavior of Messages. Implements canned messages.|
|MessageRecipient|A recipient of a message, such as an email address.|

Interfaces offered by the Message module include:

|Interface|Description|
|--|--|
|IMailOutbound|Contract for sending messages (email, SMS).|
|IMailInbound|Contract for receiving messages (email via POP3 or IMAP).|
|IMailProcess|Contract for processing (parsing) messages received via an `IMailInbound` plugin.|

## Templates: Canned Messages

Message Templates allow you to create "canned" or "mail merged" messages.  For example:

```
-- Create a template ('canned message') that applies to a Contact; form elements have newlines for readability
POST MessageTemplate/Save
MessageTemplate=Welcome Email
&Subject=Welcome {FirstName}!
&Object=Contact
&BodyHTML=<p>We're glad you're interested in our products!</p>

-- Create a new Contact
POST Contact/Save
FirstName=Alice&LastName=Anderson&Email=alice@me.com

-- Send Alice a welcome email
POST Message/Save
Object=Contact&ObjectID=1&Template=Welcome Email
```

> Note: The Subject and Body may use "mail merge" fields by using curly braces around a field name (e.g. {FirstName}
The fields available are determined by the object the message applies to (in this case, a Contact).

You may also pre-determine the `To`, `Cc` and `Bcc` recipients:

Three examples of recipients:

|Type|Value|Behavior|
|-|-|-|
|Email|`sales@quandis.com`|This is a 'hard coded' recipient; a copy of this message will always go to `sales@quandis.com`.|
|XPath|`//Email`|Similar to the use of curly braces, it leverages any field that is part of the object the message applies to.|
|Method|`Contact/ListWhere`|Runs a query to fetch all contacts for the organization the message applies to, and includes each one as a message recipient.|

## Outbound Email

QBO sends outbound email via one or more providers, such as `SMTP` or Amazon's `SES`. 

### SMTP Email Configuration

In the example below, we configure QBO to [send email via Gmail](https://support.google.com/a/answer/176600?hl=en) by creating:

1. A `MailOutbound.config` entry referencing QBO's `qbo.Message.Providers.Smtp` provider, and
2. A `Credential` entry providing QBO the Gmail credentials to use when sending email.

``` xml
<ConfigurationEntryCollection>
  <ConfigurationEntryItem>
    <ConfigurationEntry>MailOutbound.config/Google</ConfigurationEntry>
    <Source>MailOutbound.config</Source>
    <ConfigurationType>qbo.Message.Configuration.MailOutboundCollection</ConfigurationType>
    <ConfigurationKey>Google</ConfigurationKey>
    <ConfigurationXml>
      <MailOutbound Name="Google" Host="smtp.gmail.com" Port="587" EnableSsl="true" Type="qbo.Message.Providers.Smtp, qbo.Message"/>
    </ConfigurationXml>
  </ConfigurationEntryItem>
  <ConfigurationEntryItem>
    <ConfigurationEntry>Google SMTP</ConfigurationEntry>
    <Source>Credential.config</Source>
    <ConfigurationType>qbo.Application.Configuration.CredentialCollection</ConfigurationType>
    <ConfigurationKey>Google SMTP</ConfigurationKey>
    <ConfigurationXml>
      <Credential Name="GoogleSMTP" UriPrefix="smtp://smtp.gmail.com" AuthType="Basic" Username="{your user name}" Password="{your password}" />
    </ConfigurationXml>
  </ConfigurationEntryItem>
</ConfigurationEntryCollection>
```

## Inbound Email Processing

The Message module can be configured to monitor email accounts, and import emails sent to these accounts as messages and attachments. Configuration includes:

* Creating MailInbound configuration entries to identify email accounts to monitor, and define how to deal with emails found in these accounts.
* Create statements used to bind a `Message` created from an email to a parent object, usually based on the email subject.
* Leverage an IMailInbound plugin (current `qbo.Message.Rebex`) to handle processing of emails over using POP3 or IMAP.

Once configured, the `Message/Receive` method signature will iterates through each configured email account, and calls the underlying code to process the email inbox.

### Binding Statements

The key to effective email processing is figuring out what object to attach the Messages or Attachments to. This is done by leveraging either standard or custom statements. Typically, a `SmartSearch` is performed based on the email subject line, and the highest weighted match is chosen as the `Object/ID` for the message. If no match is found, the `Message` can be attached to a "default" object to act as a global inbox.

Assume a client named Acme Loan Servicing uses is loan-centric QBO installation (that is, most users spend their day working from `Loan/Summary`). They may set up an email address loans@acme.org, and provide Quandis with the credentials to access that email account. The standard `Message/BindBySubject` statement can be used to bind an email to a Loan by scanning the subject line for either a Loan number or a Property Address. 

If Acme starts doing a lot of title work (that is, some of their users start working from `Title/Summary` in addition to `Loan/Summary`), they have two options to determine whether messages get routed to a `Loan` vs. a `Title`:

* They can extend the BindBySubject statement to Smart Search on Title rows as well as Loan rows, or
* They can create another email account (titles@amce.org), and configure that account to use a different statement (BindTitleBySubject)

The later method is preferred, as it is easier to resolve conflicts between matching identifiers.

### MailInbound configuration

The configuration for inbound mail for the above scenario might look like this:

```
<MailInbound>
 <Accounts>
   <Account Name="Loans" MessageStatement="BindBySubject" Host="pop.gmail.com" Port="995" Account="loans@acme.org" Password="myLoanPassword" Type="qbo.Message.Rebex.Pop, qbo.Message.Rebex"/>
   <Account Name="Titles" MessageStatement="BindTitleBySubject" Host="pop.gmail.com" Port="995" Account="titles@acme.org" Password="myTitlePassword" Type="qbo.Message.Rebex.Pop, qbo.Message.Rebex" />
 </Accounts>
</MailInbound>
```

Specific properties of an `Account` include:

|Property|Required|Description|
|--|--|--|
|Name|Yes|A unique name representing the account.|
|Type|Yes|System type of the class that will process the account (e.g. qbo.Message.Rebex.Pop).|
|Host|Yes|Host name of the email server (e.g. pop.gmail.com)|
|Account|Yes|Email account to access (e.g. loan@acme.org).|
|Password|Yes|Email account password.|
|Timeout|No|Timeout setting when connecting to the email server.|
|Port|Yes|Port to use when access email server|
|EnableSsl|No|Whether to use SSL when communicating with the email server. Defaults to `true`.|
|Permission|No|If set, the From email address must be an active user, and have permissions to this function (e.g. `MessageInsert`)|
|BindAttachmentsToMessage|No|If true, any attachments will be bound to the Message; otherwise to the Message's parent. Defaults to `false`.|
|MessageStatement|No|Determines the Statement in the Message.config file to use to determine message binding. Defaults to `Message/BindBySubject`.|

## Inbox: Individuals and Groups

### Use case: Require a Read Receipt from a User

One can create a `MessageRecipient`, with the `ReadRequired` bit set to true. This will cause a message to appear in the individual's inbox, with a visual indication that they must read the message. When the user views the message, the system will mark the `MessageRecipient.ReadDate`, providing an audit trail proving the user read the message.

### Use case: Require a Read Receipt from a Department

QBO systems are used to coordinate work across multiple organizations. Frequently, a client requires that someone within a vendor's organization acknowledges receipt of a message, but they do not care who. In this case, a `MessageRecipient` targeting a `Group` can be created, and **any member of the group** can mark the message as read. After one member of the group acknowledges the message as read, it is considered read by the entire group; other users reading it makes no technical difference.

```
-- Require anyone from a specific company (OrganizationID 15) to acknowledge MessageID 13
MessageRecipient/Save?MessageID=13&RecipientObject=Organization&RecipientObjectID=15

-- Require anyone from a department (CollectionID 3) to acknowledge MessageID 13
MessageRecipient/Save?MessageID=13&RecipientObject=Collection&RecipientObjectID=3

-- Require anyone from a brokerage (BrokerID 2) to acknowledge MessageID 13
MessageRecipient/Save?MessageID=13&RecipientObject=Broker&RecipientObjectID=2

```

### Use case: Require a Read Receipt from all members of a System Role.

In some cases, one wishes every single member of a group to explicitly acknowledge receipt of a message. In this case, one would add a `MessageRecipient` row for each user that is a member of the group. For example, one may require all Brokers to acknowledge a change to terms of service. If there are 12000 brokers in the system, this implies the creation of 12000 `MessageRecipient` rows, each tracking it's own Read date, rather than a single `MessageRecipient` row targeting the `Broker` role.

## Texting (SMS)

Standard QBO installations include a plugin that implements the `IMailOutbound` around [Twilio](https://www.twilio.com/) to provide two-way SMS. 

This can be invoked via:

```
Message/Send?Subject=Hello World!&To=9494689534@twilio.com&Provider=SMS
```

> Note: that the Message module requires that From, To, Cc, and Bcc address be formatted as email addresses. The Twilio plugin simply strips the phone from from the front of the email address.

Similarly, you can SMS any Twilio number that posts messages to `Message/Twilio.ashx/SMSReceive`, and a `Message` will be added to the `Message` table containing the SMS message.

### SMS Configuration

To SMS-enable a QBO 3 system via Twilio:

* Create an account on Twilio
  * Configure at least one number to post messages to `Message/Twilio.ashx/SMSReceive`
* From the QBO 3 system:
  * create a `MailOutbound` configuration entry pointing to `Twilio` (example below)
  * create a `Credential` using the Twilio `AccountSid` and `AuthToken`

Sample MailOutbound.config entry:

```
-- Sample MailOutbound configuration entry
<MailOutbound Name="SMS" Host="https://api.twilio.com/2010-04-01/+14242171014" EnableSsl="true" Type="qbo.Message.Twilio.SMS, qbo.Message.Twilio"/>

-- Sample Credential configuration entry
<Credential UriPrefix="https://api.twilio.com/2010-04-01" AuthType="Basic" Username="AC7612***" Password="732***"/>
```

> Note: The Twilio phone number should appear to the right of the main API Url in the Twilio interface. The main API Url will change if Twilio rolls out updates; this is data-driven in `qbo.Message.Twilio.Settings.APIUrl`.
Sample Credential.config entry:

### Use Cases

Use cases for SMS integration include:

* Two-factor authentication with the qbo.Security module
* Sending an SMS to real estate brokers when a BPO is available for acceptance
* Notifying a borrower that a Loan Modification or Short Sale status has changed
* Notifying a client's IT resources when an import routine has been completed

## Application Settings

Application settings are standard settings built into a class that can be overridden by a configuration file. 

These settings can be maintained from Design > Configuration > Installed Modules > Message > Settings.

|Setting|Default|Description|
|--|--|--|
|EmailCss|email.css|This is a comma-seperated list of css files to include as inline styles for outbound emails. Many web-based email clients (including Gmail) strip links to external css files. The `Message/Send` method signature will build the body of an email including inline css read from external .css files.  This allows a developer to maintain source-controlled .css files for email styling, while leveraging inline styles supported by web email clients.|
|EmailDefaultBody|(No body specified)|This is the text to use for the body of an email if no body is specified.|
|EmailDefaultFromAddress|no-reply@quandis.com|This is the from address to use, if not otherwise specified.|
|EmailDefaultFromName|Quandis Business Objects|This is the from name to use, if not otherwise specified.|
|EmailDefaultSubject|(No subject specified)|This is the default subject to use, if not otherwise specified.|
