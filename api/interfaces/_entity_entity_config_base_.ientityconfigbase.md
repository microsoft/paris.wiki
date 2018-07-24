[wcdportal.paris](../README.md) > ["entity/entity-config.base"](../modules/_entity_entity_config_base_.md) > [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)

# Interface: IEntityConfigBase

## Type parameters
#### TEntity :  [ModelBase](../classes/_models_model_base_.modelbase.md)
#### TRawData 
## Hierarchy

**IEntityConfigBase**

↳  [EntityConfig](_entity_entity_config_.entityconfig.md)

## Implemented by

* [EntityConfigBase](../classes/_entity_entity_config_base_.entityconfigbase.md)
* [ModelEntity](../classes/_entity_entity_config_.modelentity.md)

## Index

### Properties

* [entityConstructor](_entity_entity_config_base_.ientityconfigbase.md#entityconstructor)
* [fields](_entity_entity_config_base_.ientityconfigbase.md#fields)
* [fieldsArray](_entity_entity_config_base_.ientityconfigbase.md#fieldsarray)
* [getDefaultValue](_entity_entity_config_base_.ientityconfigbase.md#getdefaultvalue)
* [getValueById](_entity_entity_config_base_.ientityconfigbase.md#getvaluebyid)
* [hasValue](_entity_entity_config_base_.ientityconfigbase.md#hasvalue)
* [idProperty](_entity_entity_config_base_.ientityconfigbase.md#idproperty)
* [parseSaveItemsQuery](_entity_entity_config_base_.ientityconfigbase.md#parsesaveitemsquery)
* [pluralName](_entity_entity_config_base_.ientityconfigbase.md#pluralname)
* [readonly](_entity_entity_config_base_.ientityconfigbase.md#readonly)
* [serializeItem](_entity_entity_config_base_.ientityconfigbase.md#serializeitem)
* [singularName](_entity_entity_config_base_.ientityconfigbase.md#singularname)
* [supportedEntityGetMethods](_entity_entity_config_base_.ientityconfigbase.md#supportedentitygetmethods)
* [values](_entity_entity_config_base_.ientityconfigbase.md#values)

---

## Properties

<a id="entityconstructor"></a>

### `<Optional>` entityConstructor

**● entityConstructor**: *[DataEntityConstructor](_entity_data_entity_base_.dataentityconstructor.md)<`TEntity`>*

*Defined in [entity/entity-config.base.ts:86](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L86)*

___
<a id="fields"></a>

### `<Optional>` fields

**● fields**: *[EntityFields](../modules/_entity_entity_fields_.md#entityfields)*

*Defined in [entity/entity-config.base.ts:78](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L78)*

___
<a id="fieldsarray"></a>

### `<Optional>` fieldsArray

**● fieldsArray**: *`Array`<[Field](_entity_entity_field_.field.md)>*

*Defined in [entity/entity-config.base.ts:82](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L82)*

___
<a id="getdefaultvalue"></a>

### `<Optional>` getDefaultValue

**● getDefaultValue**: *`function`*

*Defined in [entity/entity-config.base.ts:84](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L84)*

#### Type declaration
▸(): `TEntity`

**Returns:** `TEntity`

___
<a id="getvaluebyid"></a>

### `<Optional>` getValueById

**● getValueById**: *`function`*

*Defined in [entity/entity-config.base.ts:85](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L85)*

#### Type declaration
▸(valueId: *[EntityId](../modules/_models_entity_id_type_.md#entityid)*): `TEntity`

**Parameters:**

| Param | Type |
| ------ | ------ |
| valueId | [EntityId](../modules/_models_entity_id_type_.md#entityid) |

**Returns:** `TEntity`

___
<a id="hasvalue"></a>

### `<Optional>` hasValue

**● hasValue**: *`function`*

*Defined in [entity/entity-config.base.ts:83](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L83)*

#### Type declaration
▸(valueId: *[EntityId](../modules/_models_entity_id_type_.md#entityid)*): `boolean`

**Parameters:**

| Param | Type |
| ------ | ------ |
| valueId | [EntityId](../modules/_models_entity_id_type_.md#entityid) |

**Returns:** `boolean`

___
<a id="idproperty"></a>

### `<Optional>` idProperty

**● idProperty**: *`string`*

*Defined in [entity/entity-config.base.ts:79](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L79)*

___
<a id="parsesaveitemsquery"></a>

### `<Optional>` parseSaveItemsQuery

**● parseSaveItemsQuery**: *`function`*

*Defined in [entity/entity-config.base.ts:89](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L89)*

#### Type declaration
▸(items: *`Array`<`TEntity`>*, options?: *[HttpOptions](_services_http_service_.httpoptions.md)*, entity?: *[IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`>*, config?: *[ParisConfig](_config_paris_config_.parisconfig.md)*): [HttpOptions](_services_http_service_.httpoptions.md)

**Parameters:**

| Param | Type |
| ------ | ------ |
| items | `Array`<`TEntity`> |
| `Optional` options | [HttpOptions](_services_http_service_.httpoptions.md) |
| `Optional` entity | [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`> |
| `Optional` config | [ParisConfig](_config_paris_config_.parisconfig.md) |

**Returns:** [HttpOptions](_services_http_service_.httpoptions.md)

___
<a id="pluralname"></a>

###  pluralName

**● pluralName**: *`string`*

*Defined in [entity/entity-config.base.ts:77](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L77)*

___
<a id="readonly"></a>

### `<Optional>` readonly

**● readonly**: *`boolean`*

*Defined in [entity/entity-config.base.ts:80](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L80)*

___
<a id="serializeitem"></a>

### `<Optional>` serializeItem

**● serializeItem**: *`function`*

*Defined in [entity/entity-config.base.ts:87](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L87)*

#### Type declaration
▸(item: *`TEntity`*, serializedItem?: *`any`*, entity?: *[IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`>*, config?: *[ParisConfig](_config_paris_config_.parisconfig.md)*, serializationData?: *`any`*): `TRawData`

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `TEntity` |
| `Optional` serializedItem | `any` |
| `Optional` entity | [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`> |
| `Optional` config | [ParisConfig](_config_paris_config_.parisconfig.md) |
| `Optional` serializationData | `any` |

**Returns:** `TRawData`

___
<a id="singularname"></a>

###  singularName

**● singularName**: *`string`*

*Defined in [entity/entity-config.base.ts:76](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L76)*

___
<a id="supportedentitygetmethods"></a>

### `<Optional>` supportedEntityGetMethods

**● supportedEntityGetMethods**: *`Array`<[EntityGetMethod](../enums/_entity_entity_config_base_.entitygetmethod.md)>*

*Defined in [entity/entity-config.base.ts:88](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L88)*

___
<a id="values"></a>

### `<Optional>` values

**● values**: *`Array`<`TEntity`>*

*Defined in [entity/entity-config.base.ts:81](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L81)*

___

