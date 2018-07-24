[wcdportal.paris](../README.md) > [ApiCallConfig](../interfaces/apicallconfig.md)

# Interface: ApiCallConfig

## Type parameters
#### TResult 
#### TInput 
#### TRawData 
## Hierarchy

 [ApiCallBackendConfigInterface](apicallbackendconfiginterface.md)<`TResult`>

**↳ ApiCallConfig**

## Index

### Properties

* [baseUrl](apicallconfig.md#baseurl)
* [cache](apicallconfig.md#cache)
* [endpoint](apicallconfig.md#endpoint)
* [fixedData](apicallconfig.md#fixeddata)
* [method](apicallconfig.md#method)
* [name](apicallconfig.md#name)
* [parse](apicallconfig.md#parse)
* [parseData](apicallconfig.md#parsedata)
* [parseQuery](apicallconfig.md#parsequery)
* [separateArrayParams](apicallconfig.md#separatearrayparams)
* [timeout](apicallconfig.md#timeout)
* [type](apicallconfig.md#type)

---

## Properties

<a id="baseurl"></a>

### `<Optional>` baseUrl

**● baseUrl**: *[EntityConfigFunctionOrValue](../#entityconfigfunctionorvalue)*

*Inherited from [ApiCallBackendConfigInterface](apicallbackendconfiginterface.md).[baseUrl](apicallbackendconfiginterface.md#baseurl)*

*Defined in [models/api-call-backend-config.interface.ts:9](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call-backend-config.interface.ts#L9)*

___
<a id="cache"></a>

### `<Optional>` cache

**● cache**: * `boolean` &#124; [DataCacheSettings](datacachesettings.md)<`TResult`>
*

*Inherited from [ApiCallBackendConfigInterface](apicallbackendconfiginterface.md).[cache](apicallbackendconfiginterface.md#cache)*

*Defined in [models/api-call-backend-config.interface.ts:8](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call-backend-config.interface.ts#L8)*

___
<a id="endpoint"></a>

### `<Optional>` endpoint

**● endpoint**: *[EntityConfigFunctionOrValue](../#entityconfigfunctionorvalue)*

*Inherited from [ApiCallBackendConfigInterface](apicallbackendconfiginterface.md).[endpoint](apicallbackendconfiginterface.md#endpoint)*

*Defined in [models/api-call-backend-config.interface.ts:7](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call-backend-config.interface.ts#L7)*

___
<a id="fixeddata"></a>

### `<Optional>` fixedData

**● fixedData**: *`object`*

*Inherited from [ApiCallBackendConfigInterface](apicallbackendconfiginterface.md).[fixedData](apicallbackendconfiginterface.md#fixeddata)*

*Defined in [models/api-call-backend-config.interface.ts:10](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call-backend-config.interface.ts#L10)*

#### Type declaration

[index: `string`]: `any`

___
<a id="method"></a>

### `<Optional>` method

**● method**: *[RequestMethod](../#requestmethod)*

*Defined in [models/api-call.model.ts:17](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call.model.ts#L17)*

___
<a id="name"></a>

###  name

**● name**: *`string`*

*Defined in [models/api-call.model.ts:14](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call.model.ts#L14)*

___
<a id="parse"></a>

### `<Optional>` parse

**● parse**: *`function`*

*Defined in [models/api-call.model.ts:16](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call.model.ts#L16)*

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

*Inherited from [ApiCallBackendConfigInterface](apicallbackendconfiginterface.md).[parseData](apicallbackendconfiginterface.md#parsedata)*

*Defined in [models/api-call-backend-config.interface.ts:12](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call-backend-config.interface.ts#L12)*

#### Type declaration
▸(data: *`TRawData`*, config?: *[ParisConfig](parisconfig.md)*, query?: *[DataQuery](dataquery.md)*): `TResult`

**Parameters:**

| Param | Type |
| ------ | ------ |
| data | `TRawData` |
| `Optional` config | [ParisConfig](parisconfig.md) |
| `Optional` query | [DataQuery](dataquery.md) |

**Returns:** `TResult`

___
<a id="parsequery"></a>

### `<Optional>` parseQuery

**● parseQuery**: *`function`*

*Defined in [models/api-call.model.ts:15](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call.model.ts#L15)*

#### Type declaration
▸(input: *`TInput`*): [HttpOptions](httpoptions.md)

**Parameters:**

| Param | Type |
| ------ | ------ |
| input | `TInput` |

**Returns:** [HttpOptions](httpoptions.md)

___
<a id="separatearrayparams"></a>

### `<Optional>` separateArrayParams

**● separateArrayParams**: *`boolean`*

*Inherited from [ApiCallBackendConfigInterface](apicallbackendconfiginterface.md).[separateArrayParams](apicallbackendconfiginterface.md#separatearrayparams)*

*Defined in [models/api-call-backend-config.interface.ts:11](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call-backend-config.interface.ts#L11)*

___
<a id="timeout"></a>

### `<Optional>` timeout

**● timeout**: *`number`*

*Defined in [models/api-call.model.ts:18](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call.model.ts#L18)*

___
<a id="type"></a>

### `<Optional>` type

**● type**: *`object`*

*Defined in [models/api-call.model.ts:19](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call.model.ts#L19)*

#### Type declaration

 constructor : function
⊕ **new __type**(): `TResult`

*Defined in [models/api-call.model.ts:19](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call.model.ts#L19)*

**Returns:** `TResult`

___

