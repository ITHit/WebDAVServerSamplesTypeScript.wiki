[ithit.webdav.server](../wiki) > [Impl](impl) > [ArgumentUtil](impl.argumentutil)

# Class: ArgumentUtil

Utility to check arguments.

## Hierarchy

**ArgumentUtil**

## Index

### Methods

* [CheckArgument](impl.argumentutil#checkargument)
* [CheckArgumentNotNull](impl.argumentutil#checkargumentnotnull)

---

## Methods

<a id="checkargument"></a>

### `<Static>` CheckArgument

▸ **CheckArgument**(b: *`boolean`*, s: *`string`*): `void`

*Defined in Impl.module/ArgumentUtil.ts:26*

Checks argument for certain condition.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| b | `boolean` |  Condition result. |
| s | `string` |  Argument name. |

**Returns:** `void`

___
<a id="checkargumentnotnull"></a>

### `<Static>` CheckArgumentNotNull

▸ **CheckArgumentNotNull**(obj: *`Object`*, paramName: *`string`*): `void`

*Defined in Impl.module/ArgumentUtil.ts:15*

Checks that argument is not null.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| obj | `Object` |  Argument to check. |
| paramName | `string` |  Argument name. |

**Returns:** `void`

___

