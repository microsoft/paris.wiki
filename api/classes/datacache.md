[wcdportal.paris](../README.md) > [DataCache](../classes/datacache.md)

# Class: DataCache

## Type parameters
#### T 
## Hierarchy

**DataCache**

## Index

### Constructors

* [constructor](datacache.md#constructor)

### Properties

* [getter](datacache.md#getter)
* [obj](datacache.md#obj)
* [time](datacache.md#time)

### Methods

* [add](datacache.md#add)
* [clear](datacache.md#clear)
* [clearGetters](datacache.md#cleargetters)
* [get](datacache.md#get)
* [remove](datacache.md#remove)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DataCache**(settings?: *[DataCacheSettings](../interfaces/datacachesettings.md)<`T`>*): [DataCache](datacache.md)

*Defined in [services/cache.ts:12](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/cache.ts#L12)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` settings | [DataCacheSettings](../interfaces/datacachesettings.md)<`T`> |

**Returns:** [DataCache](datacache.md)

___

## Properties

<a id="getter"></a>

###  getter

**● getter**: *`function`*

*Defined in [services/cache.ts:7](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/cache.ts#L7)*

#### Type declaration
▸(_: *`any`*, params?: *`object`*):  `Promise`<`T`> &#124; `Observable`<`T`>

**Parameters:**

| Param | Type |
| ------ | ------ |
| _ | `any` |
| `Optional` params | `object` |

**Returns:**  `Promise`<`T`> &#124; `Observable`<`T`>

___
<a id="obj"></a>

###  obj

**● obj**: *`number`*

*Defined in [services/cache.ts:6](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/cache.ts#L6)*

___
<a id="time"></a>

###  time

**● time**: * `function` &#124; `number`
*

*Defined in [services/cache.ts:5](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/cache.ts#L5)*

___

## Methods

<a id="add"></a>

###  add

▸ **add**(key: *`any`*, value: *`T`*): [DataCache](datacache.md)<`T`>

*Defined in [services/cache.ts:80](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/cache.ts#L80)*

Adds an item to the Cached collection. If DataCache.time was specified, the item will expire after this time (in milliseconds), and will be deleted.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| key | `any` |  - |
| value | `T` |  - |

**Returns:** [DataCache](datacache.md)<`T`>

___
<a id="clear"></a>

###  clear

▸ **clear**(): `void`

*Defined in [services/cache.ts:146](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/cache.ts#L146)*

Removes all cached items

**Returns:** `void`

___
<a id="cleargetters"></a>

###  clearGetters

▸ **clearGetters**(): `void`

*Defined in [services/cache.ts:150](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/cache.ts#L150)*

**Returns:** `void`

___
<a id="get"></a>

###  get

▸ **get**(key: *`any`*, params?: *`object`*, getter?: *`function`*): `Observable`<`T`>

*Defined in [services/cache.ts:37](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/cache.ts#L37)*

Gets a value from the cache collection. If getter is specified, uses it to get the data.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| key | `any` |  - |
| `Optional` params | `object` |
| `Optional` getter | `function` |

**Returns:** `Observable`<`T`>

___
<a id="remove"></a>

###  remove

▸ **remove**(key: *`any`*): `T`

*Defined in [services/cache.ts:116](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/cache.ts#L116)*

Removes an item from the cache collection.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| key | `any` |  - |

**Returns:** `T`
The removed value, or null if none was removed

___

