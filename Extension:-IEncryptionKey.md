The `IEncryptionKey` interface support [symmetric](https://en.wikipedia.org/wiki/Symmetric-key_algorithm) encryption, typically used to encrypt small strings like passwords. Quandis recommends storing keys in a key management service such as AWS [Key Management Service](https://aws.amazon.com/kms/) or Azure [KeyVault](https://docs.microsoft.com/en-us/azure/key-vault/key-vault-whatis). In each case, the keys are not stored in QBO instances, but accessed as a service, reducing the likelihood of compromised keys.

The `IEncryptionKey` interface requires implementation of:

``` csharp
public interface IEncryptionKey
{
  Task<string> EncryptAsync(string textToEncrypt);
  Task<string> DecryptAsync(string textToDecrypt);
}
```

To use encryption keys configured with QBO:

``` csharp
var encryptionKeyConfiguration = EncryptionKeyConfiguration.Load();
key = encryptionKeyConfiguration.GetEncryptionKey(encryptionKeyConfiguration.DefaultEncryptionKey);
var secret = await key.EncryptAsync("secret"); // returns an encrypted version of the word 'secret'
var clear = await key.DecryptAsync(secret);  // returns 'secret'
```

Keys configured in QBO are configured with a name, such as 'MyUATKey', and may be retrieved by name:

``` csharp
key = encryptionKeyConfiguration.GetEncryptionKey("MyUATKey");
```

If your code simply needs a key, but you don't care which key is used, leverage the `EncryptionKeyConfiguration.DefaultEncryptionKey`, which will use a key specified by the application setting `qbo.Application.Properties.Settings.Default.DefaultEncryptionKey` if defined, otherwise will fetch the first key used.

> Caution: the following steps can result in incorrect decryption:
> * configure a single key in QBO; let's call this **myFirstKey**
> * use code that leverages the `DefaultEncryptionKey`
> * configure a second key in QBO; let's call this **aSecondKey**
> 
> In this scenario, set the `qbo.Application.Properties.Settings.Default.DefaultEncryptionKey = 'myFirstKey'` so that string encrypted before **aSecondKey** was added continue to be decrypted with **myFirstKey**.

## Azure Key Vault Configuration





