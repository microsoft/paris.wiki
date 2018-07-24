[wcdportal.paris](../README.md) > ["services/cache"](../modules/_services_cache_.md) > [DataCache](../classes/_services_cache_.datacache.md)

# Class: DataCache

## Type parameters
#### T 
## Hierarchy

**DataCache**

## Index

### Constructors

* [constructor](_services_cache_.datacache.md#constructor)

### Properties

* [getter](_services_cache_.datacache.md#getter)
* [obj](_services_cache_.datacache.md#obj)
* [time](_services_cache_.datacache.md#time)

### Methods

* [add](_services_cache_.datacache.md#add)
* [clear](_services_cache_.datacache.md#clear)
* [clearGetters](_services_cache_.datacache.md#cleargetters)
* [get](_services_cache_.datacache.md#get)
* [remove](_services_cache_.datacache.md#remove)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DataCache**(settings?: *[DataCacheSettings](../interfaces/_services_cache_.datacachesettings.md)<`T`>*): [DataCache](_services_cache_.datacache.md)

*Defined in [services/cache.ts:12](https://github.com/Microsoft/paris/blob/07738f6/lib/services/cache.ts#L12)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` settings | [DataCacheSettings](../interfaces/_services_cache_.datacachesettings.md)<`T`> |

**Returns:** [DataCache](_services_cache_.datacache.md)

___

## Properties

<a id="getter"></a>

###  getter

**● getter**: *`function`*

*Defined in [services/cache.ts:7](https://github.com/Microsoft/paris/blob/07738f6/lib/services/cache.ts#L7)*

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

*Defined in [services/cache.ts:6](https://github.com/Microsoft/paris/blob/07738f6/lib/services/cache.ts#L6)*

___
<a id="time"></a>

###  time

**● time**: * `function` &#124; `number`
*

*Defined in [services/cache.ts:5](https://github.com/Microsoft/paris/blob/07738f6/lib/services/cache.ts#L5)*

___

## Methods

<a id="add"></a>

###  add

▸ **add**(key: *`any`*, value: *`T`*): [DataCache](_services_cache_.datacache.md)<`T`>

*Defined in [services/cache.ts:80](https://github.com/Microsoft/paris/blob/07738f6/lib/services/cache.ts#L80)*

Adds an item to the Cached collection. If DataCache.time was specified, the item will expire after this time (in milliseconds), and will be deleted.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| key | `any` |  - |
| value | `T` |  - |

**Returns:** [DataCache](_services_cache_.datacache.md)<`T`>

___
<a id="clear"></a>

###  clear

▸ **clear**(): `void`

*Defined in [services/cache.ts:146](https://github.com/Microsoft/paris/blob/07738f6/lib/services/cache.ts#L146)*

Removes all cached items

**Returns:** `void`

___
<a id="cleargetters"></a>

###  clearGetters

▸ **clearGetters**(): `void`

*Defined in [services/cache.ts:150](https://github.com/Microsoft/paris/blob/07738f6/lib/services/cache.ts#L150)*

**Returns:** `void`

___
<a id="get"></a>

###  get

▸ **get**(key: *`any`*, params?: *`object`*, getter?: *`function`*): `Observable`<`T`>

*Defined in [services/cache.ts:37](https://github.com/Microsoft/paris/blob/07738f6/lib/services/cache.ts#L37)*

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

*Defined in [services/cache.ts:116](https://github.com/Microsoft/paris/blob/07738f6/lib/services/cache.ts#L116)*

Removes an item from the cache collection.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| key | `any` |  - |

**Returns:** `T`
The removed value, or null if none was removed

___

