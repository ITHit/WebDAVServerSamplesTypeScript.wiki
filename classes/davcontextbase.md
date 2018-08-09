[ithit.webdav.server](../wiki) > [DavContextBase](davcontextbase)

# Class: DavContextBase

Serves as the abstract base class for WebDAV context.
*__remarks__*: Context holds request, response and provides item factory method [GetHierarchyItemAsync](davcontextbase#gethierarchyitemasync) .

*__remarks__*: When you inherit from WebDAV Context class, you must override [GetHierarchyItemAsync](davcontextbase#gethierarchyitemasync) method. In this method you will search for file, folder, version or history item in your storage by path provided and return it to WebDAV engine.

*__remarks__*: In each HTTP request you will create separate instance of your class derived from WebDAV Context with one of its overloaded constructors and pass it to {@link DavEngineAsync.RunAsync}

*__remarks__*: You can implement your own request and response classes to run the Engine in virtually any hosting environment.

*__threadsafety__*: Instance members of this class are not thread safe. You must create a separate instance of {@link DavContextBaseAsync} class for each request.

## Hierarchy

**DavContextBase**

## Index

### Constructors

* [constructor](davcontextbase#constructor)

### Properties

* [Engine](davcontextbase#engine)
* [Exception](davcontextbase#exception)
* [Request](davcontextbase#request)
* [Response](davcontextbase#response)

### Methods

* [BeforeResponseAsync](davcontextbase#beforeresponseasync)
* [EnsureBeforeResponseWasCalledAsync](davcontextbase#ensurebeforeresponsewascalledasync)
* [GetHierarchyItemAsync](davcontextbase#gethierarchyitemasync)
* [LocalizeSatus](davcontextbase#localizesatus)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavContextBase**(request: *[DavRequest](davrequest)*, response: *[DavResponse](davresponse)*): [DavContextBase](davcontextbase)

*Defined in [DavContextBase.ts:48](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavContextBase.ts#L48)*

Initializes a new instance of the WebDAV context. Initializes [Request](davcontextbase#request) and [Response](davcontextbase#response) properties.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| request | [DavRequest](davrequest) |  implementation. |
| response | [DavResponse](davresponse) |  implementation. |

**Returns:** [DavContextBase](davcontextbase)

___

## Properties

<a id="engine"></a>

###  Engine

**● Engine**: *[DavEngine](davengine)*

*Defined in [DavContextBase.ts:63](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavContextBase.ts#L63)*

Instance of DavEngine which is currently executing the request.

___
<a id="exception"></a>

###  Exception

**● Exception**: *`Exception`*

*Defined in [DavContextBase.ts:32](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavContextBase.ts#L32)*

Exception which occurred during request execution.
*__remarks__*: This can be either exception raised by your implementation or exception raised be engine internally. In your {@link BeforeResponse} implementation you will use it to see if processing was successful or not and to commit or rollback a transaction.

*__remarks__*: This exception will be sent to client.

___
<a id="request"></a>

###  Request

**● Request**: *[DavRequest](davrequest)*

*Defined in [DavContextBase.ts:40](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavContextBase.ts#L40)*

Object representing current request.
*__remarks__*: This may not be necesserily the request that was passed to the constructor because engine may wraps the request and response.

___
<a id="response"></a>

###  Response

**● Response**: *[DavResponse](davresponse)*

*Defined in [DavContextBase.ts:48](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavContextBase.ts#L48)*

Object representing current response.
*__remarks__*: This may not be necesserily the response that was passed to the constructor because engine may wrap the request and response.

___

## Methods

<a id="beforeresponseasync"></a>

### `<Abstract>` BeforeResponseAsync

▸ **BeforeResponseAsync**(): `Promise`<`void`>

*Defined in [DavContextBase.ts:75](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavContextBase.ts#L75)*

This method is called right before engine starts writing response.
*__remarks__*: Specifically this method is called when the request is parsed, engine has called all methods which shall change state of an item and is ready to start writing response.

*__remarks__*: However methods of interfaces which read data may also be called after this method.

*__remarks__*: This method can be overriden to either commit or rollback transaction.

*__remarks__*: In your implementation of {@link IMethodHandlerAsync} you need to call [EnsureBeforeResponseWasCalledAsync](davcontextbase#ensurebeforeresponsewascalledasync) instead of this method to avoid double execution.

**Returns:** `Promise`<`void`>

___
<a id="ensurebeforeresponsewascalledasync"></a>

###  EnsureBeforeResponseWasCalledAsync

▸ **EnsureBeforeResponseWasCalledAsync**(): `Promise`<`void`>

*Defined in [DavContextBase.ts:83](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavContextBase.ts#L83)*

Calls [BeforeResponseAsync](davcontextbase#beforeresponseasync) only first time this method is invoked.

**Returns:** `Promise`<`void`>

___
<a id="gethierarchyitemasync"></a>

### `<Abstract>` GetHierarchyItemAsync

▸ **GetHierarchyItemAsync**(path: *`string`*): `Promise`<`void`>

*Defined in [DavContextBase.ts:112](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavContextBase.ts#L112)*

Implementation of this abstract method is used by WebDAV engine to find hierarchy item objects by path.
*__remarks__*: When you inherit from the WebDAV Context class, you must override this abstract method. For WebDAV Class 1 and Class 2 server in this method implementation you will search for file or folder in your storage by path provided and return it to WebDAV engine. For DeltaV server in addition to folder or file item you will return version and history items.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| path | `string` |  Path of the hierarchy item object. It is always the full path from the root of the WebDAV repository. |

**Returns:** `Promise`<`void`>
Hierarchy item object referenced by the specified path or null if hierarchy item not found.

___
<a id="localizesatus"></a>

###  LocalizeSatus

▸ **LocalizeSatus**(status: *[DavStatus](davstatus)*): [DavStatus](davstatus)

*Defined in [DavContextBase.ts:98](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavContextBase.ts#L98)*

May be overriden to localize HTTP status message.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| status | [DavStatus](davstatus) |  Status to be localized. |

**Returns:** [DavStatus](davstatus)
Localized status which will be written to the response.

___

