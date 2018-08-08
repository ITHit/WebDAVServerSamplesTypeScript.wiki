[ithit.webdav.server](../README.md) > [DavContextBase](../classes/davcontextbase.md)

# Class: DavContextBase

Serves as the abstract base class for WebDAV context.
*__remarks__*: Context holds request, response and provides item factory method @see GetHierarchyItemAsync .

*__remarks__*: When you inherit from WebDAV Context class, you must override @see GetHierarchyItemAsync method. In this method you will search for file, folder, version or history item in your storage by path provided and return it to WebDAV engine.

*__remarks__*: In each HTTP request you will create separate instance of your class derived from WebDAV Context with one of its overloaded constructors and pass it to @see DavEngineAsync.RunAsync

*__remarks__*: You can implement your own request and response classes to run the Engine in virtually any hosting environment.

*__threadsafety__*: Instance members of this class are not thread safe. You must create a separate instance of @see DavContextBaseAsync class for each request.

*__example__*: ##### HttpListener-based server:

```csharp
class Program
{
    static void Main(string[] args)
    {
        HttpListener listener = new HttpListener();
        listener.Prefixes.Add("http://localhost:8080/");
        listener.Start();
        DavEngine engine = new DavEngine();

        while (true)
        {
            HttpListenerContext context = listener.GetContext();
            MacOsXPreprocessor.Process(context.Request); // fixes headers for Mac OS X v10.5.3 or later

            if (!userAutorized(context))
            {
                context.Response.StatusCode = 401;
                showLoginDialog(context, context.Response);
                closeResponse(context);
                continue;
            }

            context.Response.SendChunked = false;

            var davContext = new MyDavContext(context, listener.Prefixes);
            engine.Run(ntfsDavContext);

            if (context.Response.StatusCode == 401)
            {
               showLoginDialog(context, context.Response);
            }

            closeResponse(context);
        }
    }
}
```

## Hierarchy

**DavContextBase**

## Index

### Constructors

* [constructor](davcontextbase.md#constructor)

### Properties

* [Engine](davcontextbase.md#engine)
* [Exception](davcontextbase.md#exception)
* [Request](davcontextbase.md#request)
* [Response](davcontextbase.md#response)

### Methods

* [BeforeResponseAsync](davcontextbase.md#beforeresponseasync)
* [EnsureBeforeResponseWasCalledAsync](davcontextbase.md#ensurebeforeresponsewascalledasync)
* [GetHierarchyItemAsync](davcontextbase.md#gethierarchyitemasync)
* [LocalizeSatus](davcontextbase.md#localizesatus)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavContextBase**(request: *[DavRequest](davrequest.md)*, response: *[DavResponse](davresponse.md)*): [DavContextBase](davcontextbase.md)

*Defined in [DavContextBase.ts:88](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavContextBase.ts#L88)*

Initializes a new instance of the WebDAV context. Initializes @see Request and @see Response properties.

**Parameters:**

| Param | Type |
| ------ | ------ |
| request | [DavRequest](davrequest.md) |
| response | [DavResponse](davresponse.md) |

**Returns:** [DavContextBase](davcontextbase.md)

___

## Properties

<a id="engine"></a>

###  Engine

**● Engine**: *[DavEngine](davengine.md)*

*Defined in [DavContextBase.ts:103](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavContextBase.ts#L103)*

Instance of DavEngine which is currently executing the request.

___
<a id="exception"></a>

###  Exception

**● Exception**: *`Exception`*

*Defined in [DavContextBase.ts:72](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavContextBase.ts#L72)*

Exception which occurred during request execution.
*__remarks__*: This can be either exception raised by your implementation or exception raised be engine internally. In your @see BeforeResponse implementation you will use it to see if processing was successful or not and to commit or rollback a transaction.

*__remarks__*: This exception will be sent to client.

___
<a id="request"></a>

###  Request

**● Request**: *[DavRequest](davrequest.md)*

*Defined in [DavContextBase.ts:80](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavContextBase.ts#L80)*

Object representing current request.
*__remarks__*: This may not be necesserily the request that was passed to the constructor because engine may wraps the request and response.

___
<a id="response"></a>

###  Response

**● Response**: *[DavResponse](davresponse.md)*

*Defined in [DavContextBase.ts:88](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavContextBase.ts#L88)*

Object representing current response.
*__remarks__*: This may not be necesserily the response that was passed to the constructor because engine may wrap the request and response.

___

## Methods

<a id="beforeresponseasync"></a>

### `<Abstract>` BeforeResponseAsync

▸ **BeforeResponseAsync**(): `Promise`<`void`>

*Defined in [DavContextBase.ts:115](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavContextBase.ts#L115)*

This method is called right before engine starts writing response.
*__remarks__*: Specifically this method is called when the request is parsed, engine has called all methods which shall change state of an item and is ready to start writing response.

*__remarks__*: However methods of interfaces which read data may also be called after this method.

*__remarks__*: This method can be overriden to either commit or rollback transaction.

*__remarks__*: In your implementation of @see IMethodHandlerAsync you need to call @see EnsureBeforeResponseWasCalledAsync instead of this method to avoid double execution.

**Returns:** `Promise`<`void`>

___
<a id="ensurebeforeresponsewascalledasync"></a>

###  EnsureBeforeResponseWasCalledAsync

▸ **EnsureBeforeResponseWasCalledAsync**(): `Promise`<`void`>

*Defined in [DavContextBase.ts:123](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavContextBase.ts#L123)*

Calls @see BeforeResponseAsync only first time this method is invoked.

**Returns:** `Promise`<`void`>

___
<a id="gethierarchyitemasync"></a>

### `<Abstract>` GetHierarchyItemAsync

▸ **GetHierarchyItemAsync**(path: *`string`*): `Promise`<`void`>

*Defined in [DavContextBase.ts:152](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavContextBase.ts#L152)*

Implementation of this abstract method is used by WebDAV engine to find hierarchy item objects by path.
*__remarks__*: When you inherit from the WebDAV Context class, you must override this abstract method. For WebDAV Class 1 and Class 2 server in this method implementation you will search for file or folder in your storage by path provided and return it to WebDAV engine. For DeltaV server in addition to folder or file item you will return version and history items.

**Parameters:**

| Param | Type |
| ------ | ------ |
| path | `string` |

**Returns:** `Promise`<`void`>
Hierarchy item object referenced by the specified path or null if hierarchy item not found.

___
<a id="localizesatus"></a>

###  LocalizeSatus

▸ **LocalizeSatus**(status: *[DavStatus](davstatus.md)*): [DavStatus](davstatus.md)

*Defined in [DavContextBase.ts:138](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/DavContextBase.ts#L138)*

May be overriden to localize HTTP status message.

**Parameters:**

| Param | Type |
| ------ | ------ |
| status | [DavStatus](davstatus.md) |

**Returns:** [DavStatus](davstatus.md)
Localized status which will be written to the response.

___

