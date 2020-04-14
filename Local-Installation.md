# Local Installation

In order to quickly get working with qbo3, a solution is available that is designed to publish qbo3 to your local machine, named `qbo3.Fintech.Local`. After the following steps are completed, you will be able to browse to a fresh qbo3 website on your browser at http://localhost which utilizes a locally running SQL Server database. Installation comprises of: IIS, Database, Publishing and a few miscellaneous steps.

## IIS

The qbo3 ASP.NET web application is designed to be hosted by Microsoft's Internet Information Services (IIS) web server.
> A couple good ways to check if IIS is installed on your local machine is to see if the path `C:\inetpub\wwwroot` exists, and if the Windows Service `World Wide Web Publishing Service` exists.

At the time of writing, IIS and related tools are offered using the following Web Platform Installer:
https://www.microsoft.com/web/downloads/platform.aspx

Use the Web Platform Installer to download the base IIS package, as well as the ASP.NET modules which are required for qbo3 to run.

Once you are able to launch the IIS Manager, click on your server (should be the name of your computer), and double click on Feature Delegation.  Right click on `Handler Mappings` and grant Read and Write access. This allows the qbo3 installation to manage handler mappings.

You can optionally change the Windows Service `World Wide Web Publishing Service (W3SVC)` to manual start mode, so that it doesn't start when your computer starts. 

## Database

You must install Microsoft SQL Server, and SQL Server Management Studio.  

At the time of writing, Microsoft SQL Server is available here (choose the free Developer edition):
https://www.microsoft.com/en-us/sql-server/sql-server-downloads

Follow the installation wizard steps to create a default database.

SQL Server Management Studio(SSMS) is available here:
https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver15

After both are installed, launch SSMS, and create a new database by right clicking on the 'Databases' folder under your server, and clicking 'Create Database' using a name such as `local.quandis.net`.

Now that you have a fresh database to use, you must create an account and login for qbo3 to use.

Right click the `Security` folder under your server (not the new database) and select `New`->`Login`.

Change the login from `Windows authentication` to `SQL Server authentication`, and enter a login name and password. You can optionally un-check `Enforce password policy`,`Enforce password expiration` and `User must change password at next login`.  Store the login name and password in a safe place; it will be used later on in the installation.

Change the Default database to your new database such as `local.quandis.net.

Switch to the `User Mapping` page, and select your database, and grant this login all roles for the new database.

At this point the login is set appropriately; hit OK.

Before you can test the new login in SSMS, you must enable SQL Server authentication for your server. Use the following guide to do so. The easiest way to ensure everything is restarted after doing this, and for it to apply, is to restart your computer as a whole.
https://www.dundas.com/support/learning/documentation/installation/how-to-enable-sql-server-authentication

You should now be able to test your login with SSMS and access the new database.

Use a database solution to deploy the qbo3 database schema, such as `qbo.Fintech.Db`. 

Right click on the highest level project and `Publish`.  

Connect to your server using your login and password that you created earlier, and ensure your new database is selected.

Populate the SQLCMD variables for all the `File*` options with the value `C:\`.

Click on Advanced and notice the `Always re-create database` is not checked.  Keep this option in mind, this allows you to wipe out all of your data and publish a fresh version of the qbo3 database.

Click on either `Generate Script` or `Publish`.  If you generated the script instead, you can run the script in SSMS after selecting `Query`->`SQLCMD Mode` from the main menu.

If you plan to utilize Queuing through ServiceBroker, you will need to ensure that it is installed for your server and database using the following guide:
http://zarez.net/?p=767

If you need to restart your server during these steps, again the easiest way is to restart your computer.

At this point, your database should be ready to run qbo3.

## Solution

Now we can publish the `qbo3.Fintech.Local` solution to our local IIS.

Publish profiles are ignored on commit, so a new one is required. Open Visual Studio in Administrator mode, and open the soltuion. Right click on the `qbo3.Fintech.Local` project (not solution) and select `Publish...`.

Create a new profile, using the `IIS, FTP, etc` option.

On the first tab `Connection`, fill in `Server: localhost` and `Site name: Default Web Site`.

On the second tab `Settings`, switch the Configuration drop-down to `Debug`, and under `File Publish Options` check the box near `Remove additional files at destination`. This last particular setting ensures that nothing is accidentally left over from a previous publish. Conversely, if you have extra files that you are currently working with in your website folder, you will not want to use this option.

Save everything and use the new profile to publish in the same manner.

At this point, your Default Web Site will have all the files for a local qbo3 installation.

The only things left at this point are to create a ConnectionStrings.config file to use, and to turn on the `World Wide Web Publishing Service` Windows Service.

## Miscellaneous Steps

### ConnectionStrings.config

Create a file `ConnectionStrings.config` and place it somewhere well known, such as your desktop. Fill in the contents of the file with the below template.  Make sure you change the different values for the two connection strings to match your SQL Server, your database, and your login you created for it.
```xml
<connectionStrings>
<add name="qbo.Default" connectionString="Data Source=DESKTOP-TD2NUG5;Initial Catalog=local.quandis.net;UserID=localconnection;Password=samplepassword;MultipleActiveResultSets=true" providerName="System.Data.SqlClient" />
<add name="qbo.AdHoc" connectionString="Data Source=DESKTOP-TD2NUG5;Initial Catalog=local.quandis.net;UserID=localconnection;Password=samplepassword;MultipleActiveResultSets=true" providerName="System.Data.SqlClient" />
</connectionStrings>
```

When you publish to your Default Web Site, you will have to ensure that you copy this file to the folder:
```path
C:\inetpub\wwwroot\Config\ConnectionStrings.config
```

### QueueService and InstanceService

In order to work with QueueService and InstanceService, you will need to register the two programs as Windows Services.
The following script will allow you to do this. Open Powershell ISE in Administrator mode, run the following script and then run the command `Add-QboServices`.

`qbo3.Fintech.Full` is designed to be run without InstanceService, so you can safely ignore the service.  To use QueueService after this is run, turn on the service from the Windows Services window.

```PowerShell
$Services = @{
  Name           = 'qbo Queue Service'
  BinaryPathName = Join-Path -Path 'c:\inetpub\wwwroot\' -ChildPath 'bin\QueueService.exe'
  DisplayName    = 'qbo Queue Service'
  StartupType    = 'Manual'
  Description    = 'Qbo service that processes queue items.'
}, 
@{
  Name           = 'qbo Instance Service'
  BinaryPathName = Join-Path -Path 'c:\inetpub\wwwroot\' -ChildPath 'bin\qbo3.InstanceService.exe'
  DisplayName    = 'qbo Instance Service'
  StartupType    = 'Manual'
  Description    = 'Qbo service that installs prerequisite items before turning on qbo Queue Service and World Wide Web Publishing Service.'
}
function Add-QboServices
{ 
  ForEach ($Service in $Services)
  {
    if ( Get-Service -Name $Service.Name  -ErrorAction 'silentlycontinue' )
    {
      Write-Host  'Service exists. '
    }
    else
    {
      Write-Host 'Installing Service... '     
      #should be able to just pass in $QboService (set) but not working right
      New-Service -Name $Service.Name -BinaryPathName $Service.BinaryPathName -DisplayName $Service.DisplayName -StartupType $Service.StartupType -Description $Service.Description
      Write-Host 'Service installed. '
    }
  }
}

function Remove-QboServices
{ 
  ForEach ($Service in $Services)
  {
    $ServiceObject = Get-Service -Name $Service.Name  -ErrorAction 'silentlycontinue'
    if ( $ServiceObject )
    {
      Write-Host 'Stopping service... '
      $ServiceObject | Stop-Service

      Write-Host 'Removing service... '
      if ( $PSVersionTable.PSVersion.Major -ge 6)
      {
        $ServiceObject | Remove-Service
      }
      else 
      {
        (Get-WmiObject -Class win32_service -Filter ("name='{0}'" -f $Service.Name) ).delete()
      }
      
      Write-Host 'Service removed. '       
    }
    else
    {
      Write-Host 'Service did not exist. '
    }
  }
}
```

### Local Automation

Continuously copying ConnectionStrings after a fresh publish, and turning on/turning off services can get tedious when you are trying to work with qbo3 locally.  You can use the following PowerShell functions to help speed things along. Run these in PowerShell ISE under Administrator mode, after adjusting where your `ConnectionStrings.config` file is located in the `Copy-ConnectionStrings` function. 

After doing so, you can stop your localhost with `Stop-Localhost`, start with `Start-Localhost`, and even `Start-QueueService` if you choose to use queuing.

```PowerShell
Function Stop-QBOServices
{
    Stop-Service -Name W3SVC
    Stop-Service -Name 'qbo Queue Service'
    Stop-Service -Name 'qbo Instance Service'
}

Function Stop-Localhost
{
  Stop-QBOServices
}

Function Start-QBOServices
{
  # Change this depending on solution, either w3svc or qbo Instance Service (W3SVC for localhost)
  Start-Service -Name W3SVC
}

Function Start-QueueService
{
  Start-Service -Name 'qbo Queue Service'
}

Function Copy-ConnectionStrings
{
    Copy-Item C:\Users\cameron\Desktop\ConnectionStrings.config C:\inetpub\wwwroot\Config\ConnectionStrings.config
}

Function Start-Localhost
{
    Copy-ConnectionStrings
    Start-QBOServices
}
```

### User Injection

Database deploys no longer give a password to the `admin@quandis.com` account. `qbo3.Fintech.Local` is designed to allow the first user to register as an administrator, however if it is necessary to add additional administrator users that you can use to login, you can use the following SQL script to do so, after changing the `@Person` name:

```SQL
--Seed login - expected that this will be set with new register/login page
DECLARE @Person nvarchar(50) = 'cwatt@quandis.com', @Password nvarchar(50) = '3E44D93E403A540DBE9F6619B19F77A0CBEE1B2E' -- pwd is PillowClip2004$

DECLARE @PersonID int, @RoleID int, @ContactID int, @BinaryPassword varbinary(256) = CONVERT(varbinary(256), CONVERT(nvarchar(50), @Password))

	SELECT @ContactID = ContactID FROM Contact WHERE Contact = @Person
IF @ContactID IS NULL BEGIN
    INSERT INTO Contact (Contact, CreatedDate, UpdatedDate)
    VALUES (@Person, GETDATE(), GETDATE())
    SET @ContactID = SCOPE_IDENTITY()

    INSERT INTO ContactMethod (ContactMethod, MethodType, ContactValue, ContactID, CreatedDate, UpdatedDate)
    VALUES ('Email', 'Email', @Person, @ContactID, GETDATE(), GETDATE())
END

SELECT @PersonID = PersonID FROM Person WHERE Person = @Person
IF @PersonID IS NULL BEGIN
    INSERT INTO Person (ContactID, Person, Active, CreatedDate, UpdatedDate, LicenseAccepted, Password)
    VALUES (@ContactID, @Person, 1, GETDATE(), GETDATE(), GETDATE(), @BinaryPassword)
    SET @PersonID = SCOPE_IDENTITY()
END

SELECT @RoleID = SystemRoleID FROM SystemRole WHERE SystemRole = 'Administrators'
IF @RoleID IS NULL BEGIN
    INSERT INTO SystemRole (SystemRole, UniversalAccess, CreatedDate, UpdatedDate) 
    VALUES ('Administrators', 1, GETDATE(), GETDATE())
    SELECT @RoleID = SCOPE_IDENTITY()
END

IF NOT EXISTS (SELECT 1 FROM SystemMember WHERE PersonID = @PersonID AND SystemRoleID = @RoleID) BEGIN
    INSERT INTO SystemMember (SystemRoleID, PersonID, CreatedDate, UpdatedDate) 
    VALUES (@RoleID, @PersonID, GETDATE(), GETDATE())
END
```