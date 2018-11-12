[ithit.webdav.server](Home) > [ResumableUpload](ITHit.WebDAV.Server.ResumableUpload) > [IResumableUpload](ITHit.WebDAV.Server.ResumableUpload.IResumableUpload)

# Interface: IResumableUpload


Implemented by a file that supports updating parts of its content.

#####



 *__remarks__*: 

  

You will implement this interface together with [IUploadProgress](ITHit.WebDAV.Server.ResumableUpload.IUploadProgress) interface when you would like to provide one or more of the following features:

*   Pause/resume uploads.
  
*   Restore broken uploads.
  
*   Upload from AJAX using POST verb and create upload progress bars. Required in IE 9 and earlier only.
  
*   Upload to ASP.NET/IIS-based server files over 2Gb.
  

The WebDAV Server Engine can process two types of upload requests:

*   Pause/resume uploads.
  
*   Restore broken uploads.
  
*   Upload from AJAX using POST verb and create upload progress bars. Required in IE 9 and earlier only.
  
*   Upload to ASP.NET/IIS-based server files over 2Gb.
  

To provide information about what segment of a file is being uploaded, the client application will attach optional Content-Range: bytes XXX-XXX/XXX header to PUT request.

Internet Explorer 9 and earlier limitations is unable to randomly read file content and upload content using PUT verb. To overcome this limitation the Engine can process files uploaded using POST verb. Internet Explorer 9 and earlier still can display upload progress submitting upload-progress REPORT request (see [IUploadProgress](ITHit.WebDAV.Server.ResumableUpload.IUploadProgress) interface description for more info).
 


## Hierarchy

 [IResumableUploadBase](ITHit.WebDAV.Server.ResumableUpload.IResumableUploadBase)

**↳ IResumableUpload**

## Index

### Properties

* [bytesUploaded](ITHit.WebDAV.Server.ResumableUpload.IResumableUpload#bytesuploaded)
* [lastChunkSaved](ITHit.WebDAV.Server.ResumableUpload.IResumableUpload#lastchunksaved)
* [totalContentLength](ITHit.WebDAV.Server.ResumableUpload.IResumableUpload#totalcontentlength)

### Methods

* [cancelUpload](ITHit.WebDAV.Server.ResumableUpload.IResumableUpload#cancelupload)

---

## Properties

<a id="bytesuploaded"></a>

###  bytesUploaded

**● bytesUploaded**: *`number`*

*Defined in ResumableUpload/IResumableUpload.ts:39*


Amount of bytes successfully saved to your storage.

#####



 *__remarks__*: 

  

Client will use value returned by this property to restore broken upload. This value shall always reflect number of bytes already stored to persistent medium.

Requested by the Engine during a call to [IUploadProgress.getUploadProgress](ITHit.WebDAV.Server.ResumableUpload.IUploadProgress#getuploadprogress) .
 



___
<a id="lastchunksaved"></a>

###  lastChunkSaved

**● lastChunkSaved**: *`Date`*

*Defined in ResumableUpload/IResumableUpload.ts:29*


The date and time when the last chunk of file was saved in your storage.

###



 *__remarks__*: 

  
Requested by the Engine during a call to [IUploadProgress.getUploadProgress](ITHit.WebDAV.Server.ResumableUpload.IUploadProgress#getuploadprogress) .
 



___
<a id="totalcontentlength"></a>

###  totalContentLength

**● totalContentLength**: *`number`*

*Defined in ResumableUpload/IResumableUpload.ts:51*


Total file size that is being uploaded.

#####



 *__remarks__*: 

  

This value is passed to [IContent.write](ITHit.WebDAV.Server.IContent#write) method. Usually AJAX/HTML based clients will use value returned by this property to display upload progress. Requested by the Engine during a call to [IUploadProgress.getUploadProgress](ITHit.WebDAV.Server.ResumableUpload.IUploadProgress#getuploadprogress)
 


 
 *__returns__*: Total file size in bytes.
 



___

## Methods

<a id="cancelupload"></a>

###  cancelUpload

▸ **cancelUpload**(): `Promise`<`void`>

*Defined in ResumableUpload/IResumableUpload.ts:71*


In this method implementation you can delete partially uploaded file.

#####



 *__remarks__*: 

  

Often during long-continued upload you will keep the old file content to be returned by GET requests and store the new file content in a temporary file (or temporary field in database, etc). To delete this partially uploaded content client can submit CANCELUPLOAD command, the Engine will call this method in this case.

If the item was automatically checked-out by the Engine when upload started it will be automatically checked-in by the Engine after this call.
 


 
 *__throws__*: \[LockedException\]{@link ITHit.WebDAV.Server.Class2.LockedException} This folder was locked. Client did not provide the lock token.
 


 
 *__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.
 


 
 *__throws__*: \[InsufficientStorageException\]{@link ITHit.WebDAV.Server.Quota.InsufficientStorageException} Quota limit is reached.
 


 
 *__throws__*: \[DavException\]{@link ITHit.WebDAV.Server.DavException} In other cases.
 



**Returns:** `Promise`<`void`>

___

