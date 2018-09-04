[ithit.webdav.server](../wiki) > [PropStat](propstat)

# Class: PropStat

Status for a number of properties to be included into multistatus response.

## Hierarchy

**PropStat**

## Index

### Constructors

* [constructor](propstat#constructor)

### Accessors

* [Exception](propstat#exception)
* [Properties](propstat#properties)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PropStat**(property: *`IEnumerable`<[PropertyValue](propertyvalue)>*, exception?: *[DavException](davexception)*): [PropStat](propstat)

*Defined in Impl/Multistatus/PropStat.ts:15*

Initializes new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| property | `IEnumerable`<[PropertyValue](propertyvalue)> |  list of properties with the same status. |
| `Optional` exception | [DavException](davexception) |

**Returns:** [PropStat](propstat)

___

## Accessors

<a id="exception"></a>

###  Exception

getException():  [DavException](davexception) &#124; `undefined`

*Defined in Impl/Multistatus/PropStat.ts:45*

**Returns:**  [DavException](davexception) &#124; `undefined`

___
<a id="properties"></a>

###  Properties

getProperties(): `IList`<[PropertyValue](propertyvalue)>

*Defined in Impl/Multistatus/PropStat.ts:41*

Retrieves list of properties with the same status.

**Returns:** `IList`<[PropertyValue](propertyvalue)>
list of properties.

___

