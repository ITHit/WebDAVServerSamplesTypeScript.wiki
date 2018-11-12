[ithit.webdav.server](Home) > [DavContextBase](ITHit.WebDAV.Server.DavContextBase)

# Class: DavContextBase


Serves as the abstract base class for WebDAV context.



 *__remarks__*: 

Context holds request, response and provides item factory method [DavContextBase.getHierarchyItem](ITHit.WebDAV.Server.DavContextBase#gethierarchyitem) .
 



 *__remarks__*: 

When you inherit from WebDAV Context class, you must override [DavContextBase.getHierarchyItem](ITHit.WebDAV.Server.DavContextBase#gethierarchyitem) method. In this method you will search for file, folder, version or history item in your storage by path provided and return it to WebDAV engine.
 



 *__remarks__*: 

In each HTTP request you will create separate instance of your class derived from WebDAV Context with one of its overloaded constructors and pass it to [DavEngine.run](ITHit.WebDAV.Server.DavEngine#run)
 



 *__remarks__*: 

You can implement your own request and response classes to run the Engine in virtually any hosting environment.
 


 
 *__threadsafety__*: Instance members of this class are not thread safe. You must create a separate instance of [DavContextBase](ITHit.WebDAV.Server.DavContextBase) class for each request.
 


## Hierarchy

**DavContextBase**

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.DavContextBase#constructor)

### Properties

* [engine](ITHit.WebDAV.Server.DavContextBase#engine)
* [exception](ITHit.WebDAV.Server.DavContextBase#exception)
* [request](ITHit.WebDAV.Server.DavContextBase#request)
* [response](ITHit.WebDAV.Server.DavContextBase#response)

### Methods

* [beforeResponse](ITHit.WebDAV.Server.DavContextBase#beforeresponse)
* [ensureBeforeResponseWasCalled](ITHit.WebDAV.Server.DavContextBase#ensurebeforeresponsewascalled)
* [getHierarchyItem](ITHit.WebDAV.Server.DavContextBase#gethierarchyitem)
* [localizeSatus](ITHit.WebDAV.Server.DavContextBase#localizesatus)
* [setStatus](ITHit.WebDAV.Server.DavContextBase#setstatus)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavContextBase**(request: *[DavRequest](ITHit.WebDAV.Server.Extensibility.DavRequest)*, response: *[DavResponse](ITHit.WebDAV.Server.Extensibility.DavResponse)*): [DavContextBase](ITHit.WebDAV.Server.DavContextBase)

*Defined in DavContextBase.ts:51*


Initializes a new instance of the WebDAV context. Initializes [DavRequest](ITHit.WebDAV.Server.Extensibility.DavRequest) and [DavResponse](ITHit.WebDAV.Server.Extensibility.DavResponse) properties.


**Parameters:**

| Name | Type |
| ------ | ------ |
| request | [DavRequest](ITHit.WebDAV.Server.Extensibility.DavRequest) |
| response | [DavResponse](ITHit.WebDAV.Server.Extensibility.DavResponse) |

**Returns:** [DavContextBase](ITHit.WebDAV.Server.DavContextBase)

___

## Properties

<a id="engine"></a>

###  engine

**● engine**: *[DavEngine](ITHit.WebDAV.Server.DavEngine)*

*Defined in DavContextBase.ts:50*


Instance of DavEngine which is currently executing the request.


___
<a id="exception"></a>

###  exception

**● exception**: *`Error`*

*Defined in DavContextBase.ts:29*


Exception which occurred during request execution.



 *__remarks__*: 

This can be either exception raised by your implementation or exception raised be engine internally. In your [DavContextBase.beforeResponse](ITHit.WebDAV.Server.DavContextBase#beforeresponse) implementation you will use it to see if processing was successful or not and to commit or rollback a transaction.
 



 *__remarks__*: 

This exception will be sent to client.
 



___
<a id="request"></a>

###  request

**● request**: *[DavRequest](ITHit.WebDAV.Server.Extensibility.DavRequest)*

*Defined in DavContextBase.ts:37*


Object representing current request.



 *__remarks__*: 

This may not be necesserily the request that was passed to the constructor because engine may wraps the request and response.
 



___
<a id="response"></a>

###  response

**● response**: *[DavResponse](ITHit.WebDAV.Server.Extensibility.DavResponse)*

*Defined in DavContextBase.ts:45*


Object representing current response.



 *__remarks__*: 

This may not be necesserily the response that was passed to the constructor because engine may wrap the request and response.
 



___

## Methods

<a id="beforeresponse"></a>

###  beforeResponse

▸ **beforeResponse**(): `void`

*Defined in DavContextBase.ts:72*


This method is called right before engine starts writing response.



 *__remarks__*: 

Specifically this method is called when the request is parsed, engine has called all methods which shall change state of an item and is ready to start writing response.
 



 *__remarks__*: 

However methods of interfaces which read data may also be called after this method.
 



 *__remarks__*: 

This method can be overriden to either commit or rollback transaction.
 



 *__remarks__*: 

In your implementation of [IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler) you need to call [DavContextBase.ensureBeforeResponseWasCalled](ITHit.WebDAV.Server.DavContextBase#ensurebeforeresponsewascalled) instead of this method to avoid double execution.
 



**Returns:** `void`

___
<a id="ensurebeforeresponsewascalled"></a>

###  ensureBeforeResponseWasCalled

▸ **ensureBeforeResponseWasCalled**(): `void`

*Defined in DavContextBase.ts:77*


Calls [DavContextBase.beforeResponse](ITHit.WebDAV.Server.DavContextBase#beforeresponse) only first time this method is invoked.


**Returns:** `void`

___
<a id="gethierarchyitem"></a>

### `<Abstract>` getHierarchyItem

▸ **getHierarchyItem**(path: *`string`*): `Promise`<`any`>

*Defined in DavContextBase.ts:105*


Implementation of this abstract method is used by WebDAV engine to find hierarchy item objects by path.



 *__remarks__*: 

When you inherit from the WebDAV Context class, you must override this abstract method. For WebDAV Class 1 and Class 2 server in this method implementation you will search for file or folder in your storage by path provided and return it to WebDAV engine. For DeltaV server in addition to folder or file item you will return version and history items.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| path | `string` |  Path of the hierarchy item object. It is always the full path from the root of the WebDAV repository. |

**Returns:** `Promise`<`any`>
Hierarchy item object referenced by the specified path or null if hierarchy item not found.

___
<a id="localizesatus"></a>

###  localizeSatus

▸ **localizeSatus**(status: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*): [DavStatus](ITHit.WebDAV.Server.DavStatus)

*Defined in DavContextBase.ts:91*


May be overriden to localize HTTP status message.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| status | [DavStatus](ITHit.WebDAV.Server.DavStatus) |  Status to be localized. |

**Returns:** [DavStatus](ITHit.WebDAV.Server.DavStatus)
Localized status which will be written to the response.

___
<a id="setstatus"></a>

###  setStatus

▸ **setStatus**(status: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*): `void`

*Defined in DavContextBase.ts:107*

**Parameters:**

| Name | Type |
| ------ | ------ |
| status | [DavStatus](ITHit.WebDAV.Server.DavStatus) |

**Returns:** `void`

___

