[ithit.webdav.server](../wiki) > [DavContext](davcontext)

# Class: DavContext

Implementation of [DavContext](davcontext). Resolves hierarchy items by paths.

## Hierarchy

 [DavContextBase](davcontextbase)

**↳ DavContext**

## Index

### Constructors

* [constructor](davcontext#constructor)

### Properties

* [Engine](davcontext#engine)
* [Exception](davcontext#exception)
* [Identity](davcontext#identity)
* [Logger](davcontext#logger)
* [RepositoryPath](davcontext#repositorypath)
* [Request](davcontext#request)
* [Response](davcontext#response)

### Accessors

* [UserName](davcontext#username)

### Methods

* [BeforeResponse](davcontext#beforeresponse)
* [EnsureBeforeResponseWasCalled](davcontext#ensurebeforeresponsewascalled)
* [GetHierarchyItem](davcontext#gethierarchyitem)
* [LocalizeSatus](davcontext#localizesatus)
* [MapPath](davcontext#mappath)
* [SetStatus](davcontext#setstatus)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavContext**(listenerContext: *[DavRequest](extensibility.davrequest)*, prefixes: *[DavResponse](extensibility.davresponse)*, principal: *`any`*, repositoryPath: *`string`*, logger: *[ILogger](ilogger)*): [DavContext](davcontext)

*Overrides [DavContextBase](davcontextbase).[constructor](davcontextbase#constructor)*

*Defined in DavContext.ts:38*

Initializes a new instance of the DavContext class.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| listenerContext | [DavRequest](extensibility.davrequest) |  @see HttpListenerContext instance. |
| prefixes | [DavResponse](extensibility.davresponse) |  Http listener prefixes. |
| principal | `any` |
| repositoryPath | `string` |  Local path to repository. |
| logger | [ILogger](ilogger) |  @see ILogger instance. |

**Returns:** [DavContext](davcontext)

___

## Properties

<a id="engine"></a>

###  Engine

**● Engine**: *[DavEngine](davengine)*

*Inherited from [DavContextBase](davcontextbase).[Engine](davcontextbase#engine)*

*Defined in DavContextBase.ts:63*

Instance of DavEngine which is currently executing the request.

___
<a id="exception"></a>

###  Exception

**● Exception**: *`Exception`*

*Inherited from [DavContextBase](davcontextbase).[Exception](davcontextbase#exception)*

*Defined in DavContextBase.ts:32*

Exception which occurred during request execution.
*__remarks__*: This can be either exception raised by your implementation or exception raised be engine internally. In your {@link DavContextBase.BeforeResponseAsync} implementation you will use it to see if processing was successful or not and to commit or rollback a transaction.

*__remarks__*: This exception will be sent to client.

___
<a id="identity"></a>

###  Identity

**● Identity**: *`any`*

*Defined in DavContext.ts:38*

Gets currently authenticated user.

Currently logged in identity.

___
<a id="logger"></a>

###  Logger

**● Logger**: *[ILogger](ilogger)*

*Defined in DavContext.ts:21*

Gets WebDAV Logger instance.

___
<a id="repositorypath"></a>

###  RepositoryPath

**● RepositoryPath**: *`string`*

*Defined in DavContext.ts:18*

Path to the folder which become available via WebDAV.

___
<a id="request"></a>

###  Request

**● Request**: *[DavRequest](extensibility.davrequest)*

*Inherited from [DavContextBase](davcontextbase).[Request](davcontextbase#request)*

*Defined in DavContextBase.ts:40*

Object representing current request.
*__remarks__*: This may not be necesserily the request that was passed to the constructor because engine may wraps the request and response.

___
<a id="response"></a>

###  Response

**● Response**: *[DavResponse](extensibility.davresponse)*

*Inherited from [DavContextBase](davcontextbase).[Response](davcontextbase#response)*

*Defined in DavContextBase.ts:48*

Object representing current response.
*__remarks__*: This may not be necesserily the response that was passed to the constructor because engine may wrap the request and response.

___

## Accessors

<a id="username"></a>

###  UserName

getUserName(): `string`

*Defined in DavContext.ts:27*

Gets user name.
*__remarks__*: In case of windows authentication returns user name without domain part.

**Returns:** `string`

___

## Methods

<a id="beforeresponse"></a>

###  BeforeResponse

▸ **BeforeResponse**(): `void`

*Inherited from [DavContextBase](davcontextbase).[BeforeResponse](davcontextbase#beforeresponse)*

*Defined in DavContextBase.ts:75*

This method is called right before engine starts writing response.
*__remarks__*: Specifically this method is called when the request is parsed, engine has called all methods which shall change state of an item and is ready to start writing response.

*__remarks__*: However methods of interfaces which read data may also be called after this method.

*__remarks__*: This method can be overriden to either commit or rollback transaction.

*__remarks__*: In your implementation of [IMethodHandler](extensibility.imethodhandler) you need to call {@link DavContextBase.EnsureBeforeResponseWasCalledAsync} instead of this method to avoid double execution.

**Returns:** `void`

___
<a id="ensurebeforeresponsewascalled"></a>

###  EnsureBeforeResponseWasCalled

▸ **EnsureBeforeResponseWasCalled**(): `void`

*Inherited from [DavContextBase](davcontextbase).[EnsureBeforeResponseWasCalled](davcontextbase#ensurebeforeresponsewascalled)*

*Defined in DavContextBase.ts:80*

Calls {@link DavContextBase.BeforeResponseAsync} only first time this method is invoked.

**Returns:** `void`

___
<a id="gethierarchyitem"></a>

###  GetHierarchyItem

▸ **GetHierarchyItem**(path: *`string`*):  [IHierarchyItem](ihierarchyitem) &#124; `null`

*Overrides [DavContextBase](davcontextbase).[GetHierarchyItem](davcontextbase#gethierarchyitem)*

*Defined in DavContext.ts:66*

Creates [IHierarchyItem](ihierarchyitem) instance by path.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| path | `string` |  Item relative path including query string. |

**Returns:**  [IHierarchyItem](ihierarchyitem) &#124; `null`

Instance of corresponding {@link IHierarchyItem} or null if item is not found.

___
<a id="localizesatus"></a>

###  LocalizeSatus

▸ **LocalizeSatus**(status: *[DavStatus](davstatus)*): [DavStatus](davstatus)

*Inherited from [DavContextBase](davcontextbase).[LocalizeSatus](davcontextbase#localizesatus)*

*Defined in DavContextBase.ts:95*

May be overriden to localize HTTP status message.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| status | [DavStatus](davstatus) |  Status to be localized. |

**Returns:** [DavStatus](davstatus)
Localized status which will be written to the response.

___
<a id="mappath"></a>

###  MapPath

▸ **MapPath**(relativePath: *`string`*): `string`

*Defined in DavContext.ts:95*

Returns the physical file path that corresponds to the specified virtual path on the Web server.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| relativePath | `string` |  Path relative to WebDAV root folder. |

**Returns:** `string`
Corresponding path in file system.

___
<a id="setstatus"></a>

###  SetStatus

▸ **SetStatus**(status: *[DavStatus](davstatus)*): `void`

*Inherited from [DavContextBase](davcontextbase).[SetStatus](davcontextbase#setstatus)*

*Defined in DavContextBase.ts:111*

**Parameters:**

| Param | Type |
| ------ | ------ |
| status | [DavStatus](davstatus) |

**Returns:** `void`

___

