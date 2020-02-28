## Introduction

`qbo3.Twilio` is a plugin that allows users to:

* Create Twilio Voice Calls with any parameter available in Twilio Call Resource creation.
* Retrieve the details of a Twilio Call Resource.
* Optionally save the details of a call to a QBO Message object when creating or retrieving Call Resources.
* Save faxes sent to Twilio fax numbers as Attachments.

## Setup

### Twilio Account Credential

In order to work with this service, you must save a QBO Credential for `https://api.twilio.com/2010-04-01`, using your 
Twilio account's `KeySID` and `KeySecret`, otherwise the service methods will error.

1. From the `Design` drop down, navigate to `Configuration`.

![Twilio Design Configuration](https://github.com/quandis/qbo3-Documentation/blob/master/images/Twilio.DesignConfiguration.png?raw=true)

2. Click the `Config Entries` tab on the left.

![Twilio Config Entries](https://github.com/quandis/qbo3-Documentation/blob/master/images/Twilio.ConfigEntries.png?raw=true)

3. Click on `qbo.Application.Configuration.CredentialCollection` to populate the main panel with a list of the credentials presently in the system (credential meta-data viewable only). You may also delete them here.

![Twilio Credential Collection](https://github.com/quandis/qbo3-Documentation/blob/master/images/Twilio.CredentialCollection.png?raw=true)

4. To add a new credential, from the main panel, hit the `+` button, and select New Credential.

![Twilio Add Credential](https://github.com/quandis/qbo3-Documentation/blob/master/images/Twilio.AddCredential.png?raw=true)

5. Enter the following and hit `Save`:

* Name: Friendly name for your credential.
* Uri Prefix: The value for the plugin setting `APIUrl` defaulted to `https://api.twilio.com/2010-04-01`.
* Username: Your AccountSID/KeySID from Twilio.
* Password: Your Password/KeySecret from Twilio.

![Twilio Credential Values](https://github.com/quandis/qbo3-Documentation/blob/master/images/Twilio.CredentialValues.png?raw=true)

The credential will now be in the system, and `TwilioService` will now make use of it in its service methods.

### Receiving Faxes

In order to receive faxes redirected from your Twilio fax number with `ReceiveFax`, you must configure your QBO environment properly in a few different areas.

1. You must allow Twilio's automation to access the QBO environment using Basic Authentication.  You can do this by adding the `TwilioProxy` user-agent prefix to the `qbo.Security.Properties.Settings.BasicAuthenticationUserAgents` setting, using the bottom most panel on any `Security` module `/Config` page. E.g. `Gecko/ /21.0;Amazon Simple Notification Service Agent;LogicMonitor;LLC;TwilioProxy`
>Be careful not to leave a trailing `;` character in this setting.

2. Installing the `qbo3.Twilio` plugin normally includes a `Person` user named `TwilioCallback@quandis.com` to act as the user for Twilio's automation. This `Person` also comes tied to a `Role` named `TwilioCallback` with basic permissions to process faxes. Give this user a password by determining the PersonID assigned to `TwilioCallback@quandis.com` and calling `.../Security/Person.ashx/SetPassword?PersonID={PersonID Here}&Password={xyz}`. Save this password for later steps.
> You may discover the PersonID of `TwilioCallback@quandis.com` by hovering your cursor over the account in the main User Accounts page and looking at what url it points to.  Ensure that your password is URL encoded if it contains any special characters.

3. Your Twilio account must contain a fax number, that is configured to run a TwiML Bin script when `A FAX COMES IN`.  Create a TwiML Bin that redirects incoming faxes as a POST request to the `Message/Twilio.ashx/ReceiveFax` endpoint of your QBO system.  Include the `TwilioCallback@quandis.com` user and the password previously set with `SetPassword` as embedded Basic Authentication credentials in the `action` URL.  Ensure that `mediaType` is set to `application/pdf`.  You may optionally set `storeMedia` to `false` if you don't want to save copies of the fax in your Twilio account.
> Ensure the embedded Basic Authentication credential contains URL Encoded values, in the format of `https://{Username}:{Password}qbowebsite.quandis.net/Message/Twilio.ashx/ReceiveFax`.

Example TwiML Bin configured correctly to forward faxes to QBO:
```
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Receive mediaType="application/pdf" storeMedia="false" action="https://TwilioCallback%40Quandis.com:ABC123%24@devqmp.quandis.net/Message/Twilio.ashx/ReceiveFax"/>
</Response>
```

## TwilioCreateCall

You can make use of most parameters available to creating a Call Resource, as defined in the Twilio documentation here:

https://www.twilio.com/docs/voice/api/call-resource#create-a-call-resource

>Important: Ensure you click C# in the code example in order to get the correct version of the names of the parameters in the main page. These parameters all start with lowercase, where the usual QBO standard is to start with uppercase, which may make it easier to distinguish between the two.

In order to include these parameters to the TwilioCreateCall IService, besides a few exceptions, pass in the parameter to `TwilioCreateCall` by how the 
parameter is named in the Twilio documentation above with the desired value. 

Be sure to make note of what is required, and what is optional in the documentation, however to summarize: 

_The 'to' and 'from' parameters are always required._

_One of 'twimlBin' (extra parameter we offer), 'applicationSid', 'twimlUrl' (or url from documentation), or 'twiml' parameters is required._
> If more than one of these are provided, the first one found is used and the rest are ignored, in this order.

### Parameter Notes:

__twimlBin:__

This is an extra parameter that `TwilioCreateCall` offers, that allows you to simply provide the SID for a TwimlBin, as opposed to the full `twimlUrl`.

__twimlUrl(url):__

Please use `twimlUrl` in place of `url` to define the url where a twiml file can be retrieved.

If calling the service from a brower URL bar or other web request, ensure you URL encode the address so that it passes to the service correctly.

__pathAccountSid / accountSid:__

Do not use this parameter, as it will be ignored.  The Account SID is picked up from the credential used.

### Passing Custom Parameters:

__SIP Parameters / Headers:__

When the `to` parameter is defined as a SIP address, you can define extra SIP headers to be passed when connecting to the SIP address by appending a query string after the address.
```
sip:bob@example.com?displayName=Alice&customerID=375d1d60-083b-404d&selectedProductID=87144192-73e2-45a6
```

__Template TwiML Bins:__

When using `twimlBin`, or `twimlUrl` defined as a TwiML Bin, you may pass in extra parameters to the `TwilioCreateCall` service, where extra parameters will be appended to the `twimlUrl` address as a query string, effectively allowing the usage of 'template' TwiML Bins to substitute these parameters in the TwiML.
```
.../Message/Message.ashx/TwilioCreateCall?to=9491112222&from=9492223333&twimlBin=2FEH84af16f2e2655ec3490e91a2994235a5&CustomParameter=12345&CustomParameterTwo=XYZ
```

__statusCallbackEvent / recordingStatusCallbackEvent__

For `statusCallbackEvent` and `recordingStatusCallbackEvent`, you may pass multiple values using a comma-delimited list without spaces.
```
...statusCallbackEvent=initiated,answered
```

## TwilioGetCallDetails

The only parameter used for this service, a Call Resource SID, is as follows.

__sid:__

The SID of the Call Resource to retrieve. This will be stored in the `Message.Message` property in QBO if you choose to save Message objects.

## ReceiveFax

You may receive faxes and save them as `Attachment` objects by pointing a Twilio fax number to send faxes to `ReceiveFax` after the setup described earlier in this page is completed.

There are a number of `qbo3.Twilio` Settings that you may alter in order to adjust the behavior when receiving a fax.

__IncomingFaxTemplate:__

You may provide a name of an `AttachmentTemplate` here to assign as the parent of new saved fax `Attachment` objects.

__IncomingFaxPathURL:__

You may change the default `PathURL` value given to new fax `Attachment` objects, which defaults to `TwilioFaxes/{FileName}`. Using `{FileName}` is recommended in order to ensure `PathURL` values are unique.

__IncomingFaxMethodSignature__:

You may provide a standard QBO method signature here, in the form of `Module/Method?Paramters=SomeValue`. Utilizing `{AttachmentID}` is recommended to utilize the new fax `Attachment`.  For example, if you wanted to launch a Workflow with each incoming fax, you could define this as `Decision/Save?Template=Process Twilio Fax&Object=Attachment&ObjectID={AttachmentID}`. The `TwilioCallback` role must either have all permissions for this method, or simply the permissions to queue the method into an elevated security/administrator queue.

__IncomingFaxQueue__:

If `IncomingFaxMethodSignature` is defined, you may specify which queue to use here. If not defined, the default qbo queue will be used instead.  You may specify an administrator queue here, but ensure the `TwilioCallback` role has permissions to push items to this queue.

## Shared Parameters

### Message Saving

You can choose to save QBO Message objects for `Call` services by using the parameters that follow.

An XML representation will be saved as the `BodyText` property, the Call Resource's SID will be saved under the label property `Message`, and finally, the `status` of the Call Resource will be saved as the Message's `Status`.

If a Message object already exists with a particular Call Resource's SID, the Message found will be updated as opposed to a new Message being created.

__MessageSave:__

Whether or not to save Message Objects. If this value is false, the rest of the Message parameters are ignored.

__MessageParentObject:__

The parent object type name to save the Message with.

__MessageParentObjectID:__

The ID of the parent object to save the Message with.

__MessageTemplate:__

The name of the MessageTemplate to bind the Message to.