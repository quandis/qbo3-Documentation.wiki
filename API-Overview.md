The QBO Application Programming Interface (API) is implemented as a REST-like interface. QBO's data tier comprises over 100 classes (tables), each of which has a matching REST endpoint ({.ashx handler). For example:

- `/Contact/Contact.ashx`: handler for all Contact-related API calls
- `/Message/Message.ashx`: handler for all Message-related API calls

Every class support a common set of RESTful operations. For example:

- `/Contact/Contact.ashx/Save`: persists contact information to the Contact table
- `/Message/Message.ashx/Select?ID=1`: returns a row from the Message table `WHERE MessageID=1`
- `/Process/Process.ashx/Search?DateOpened>=1/1/2018`: returns all Process rows `WHERE DateOpened >= '1/1/2018'`
- `/Attachment/Attachment.ashx/Delete?ID=2,3,4`: deletes Attachments `WHERE AttachmentID IN (2,3,4)`
- `/Score/Score.ashx/Dashboard?Dimensions=CreatedDate,ScoreTemplateID` renders a cube of the Score table based on the `CreatedDate` and `ScoreTemplateID` dimensions.

> Note: the Document module's primary table name is `Attachment`. Note that `Attachment/Delete` removes `Attachment` row(s) from the `Attachment` table, **and** deletes the corresponding file(s) from the imaging store.

Unlike most software systems, QBO can have new RESTful endpoint created on the fly by power users.
