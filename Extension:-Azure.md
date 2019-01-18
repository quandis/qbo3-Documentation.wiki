Quandis has implemented a suite of Azure-based plugins:

|Plugin|Description|
|-|-|
|qbo.Attachment.Azure|IFileObject implementation using [Azure Blob Storage](https://docs.microsoft.com/en-us/azure/storage/).|
|qbo.Encryption.Azure|IEncryptionKey implementation using [Azure Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/key-vault-whatis).|
|qbo.Queue.Azure|IQueue implementation using [Azure Service Bus](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview).|
|qbo.Security.Azure|Support federated authentication via [Azure Active Directory](https://docs.microsoft.com/en-us/azure/active-directory/).|
|qbo.Service.Azure|IService implementation enables invoking [Azure Functions](https://docs.microsoft.com/en-us/azure/azure-functions/functions-overview).|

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