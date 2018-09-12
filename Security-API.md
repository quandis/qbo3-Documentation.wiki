The Security modules comprise the following classes:

|Class|Description|
|--|--|
|Person|Tracks users of the system. Derives from the [Contact](https://github.com/quandis/qbo3-Documentation/wiki/Contact-Class) class.|
|PersonAccess|Maps Person rows to security groups, such as [Organization](https://github.com/quandis/qbo3-Documentation/wiki/Organization-Class).|
|PersonDefault|Overrides defaults for a Person or Role.|
|SecurityAccess|Enables one-time login to non-users of the system.|
|SystemAddress|Maps the IP addresses or address ranges allow on a Person or System Role basis.|
|SystemDefault|Data driven defaults for the system, such as the site name.|
|SystemFunction|A functional permission of the system, such as MessageInsert or AttachmentDelete.|
|SystemMember|Maps users to roles.|
|SystemPermission|Maps roles to functional permissions.|
|SystemRole|Roles are a group of users, to which permissions are granted.|

### Password Control

Password strength, reuse, and lockout after failed login attempts can be controlled via application and security settings.  See Application Settings below.

#### Password Strength 

Password strength is controlled via the `qbo.Security.PasswordRE` application setting. QBO enforces password strength via regular expressions so that each system can be configured independently. The default regular expression requires a minimum of 6 characters, without any required special characters or uppercase/lowercase mix. 

#### Password Reuse

Company password policies often dictate the frequency with which a user may reuse a password. For example, "the user may not reuse a given password within a 12 month timespan". Password reuse is controlled via the `qbo.Security.PasswordReuseMonths`. The default is NULL, which does not prevent password reuse.

#### Lockout after Failed Login Attempts

If you wish to lock an account out after X number of failed login attempts, this can be configured from:

- Design > Configuration > Application Configuration
- Create a key called `qbo.Security.LockAttempts`, and set the number of failed attempts that should cause a user to be locked out. 

The default is 0, which never locks a user out for failed login attempts. 

### One-Time Access

There are situations where business requirements dictate granting access to a specific record to an entity that may not be a member of the Person table. Examples include:

- Emailing a document to a requesting party
- Enabling the public to view Foreclosure Notices of Default
- Requesting investor approval for a loan modification

In such cases, the `SecurityAccess` table can be configured to provide seamless but highly restricted access to record(s) without the need to set up user credentials.

### System Address: IP-based restrictions

Access for the entire system, or for specific roles or users, can be restricted using the SystemAddress class.

#### Use case: granting administrators access from any IP address   

- Navigate to Security/SystemAddress.ashx
- Under Allowed IPs panel go to options -> Add IP Address
  - for System Address put in % to allow all IPs 
  - for Applies to Role select Adminstrators from the drop down control
  - Ensure that the Exclude checkbox is unchecked

#### Use case: prohibit access from outside the United States 

This might get out of hand since there are several hundred possible class C IP address ranges in the US. But the sample below can get you started.

- Navigate to Security/SystemAddress.ashx
- Under Allowed IPs panel go to options -> Add IP Address
  - for System Address put in 3% to allow all IPs in the 3.* address ranges
  - for Applies to Role leave it as All Roles
  - Ensure that the Exclude checkbox is unchecked
- After clicking save you would need to go back and add other IP blocks to allow access such as:
  - 4% to allow 4.*.*.* address ranges and 5.1.94% to allow 5.1.94.* address ranges

#### Use case: managers may access from IP addresses registered in India 

Similar caveat to the one above.  It is best to find the exact IPs that your team is using and restrict access just to those.
    
- Navigate to Security/SystemAddress.ashx
- Under Allowed IPs panel go to options -> Add IP Address
  - for System Address put in 1.6.% to allow all IPs in the 1.6.* address ranges
  - for Applies to Role select the Manager Role you want to grant access
  - Ensure that the Exclude checkbox is unchecked
- After clicking save you would need to go back and add other IP ranges to allow access such as:
  - 1.7.% to allow 1.7.*.* ranges and 1.22.% to allow 1.22.*.* ranges

#### Use case: someone@mycompany.com may access from IP address 193.169.169.1 

- Navigate to Security/SystemAddress.ashx
- Under Allowed IPs panel go to options -> Add IP Address
  - for System Address put in 193.169.169.1
  - for Person select the Person you want to provide access via the drop down
  - Ensure that the Exclude checkbox is unchecked

### Application Settings
The following application settings (Design > Configuration > Application Settings, or /Config/AppSettings.config) apply to the security module.

General settings:

- `qbo.SecurityWeb.Services.Message.Email.EmailService`: determines the web service that sends emails
- `qbo.Security.SecurityAdminRole`: defines the `SystemRole` membership required to perform advanced security functions (defaults to 'Administrators')
- `qbo.Authentication`: defines the authentication mechanism used; options are `Application | Windows | None`. Use 'Application'.
- `qbo.Security.SupportEmail`: defines the 'from' address in emails generated by the security module
- `qbo.Security.PasswordReset.FromAddress`: defines the 'from' address in password recovery emails

Login page details:
- `qbo.LoginHeader`: custom login message
- `qbo.BaseUrl`: base url to include in emails
- `qbo.Security.LicenseXslt`: determines whether a license must be accepted
- `qbo.Security.ShowIPAddress`: whether to display the user's IP address on the login screen
- `qbo.Security.PINRequired`: whether a PIN is required

Registration details:

- `qbo.LoginPassword`: whether to show the "Password Reset" hyperlink on the Login page
- `qbo.LoginRegister`: whether to show the "Register" hyperlink on the Login page
- `qbo.Security.PersistPassword`: setting whether a password is saved across sessions
- `qbo.Security.LockAttempts`: number of failed login attempts before a lockout
- `qbo.Security.LockTime`: how long to keep an account locked out

Registration details:

- `qbo.RegistrationInstructionsXsltPath`: registration instructions XSLT
- `qbo.Security.Register.MakeActive`: whether to make a new registrant active
- `qbo.SystemRoleID`: system role to automatically add a new person to

Password Changing details:
- `qbo.Security.PasswordRE`: regular expression controlling password strength
- `qbo.Security.PasswordError`: password strength error message
- `qbo.Security.PasswordReservedWords`: reserved (disallowed) words
- `qbo.Security.PasswordReuseMonths`: setting password reuse time frame 
- `qbo.Security.PasswordEmail`: whether to email user when passwords are changed
  - note: password reset email body is controlled by `/Templates/Security/PasswordResetEmail.xslt`

