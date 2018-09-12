[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [DavEngine](ITHit.WebDAV.Server.DavEngine)

# Class: DavEngine

The DavEngine class provides the core implementation for WebDAV engine.

#####
*__description__*:   

Engine parses XML send by WebDAV client, processes requests making calls to your implementations of WebDAV interfaces ([IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) , [IFolder](ITHit.WebDAV.Server.Class1.IFolder) , [IFile](ITHit.WebDAV.Server.Class1.IFile) and other) and finally generates XML response.

In each HTTP request you will create a separate instance of your class derived from [DavContextBase](ITHit.WebDAV.Server.DavContextBase) class and pass it to the [run](ITHit.WebDAV.Server.DavEngine#run) method. Via the context, engine receives all necessary information about hosting environment.

You must set [license](ITHit.WebDAV.Server.DavEngine#license) property before you can use the engine.

All updates invoked within one request execution shall be inside a single transaction. Transaction can be committed or rollbacked in [DavContextBase.beforeResponse](ITHit.WebDAV.Server.DavContextBase#beforeresponse) method, which is called right before starting sending response to the client. After this method is called, no methods of interfaces which update state will be called. However methods which read state can be called.

## Hierarchy

**DavEngine**

## Index

### Properties

* [allowOffice12Versioning](ITHit.WebDAV.Server.DavEngine#allowoffice12versioning)
* [autoPutUnderVersionControl](ITHit.WebDAV.Server.DavEngine#autoputunderversioncontrol)
* [calculateContentLength](ITHit.WebDAV.Server.DavEngine#calculatecontentlength)
* [contentEncoding](ITHit.WebDAV.Server.DavEngine#contentencoding)
* [corsAllowedFor](ITHit.WebDAV.Server.DavEngine#corsallowedfor)
* [license](ITHit.WebDAV.Server.DavEngine#license)
* [logger](ITHit.WebDAV.Server.DavEngine#logger)
* [outputXmlFormatting](ITHit.WebDAV.Server.DavEngine#outputxmlformatting)
* [useFullUris](ITHit.WebDAV.Server.DavEngine#usefulluris)

### Methods

* [registerMethodHandler](ITHit.WebDAV.Server.DavEngine#registermethodhandler)
* [registerOptionsHandler](ITHit.WebDAV.Server.DavEngine#registeroptionshandler)
* [registerPropertyHandler](ITHit.WebDAV.Server.DavEngine#registerpropertyhandler)
* [registerReportHandler](ITHit.WebDAV.Server.DavEngine#registerreporthandler)
* [run](ITHit.WebDAV.Server.DavEngine#run)

---

## Properties

<a id="allowoffice12versioning"></a>

###  allowOffice12Versioning

**● allowOffice12Versioning**: *`boolean`*

*Defined in DavEngine.d.ts:71*

Result of DocsGenerator activity

___
<a id="autoputunderversioncontrol"></a>

###  autoPutUnderVersionControl

**● autoPutUnderVersionControl**: *`boolean`*

*Defined in DavEngine.d.ts:45*

Determines if placing file under version control is automatic.

#####
*__description__*:   
Boolean value indicating if items must be put under version control before content or properties update. Default is **true**.

Determines whether items will be placed under version control automatically or explicit request from client shall be made to put an item under version control.

If this property is true the [IVersionableItem.putUnderVersionControl](ITHit.WebDAV.Server.DeltaV.IVersionableItem#putunderversioncontrol) will be called after item is created and prior item content or properties update.

___
<a id="calculatecontentlength"></a>

###  calculateContentLength

**● calculateContentLength**: *`boolean`*

*Defined in DavEngine.d.ts:31*

Indicates if response content length is calculated. Default is **true**.

#####
*__description__*:   

If this property is set to **true** engine will calculate output content length and set [DavResponse.contentLength](ITHit.WebDAV.Server.Extensibility.DavResponse#contentlength) property before returning from [run](ITHit.WebDAV.Server.DavEngine#run) method. If you would like to send chunked responses you must set this property to **false**.

ASP.NET will send chunked responses only to **GET** verb if **HttpContext.Current.Response.BufferOutput = false** and request is HTTP 1.1. Responses to all other verbs will not be chunked.

To send chunked responses from **HttpListener** you must set this property to false and set **HttpListenerContext.Response.SendChunked = true**. If **SendChunked=false** and **CalculateContentLength=false** than **HttpListener** will not send any response because the content length will be unknown.

Responses must not include both **Content-Length** header and **Transfer-Encoding: chunked** header. If server is sending chunked response client application will not be able to detect content length. Downloading a large file using download manager client will not be able to see the entire content length and evaluate time required for download.

___
<a id="contentencoding"></a>

###  contentEncoding

**● contentEncoding**: *`any`*

*Defined in DavEngine.d.ts:50*

Gets or sets the HTTP character set of the output stream. Default is UTF-8.

#####

___
<a id="corsallowedfor"></a>

###  corsAllowedFor

**● corsAllowedFor**: *`string`*

*Defined in DavEngine.d.ts:38*

Enables or disables CORS.

#####
*__description__*:   

If this property is set to _CORS will be enabled for in all domains. In this case, if the **Origin** request header is available the Engine will extract the value of the **Origin** header and set the **Access-Control-Allow-Origin** header to the value of the **Origin** header. If **Origin** header is not available the **Access-Control-Allow-Origin** header will be set to '_'.

To enable CORS for a specific domain set this property to the name of the of the domain. To disable CORS set this property to **null** or empty string.

If CORS is enabled Access-Control headers are included in all responses.

___
<a id="license"></a>

###  license

**● license**: *`string`*

*Defined in DavEngine.d.ts:24*

Gets or sets the license text.

#####
*__description__*:   
Make sure you do not make any changes in Data and Signature tags as license validation will fail in this case.

___
<a id="logger"></a>

###  logger

**● logger**: *[ILogger](ITHit.WebDAV.Server.ILogger)*

*Defined in DavEngine.d.ts:64*

[ILogger](ITHit.WebDAV.Server.ILogger) instance which engine will use for logging.

#####
*__description__*:   
By default this is [DefaultLoggerImpl](ITHit.WebDAV.Server.Logger.DefaultLoggerImpl) .

___
<a id="outputxmlformatting"></a>

###  outputXmlFormatting

**● outputXmlFormatting**: *`boolean`*

*Defined in DavEngine.d.ts:69*

Specifies whether XML written to the output will be formatted. Default is **false**.

#####

___
<a id="usefulluris"></a>

###  useFullUris

**● useFullUris**: *`boolean`*

*Defined in DavEngine.d.ts:57*

Specifies whether engine shall use full or relative urls. Default is **true**.

#####
*__description__*:   
By default full urls are used.

___

## Methods

<a id="registermethodhandler"></a>

###  registerMethodHandler

▸ **registerMethodHandler**(method: *`string`*, handler: *[IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler)*): [IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler)

*Defined in DavEngine.d.ts:81*

Registers custom method handler.

#####
*__description__*:   
Using this method you can register custom method handler to be called by the engine. If the handler for the specified method was already defined it is returned from this method. The original handler can be saved and called later from your custom handler.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| method | `string` |  HTTP verb. |
| handler | [IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler) |  Custom handled implementing [IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler) interface. |

**Returns:** [IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler)
Original handler if any.

___
<a id="registeroptionshandler"></a>

###  registerOptionsHandler

▸ **registerOptionsHandler**(name: *`string`*, handler: *[IOptionsHandler](ITHit.WebDAV.Server.Extensibility.IOptionsHandler)*): [IOptionsHandler](ITHit.WebDAV.Server.Extensibility.IOptionsHandler)

*Defined in DavEngine.d.ts:101*

Registers custom options handler.

#####
*__description__*:   
Using this method you can register custom options handler to be called by the engine. If the handler for the specified token was already defined it is returned from this method. The original handler can be saved and called later from your custom handler.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  Token that will be added to 'DAV' header for OPTIONS response. |
| handler | [IOptionsHandler](ITHit.WebDAV.Server.Extensibility.IOptionsHandler) |  Custom handled implementing [IOptionsHandler](ITHit.WebDAV.Server.Extensibility.IOptionsHandler) interface. |

**Returns:** [IOptionsHandler](ITHit.WebDAV.Server.Extensibility.IOptionsHandler)
Original handler if any.

___
<a id="registerpropertyhandler"></a>

###  registerPropertyHandler

▸ **registerPropertyHandler**(propName: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*, handler: *[IPropertyHandler](ITHit.WebDAV.Server.Extensibility.IPropertyHandler)*): [IPropertyHandler](ITHit.WebDAV.Server.Extensibility.IPropertyHandler)

*Defined in DavEngine.d.ts:91*

Registers custom property handler.

#####
*__description__*:   
Property handler allows formatting of property values to XML and reading property values from XML. Using this method you can register custom property handler to be called by the engine. If the handler for the specified property was already defined it is returned from this method. The original handler can be saved and called later from your custom handler.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| propName | [PropertyName](ITHit.WebDAV.Server.PropertyName) |  Property name. |
| handler | [IPropertyHandler](ITHit.WebDAV.Server.Extensibility.IPropertyHandler) |  Custom handled implementing [IPropertyHandler](ITHit.WebDAV.Server.Extensibility.IPropertyHandler) interface. |

**Returns:** [IPropertyHandler](ITHit.WebDAV.Server.Extensibility.IPropertyHandler)
Original handler if any.

___
<a id="registerreporthandler"></a>

###  registerReportHandler

▸ **registerReportHandler**(name: *`string`*, namespace: *`string`*, handler: *[IReportHandler](ITHit.WebDAV.Server.Extensibility.IReportHandler)*): [IReportHandler](ITHit.WebDAV.Server.Extensibility.IReportHandler)

*Defined in DavEngine.d.ts:112*

Registers custom report handler.

#####
*__description__*:   
Using this method you can register custom report handler to be called by the engine. If the handler for the specified token was already defined it is returned from this method. The original handler can be saved and called later from your custom handler.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  Report element name. |
| namespace | `string` |  Report namespace. |
| handler | [IReportHandler](ITHit.WebDAV.Server.Extensibility.IReportHandler) |  Custom handled implementing [IReportHandler](ITHit.WebDAV.Server.Extensibility.IReportHandler) interface. |

**Returns:** [IReportHandler](ITHit.WebDAV.Server.Extensibility.IReportHandler)
Original handler if any.

___
<a id="run"></a>

###  run

▸ **run**(context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*): `any`

*Defined in DavEngine.d.ts:121*

Processes WebDAV request and generates WebDAV response.

#####
*__description__*:   
You must call Run method in each request to your WebDAV server passing your context class derived from [DavContextBase](ITHit.WebDAV.Server.DavContextBase) as input parameter.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Instance of your context class derived from [DavContextBase](ITHit.WebDAV.Server.DavContextBase) class. |

**Returns:** `any`
.

___

