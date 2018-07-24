[wcdportal.paris](../README.md) > [EntityConfigBase](../classes/entityconfigbase.md)

# Class: EntityConfigBase

## Type parameters
#### TEntity :  [ModelBase](modelbase.md)<`TRawData`>
#### TRawData 
## Hierarchy

**EntityConfigBase**

↳  [ModelEntity](modelentity.md)

## Implements

* [IEntityConfigBase](../interfaces/ientityconfigbase.md)<`TEntity`, `TRawData`>

## Index

### Constructors

* [constructor](entityconfigbase.md#constructor)

### Properties

* [entityConstructor](entityconfigbase.md#entityconstructor)
* [fields](entityconfigbase.md#fields)
* [idProperty](entityconfigbase.md#idproperty)
* [pluralName](entityconfigbase.md#pluralname)
* [readonly](entityconfigbase.md#readonly)
* [serializeItem](entityconfigbase.md#serializeitem)
* [singularName](entityconfigbase.md#singularname)
* [values](entityconfigbase.md#values)

### Accessors

* [fieldsArray](entityconfigbase.md#fieldsarray)

### Methods

* [getDefaultValue](entityconfigbase.md#getdefaultvalue)
* [getValueById](entityconfigbase.md#getvaluebyid)
* [hasValue](entityconfigbase.md#hasvalue)
* [supportsGetMethod](entityconfigbase.md#supportsgetmethod)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new EntityConfigBase**(config: *[IEntityConfigBase](../interfaces/ientityconfigbase.md)<`TEntity`, `TRawData`>*, entityConstructor: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TEntity`>*): [EntityConfigBase](entityconfigbase.md)

*Defined in [entity/entity-config.base.ts:42](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L42)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| config | [IEntityConfigBase](../interfaces/ientityconfigbase.md)<`TEntity`, `TRawData`> |
| entityConstructor | [DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TEntity`> |

**Returns:** [EntityConfigBase](entityconfigbase.md)

___

## Properties

<a id="entityconstructor"></a>

###  entityConstructor

**● entityConstructor**: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TEntity`>*

*Implementation of [IEntityConfigBase](../interfaces/ientityconfigbase.md).[entityConstructor](../interfaces/ientityconfigbase.md#entityconstructor)*

*Defined in [entity/entity-config.base.ts:44](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L44)*

___
<a id="fields"></a>

### `<Optional>` fields

**● fields**: *[EntityFields](../#entityfields)*

*Implementation of [IEntityConfigBase](../interfaces/ientityconfigbase.md).[fields](../interfaces/ientityconfigbase.md#fields)*

*Defined in [entity/entity-config.base.ts:15](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L15)*

___
<a id="idproperty"></a>

### `<Optional>` idProperty

**● idProperty**: *`string`*

*Implementation of [IEntityConfigBase](../interfaces/ientityconfigbase.md).[idProperty](../interfaces/ientityconfigbase.md#idproperty)*

*Defined in [entity/entity-config.base.ts:16](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L16)*

___
<a id="pluralname"></a>

###  pluralName

**● pluralName**: *`string`*

*Implementation of [IEntityConfigBase](../interfaces/ientityconfigbase.md).[pluralName](../interfaces/ientityconfigbase.md#pluralname)*

*Defined in [entity/entity-config.base.ts:14](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L14)*

___
<a id="readonly"></a>

###  readonly

**● readonly**: *`boolean`* = false

*Implementation of [IEntityConfigBase](../interfaces/ientityconfigbase.md).[readonly](../interfaces/ientityconfigbase.md#readonly)*

*Defined in [entity/entity-config.base.ts:17](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L17)*

___
<a id="serializeitem"></a>

### `<Optional>` serializeItem

**● serializeItem**: *`function`*

*Implementation of [IEntityConfigBase](../interfaces/ientityconfigbase.md).[serializeItem](../interfaces/ientityconfigbase.md#serializeitem)*

*Defined in [entity/entity-config.base.ts:18](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L18)*

#### Type declaration
▸(item: *`TEntity`*, serializedItem?: *`any`*, entity?: *[IEntityConfigBase](../interfaces/ientityconfigbase.md)<`TEntity`, `TRawData`>*, config?: *[ParisConfig](../interfaces/parisconfig.md)*, serializationData?: *`any`*): `any`

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `TEntity` |
| `Optional` serializedItem | `any` |
| `Optional` entity | [IEntityConfigBase](../interfaces/ientityconfigbase.md)<`TEntity`, `TRawData`> |
| `Optional` config | [ParisConfig](../interfaces/parisconfig.md) |
| `Optional` serializationData | `any` |

**Returns:** `any`

___
<a id="singularname"></a>

###  singularName

**● singularName**: *`string`*

*Implementation of [IEntityConfigBase](../interfaces/ientityconfigbase.md).[singularName](../interfaces/ientityconfigbase.md#singularname)*

*Defined in [entity/entity-config.base.ts:13](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L13)*

___
<a id="values"></a>

###  values

**● values**: *`Array`<`TEntity`>*

*Implementation of [IEntityConfigBase](../interfaces/ientityconfigbase.md).[values](../interfaces/ientityconfigbase.md#values)*

*Defined in [entity/entity-config.base.ts:24](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L24)*

___

## Accessors

<a id="fieldsarray"></a>

###  fieldsArray

getfieldsArray(): `Array`<[Field](../interfaces/field.md)>

*Defined in [entity/entity-config.base.ts:20](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L20)*

**Returns:** `Array`<[Field](../interfaces/field.md)>

___

## Methods

<a id="getdefaultvalue"></a>

###  getDefaultValue

▸ **getDefaultValue**(): `TEntity`

*Defined in [entity/entity-config.base.ts:62](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L62)*

**Returns:** `TEntity`

___
<a id="getvaluebyid"></a>

###  getValueById

▸ **getValueById**(valueId: *[EntityId](../#entityid)*): `TEntity`

*Defined in [entity/entity-config.base.ts:58](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L58)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| valueId | [EntityId](../#entityid) |

**Returns:** `TEntity`

___
<a id="hasvalue"></a>

###  hasValue

▸ **hasValue**(valueId: *[EntityId](../#entityid)*): `boolean`

*Defined in [entity/entity-config.base.ts:66](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L66)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| valueId | [EntityId](../#entityid) |

**Returns:** `boolean`

___
<a id="supportsgetmethod"></a>

###  supportsGetMethod

▸ **supportsGetMethod**(getMethod: *[EntityGetMethod](../enums/entitygetmethod.md)*): `boolean`

*Defined in [entity/entity-config.base.ts:70](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L70)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| getMethod | [EntityGetMethod](../enums/entitygetmethod.md) |

**Returns:** `boolean`

___

