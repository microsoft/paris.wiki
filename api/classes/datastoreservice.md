[wcdportal.paris](../README.md) > [DataStoreService](../classes/datastoreservice.md)

# Class: DataStoreService

## Hierarchy

**DataStoreService**

## Index

### Constructors

* [constructor](datastoreservice.md#constructor)

### Methods

* [delete](datastoreservice.md#delete)
* [get](datastoreservice.md#get)
* [request](datastoreservice.md#request)
* [save](datastoreservice.md#save)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DataStoreService**(config: *[ParisConfig](../interfaces/parisconfig.md)*): [DataStoreService](datastoreservice.md)

*Defined in [services/data-store.service.ts:8](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/data-store.service.ts#L8)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| config | [ParisConfig](../interfaces/parisconfig.md) |

**Returns:** [DataStoreService](datastoreservice.md)

___

## Methods

<a id="delete"></a>

###  delete

▸ **delete**(endpoint: *`string`*, data?: *[HttpOptions](../interfaces/httpoptions.md)*, baseUrl?: *`string`*, httpConfig?: *`AjaxRequest`*): `Observable`<`any`>

*Defined in [services/data-store.service.ts:20](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/data-store.service.ts#L20)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| endpoint | `string` |
| `Optional` data | [HttpOptions](../interfaces/httpoptions.md) |
| `Optional` baseUrl | `string` |
| `Optional` httpConfig | `AjaxRequest` |

**Returns:** `Observable`<`any`>

___
<a id="get"></a>

###  get

▸ **get**T(endpoint: *`string`*, data?: *[HttpOptions](../interfaces/httpoptions.md)*, baseUrl?: *`string`*, httpConfig?: *`AjaxRequest`*): `Observable`<`T`>

*Defined in [services/data-store.service.ts:12](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/data-store.service.ts#L12)*

**Type parameters:**

#### T 
**Parameters:**

| Param | Type |
| ------ | ------ |
| endpoint | `string` |
| `Optional` data | [HttpOptions](../interfaces/httpoptions.md) |
| `Optional` baseUrl | `string` |
| `Optional` httpConfig | `AjaxRequest` |

**Returns:** `Observable`<`T`>

___
<a id="request"></a>

###  request

▸ **request**T(method: *[RequestMethod](../#requestmethod)*, endpoint: *`string`*, data?: *[HttpOptions](../interfaces/httpoptions.md)*, baseUrl?: *`string`*, httpConfig?: *`AjaxRequest`*): `Observable`<`T`>

*Defined in [services/data-store.service.ts:24](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/data-store.service.ts#L24)*

**Type parameters:**

#### T 
**Parameters:**

| Param | Type |
| ------ | ------ |
| method | [RequestMethod](../#requestmethod) |
| endpoint | `string` |
| `Optional` data | [HttpOptions](../interfaces/httpoptions.md) |
| `Optional` baseUrl | `string` |
| `Optional` httpConfig | `AjaxRequest` |

**Returns:** `Observable`<`T`>

___
<a id="save"></a>

###  save

▸ **save**T(endpoint: *`string`*, method?: *[RequestMethod](../#requestmethod)*, data?: *[HttpOptions](../interfaces/httpoptions.md)*, baseUrl?: *`string`*, httpConfig?: *`AjaxRequest`*): `Observable`<`T`>

*Defined in [services/data-store.service.ts:16](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/data-store.service.ts#L16)*

**Type parameters:**

#### T 
**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| endpoint | `string` | - |
| `Default value` method | [RequestMethod](../#requestmethod) | &quot;POST&quot; |
| `Optional` data | [HttpOptions](../interfaces/httpoptions.md) | - |
| `Optional` baseUrl | `string` | - |
| `Optional` httpConfig | `AjaxRequest` | - |

**Returns:** `Observable`<`T`>

___

