The Document module is a management suite that includes:

* **Creation**: create new documents based on mail merge templates (Word, PDF, Crystal Reports, HTML, etc.).
* **Imaging**: store documents in one or more file system(s).
* **Transfer**: move documents between file systems, FTP sites, Amazon S3, Azure, etc.
* **Zipping**: zip, unzip, password protect documents.
* **OCR**: make those nasty faxes searchable
* **Text extraction**: do your documents contain what you think they contain?
* **Classification**: automate recognizing document types (based on OCR and text extraction)

The modules comprises the following classes:

|Class|Description|
|--|--|
|Attachment|Class for managing a single document.|
|AttachmentTemplate|Template class for dictating the behavior of documents.|

Additionally, the modules includes the following interfaces:

|Interface|Description|
|--|--|
|IDelivery|A contract for the preparation, delivery and receipt of documents, such as USPS Certified mail.|
|IFileObject|A contract for reading, writing, listing and deletion of documents from a backing store, such as a SAN, FTP site, Amazon S3, Azure Blog storage, etc.|
|IGenerator|A contract for invoking third-party mail merge functionality to create new documents.|
|IPrinter|A contract for providing cloud or enterprise-class remote printing.|

## Document creation

Templates (`AttachmentTemplate`) combine:

* a method signature (`AttachmentTemplate.Method`) to get data, 
* an `IGenerator` plugin (`AttachmentTemplate.AttachmentService`) to perform a mail merge, 
* a location (`IFileObject`) and filename to save the resulting stream to

Power users may create an unlimited number of template, which may be invoked as follows:

```
POST /Attachment/Attachment.ashx/Generate?Template=Welcome Letter&Object=Contact&ObjectID=1
Response: {a stream containing the document content}
```

QBO includes a standard set of `IGenerator` plugins to facilitate the mail merge, including:

* **Aspose.Words**: create MS Word templates, and merge to Word, PDF, or RTF.
* **ABCPDF**: create HTML templates, or manipulate existing PDF files, creating new PDFs.
* **Delimited**: create delimited files (spreadsheets, CSV, pipe-delimited, etc.)
* **DotNetZip**: create zip files (and do much more - see Zipping below).
* **iTextSharp**: use form-based PDFs to create pre-filled PDFs
* **Google Maps**: pass address data to Google Maps API to create map-based images for inclusion in other documents.

## Document imaging

Most QBO installations store documents in a private, secured and encrypted Amazon S3 bucket or Azure blog storage resource. Power users may add additional storage locations via the front end, including sFTP sites, additional Amazon or Azure storage, Google Docs, and more.

```
// Upload a small file
POST /Attachment/Attachment.ashx/UploadChunk?Object=Organization&ObjectID=1&X-File-Name=Test.pdf&X-File-Size={File size}
{raw file stream}
Response: 
{
    "name": "Test.pdf",
    "size": "{File Size}",
    "finish": true,
    "upload_name": "{Guid}.pdf",
    "AttachmentItem": {
        "Object": "Organization",
        "ObjectID": 1,
        "Attachment": "Test.pdf",
        "AttachmentID": 1,
        "FileName": "Test.pdf",
        "FileObjectAssembly": "Scratchpad",
        "PathURL": "{Guid}.pdf"
    },
    ...
}
```

> Note: the response contains *finish* and *upload_name* properties. Small files (<500K) can be uploaded in a single chunk, in which case *finish* will be true.  If you have to upload multiple chunks, *finish* will be false until the last chunk is received, and **chunks after the first one** must pass `X-File-GUID={upload_name}`.

```
// Upload a large file ( > 500K )
POST /Attachment/Attachment.ashx/UploadChunk?Object=Organization&ObjectID=1&X-File-Name=Test.pdf&X-File-Size={File size}
{raw file stream 1st 500K}

POST /Attachment/Attachment.ashx/UploadChunk?Object=Organization&ObjectID=1&X-File-Name=Test.pdf&X-File-Size={File size}&X-File-GUID={upload_name from 1st chunk response}
{raw file stream 2nd 500K}

POST /Attachment/Attachment.ashx/UploadChunk?Object=Organization&ObjectID=1&X-File-Name=Test.pdf&X-File-Size={File size}&X-File-GUID={upload_name from 1st chunk response}
{raw file stream 3rd 500K}

// Repeat until all chunks are delivered
```

### 

## Document transfer

## Zipping

## OCR

## Text extraction

## Document classification