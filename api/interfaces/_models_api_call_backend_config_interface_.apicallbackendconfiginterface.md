[wcdportal.paris](../README.md) > ["models/api-call-backend-config.interface"](../modules/_models_api_call_backend_config_interface_.md) > [ApiCallBackendConfigInterface](../interfaces/_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md)

# Interface: ApiCallBackendConfigInterface

## Type parameters
#### T 
#### TRawData 
## Hierarchy

**ApiCallBackendConfigInterface**

↳  [EntityBackendConfig](_entity_entity_config_.entitybackendconfig.md)

↳  [ApiCallConfig](_models_api_call_model_.apicallconfig.md)

## Index

### Properties

* [baseUrl](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#baseurl)
* [cache](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#cache)
* [endpoint](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#endpoint)
* [fixedData](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#fixeddata)
* [parseData](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#parsedata)
* [separateArrayParams](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#separatearrayparams)

---

## Properties

<a id="baseurl"></a>

### `<Optional>` baseUrl

**● baseUrl**: *[EntityConfigFunctionOrValue](../modules/_entity_entity_config_.md#entityconfigfunctionorvalue)*

*Defined in [models/api-call-backend-config.interface.ts:9](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L9)*

___
<a id="cache"></a>

### `<Optional>` cache

**● cache**: * `boolean` &#124; [DataCacheSettings](_services_cache_.datacachesettings.md)<`T`>
*

*Defined in [models/api-call-backend-config.interface.ts:8](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L8)*

___
<a id="endpoint"></a>

### `<Optional>` endpoint

**● endpoint**: *[EntityConfigFunctionOrValue](../modules/_entity_entity_config_.md#entityconfigfunctionorvalue)*

*Defined in [models/api-call-backend-config.interface.ts:7](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L7)*

___
<a id="fixeddata"></a>

### `<Optional>` fixedData

**● fixedData**: *`object`*

*Defined in [models/api-call-backend-config.interface.ts:10](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L10)*

#### Type declaration

[index: `string`]: `any`

___
<a id="parsedata"></a>

### `<Optional>` parseData

**● parseData**: *`function`*

*Defined in [models/api-call-backend-config.interface.ts:12](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L12)*

#### Type declaration
▸(data: *`TRawData`*, config?: *[ParisConfig](_config_paris_config_.parisconfig.md)*, query?: *[DataQuery](_dataset_data_query_.dataquery.md)*): `T`

**Parameters:**

| Param | Type |
| ------ | ------ |
| data | `TRawData` |
| `Optional` config | [ParisConfig](_config_paris_config_.parisconfig.md) |
| `Optional` query | [DataQuery](_dataset_data_query_.dataquery.md) |

**Returns:** `T`

___
<a id="separatearrayparams"></a>

### `<Optional>` separateArrayParams

**● separateArrayParams**: *`boolean`*

*Defined in [models/api-call-backend-config.interface.ts:11](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L11)*

___

