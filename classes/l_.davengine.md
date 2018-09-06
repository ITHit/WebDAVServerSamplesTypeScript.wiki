[ithit.webdav.server](../wiki) > [L:](l_) > [DavEngine](l_.davengine)

# Class: DavEngine

The DavEngine class provides the core implementation for WebDAV engine.
*__desc__*: Engine parses XML send by WebDAV client, processes requests making calls to your implementations of WebDAV interfaces ([IHierarchyItem](l_.ihierarchyitem) , [IFolder](l_.ifolder), [IFile](l_.ifile) and other) and finally generates XML response.

*__desc__*: In each HTTP request you will create separate instance of your class derived from [DavContextBase](l_.davcontextbase) class and pass it to the {@link DavEngine.RunAsync} method. Via the context, engine receives all necessary information about hosting environment.

*__desc__*: You must set [License](l_.davengine#license) property before you can use the engine.

*__desc__*: All updates invoked within one request execution shall be inside one transactions. Transaction can be committed or rollbacked in {@link DavContextBase.BeforeResponseAsync} method, which is called right before starting sending response to client. After this method is called, no methods of interfaces which update state will be called. However methods which read state can be called.

*__threadsafety__*: Method {@link DavEngine.RunAsync} is threadsafe. All other members are not threadsafe. You can create a single instance of DavEngine, initialize it onces and use to serve all requests from different threads.

## Hierarchy

**DavEngine**

## Index

### Constructors

* [constructor](l_.davengine#constructor)

### Properties

* [AllowOffice12Versioning](l_.davengine#allowoffice12versioning)
* [AutoPutUnderVersionControl](l_.davengine#autoputunderversioncontrol)
* [CalculateContentLength](l_.davengine#calculatecontentlength)
* [ContentEncoding](l_.davengine#contentencoding)
* [CorsAllowedFor](l_.davengine#corsallowedfor)
* [License](l_.davengine#license)
* [Logger](l_.davengine#logger)
* [OutputXmlFormatting](l_.davengine#outputxmlformatting)
* [UseFullUris](l_.davengine#usefulluris)
* [methodHandlers](l_.davengine#methodhandlers)
* [propertyHandlers](l_.davengine#propertyhandlers)

### Methods

* [GetAllProp](l_.davengine#getallprop)
* [GetPropertiesForItem](l_.davengine#getpropertiesforitem)
* [RegisterMethodHandler](l_.davengine#registermethodhandler)
* [RegisterOptionsHandler](l_.davengine#registeroptionshandler)
* [RegisterPropertyHandler](l_.davengine#registerpropertyhandler)
* [RegisterReportHandler](l_.davengine#registerreporthandler)
* [Run](l_.davengine#run)
* [DisposeSafe](l_.davengine#disposesafe)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavEngine**(): [DavEngine](l_.davengine)

*Defined in DavEngine.ts:129*

Initializes a new instance of the DavEngine class.

**Returns:** [DavEngine](l_.davengine)

___

## Properties

<a id="allowoffice12versioning"></a>

###  AllowOffice12Versioning

**● AllowOffice12Versioning**: *`boolean`*

*Defined in DavEngine.ts:129*

___
<a id="autoputunderversioncontrol"></a>

###  AutoPutUnderVersionControl

**● AutoPutUnderVersionControl**: *`boolean`*

*Defined in DavEngine.ts:103*

Determines if placing file under version control is automatic.
*__value__*: Boolean value indicating if items must be put under version control before content or properties update. Default is true.

*__remarks__*: Determines whether items will be placed under version control automatically or explicit request from client shall be made to put an item under version control.

*__remarks__*: If this property is true the {@link IVersionableItemAsync.PutUnderVersionControlAsync} will be called after item is created and prior item content or properties update.

___
<a id="calculatecontentlength"></a>

###  CalculateContentLength

**● CalculateContentLength**: *`boolean`*

*Defined in DavEngine.ts:81*

Indicates if response content length is calculated. Default is true.
*__value__*: Boolean value indicating if content length will be calculated in {@link DavEngine.RunAsync} method. Default is true.

*__remarks__*: If this property is set to true engine will calculate output content length and set [DavResponse.ContentLength](l_.davresponse#contentlength) property before returning from {@link RunAsync} method. If you would like to send chunked responses you must set this property to false.

*__remarks__*: ASP.NET will send chunked responses only to GET verb if HttpContext.Current.Response.BufferOutput = false and request is HTTP 1.1. Responses to all other verbs will not be chunked.

*__remarks__*: To send chunked responses from HttpListener you must set this property to false and set HttpListenerContext.Response.SendChunked = true. If SendChunked=false and CalculateContentLength=false than HttpListener will not send any response because the content length will be unknown.

*__remarks__*: Responses must not include both Content-Length header and Transfer-Encoding: chunked header. If server is sending chunked response client application will not be able to detect content length. Downloading a large file using download manager client will not be able to see the entire content length and evaluate time required for download.

___
<a id="contentencoding"></a>

###  ContentEncoding

**● ContentEncoding**: *`BufferEncoding`*

*Defined in DavEngine.ts:110*

Gets or sets the HTTP character set of the output stream. Default is UTF-8.
*__value__*: A Encoding object that contains information about the character set of the response. Default is UTF-8.

___
<a id="corsallowedfor"></a>

###  CorsAllowedFor

**● CorsAllowedFor**: *`string`*

*Defined in DavEngine.ts:92*

Enables or disables CORS.
*__remarks__*: If this property is set to _CORS will be enabled for in all domains. In this case, if the Origin request header is available the Engine will extract the value of the Origin header and set the Access-Control-Allow-Origin header to the value of the Origin header. If Origin header is not available the Access-Control-Allow-Origin header will be set to '_'.

*__remarks__*: To enable CORS for a specific domain set this property to the name of the of the domain. To disable CORS set this property to null or empty string.

*__remarks__*: If CORS is enabled Access-Control headers are included in all responses.

*__value__*: Domain for which CORS is enabled. Null or empty string if CORS is disabled. Default is * - CORS is enabled for all domains.

___
<a id="license"></a>

###  License

**● License**: *`string`*

*Defined in DavEngine.ts:65*

Gets or sets the license text.
*__value__*: License string.

___
<a id="logger"></a>

###  Logger

**● Logger**: *[ILogger](l_.ilogger)*

*Defined in DavEngine.ts:122*

ILogger instance which engine will use for logging.
*__remarks__*: By default this is [DefaultLoggerImpl](l_.defaultloggerimpl) .

___
<a id="outputxmlformatting"></a>

###  OutputXmlFormatting

**● OutputXmlFormatting**: *`boolean`*

*Defined in DavEngine.ts:127*

Specifies whether XML written to the output will be formatted. Default is @b false.

___
<a id="usefulluris"></a>

###  UseFullUris

**● UseFullUris**: *`boolean`*

*Defined in DavEngine.ts:116*

Specifies whether engine shall use full or relative urls. Default is true.
*__remarks__*: By default full urls are used.

___
<a id="methodhandlers"></a>

###  methodHandlers

**● methodHandlers**: *`IDictionary`<`string`, [IMethodHandler](l_.imethodhandler)>*

*Defined in DavEngine.ts:59*

___
<a id="propertyhandlers"></a>

###  propertyHandlers

**● propertyHandlers**: *`IDictionary`<`string`, [IPropertyHandler](l_.ipropertyhandler)>*

*Defined in DavEngine.ts:60*

___

## Methods

<a id="getallprop"></a>

###  GetAllProp

▸ **GetAllProp**(): `IList`<[PropertyName](l_.propertyname)>

*Defined in DavEngine.ts:348*

**Returns:** `IList`<[PropertyName](l_.propertyname)>

___
<a id="getpropertiesforitem"></a>

###  GetPropertiesForItem

▸ **GetPropertiesForItem**(item: *[IHierarchyItem](l_.ihierarchyitem)*): `IEnumerable`<[PropertyName](l_.propertyname)>

*Defined in DavEngine.ts:367*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](l_.ihierarchyitem) |

**Returns:** `IEnumerable`<[PropertyName](l_.propertyname)>

___
<a id="registermethodhandler"></a>

###  RegisterMethodHandler

▸ **RegisterMethodHandler**(method: *`string`*, handler: *[IMethodHandler](l_.imethodhandler)*): [IMethodHandler](l_.imethodhandler)

*Defined in DavEngine.ts:173*

Registers custom method handler.
*__remarks__*: Using this method you can register custom method handler to be called by the engine. If the handler for the specified method was already defined it is returned from this method.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| method | `string` |  HTTP verb. |
| handler | [IMethodHandler](l_.imethodhandler) |  Custom handled implementing [IMethodHandler](l_.imethodhandler) interface. |

**Returns:** [IMethodHandler](l_.imethodhandler)
Original handler if any.

___
<a id="registeroptionshandler"></a>

###  RegisterOptionsHandler

▸ **RegisterOptionsHandler**(name: *`string`*, handler: *[IOptionsHandler](l_.ioptionshandler)*): [IOptionsHandler](l_.ioptionshandler)

*Defined in DavEngine.ts:219*

Registers custom options handler.
*__remarks__*: Using this method you can register custom options handler to be called by the engine. If the handler for the specified token was already defined it is returned from this method. The original handler can be saved and called later from your custom handler.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  Token that will be added to 'DAV' header for OPTIONS response. |
| handler | [IOptionsHandler](l_.ioptionshandler) |  Custom handled implementing [IOptionsHandler](l_.ioptionshandler) interface. |

**Returns:** [IOptionsHandler](l_.ioptionshandler)
Original handler if any.

___
<a id="registerpropertyhandler"></a>

###  RegisterPropertyHandler

▸ **RegisterPropertyHandler**(propName: *`string`*, handler: *[IPropertyHandler](l_.ipropertyhandler)*): [IPropertyHandler](l_.ipropertyhandler)

*Defined in DavEngine.ts:196*

Registers custom property handler.
*__remarks__*: Property handler allows formatting of property values to XML and reading property values from XML. Using this method you can register custom property handler to be called by the engine. If the handler for the specified property was already defined it is returned from this method. The original handler can be saved and called later from your custom handler.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| propName | `string` |  Property name. |
| handler | [IPropertyHandler](l_.ipropertyhandler) |  Custom handled implementing [IPropertyHandler](l_.ipropertyhandler) interface. |

**Returns:** [IPropertyHandler](l_.ipropertyhandler)
Original handler if any.

___
<a id="registerreporthandler"></a>

###  RegisterReportHandler

▸ **RegisterReportHandler**(name: *`string`*, namespace: *`string`*, handler: *[IReportHandler](l_.ireporthandler)*): [IReportHandler](l_.ireporthandler)

*Defined in DavEngine.ts:235*

Registers custom report handler.
*__remarks__*: Using this method you can register custom report handler to be called by the engine. If the handler for the specified token was already defined it is returned from this method. The original handler can be saved and called later from your custom handler.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  Report element name. |
| namespace | `string` |  Report namespace. |
| handler | [IReportHandler](l_.ireporthandler) |  Custom handled implementing [IReportHandler](l_.ireporthandler) interface. |

**Returns:** [IReportHandler](l_.ireporthandler)
Original handler if any.

___
<a id="run"></a>

###  Run

▸ **Run**(context: *[DavContextBase](l_.davcontextbase)*): `Promise`<`void`>

*Defined in DavEngine.ts:249*

Processes WebDAV request and generates WebDAV response.
*__desc__*: You must call Run method in each request to your WebDAV server passing your context class derived from [DavContextBase](l_.davcontextbase) as input parameter.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |  Instance of your context class derived from [DavContextBase](l_.davcontextbase) class. |

**Returns:** `Promise`<`void`>

___
<a id="disposesafe"></a>

### `<Static>` DisposeSafe

▸ **DisposeSafe**(item: *[IHierarchyItem](l_.ihierarchyitem)*): `void`

*Defined in DavEngine.ts:361*

If item is not null and item implements {@link IDisposable} calls {@link IDisposable.Dispose} wrapped in try-catch block.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](l_.ihierarchyitem) |  Item that can optionally implement {@link IDisposable}. |

**Returns:** `void`

___

