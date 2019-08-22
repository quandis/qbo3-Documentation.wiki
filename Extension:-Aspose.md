Aspose provides a suite of tools to manipulate Microsoft Office documents on a server. QBO leverages several of these components.

|Module|Interface|Description|
|-|-|-|
|AsposeWordGenerator|IGenerator|Execute mail merges against Microsoft Word templates. Data must be in the form of a DataSet.|
|AspenXmlGenerator|IGenerator|Execute mail merges against Microsoft Word templates. Data may be in the form of a XmlReader.|
|ExcelGenerator|IGenerator|Execute mail merges against Microsoft Excel templates. Useful when native ACE Drivers cannot read the Excel spreadsheet correctly.|
|AsposeExcelEngine|IImport|Reads data from Excel using Aspose Cells, 
|ExcelEngine|IScore|Performs analytics leveraging Excel modelling.|

## AsposeXmlGenerator

This plugin enables Word mail merges **without the need to write custom queries**. 