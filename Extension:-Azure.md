Quandis has implemented a suite of Azure-based plugins:

|Plugin|Description|
|-|-|
|qbo.Attachment.Azure|IFileObject implementation using [Azure Blob Storage](https://docs.microsoft.com/en-us/azure/storage/).|
|qbo.Encryption.Azure|IEncryptionKey implementation using [Azure Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/key-vault-whatis).|
|qbo.Queue.Azure|IQueue implementation using [Azure Service Bus](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview).|
|qbo.Security.Azure|Support federated authentication via [Azure Active Directory](https://docs.microsoft.com/en-us/azure/active-directory/).|
|qbo.Service.Azure|IService implementation enables invoking [Azure Functions](https://docs.microsoft.com/en-us/azure/azure-functions/functions-overview).|

## qbo.Attachment.Azure

The qbo.Attachment.Azure plugin implements QBO's `IFileObject` interface for Azure's Storage `AppendBlob`s. Each qbo instance (DEV, UAT, PROD) should have a dedicated storage resource created. For example, the `devqbo.acme.com` qbo instance used credentials to access a Storage resource named `devqbo`. 

### Attachment Configuration Details

Configuration details include:

- A `FileObject` entry:
  - `Name`: `Azure`
  - `Uri`: `https://samplebucket.core.windows.net`
  - `Type`: `qbo.Attachment.Azure.BlobStorage, qbo.Attachment.Azure`
- A credential entry:
  - `Uri`: `https://samplebucket.core.windows.net`
  - `Username`: `devqbo`
  - `Password:` {`AccessKey` from the configured storage account}

Microsoft's `CloudBlobClient` requires a connection string in the following format:

```
DefaultEndpointsProtocol=https;AccountName={user name};AccountKey={access key};EndpointSuffix=core.windows.net
```

The `qbo.Attachment.Azure.BlobStorage` class will populate this connection string by substituting the credential's user name and password associated with the `FileObject` entry. One can have an unlimited number of Azure storage accounts configured from a single QBO instance, so QBO can read and write files with external partners using Azure storage (or S3, or Dropbox, etc.).

Relevant application settings include:

- `qbo.Attachment.Properties.Settings`
  - `DefaultFileObject`: Azure
  - `AppendFileObject`: Azure
  - `ScratchpadFileObject`: Azure
- `qbo.Attachment.Azure.Properties.Settings`
  - Endpoint: `DefaultEndpointsProtocol=https;AccountName={user name};AccountKey={access key};EndpointSuffix=core.windows.net`

### Sample Azure Storage Configuration

``` xml
<ImportCollection>
  <ConfigurationEntryCollection>
    <ConfigurationEntryItem>
      <ConfigurationEntry>Azure Blob Storage</ConfigurationEntry>
      <Source>FileObject.config</Source>
      <ConfigurationType>qbo.Attachment.Configuration.FileObjectCollection</ConfigurationType>
      <ConfigurationKey>LocalFile</ConfigurationKey>
      <ConfigurationXml>
        <FileObject Name="Azure" Uri="https://samplebucket.core.windows.net" Type="qbo.Attachment.Azure.BlobStorage, qbo.Attachment.Azure" Compression="False" />
      </ConfigurationXml>
    </ConfigurationEntryItem>
    <ConfigurationEntryItem>
      <ConfigurationEntry>Azure Blob Credential</ConfigurationEntry>
      <Source>Credential.config</Source>
      <ConfigurationType>qbo.Application.Configuration.CredentialCollection</ConfigurationType>
      <ConfigurationKey>Google SMTP</ConfigurationKey>
      <ConfigurationXml>
        <Credential Name="AzureBlob" UriPrefix="https://samplebucket.core.windows.net" AuthType="Basic" Username="{your user name}" Password="{your access key}" />
      </ConfigurationXml>
    </ConfigurationEntryItem>
  </ConfigurationEntryCollection>

  <SystemDefaultCollection>
    <SystemDefaultItem>
      <SystemDefault>qbo.Attachment.Properties.Settings.DefaultFileObject</SystemDefault>
      <Value>Azure</Value>
    </SystemDefaultItem>
    <SystemDefaultItem>
      <SystemDefault>qbo.Attachment.Properties.Settings.AppendFileObject</SystemDefault>
      <Value>Azure</Value>
    </SystemDefaultItem>
    <SystemDefaultItem>
      <SystemDefault>qbo.Attachment.Properties.Settings.ScratchpadFileObject</SystemDefault>
      <Value>Azure</Value>
    </SystemDefaultItem>
  </SystemDefaultCollection>
</ImportCollection>
```

## qbo.Queue.Azure

The `qbo.Queue.Azure` plugin implements QBO's `IQueue` interface for Azure's ServiceBus. Each ServiceMac QBO instance (DEV, UAT, PROD) should have a dedicated ServiceBus namespace created. For example, the `devqbo.api.servicemacusa.com` QBO instance used credentials to access a ServiceBus Namespace called `qbodev-servicebus`. 
 
### Queue Configuration
 
- Application Settings: `qbo.Queue.Azure.Properties.Settings`
  - `AzureSubscriptionID`
  - `AzureResourceGroup`
  - `AzureTenantID`
- Credentials
  - `ServiceBusManager`: used to create and manage queues
  - `ServiceBusUser`: used to send and receive messages
- Queues: `DefaultQueue` and `SystemMaintenance` queues
  - The Uri of a queue shall be formatted as: `{namespace}/{Queue}`
  - E.g. `qbodev-servicebus/DefaultQueue`
  - E.g. `qbodev-servicebus/SystemMaintenance`

The use of application settings to config-drive some variables for the `qbo.Queue.Azure` plugin limits the plugin to accessing **just one Azure tenant** from a given qbo environment. Should other organizations wish to share Azure ServiceBus queues with qbo, they will need to be granted access to the `ServiceBus` namespace created under the `AzureTenantID` configured for the qbo environment.
 
> Topics enable a pub/sub model over a queue. To use topics, the `ServiceBus` namespace must use the Standard pricing tier.

### Queue Configuration Steps

Configure a qbo environment as follows:

- Design > Configuration > Queuing
  - DefaultQueue
  - SystemMaintenance
- Design > Configuration > Config Entries
  - Credential entries `AzureServiceBus/Manager` and `AzureServiceBus/User`
- Security > Roles > Administrator, Defaults tab
  - qbo.Queue.Azure.Properties.Settings.AzureSubscriptionID
  - qbo.Queue.Azure.Properties.Settings.AzureResourceGroup
  - qbo.Queue.Azure.Properties.Settings.AzureTenantID

### Pushing qbo Compliant Messages to `ServiceBus`

The qbo `QueueService` is designed to process QBO method signatures from a queue. An example method signature is:

``` 
Message/Send?ToAddress=jdoe@acme.com&Subject=Hello World&BodyText=Foo Bar
```
 
To create such as message to `ServiceBus` from third party code (C#):

``` Csharp
var message = new BrokeredMessage($"Message/Send");
message.ContentType = "application/text";
message.Label = "My Sample Label";
message.MessageId = Guid.NewGuid().ToString();
message.Properties.Add("ToAddress", "jdoe@acme.com");
message.Properties.Add("Subject", "Hello World");
message.Properties.Add("BodyText", "Foo Bar");
message.Properties.Add("X-User", "some.processor@servicemacusa.com");
```

Microsoft provides [examples of sending such a message](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-quickstart-powershell#send-messages) to a `ServiceBus` queue.

### Topics vs. Event Grid

Azure offers three pub/sub services: ServiceBus Topics, EventGrid, and EventHub. Comparing the three, most qbo clients are likely to find Topics the most useful:
 
- Topics support larger messages, enabling messages to contain all the necessary data for subscribers to act (reducing overall network chatter)
- De-duplication is likely to have significant use cases (particularly in payment processing)

However, subscribers need to leverage either a native Microsoft ServiceBus client, or an AMQP client - this may be a challenge for some third party providers. It's easy to write a proxy using Azure Automation or a QBO monitoring method.

With that said, there's no reason Event Grid (or EventHub) cannot be used where appropriate - status notifications without detailed supporting data.

## qbo.Security.Azure

The `qbo.Security.Azure` plugin assembly provides a new endpoint (`/Security/Azure.ashx`) and logic to allow users to authenticate and log in to QBO by signing in to their specified Azure Active Directory tenant.

### Azure Active Directory Setup

1. Log in to Azure Portal.
2. Open the Azure Active Directory tab.
3. Select App registrations.
4. Hit 'New application registration'
5. Enter an application name.
6. As the sign on URL, add the application's sign on URL to hit the new endpoint; e.g.

``` http
https://acme.quandis.net/Security/Azure.ashx/Authenticate
```

7. Click create.
8. The summary screen should be displayed. Make note of the Application ID (otherwise known as Client ID) to use in later steps.
9. Navigate to Settings > Reply URLs, and ensure that the value used for the sign on URL is present.

### Plugin Setup

1. Include `Azure.Targets` in your build script, and ensure the `qbo.Security.Azure` assembly is built and deployed.
2. Create new `SystemDefault` rows for:
  - `qbo.Security.Azure.Properties.Settings.AzureTenantID`: the AD Tenant ID to use, and 
  - `qbo.Security.Azure.Properties.Settings.AzureClientID`: the client ID of the application's registration (see above)
3. Modify `web.config` to allow anonymous access to `Azure.ashx`, similar to the entry for `Security/Login.ashx`:

```xml
<location path="Security/Azure.ashx">
  <system.web>
    <authorization>
      <allow users="?" />
    </authorization>
  </system.web>
</location>
```

### Login Button Setup

The functionality is designed to be invoked using a new button on the login page. The theme.Servicemac solution has an example with its override of theme.xslt. The button needs to point to `Security/Azure.ashx/Authenticate` which is the entry point for users to authenticate with Azure Active Directory:

``` xml
<a href="Security/Azure.ashx/Authenticate">
  <img src="https://docs.microsoft.com/en-us/azure/active-directory/develop/media/howto-add-branding-in-azure-ad-apps/ms-symbollockup_signin_light.png" height="41" width="215" />
</a>
```

## qbo.Encryption.Azure

The `qbo.Encryption.Azure` plugin enables QBO to use Azure KeyVault to manage encryption keys.

### KeyVault Setup

From the Azure Portal:

1. Create a new resource
2. Select Key Vault
3. Fill out desired details and Create

### Create a key to be used with IEncryptionKey

1. Navigate to the Key Vault that was created
2. Select Keys
3. Click Generate/Import
4. Ensure Generate is selected on the drop down, RSA Key Type is selected, and other details are filled out
5. Click Create
6. Select your new key, click the current version and find the field Key Identifier. 

This string is how we will be able to reference the key in code

### Configuring Azure connectivity

To take advantage of managed identities for Azure resources, make [default Azure credentials available]((https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/overview)) to the virtual machine QBO is running one:

1. Select Identity when viewing the resource
2. Click System Assigned
3. Switch Status to on.

### Add Access policy on the Key Vault

Next, give permissions to our VM/Application

1. Select Access policies on the resource, and choose Add New
1. Select principal, type in the name of the VM resource, and select it
1. Ensure the desired permissions are selected. For `qbo.Encryption.Azure` purposes we need `Decrypt` and `Get` under **Key Permissions**.
1. **Do not** change Authorized application (leave it as None selected). Click OK.
1. The access policy should now be shown in the list.
1. Click Save

### Configure QBO

Now we need to set up the website to use `qbo.Encryption.Azure` with our new Key in the Key Vault.

**EncryptionKeys.Config**

Using EncryptionKeys.Base.Config, create a new EncryptionKeys.Config by adding a new child of Keys as

`
<EncryptionKey Name="Unique Key Name" KeyUri="Complete url to new key" Type=" 'Class, assembly' like: qbo.Encryption.Azure.KvEncryptionKey, qbo.Encryption.Azure">
`

#### `SystemDefault` configuration

Create a system default to override `qbo.Application.Properties.Settings.Default.DefaultEncryptionKey` and set it to the unique key name of the new `EncryptionKey` in `EncryptionKeys.Config`.

#### Verification

When the previous steps have been taken on an environment, credentials should now be making use of your new `EncryptionKey`. When the application uses its credentials, it will recognize we have an `EncryptionKey` set up and make use of it.