[ithit.webdav.server](../wiki) > [L:](l_) > [PropStat](l_.propstat)

# Class: PropStat

Status for a number of properties to be included into multistatus response.

## Hierarchy

**PropStat**

## Index

### Constructors

* [constructor](l_.propstat#constructor)

### Accessors

* [Exception](l_.propstat#exception)
* [Properties](l_.propstat#properties)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PropStat**(property: *`IEnumerable`<[PropertyValue](l_.propertyvalue)>*, exception?: *[DavException](l_.davexception)*): [PropStat](l_.propstat)

*Defined in Impl/Multistatus/PropStat.ts:15*

Initializes new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| property | `IEnumerable`<[PropertyValue](l_.propertyvalue)> |  list of properties with the same status. |
| `Optional` exception | [DavException](l_.davexception) |

**Returns:** [PropStat](l_.propstat)

___

## Accessors

<a id="exception"></a>

###  Exception

getException():  [DavException](l_.davexception) &#124; `undefined`

*Defined in Impl/Multistatus/PropStat.ts:45*

**Returns:**  [DavException](l_.davexception) &#124; `undefined`

___
<a id="properties"></a>

###  Properties

getProperties(): `IList`<[PropertyValue](l_.propertyvalue)>

*Defined in Impl/Multistatus/PropStat.ts:41*

Retrieves list of properties with the same status.

**Returns:** `IList`<[PropertyValue](l_.propertyvalue)>
list of properties.

___

