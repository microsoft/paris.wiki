[wcdportal.paris](../README.md) > ["models/api-call.model"](../modules/_models_api_call_model_.md) > [ApiCallConfig](../interfaces/_models_api_call_model_.apicallconfig.md)

# Interface: ApiCallConfig

## Type parameters
#### TResult 
#### TInput 
#### TRawData 
## Hierarchy

 [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md)<`TResult`>

**↳ ApiCallConfig**

## Index

### Properties

* [baseUrl](_models_api_call_model_.apicallconfig.md#baseurl)
* [cache](_models_api_call_model_.apicallconfig.md#cache)
* [endpoint](_models_api_call_model_.apicallconfig.md#endpoint)
* [fixedData](_models_api_call_model_.apicallconfig.md#fixeddata)
* [method](_models_api_call_model_.apicallconfig.md#method)
* [name](_models_api_call_model_.apicallconfig.md#name)
* [parse](_models_api_call_model_.apicallconfig.md#parse)
* [parseData](_models_api_call_model_.apicallconfig.md#parsedata)
* [parseQuery](_models_api_call_model_.apicallconfig.md#parsequery)
* [separateArrayParams](_models_api_call_model_.apicallconfig.md#separatearrayparams)
* [timeout](_models_api_call_model_.apicallconfig.md#timeout)
* [type](_models_api_call_model_.apicallconfig.md#type)

---

## Properties

<a id="baseurl"></a>

### `<Optional>` baseUrl

**● baseUrl**: *[EntityConfigFunctionOrValue](../modules/_entity_entity_config_.md#entityconfigfunctionorvalue)*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[baseUrl](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#baseurl)*

*Defined in [models/api-call-backend-config.interface.ts:9](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L9)*

___
<a id="cache"></a>

### `<Optional>` cache

**● cache**: * `boolean` &#124; [DataCacheSettings](_services_cache_.datacachesettings.md)<`TResult`>
*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[cache](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#cache)*

*Defined in [models/api-call-backend-config.interface.ts:8](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L8)*

___
<a id="endpoint"></a>

### `<Optional>` endpoint

**● endpoint**: *[EntityConfigFunctionOrValue](../modules/_entity_entity_config_.md#entityconfigfunctionorvalue)*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[endpoint](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#endpoint)*

*Defined in [models/api-call-backend-config.interface.ts:7](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L7)*

___
<a id="fixeddata"></a>

### `<Optional>` fixedData

**● fixedData**: *`object`*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[fixedData](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#fixeddata)*

*Defined in [models/api-call-backend-config.interface.ts:10](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L10)*

#### Type declaration

[index: `string`]: `any`

___
<a id="method"></a>

### `<Optional>` method

**● method**: *[RequestMethod](../modules/_services_http_service_.md#requestmethod)*

*Defined in [models/api-call.model.ts:17](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call.model.ts#L17)*

___
<a id="name"></a>

###  name

**● name**: *`string`*

*Defined in [models/api-call.model.ts:14](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call.model.ts#L14)*

___
<a id="parse"></a>

### `<Optional>` parse

**● parse**: *`function`*

*Defined in [models/api-call.model.ts:16](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call.model.ts#L16)*

#### Type declaration
▸(data?: *`any`*, input?: *`TInput`*): `TResult`

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` data | `any` |
| `Optional` input | `TInput` |

**Returns:** `TResult`

___
<a id="parsedata"></a>

### `<Optional>` parseData

**● parseData**: *`function`*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[parseData](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#parsedata)*

*Defined in [models/api-call-backend-config.interface.ts:12](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L12)*

#### Type declaration
▸(data: *`TRawData`*, config?: *[ParisConfig](_config_paris_config_.parisconfig.md)*, query?: *[DataQuery](_dataset_data_query_.dataquery.md)*): `TResult`

**Parameters:**

| Param | Type |
| ------ | ------ |
| data | `TRawData` |
| `Optional` config | [ParisConfig](_config_paris_config_.parisconfig.md) |
| `Optional` query | [DataQuery](_dataset_data_query_.dataquery.md) |

**Returns:** `TResult`

___
<a id="parsequery"></a>

### `<Optional>` parseQuery

**● parseQuery**: *`function`*

*Defined in [models/api-call.model.ts:15](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call.model.ts#L15)*

#### Type declaration
▸(input: *`TInput`*): [HttpOptions](_services_http_service_.httpoptions.md)

**Parameters:**

| Param | Type |
| ------ | ------ |
| input | `TInput` |

**Returns:** [HttpOptions](_services_http_service_.httpoptions.md)

___
<a id="separatearrayparams"></a>

### `<Optional>` separateArrayParams

**● separateArrayParams**: *`boolean`*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[separateArrayParams](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#separatearrayparams)*

*Defined in [models/api-call-backend-config.interface.ts:11](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L11)*

___
<a id="timeout"></a>

### `<Optional>` timeout

**● timeout**: *`number`*

*Defined in [models/api-call.model.ts:18](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call.model.ts#L18)*

___
<a id="type"></a>

### `<Optional>` type

**● type**: *`object`*

*Defined in [models/api-call.model.ts:19](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call.model.ts#L19)*

#### Type declaration

 constructor : function
⊕ **new __type**(): `TResult`

*Defined in [models/api-call.model.ts:19](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call.model.ts#L19)*

**Returns:** `TResult`

___

