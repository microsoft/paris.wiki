[wcdportal.paris](../README.md) > [ApiCallBackendConfigInterface](../interfaces/apicallbackendconfiginterface.md)

# Interface: ApiCallBackendConfigInterface

## Type parameters
#### T 
#### TRawData 
## Hierarchy

**ApiCallBackendConfigInterface**

↳  [EntityBackendConfig](entitybackendconfig.md)

↳  [ApiCallConfig](apicallconfig.md)

## Index

### Properties

* [baseUrl](apicallbackendconfiginterface.md#baseurl)
* [cache](apicallbackendconfiginterface.md#cache)
* [endpoint](apicallbackendconfiginterface.md#endpoint)
* [fixedData](apicallbackendconfiginterface.md#fixeddata)
* [parseData](apicallbackendconfiginterface.md#parsedata)
* [separateArrayParams](apicallbackendconfiginterface.md#separatearrayparams)

---

## Properties

<a id="baseurl"></a>

### `<Optional>` baseUrl

**● baseUrl**: *[EntityConfigFunctionOrValue](../#entityconfigfunctionorvalue)*

*Defined in [models/api-call-backend-config.interface.ts:9](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call-backend-config.interface.ts#L9)*

___
<a id="cache"></a>

### `<Optional>` cache

**● cache**: * `boolean` &#124; [DataCacheSettings](datacachesettings.md)<`T`>
*

*Defined in [models/api-call-backend-config.interface.ts:8](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call-backend-config.interface.ts#L8)*

___
<a id="endpoint"></a>

### `<Optional>` endpoint

**● endpoint**: *[EntityConfigFunctionOrValue](../#entityconfigfunctionorvalue)*

*Defined in [models/api-call-backend-config.interface.ts:7](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call-backend-config.interface.ts#L7)*

___
<a id="fixeddata"></a>

### `<Optional>` fixedData

**● fixedData**: *`object`*

*Defined in [models/api-call-backend-config.interface.ts:10](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call-backend-config.interface.ts#L10)*

#### Type declaration

[index: `string`]: `any`

___
<a id="parsedata"></a>

### `<Optional>` parseData

**● parseData**: *`function`*

*Defined in [models/api-call-backend-config.interface.ts:12](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call-backend-config.interface.ts#L12)*

#### Type declaration
▸(data: *`TRawData`*, config?: *[ParisConfig](parisconfig.md)*, query?: *[DataQuery](dataquery.md)*): `T`

**Parameters:**

| Param | Type |
| ------ | ------ |
| data | `TRawData` |
| `Optional` config | [ParisConfig](parisconfig.md) |
| `Optional` query | [DataQuery](dataquery.md) |

**Returns:** `T`

___
<a id="separatearrayparams"></a>

### `<Optional>` separateArrayParams

**● separateArrayParams**: *`boolean`*

*Defined in [models/api-call-backend-config.interface.ts:11](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/api-call-backend-config.interface.ts#L11)*

___

