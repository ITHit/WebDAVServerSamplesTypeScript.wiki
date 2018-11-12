[ithit.webdav.server](Home) > [DavEngine](ITHit.WebDAV.Server.DavEngine)

# Class: DavEngine


The DavEngine class provides the core implementation for WebDAV engine.


 
 *__desc__*: Engine parses XML send by WebDAV client, processes requests making calls to your implementations of WebDAV interfaces ([IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) , [IFolder](ITHit.WebDAV.Server.Class1.IFolder), [IFile](ITHit.WebDAV.Server.Class1.IFile) and other) and finally generates XML response.
 


 
 *__desc__*: In each HTTP request you will create separate instance of your class derived from [DavContextBase](ITHit.WebDAV.Server.DavContextBase) class and pass it to the [DavEngine.run](ITHit.WebDAV.Server.DavEngine#run) method. Via the context, engine receives all necessary information about hosting environment.
 


 
 *__desc__*: You must set {@link License} property before you can use the engine.
 


 
 *__desc__*: All updates invoked within one request execution shall be inside one transactions. Transaction can be committed or rollbacked in [DavContextBase.beforeResponse](ITHit.WebDAV.Server.DavContextBase#beforeresponse) method, which is called right before starting sending response to client. After this method is called, no methods of interfaces which update state will be called. However methods which read state can be called.
 


 
 *__threadsafety__*: Method [DavEngine.run](ITHit.WebDAV.Server.DavEngine#run) is threadsafe. All other members are not threadsafe. You can create a single instance of DavEngine, initialize it onces and use to serve all requests from different threads.
 


## Hierarchy

**DavEngine**

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.DavEngine#constructor)

### Properties

* [allowOffice12Versioning](ITHit.WebDAV.Server.DavEngine#allowoffice12versioning)
* [autoPutUnderVersionControl](ITHit.WebDAV.Server.DavEngine#autoputunderversioncontrol)
* [calculateContentLength](ITHit.WebDAV.Server.DavEngine#calculatecontentlength)
* [contentEncoding](ITHit.WebDAV.Server.DavEngine#contentencoding)
* [corsAllowedFor](ITHit.WebDAV.Server.DavEngine#corsallowedfor)
* [license](ITHit.WebDAV.Server.DavEngine#license)
* [logger](ITHit.WebDAV.Server.DavEngine#logger)
* [methodHandlers](ITHit.WebDAV.Server.DavEngine#methodhandlers)
* [outputXmlFormatting](ITHit.WebDAV.Server.DavEngine#outputxmlformatting)
* [propertyHandlers](ITHit.WebDAV.Server.DavEngine#propertyhandlers)
* [reportHandlers](ITHit.WebDAV.Server.DavEngine#reporthandlers)
* [useFullUris](ITHit.WebDAV.Server.DavEngine#usefulluris)

### Methods

* [getAllProp](ITHit.WebDAV.Server.DavEngine#getallprop)
* [getMethodsThatApplyTo](ITHit.WebDAV.Server.DavEngine#getmethodsthatapplyto)
* [getOptionsForItem](ITHit.WebDAV.Server.DavEngine#getoptionsforitem)
* [getPropertiesForItem](ITHit.WebDAV.Server.DavEngine#getpropertiesforitem)
* [getReportHandler](ITHit.WebDAV.Server.DavEngine#getreporthandler)
* [registerMethodHandler](ITHit.WebDAV.Server.DavEngine#registermethodhandler)
* [registerOptionsHandler](ITHit.WebDAV.Server.DavEngine#registeroptionshandler)
* [registerPropertyHandler](ITHit.WebDAV.Server.DavEngine#registerpropertyhandler)
* [registerReportHandler](ITHit.WebDAV.Server.DavEngine#registerreporthandler)
* [run](ITHit.WebDAV.Server.DavEngine#run)
* [DisposeSafe](ITHit.WebDAV.Server.DavEngine#disposesafe)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavEngine**(): [DavEngine](ITHit.WebDAV.Server.DavEngine)

*Defined in DavEngine.ts:154*


Initializes a new instance of the DavEngine class.


**Returns:** [DavEngine](ITHit.WebDAV.Server.DavEngine)

___

## Properties

<a id="allowoffice12versioning"></a>

###  allowOffice12Versioning

**● allowOffice12Versioning**: *`boolean`*

*Defined in DavEngine.ts:146*

___
<a id="autoputunderversioncontrol"></a>

###  autoPutUnderVersionControl

**● autoPutUnderVersionControl**: *`boolean`*

*Defined in DavEngine.ts:120*


Determines if placing file under version control is automatic.


 
 *__value__*: Boolean value indicating if items must be put under version control before content or properties update. Default is true.
 



 *__remarks__*: 

Determines whether items will be placed under version control automatically or explicit request from client shall be made to put an item under version control.
 



 *__remarks__*: 

If this property is true the [IVersionableItem.putUnderVersionControl](ITHit.WebDAV.Server.DeltaV.IVersionableItem#putunderversioncontrol) will be called after item is created and prior item content or properties update.
 



___
<a id="calculatecontentlength"></a>

###  calculateContentLength

**● calculateContentLength**: *`boolean`*

*Defined in DavEngine.ts:96*


Indicates if response content length is calculated. Default is true.


 
 *__value__*: Boolean value indicating if content length will be calculated in [DavEngine.run](ITHit.WebDAV.Server.DavEngine#run) method. Default is true.
 



 *__remarks__*: 

If this property is set to true engine will calculate output content length and set [DavResponse.contentLength](ITHit.WebDAV.Server.Extensibility.DavResponse#contentlength) property before returning from [run](ITHit.WebDAV.Server.DavEngine#run) method. If you would like to send chunked responses you must set this property to false.
 



 *__remarks__*: 

ASP.NET will send chunked responses only to GET verb if HttpContext.Current.Response.BufferOutput = false and request is HTTP 1.1. Responses to all other verbs will not be chunked.
 



 *__remarks__*: 

To send chunked responses from HttpListener you must set this property to false and set HttpListenerContext.Response.SendChunked = true. If SendChunked=false and CalculateContentLength=false than HttpListener will not send any response because the content length will be unknown.
 



 *__remarks__*: 

Responses must not include both Content-Length header and Transfer-Encoding: chunked header. If server is sending chunked response client application will not be able to detect content length. Downloading a large file using download manager client will not be able to see the entire content length and evaluate time required for download.
 



___
<a id="contentencoding"></a>

###  contentEncoding

**● contentEncoding**: *`string`* = "utf-8"

*Defined in DavEngine.ts:127*


Gets or sets the HTTP character set of the output stream. Default is UTF-8.


 
 *__value__*: A Encoding object that contains information about the character set of the response. Default is UTF-8.
 



___
<a id="corsallowedfor"></a>

###  corsAllowedFor

**● corsAllowedFor**: *`string`*

*Defined in DavEngine.ts:109*


Enables or disables CORS.



 *__remarks__*: 

If this property is set to \* CORS will be enabled for in all domains. In this case, if the Origin request header is available the Engine will extract the value of the Origin header and set the Access-Control-Allow-Origin header to the value of the Origin header. If Origin header is not available the Access-Control-Allow-Origin header will be set to '\*'.
 



 *__remarks__*: 

To enable CORS for a specific domain set this property to the name of the of the domain. To disable CORS set this property to null or empty string.
 



 *__remarks__*: 

If CORS is enabled Access-Control headers are included in all responses.
 


 
 *__value__*: Domain for which CORS is enabled. Null or empty string if CORS is disabled. Default is \* - CORS is enabled for all domains.
 



___
<a id="license"></a>

###  license

**● license**: *`string`*

*Defined in DavEngine.ts:77*


Gets or sets the license text.


 
 *__value__*: License string.
 



___
<a id="logger"></a>

###  logger

**● logger**: *[ILogger](ITHit.WebDAV.Server.ILogger)*

*Defined in DavEngine.ts:139*


ILogger instance which engine will use for logging.



 *__remarks__*: 

By default this is [DefaultLoggerImpl](ITHit.WebDAV.Server.Logger.DefaultLoggerImpl) .
 



___
<a id="methodhandlers"></a>

###  methodHandlers

**● methodHandlers**: *[IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler)[]*

*Defined in DavEngine.ts:70*

___
<a id="outputxmlformatting"></a>

###  outputXmlFormatting

**● outputXmlFormatting**: *`boolean`*

*Defined in DavEngine.ts:144*


Specifies whether XML written to the output will be formatted. Default is @b false.


___
<a id="propertyhandlers"></a>

###  propertyHandlers

**● propertyHandlers**: *[IPropertyHandler](ITHit.WebDAV.Server.Extensibility.IPropertyHandler)[]*

*Defined in DavEngine.ts:71*

___
<a id="reporthandlers"></a>

###  reportHandlers

**● reportHandlers**: *[IReportHandler](ITHit.WebDAV.Server.Extensibility.IReportHandler)[]*

*Defined in DavEngine.ts:72*

___
<a id="usefulluris"></a>

###  useFullUris

**● useFullUris**: *`boolean`*

*Defined in DavEngine.ts:133*


Specifies whether engine shall use full or relative urls. Default is true.



 *__remarks__*: 

By default full urls are used.
 



___

## Methods

<a id="getallprop"></a>

###  getAllProp

▸ **getAllProp**(): [PropertyName](ITHit.WebDAV.Server.PropertyName)[]

*Defined in DavEngine.ts:347*

**Returns:** [PropertyName](ITHit.WebDAV.Server.PropertyName)[]

___
<a id="getmethodsthatapplyto"></a>

###  getMethodsThatApplyTo

▸ **getMethodsThatApplyTo**(item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*): `string`[]

*Defined in DavEngine.ts:172*

**Parameters:**

| Name | Type |
| ------ | ------ |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |

**Returns:** `string`[]

___
<a id="getoptionsforitem"></a>

###  getOptionsForItem

▸ **getOptionsForItem**(item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*): `string`[]

*Defined in DavEngine.ts:193*

**Parameters:**

| Name | Type |
| ------ | ------ |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |

**Returns:** `string`[]

___
<a id="getpropertiesforitem"></a>

###  getPropertiesForItem

▸ **getPropertiesForItem**(item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*): [PropertyName](ITHit.WebDAV.Server.PropertyName)[]

*Defined in DavEngine.ts:362*

**Parameters:**

| Name | Type |
| ------ | ------ |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |

**Returns:** [PropertyName](ITHit.WebDAV.Server.PropertyName)[]

___
<a id="getreporthandler"></a>

###  getReportHandler

▸ **getReportHandler**(name: *`string`*, namespace: *`string`*):  [IReportHandler](ITHit.WebDAV.Server.Extensibility.IReportHandler) &#124; `null`

*Defined in DavEngine.ts:374*

**Parameters:**

| Name | Type |
| ------ | ------ |
| name | `string` |
| namespace | `string` |

**Returns:**  [IReportHandler](ITHit.WebDAV.Server.Extensibility.IReportHandler) &#124; `null`

___
<a id="registermethodhandler"></a>

###  registerMethodHandler

▸ **registerMethodHandler**(method: *`string`*, handler: *[IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler)*): [IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler)

*Defined in DavEngine.ts:207*


Registers custom method handler.



 *__remarks__*: 

Using this method you can register custom method handler to be called by the engine. If the handler for the specified method was already defined it is returned from this method.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| method | `string` |  HTTP verb. |
| handler | [IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler) |  Custom handled implementing [IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler) interface. |

**Returns:** [IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler)
Original handler if any.

___
<a id="registeroptionshandler"></a>

###  registerOptionsHandler

▸ **registerOptionsHandler**(name: *`string`*, handler: *[IOptionsHandler](ITHit.WebDAV.Server.Extensibility.IOptionsHandler)*): [IOptionsHandler](ITHit.WebDAV.Server.Extensibility.IOptionsHandler)

*Defined in DavEngine.ts:253*


Registers custom options handler.



 *__remarks__*: 

Using this method you can register custom options handler to be called by the engine. If the handler for the specified token was already defined it is returned from this method. The original handler can be saved and called later from your custom handler.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  Token that will be added to 'DAV' header for OPTIONS response. |
| handler | [IOptionsHandler](ITHit.WebDAV.Server.Extensibility.IOptionsHandler) |  Custom handled implementing [IOptionsHandler](ITHit.WebDAV.Server.Extensibility.IOptionsHandler) interface. |

**Returns:** [IOptionsHandler](ITHit.WebDAV.Server.Extensibility.IOptionsHandler)
Original handler if any.

___
<a id="registerpropertyhandler"></a>

###  registerPropertyHandler

▸ **registerPropertyHandler**(propName: *`string`*, handler: *[IPropertyHandler](ITHit.WebDAV.Server.Extensibility.IPropertyHandler)*): [IPropertyHandler](ITHit.WebDAV.Server.Extensibility.IPropertyHandler)

*Defined in DavEngine.ts:230*


Registers custom property handler.



 *__remarks__*: 

Property handler allows formatting of property values to XML and reading property values from XML. Using this method you can register custom property handler to be called by the engine. If the handler for the specified property was already defined it is returned from this method. The original handler can be saved and called later from your custom handler.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| propName | `string` |  Property name. |
| handler | [IPropertyHandler](ITHit.WebDAV.Server.Extensibility.IPropertyHandler) |  Custom handled implementing [IPropertyHandler](ITHit.WebDAV.Server.Extensibility.IPropertyHandler) interface. |

**Returns:** [IPropertyHandler](ITHit.WebDAV.Server.Extensibility.IPropertyHandler)
Original handler if any.

___
<a id="registerreporthandler"></a>

###  registerReportHandler

▸ **registerReportHandler**(name: *`string`*, namespace: *`string`*, handler: *[IReportHandler](ITHit.WebDAV.Server.Extensibility.IReportHandler)*): [IReportHandler](ITHit.WebDAV.Server.Extensibility.IReportHandler)

*Defined in DavEngine.ts:269*


Registers custom report handler.



 *__remarks__*: 

Using this method you can register custom report handler to be called by the engine. If the handler for the specified token was already defined it is returned from this method. The original handler can be saved and called later from your custom handler.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  Report element name. |
| namespace | `string` |  Report namespace. |
| handler | [IReportHandler](ITHit.WebDAV.Server.Extensibility.IReportHandler) |  Custom handled implementing [IReportHandler](ITHit.WebDAV.Server.Extensibility.IReportHandler) interface. |

**Returns:** [IReportHandler](ITHit.WebDAV.Server.Extensibility.IReportHandler)
Original handler if any.

___
<a id="run"></a>

###  run

▸ **run**(context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*): `Promise`<`void`>

*Defined in DavEngine.ts:292*


Processes WebDAV request and generates WebDAV response.


 
 *__desc__*: You must call Run method in each request to your WebDAV server passing your context class derived from [DavContextBase](ITHit.WebDAV.Server.DavContextBase) as input parameter.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Instance of your context class derived from [DavContextBase](ITHit.WebDAV.Server.DavContextBase) class. |

**Returns:** `Promise`<`void`>

___
<a id="disposesafe"></a>

### `<Static>` DisposeSafe

▸ **DisposeSafe**(item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*): `void`

*Defined in DavEngine.ts:154*


If item is not null and item implements {@link IDisposable} calls {@link IDisposable.dispose} wrapped in try-catch block.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Item that can optionally implement {@link IDisposable}. |

**Returns:** `void`

___

