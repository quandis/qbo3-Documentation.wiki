The `qbo.MSP` plugin enables communication with BFKS's MSP platform. To use this plugin you will need to create a service entry that invokes the MSP entitled service.

## Service configuration for MSP endpoint

For this example, we will invoke MSP's FlexAccountView endpoint

From Design > Configuration > Modules, choose a module to extend with a Service entry, such as Loan. From the Services tab, add a service:

- Name: MSPFAV
- Return Type: XmlReader
- Plugin Type: qbo.MSP.MSP, qbo.MSP
- Endpoint: Soap Action based on endpoints schema `FlexAccountView/v2.15/FlexAccountViewRead`
- RequestTransform: XSLT to create the outbound SOAP request `Templates/Mortgage/MSP/MSP.FlexAccountViewRead.Request.xslt?Element=LoanActiveStatusFlag,LoanCreditQualityPreviousCode,CurrentPaymentOutstandingBalance`
- ResponseTransform: XSLT to transform the results from MSP `Templates/Mortgage/MSP/MSP.QBO.Response.xslt`

Once configured, you may call `Loan/MSPFAV?Output=Xml` 

## FlexAccountView entitlement
### FlexAccountView configuration
``` xml
<ConfigurationEntryItem>
      <ConfigurationEntry>MSPFAV</ConfigurationEntry>
      <Source>Loan.config</Source>
      <ConfigurationType>qbo.Application.Configuration.ServiceCollection</ConfigurationType>
      <ConfigurationKey>MSPFAV</ConfigurationKey>
      <ConfigurationXml>
        <Service Name="MSPFAV" 
                 Type="qbo.MSP.MSP, qbo.MSP, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null" 
                 ReturnType="XmlReader" 
                 RequestTransform="Templates/Mortgage/MSP/MSP.FlexAccountViewRead.Request.xslt?Element=LoanActiveStatusFlag,LoanCreditQualityPreviousCode,LoanCurrentYearPaymentReceivedTable,LoanDischargeDate,LoanInterestInAdvanceCode,LoanLossReserveFlatAmount,LoanLossReservePercentage" 
                 ResponseTransform="Templates/Mortgage/MSP/MSP.QBO.Response.xslt" 
                 EndPoint="FlexAccountView/v2.15/FlexAccountViewRead" 
                 Async="False" 
                 RequireStream="False" 
                 CompleteStep="False" 
                 LogData="True" 
                 Repeatable="OneActive" 
                 AllowInheritance="True" />
      </ConfigurationXml>
    </ConfigurationEntryItem>
```

### FlexAccountView parameters

|Parameter|Description|Required/Optional|
|-|-|-|
|Loan|Loan number|required|
|Element|Elements submitted when invoking the endpoint will overwrite any default element listed in the service config Request Transform|optional|  
|ViewName|View configured previously in MSP which will return set of elements|optional|  


### FlexAccountView Request

``` http
POST /Mortgage/Loan.ashx/MSPFAV
Loan=123456789
&Element=CurrentPrincipalBalance
&Output=Xml

POST /Mortgage/Loan.ashx/MSPFAV
Loan=123456789
&Output=Xml
```


