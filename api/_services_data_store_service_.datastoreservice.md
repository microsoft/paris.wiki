[wcdportal.paris](../README.md) > ["services/data-store.service"](../modules/_services_data_store_service_.md) > [DataStoreService](../classes/_services_data_store_service_.datastoreservice.md)

# Class: DataStoreService

## Hierarchy

**DataStoreService**

## Index

### Constructors

* [constructor](_services_data_store_service_.datastoreservice.md#constructor)

### Methods

* [delete](_services_data_store_service_.datastoreservice.md#delete)
* [get](_services_data_store_service_.datastoreservice.md#get)
* [request](_services_data_store_service_.datastoreservice.md#request)
* [save](_services_data_store_service_.datastoreservice.md#save)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DataStoreService**(config: *[ParisConfig](../interfaces/_config_paris_config_.parisconfig.md)*): [DataStoreService](_services_data_store_service_.datastoreservice.md)

*Defined in [services/data-store.service.ts:8](https://github.com/Microsoft/paris/blob/953918e/lib/services/data-store.service.ts#L8)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| config | [ParisConfig](../interfaces/_config_paris_config_.parisconfig.md) |

**Returns:** [DataStoreService](_services_data_store_service_.datastoreservice.md)

___

## Methods

<a id="delete"></a>

###  delete

▸ **delete**(endpoint: *`string`*, data?: *[HttpOptions](../interfaces/_services_http_service_.httpoptions.md)*, baseUrl?: *`string`*, httpConfig?: *`AjaxRequest`*): `Observable`<`any`>

*Defined in [services/data-store.service.ts:20](https://github.com/Microsoft/paris/blob/953918e/lib/services/data-store.service.ts#L20)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| endpoint | `string` |
| `Optional` data | [HttpOptions](../interfaces/_services_http_service_.httpoptions.md) |
| `Optional` baseUrl | `string` |
| `Optional` httpConfig | `AjaxRequest` |

**Returns:** `Observable`<`any`>

___
<a id="get"></a>

###  get

▸ **get**T(endpoint: *`string`*, data?: *[HttpOptions](../interfaces/_services_http_service_.httpoptions.md)*, baseUrl?: *`string`*, httpConfig?: *`AjaxRequest`*): `Observable`<`T`>

*Defined in [services/data-store.service.ts:12](https://github.com/Microsoft/paris/blob/953918e/lib/services/data-store.service.ts#L12)*

**Type parameters:**

#### T 
**Parameters:**

| Param | Type |
| ------ | ------ |
| endpoint | `string` |
| `Optional` data | [HttpOptions](../interfaces/_services_http_service_.httpoptions.md) |
| `Optional` baseUrl | `string` |
| `Optional` httpConfig | `AjaxRequest` |

**Returns:** `Observable`<`T`>

___
<a id="request"></a>

###  request

▸ **request**T(method: *[RequestMethod](../modules/_services_http_service_.md#requestmethod)*, endpoint: *`string`*, data?: *[HttpOptions](../interfaces/_services_http_service_.httpoptions.md)*, baseUrl?: *`string`*, httpConfig?: *`AjaxRequest`*): `Observable`<`T`>

*Defined in [services/data-store.service.ts:24](https://github.com/Microsoft/paris/blob/953918e/lib/services/data-store.service.ts#L24)*

**Type parameters:**

#### T 
**Parameters:**

| Param | Type |
| ------ | ------ |
| method | [RequestMethod](../modules/_services_http_service_.md#requestmethod) |
| endpoint | `string` |
| `Optional` data | [HttpOptions](../interfaces/_services_http_service_.httpoptions.md) |
| `Optional` baseUrl | `string` |
| `Optional` httpConfig | `AjaxRequest` |

**Returns:** `Observable`<`T`>

___
<a id="save"></a>

###  save

▸ **save**T(endpoint: *`string`*, method?: *[RequestMethod](../modules/_services_http_service_.md#requestmethod)*, data?: *[HttpOptions](../interfaces/_services_http_service_.httpoptions.md)*, baseUrl?: *`string`*, httpConfig?: *`AjaxRequest`*): `Observable`<`T`>

*Defined in [services/data-store.service.ts:16](https://github.com/Microsoft/paris/blob/953918e/lib/services/data-store.service.ts#L16)*

**Type parameters:**

#### T 
**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| endpoint | `string` | - |
| `Default value` method | [RequestMethod](../modules/_services_http_service_.md#requestmethod) | &quot;POST&quot; |
| `Optional` data | [HttpOptions](../interfaces/_services_http_service_.httpoptions.md) | - |
| `Optional` baseUrl | `string` | - |
| `Optional` httpConfig | `AjaxRequest` | - |

**Returns:** `Observable`<`T`>

___

