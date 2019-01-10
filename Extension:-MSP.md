The `qbo.MSP` plugin enables communication with BFKS's MSP platform. To use this plugin you will need to create a service entry that invokes the MSP entitled service.

## Service configuration for MSP endpoint

For this example, we will invoke MSP's FlexAccountView endpoint

From Design > Configuration > Modules, choose a module to extend with a Service entry, such as Loan. From the Services tab, add a service:

- Name: MSPFAV
- Return Type: XmlReader
- Plugin Type: qbo.MSP.MSP, qbo.MSP
- Endpoint: FlexAccountView/v2.15/FlexAccountViewRead  ** Soap action from entitlement's schema
- RequestTransform: Templates/Mortgage/MSP/MSP.FlexAccountViewRead.Request.xslt?Element=LoanActiveStatusFlag,LoanCreditQualityPreviousCode,CurrentPaymentOutstandingBalance
- ResponseTransform: Templates/Mortgage/MSP/MSP.QBO.Response.xslt ** Generic QBO transform that returns `ResponseHeader` and `ResponseBody` XML nodes

Once configured, you may call `Loan/MSPFAV` and pass Output=Xml to view the results on the browser. 

