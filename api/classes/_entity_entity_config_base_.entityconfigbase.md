[wcdportal.paris](../README.md) > ["entity/entity-config.base"](../modules/_entity_entity_config_base_.md) > [EntityConfigBase](../classes/_entity_entity_config_base_.entityconfigbase.md)

# Class: EntityConfigBase

## Type parameters
#### TEntity :  [ModelBase](_models_model_base_.modelbase.md)<`TRawData`>
#### TRawData 
## Hierarchy

**EntityConfigBase**

↳  [ModelEntity](_entity_entity_config_.modelentity.md)

## Implements

* [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`, `TRawData`>

## Index

### Constructors

* [constructor](_entity_entity_config_base_.entityconfigbase.md#constructor)

### Properties

* [entityConstructor](_entity_entity_config_base_.entityconfigbase.md#entityconstructor)
* [fields](_entity_entity_config_base_.entityconfigbase.md#fields)
* [idProperty](_entity_entity_config_base_.entityconfigbase.md#idproperty)
* [pluralName](_entity_entity_config_base_.entityconfigbase.md#pluralname)
* [readonly](_entity_entity_config_base_.entityconfigbase.md#readonly)
* [serializeItem](_entity_entity_config_base_.entityconfigbase.md#serializeitem)
* [singularName](_entity_entity_config_base_.entityconfigbase.md#singularname)
* [values](_entity_entity_config_base_.entityconfigbase.md#values)

### Accessors

* [fieldsArray](_entity_entity_config_base_.entityconfigbase.md#fieldsarray)

### Methods

* [getDefaultValue](_entity_entity_config_base_.entityconfigbase.md#getdefaultvalue)
* [getValueById](_entity_entity_config_base_.entityconfigbase.md#getvaluebyid)
* [hasValue](_entity_entity_config_base_.entityconfigbase.md#hasvalue)
* [supportsGetMethod](_entity_entity_config_base_.entityconfigbase.md#supportsgetmethod)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new EntityConfigBase**(config: *[IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`, `TRawData`>*, entityConstructor: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`TEntity`>*): [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)

*Defined in [entity/entity-config.base.ts:42](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L42)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| config | [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`, `TRawData`> |
| entityConstructor | [DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`TEntity`> |

**Returns:** [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)

___

## Properties

<a id="entityconstructor"></a>

###  entityConstructor

**● entityConstructor**: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`TEntity`>*

*Implementation of [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md).[entityConstructor](../interfaces/_entity_entity_config_base_.ientityconfigbase.md#entityconstructor)*

*Defined in [entity/entity-config.base.ts:44](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L44)*

___
<a id="fields"></a>

### `<Optional>` fields

**● fields**: *[EntityFields](../modules/_entity_entity_fields_.md#entityfields)*

*Implementation of [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md).[fields](../interfaces/_entity_entity_config_base_.ientityconfigbase.md#fields)*

*Defined in [entity/entity-config.base.ts:15](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L15)*

___
<a id="idproperty"></a>

### `<Optional>` idProperty

**● idProperty**: *`string`*

*Implementation of [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md).[idProperty](../interfaces/_entity_entity_config_base_.ientityconfigbase.md#idproperty)*

*Defined in [entity/entity-config.base.ts:16](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L16)*

___
<a id="pluralname"></a>

###  pluralName

**● pluralName**: *`string`*

*Implementation of [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md).[pluralName](../interfaces/_entity_entity_config_base_.ientityconfigbase.md#pluralname)*

*Defined in [entity/entity-config.base.ts:14](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L14)*

___
<a id="readonly"></a>

###  readonly

**● readonly**: *`boolean`* = false

*Implementation of [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md).[readonly](../interfaces/_entity_entity_config_base_.ientityconfigbase.md#readonly)*

*Defined in [entity/entity-config.base.ts:17](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L17)*

___
<a id="serializeitem"></a>

### `<Optional>` serializeItem

**● serializeItem**: *`function`*

*Implementation of [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md).[serializeItem](../interfaces/_entity_entity_config_base_.ientityconfigbase.md#serializeitem)*

*Defined in [entity/entity-config.base.ts:18](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L18)*

#### Type declaration
▸(item: *`TEntity`*, serializedItem?: *`any`*, entity?: *[IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`, `TRawData`>*, config?: *[ParisConfig](../interfaces/_config_paris_config_.parisconfig.md)*, serializationData?: *`any`*): `any`

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `TEntity` |
| `Optional` serializedItem | `any` |
| `Optional` entity | [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`, `TRawData`> |
| `Optional` config | [ParisConfig](../interfaces/_config_paris_config_.parisconfig.md) |
| `Optional` serializationData | `any` |

**Returns:** `any`

___
<a id="singularname"></a>

###  singularName

**● singularName**: *`string`*

*Implementation of [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md).[singularName](../interfaces/_entity_entity_config_base_.ientityconfigbase.md#singularname)*

*Defined in [entity/entity-config.base.ts:13](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L13)*

___
<a id="values"></a>

###  values

**● values**: *`Array`<`TEntity`>*

*Implementation of [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md).[values](../interfaces/_entity_entity_config_base_.ientityconfigbase.md#values)*

*Defined in [entity/entity-config.base.ts:24](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L24)*

___

## Accessors

<a id="fieldsarray"></a>

###  fieldsArray

getfieldsArray(): `Array`<[Field](../interfaces/_entity_entity_field_.field.md)>

*Defined in [entity/entity-config.base.ts:20](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L20)*

**Returns:** `Array`<[Field](../interfaces/_entity_entity_field_.field.md)>

___

## Methods

<a id="getdefaultvalue"></a>

###  getDefaultValue

▸ **getDefaultValue**(): `TEntity`

*Defined in [entity/entity-config.base.ts:62](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L62)*

**Returns:** `TEntity`

___
<a id="getvaluebyid"></a>

###  getValueById

▸ **getValueById**(valueId: *[EntityId](../modules/_models_entity_id_type_.md#entityid)*): `TEntity`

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

*Defined in [entity/entity-config.base.ts:70](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L70)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| getMethod | [EntityGetMethod](../enums/_entity_entity_config_base_.entitygetmethod.md) |

**Returns:** `boolean`

___

