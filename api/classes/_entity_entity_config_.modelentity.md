[wcdportal.paris](../README.md) > ["entity/entity.config"](../modules/_entity_entity_config_.md) > [ModelEntity](../classes/_entity_entity_config_.modelentity.md)

# Class: ModelEntity

## Type parameters
#### TEntity :  [ModelBase](_models_model_base_.modelbase.md)<`TRawData`>
#### TRawData 
#### TRawData 
## Hierarchy

 [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)<`TEntity`>

**↳ ModelEntity**

## Implements

* [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`, `TRawData`>
* [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md)<`TEntity`, `TRawData`>

## Index

### Constructors

* [constructor](_entity_entity_config_.modelentity.md#constructor)

### Properties

* [allItemsEndpoint](_entity_entity_config_.modelentity.md#allitemsendpoint)
* [allItemsEndpointTrailingSlash](_entity_entity_config_.modelentity.md#allitemsendpointtrailingslash)
* [allItemsProperty](_entity_entity_config_.modelentity.md#allitemsproperty)
* [baseUrl](_entity_entity_config_.modelentity.md#baseurl)
* [cache](_entity_entity_config_.modelentity.md#cache)
* [endpoint](_entity_entity_config_.modelentity.md#endpoint)
* [entityConstructor](_entity_entity_config_.modelentity.md#entityconstructor)
* [fields](_entity_entity_config_.modelentity.md#fields)
* [getRemoveData](_entity_entity_config_.modelentity.md#getremovedata)
* [idProperty](_entity_entity_config_.modelentity.md#idproperty)
* [loadAll](_entity_entity_config_.modelentity.md#loadall)
* [parseDataQuery](_entity_entity_config_.modelentity.md#parsedataquery)
* [parseItemQuery](_entity_entity_config_.modelentity.md#parseitemquery)
* [parseRemoveQuery](_entity_entity_config_.modelentity.md#parseremovequery)
* [parseSaveQuery](_entity_entity_config_.modelentity.md#parsesavequery)
* [pluralName](_entity_entity_config_.modelentity.md#pluralname)
* [readonly](_entity_entity_config_.modelentity.md#readonly)
* [serializeItem](_entity_entity_config_.modelentity.md#serializeitem)
* [singularName](_entity_entity_config_.modelentity.md#singularname)
* [values](_entity_entity_config_.modelentity.md#values)

### Accessors

* [fieldsArray](_entity_entity_config_.modelentity.md#fieldsarray)

### Methods

* [getDefaultValue](_entity_entity_config_.modelentity.md#getdefaultvalue)
* [getValueById](_entity_entity_config_.modelentity.md#getvaluebyid)
* [hasValue](_entity_entity_config_.modelentity.md#hasvalue)
* [supportsGetMethod](_entity_entity_config_.modelentity.md#supportsgetmethod)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ModelEntity**(config: *[EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md)<`TEntity`, `TRawData`>*, entityConstructor: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`TEntity`>*): [ModelEntity](_entity_entity_config_.modelentity.md)

*Overrides [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md).[constructor](_entity_entity_config_base_.entityconfigbase.md#constructor)*

*Defined in [entity/entity.config.ts:24](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L24)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| config | [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md)<`TEntity`, `TRawData`> |
| entityConstructor | [DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`TEntity`> |

**Returns:** [ModelEntity](_entity_entity_config_.modelentity.md)

___

## Properties

<a id="allitemsendpoint"></a>

### `<Optional>` allItemsEndpoint

**● allItemsEndpoint**: *`string`*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[allItemsEndpoint](../interfaces/_entity_entity_config_.entityconfig.md#allitemsendpoint)*

*Defined in [entity/entity.config.ts:17](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L17)*

___
<a id="allitemsendpointtrailingslash"></a>

### `<Optional>` allItemsEndpointTrailingSlash

**● allItemsEndpointTrailingSlash**: *`boolean`*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[allItemsEndpointTrailingSlash](../interfaces/_entity_entity_config_.entityconfig.md#allitemsendpointtrailingslash)*

*Defined in [entity/entity.config.ts:18](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L18)*

___
<a id="allitemsproperty"></a>

### `<Optional>` allItemsProperty

**● allItemsProperty**: *`string`*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[allItemsProperty](../interfaces/_entity_entity_config_.entityconfig.md#allitemsproperty)*

*Defined in [entity/entity.config.ts:16](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L16)*

___
<a id="baseurl"></a>

### `<Optional>` baseUrl

**● baseUrl**: *[EntityConfigFunctionOrValue](../modules/_entity_entity_config_.md#entityconfigfunctionorvalue)*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[baseUrl](../interfaces/_entity_entity_config_.entityconfig.md#baseurl)*

*Defined in [entity/entity.config.ts:15](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L15)*

___
<a id="cache"></a>

### `<Optional>` cache

**● cache**: * `boolean` &#124; [ModelEntityCacheConfig](../interfaces/_entity_entity_config_.modelentitycacheconfig.md)<`TEntity`>
*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[cache](../interfaces/_entity_entity_config_.entityconfig.md#cache)*

*Defined in [entity/entity.config.ts:14](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L14)*

___
<a id="endpoint"></a>

###  endpoint

**● endpoint**: *[EntityConfigFunctionOrValue](../modules/_entity_entity_config_.md#entityconfigfunctionorvalue)*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[endpoint](../interfaces/_entity_entity_config_.entityconfig.md#endpoint)*

*Defined in [entity/entity.config.ts:12](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L12)*

___
<a id="entityconstructor"></a>

###  entityConstructor

**● entityConstructor**: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`TEntity`>*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[entityConstructor](../interfaces/_entity_entity_config_.entityconfig.md#entityconstructor)*

*Inherited from [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md).[entityConstructor](_entity_entity_config_base_.entityconfigbase.md#entityconstructor)*

*Defined in [entity/entity-config.base.ts:44](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L44)*

___
<a id="fields"></a>

### `<Optional>` fields

**● fields**: *[EntityFields](../modules/_entity_entity_fields_.md#entityfields)*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[fields](../interfaces/_entity_entity_config_.entityconfig.md#fields)*

*Inherited from [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md).[fields](_entity_entity_config_base_.entityconfigbase.md#fields)*

*Defined in [entity/entity-config.base.ts:15](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L15)*

___
<a id="getremovedata"></a>

### `<Optional>` getRemoveData

**● getRemoveData**: *`function`*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[getRemoveData](../interfaces/_entity_entity_config_.entityconfig.md#getremovedata)*

*Defined in [entity/entity.config.ts:24](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L24)*

#### Type declaration
▸(items: *`Array`<`TEntity`>*): `any`

**Parameters:**

| Param | Type |
| ------ | ------ |
| items | `Array`<`TEntity`> |

**Returns:** `any`

___
<a id="idproperty"></a>

### `<Optional>` idProperty

**● idProperty**: *`string`*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[idProperty](../interfaces/_entity_entity_config_.entityconfig.md#idproperty)*

*Inherited from [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md).[idProperty](_entity_entity_config_base_.entityconfigbase.md#idproperty)*

*Defined in [entity/entity-config.base.ts:16](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L16)*

___
<a id="loadall"></a>

### `<Optional>` loadAll

**● loadAll**: *`boolean`* = false

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[loadAll](../interfaces/_entity_entity_config_.entityconfig.md#loadall)*

*Defined in [entity/entity.config.ts:13](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L13)*

___
<a id="parsedataquery"></a>

### `<Optional>` parseDataQuery

**● parseDataQuery**: *`function`*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[parseDataQuery](../interfaces/_entity_entity_config_.entityconfig.md#parsedataquery)*

*Defined in [entity/entity.config.ts:19](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L19)*

#### Type declaration
▸(dataQuery: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*): `object`

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataQuery | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) |

**Returns:** `object`

___
<a id="parseitemquery"></a>

### `<Optional>` parseItemQuery

**● parseItemQuery**: *`function`*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[parseItemQuery](../interfaces/_entity_entity_config_.entityconfig.md#parseitemquery)*

*Defined in [entity/entity.config.ts:20](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L20)*

#### Type declaration
▸(itemId: *[EntityId](../modules/_models_entity_id_type_.md#entityid)*, entity?: *[IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`>*, config?: *[ParisConfig](../interfaces/_config_paris_config_.parisconfig.md)*, params?: *`object`*): `string`

**Parameters:**

| Param | Type |
| ------ | ------ |
| itemId | [EntityId](../modules/_models_entity_id_type_.md#entityid) |
| `Optional` entity | [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`> |
| `Optional` config | [ParisConfig](../interfaces/_config_paris_config_.parisconfig.md) |
| `Optional` params | `object` |

**Returns:** `string`

___
<a id="parseremovequery"></a>

### `<Optional>` parseRemoveQuery

**● parseRemoveQuery**: *`function`*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[parseRemoveQuery](../interfaces/_entity_entity_config_.entityconfig.md#parseremovequery)*

*Defined in [entity/entity.config.ts:22](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L22)*

#### Type declaration
▸(items: *`Array`<`TEntity`>*, entity?: *[IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)*, config?: *[ParisConfig](../interfaces/_config_paris_config_.parisconfig.md)*): `string`

**Parameters:**

| Param | Type |
| ------ | ------ |
| items | `Array`<`TEntity`> |
| `Optional` entity | [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md) |
| `Optional` config | [ParisConfig](../interfaces/_config_paris_config_.parisconfig.md) |

**Returns:** `string`

___
<a id="parsesavequery"></a>

### `<Optional>` parseSaveQuery

**● parseSaveQuery**: *`function`*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[parseSaveQuery](../interfaces/_entity_entity_config_.entityconfig.md#parsesavequery)*

*Defined in [entity/entity.config.ts:21](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L21)*

#### Type declaration
▸(item: *`TEntity`*, entity?: *[IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)*, config?: *[ParisConfig](../interfaces/_config_paris_config_.parisconfig.md)*): `string`

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `TEntity` |
| `Optional` entity | [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md) |
| `Optional` config | [ParisConfig](../interfaces/_config_paris_config_.parisconfig.md) |

**Returns:** `string`

___
<a id="pluralname"></a>

###  pluralName

**● pluralName**: *`string`*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[pluralName](../interfaces/_entity_entity_config_.entityconfig.md#pluralname)*

*Inherited from [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md).[pluralName](_entity_entity_config_base_.entityconfigbase.md#pluralname)*

*Defined in [entity/entity-config.base.ts:14](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L14)*

___
<a id="readonly"></a>

###  readonly

**● readonly**: *`boolean`* = false

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[readonly](../interfaces/_entity_entity_config_.entityconfig.md#readonly)*

*Inherited from [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md).[readonly](_entity_entity_config_base_.entityconfigbase.md#readonly)*

*Defined in [entity/entity-config.base.ts:17](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L17)*

___
<a id="serializeitem"></a>

### `<Optional>` serializeItem

**● serializeItem**: *`function`*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[serializeItem](../interfaces/_entity_entity_config_.entityconfig.md#serializeitem)*

*Overrides [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md).[serializeItem](_entity_entity_config_base_.entityconfigbase.md#serializeitem)*

*Defined in [entity/entity.config.ts:23](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L23)*

#### Type declaration
▸(item: *`TEntity`*, serializedItem?: *`any`*, entity?: *[IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)*, config?: *[ParisConfig](../interfaces/_config_paris_config_.parisconfig.md)*, serializationData?: *`any`*): `any`

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `TEntity` |
| `Optional` serializedItem | `any` |
| `Optional` entity | [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md) |
| `Optional` config | [ParisConfig](../interfaces/_config_paris_config_.parisconfig.md) |
| `Optional` serializationData | `any` |

**Returns:** `any`

___
<a id="singularname"></a>

###  singularName

**● singularName**: *`string`*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[singularName](../interfaces/_entity_entity_config_.entityconfig.md#singularname)*

*Inherited from [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md).[singularName](_entity_entity_config_base_.entityconfigbase.md#singularname)*

*Defined in [entity/entity-config.base.ts:13](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L13)*

___
<a id="values"></a>

###  values

**● values**: *`Array`<`TEntity`>*

*Implementation of [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md).[values](../interfaces/_entity_entity_config_.entityconfig.md#values)*

*Inherited from [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md).[values](_entity_entity_config_base_.entityconfigbase.md#values)*

*Defined in [entity/entity-config.base.ts:24](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L24)*

___

## Accessors

<a id="fieldsarray"></a>

###  fieldsArray

getfieldsArray(): `Array`<[Field](../interfaces/_entity_entity_field_.field.md)>

*Inherited from [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md).[fieldsArray](_entity_entity_config_base_.entityconfigbase.md#fieldsarray)*

*Defined in [entity/entity-config.base.ts:20](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L20)*

**Returns:** `Array`<[Field](../interfaces/_entity_entity_field_.field.md)>

___

## Methods

<a id="getdefaultvalue"></a>

###  getDefaultValue

▸ **getDefaultValue**(): `TEntity`

*Inherited from [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md).[getDefaultValue](_entity_entity_config_base_.entityconfigbase.md#getdefaultvalue)*

*Defined in [entity/entity-config.base.ts:62](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L62)*

**Returns:** `TEntity`

___
<a id="getvaluebyid"></a>

###  getValueById

▸ **getValueById**(valueId: *[EntityId](../modules/_models_entity_id_type_.md#entityid)*): `TEntity`

*Inherited from [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md).[getValueById](_entity_entity_config_base_.entityconfigbase.md#getvaluebyid)*

*Defined in [entity/entity-config.base.ts:58](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L58)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| valueId | [EntityId](../modules/_models_entity_id_type_.md#entityid) |

**Returns:** `TEntity`

___
<a id="hasvalue"></a>

###  hasValue

▸ **hasValue**(valueId: *[EntityId](../modules/_models_entity_id_type_.md#entityid)*): `boolean`

*Inherited from [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md).[hasValue](_entity_entity_config_base_.entityconfigbase.md#hasvalue)*

*Defined in [entity/entity-config.base.ts:66](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L66)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| valueId | [EntityId](../modules/_models_entity_id_type_.md#entityid) |

**Returns:** `boolean`

___
<a id="supportsgetmethod"></a>

###  supportsGetMethod

▸ **supportsGetMethod**(getMethod: *[EntityGetMethod](../enums/_entity_entity_config_base_.entitygetmethod.md)*): `boolean`

*Inherited from [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md).[supportsGetMethod](_entity_entity_config_base_.entityconfigbase.md#supportsgetmethod)*

*Defined in [entity/entity-config.base.ts:70](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L70)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| getMethod | [EntityGetMethod](../enums/_entity_entity_config_base_.entitygetmethod.md) |

**Returns:** `boolean`

___

