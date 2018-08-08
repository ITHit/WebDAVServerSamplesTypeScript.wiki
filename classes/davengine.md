[ithit.webdav.server](../wiki) > [DavEngine](davengine)

# Class: DavEngine

The DavEngine class provides the core implementation for WebDAV engine.
*__desc__*: Engine parses XML send by WebDAV client, processes requests making calls to your implementations of WebDAV interfaces (@see IHierarchyItemAsync , @see IFolderAsync , @see IFileAsync and other) and finally generates XML response.

*__desc__*: In each HTTP request you will create separate instance of your class derived from @see DavContextBaseAsync class and pass it to the @see DavEngineAsync.RunAsync method. Via the context, engine receives all necessary information about hosting environment.

*__desc__*: You must set @see License property before you can use the engine.

*__desc__*: All updates invoked within one request execution shall be inside one transactions. Transaction can be committed or rollbacked in @see DavContextBaseAsync.BeforeResponseAsync method, which is called right before starting sending response to client. After this method is called, no methods of interfaces which update state will be called. However methods which read state can be called.

*__threadsafety__*: Method @see RunAsync is threadsafe. All other members are not threadsafe. You can create a single instance of DavEngine, initialize it onces and use to serve all requests from different threads.

*__example__*: HttpListener-based server:

```csharp
class Program
{
    static void Main(string[] args)
    {
        HttpListener listener = new HttpListener();
        listener.Prefixes.Add("http://localhost:8080/");
        listener.Start();
        DavEngine engine = new DavEngine();
        engine.License = "...";
        while (true)
        {
            HttpListenerContext context = listener.GetContext();
            engine.Run(new MyContext(context, listener.Prefixes));
            try
            {
                context.Response.Close();
            }
            catch
            {
                // client closed connection before the content was sent
            }
        }
    }
}
```

## Hierarchy

**DavEngine**

## Index

### Constructors

* [constructor](davengine#constructor)

### Properties

* [AllowOffice12Versioning](davengine#allowoffice12versioning)
* [AutoPutUnderVersionControl](davengine#autoputunderversioncontrol)
* [CalculateContentLength](davengine#calculatecontentlength)
* [ContentEncoding](davengine#contentencoding)
* [CorsAllowedFor](davengine#corsallowedfor)
* [License](davengine#license)
* [Logger](davengine#logger)
* [OutputXmlFormatting](davengine#outputxmlformatting)
* [UseFullUris](davengine#usefulluris)

### Methods

* [RegisterMethodHandler](davengine#registermethodhandler)
* [RegisterOptionsHandler](davengine#registeroptionshandler)
* [RegisterPropertyHandler](davengine#registerpropertyhandler)
* [RegisterReportHandler](davengine#registerreporthandler)
* [RunAsync](davengine#runasync)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavEngine**(): [DavEngine](davengine)

*Defined in [DavEngine.ts:138](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L138)*

Initializes a new instance of the DavEngine class.

**Returns:** [DavEngine](davengine)

___

## Properties

<a id="allowoffice12versioning"></a>

###  AllowOffice12Versioning

**● AllowOffice12Versioning**: *`boolean`*

*Defined in [DavEngine.ts:138](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L138)*

___
<a id="autoputunderversioncontrol"></a>

###  AutoPutUnderVersionControl

**● AutoPutUnderVersionControl**: *`boolean`*

*Defined in [DavEngine.ts:112](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L112)*

Determines if placing file under version control is automatic.
*__value__*: Boolean value indicating if items must be put under version control before content or properties update. Default is true.

*__remarks__*: Determines whether items will be placed under version control automatically or explicit request from client shall be made to put an item under version control.

*__remarks__*: If this property is true the @see IVersionableItemAsync.PutUnderVersionControlAsync will be called after item is created and prior item content or properties update.

___
<a id="calculatecontentlength"></a>

###  CalculateContentLength

**● CalculateContentLength**: *`boolean`*

*Defined in [DavEngine.ts:90](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L90)*

Indicates if response content length is calculated. Default is true.
*__value__*: Boolean value indicating if content length will be calculated in @see RunAsync method. Default is true.

*__remarks__*: If this property is set to true engine will calculate output content length and set @see DavResponse.ContentLength property before returning from @see RunAsync method. If you would like to send chunked responses you must set this property to false.

*__remarks__*: ASP.NET will send chunked responses only to GET verb if HttpContext.Current.Response.BufferOutput = false and request is HTTP 1.1. Responses to all other verbs will not be chunked.

*__remarks__*: To send chunked responses from HttpListener you must set this property to false and set HttpListenerContext.Response.SendChunked = true. If SendChunked=false and CalculateContentLength=false than HttpListener will not send any response because the content length will be unknown.

*__remarks__*: Responses must not include both Content-Length header and Transfer-Encoding: chunked header. If server is sending chunked response client application will not be able to detect content length. Downloading a large file using download manager client will not be able to see the entire content length and evaluate time required for download.

___
<a id="contentencoding"></a>

###  ContentEncoding

**● ContentEncoding**: *`BufferEncoding`*

*Defined in [DavEngine.ts:119](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L119)*

Gets or sets the HTTP character set of the output stream. Default is UTF-8.
*__value__*: A Encoding object that contains information about the character set of the response. Default is UTF-8.

___
<a id="corsallowedfor"></a>

###  CorsAllowedFor

**● CorsAllowedFor**: *`string`*

*Defined in [DavEngine.ts:101](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L101)*

Enables or disables CORS.
*__remarks__*: If this property is set to _CORS will be enabled for in all domains. In this case, if the Origin request header is available the Engine will extract the value of the Origin header and set the Access-Control-Allow-Origin header to the value of the Origin header. If Origin header is not available the Access-Control-Allow-Origin header will be set to '_'.

*__remarks__*: To enable CORS for a specific domain set this property to the name of the of the domain. To disable CORS set this property to null or empty string.

*__remarks__*: If CORS is enabled Access-Control headers are included in all responses.

*__value__*: Domain for which CORS is enabled. Null or empty string if CORS is disabled. Default is * - CORS is enabled for all domains.

___
<a id="license"></a>

###  License

**● License**: *`string`*

*Defined in [DavEngine.ts:74](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L74)*

Gets or sets the license text.
*__value__*: License string.

*__example__*: Make sure you do not make any changes in Data and Signature tags as license validation will fail in this case.

```csharp
engine.License = File.ReadAllText(HttpContext.Current.Request.PhysicalApplicationPath + "License.lic");
```

___
<a id="logger"></a>

###  Logger

**● Logger**: *[ILogger](ilogger)*

*Defined in [DavEngine.ts:131](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L131)*

ILogger instance which engine will use for logging.
*__remarks__*: By default this is @see DefaultLoggerImpl .

___
<a id="outputxmlformatting"></a>

###  OutputXmlFormatting

**● OutputXmlFormatting**: *`boolean`*

*Defined in [DavEngine.ts:136](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L136)*

Specifies whether XML written to the output will be formatted. Default is @b false.

___
<a id="usefulluris"></a>

###  UseFullUris

**● UseFullUris**: *`boolean`*

*Defined in [DavEngine.ts:125](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L125)*

Specifies whether engine shall use full or relative urls. Default is true.
*__remarks__*: By default full urls are used.

___

## Methods

<a id="registermethodhandler"></a>

###  RegisterMethodHandler

▸ **RegisterMethodHandler**(method: *`string`*, handler: *[IMethodHandler](imethodhandler)*): [IMethodHandler](imethodhandler)

*Defined in [DavEngine.ts:173](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L173)*

Registers custom method handler.
*__remarks__*: Using this method you can register custom method handler to be called by the engine. If the handler for the specified method was already defined it is returned from this method.

*__example__*: The original handler can be saved and called later from your custom handler.

```
<![CDATA[
DavEngine engine = new DavEngine();
MyCustomGetHandler handler = new MyCustomGetHandler();
handler.OriginalHandler = engine.RegisterMethodHandler("GET", handler);
///    MyDavContext context = new MyDavContext(...);
engine.Run(context);
]]>
```

**Parameters:**

| Param | Type |
| ------ | ------ |
| method | `string` |
| handler | [IMethodHandler](imethodhandler) |

**Returns:** [IMethodHandler](imethodhandler)
Original handler if any.

___
<a id="registeroptionshandler"></a>

###  RegisterOptionsHandler

▸ **RegisterOptionsHandler**(name: *`string`*, handler: *[IOptionsHandler](ioptionshandler)*): [IOptionsHandler](ioptionshandler)

*Defined in [DavEngine.ts:204](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L204)*

Registers custom options handler.
*__remarks__*: Using this method you can register custom options handler to be called by the engine. If the handler for the specified token was already defined it is returned from this method. The original handler can be saved and called later from your custom handler.

**Parameters:**

| Param | Type |
| ------ | ------ |
| name | `string` |
| handler | [IOptionsHandler](ioptionshandler) |

**Returns:** [IOptionsHandler](ioptionshandler)
Original handler if any.

___
<a id="registerpropertyhandler"></a>

###  RegisterPropertyHandler

▸ **RegisterPropertyHandler**(propName: *[PropertyName](propertyname)*, handler: *[IPropertyHandler](ipropertyhandler)*): [IPropertyHandler](ipropertyhandler)

*Defined in [DavEngine.ts:190](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L190)*

Registers custom property handler.
*__remarks__*: Property handler allows formatting of property values to XML and reading property values from XML. Using this method you can register custom property handler to be called by the engine. If the handler for the specified property was already defined it is returned from this method. The original handler can be saved and called later from your custom handler.

**Parameters:**

| Param | Type |
| ------ | ------ |
| propName | [PropertyName](propertyname) |
| handler | [IPropertyHandler](ipropertyhandler) |

**Returns:** [IPropertyHandler](ipropertyhandler)
Original handler if any.

___
<a id="registerreporthandler"></a>

###  RegisterReportHandler

▸ **RegisterReportHandler**(name: *`string`*, namespace: *`string`*, handler: *[IReportHandler](ireporthandler)*): [IReportHandler](ireporthandler)

*Defined in [DavEngine.ts:220](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L220)*

Registers custom report handler.
*__remarks__*: Using this method you can register custom report handler to be called by the engine. If the handler for the specified token was already defined it is returned from this method. The original handler can be saved and called later from your custom handler.

**Parameters:**

| Param | Type |
| ------ | ------ |
| name | `string` |
| namespace | `string` |
| handler | [IReportHandler](ireporthandler) |

**Returns:** [IReportHandler](ireporthandler)
Original handler if any.

___
<a id="runasync"></a>

###  RunAsync

▸ **RunAsync**(context: *[DavContextBase](davcontextbase)*): `Promise`<`any`>

*Defined in [DavEngine.ts:241](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavEngine.ts#L241)*

Processes WebDAV request and generates WebDAV response.
*__example__*: You must call Run method in each request to your WebDAV server passing your context class derived from @see DavContextBaseAsync as input parameter.

```
DavEngine engine = new DavEngine();
engine.License = "...";
...
MyContext context = new MyContext(HttpContext.Current);
engine.Run(context);
```

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](davcontextbase) |

**Returns:** `Promise`<`any`>

___

