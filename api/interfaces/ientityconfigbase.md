[wcdportal.paris](../README.md) > [IEntityConfigBase](../interfaces/ientityconfigbase.md)

# Interface: IEntityConfigBase

## Type parameters
#### TEntity :  [ModelBase](../classes/modelbase.md)
#### TRawData 
## Hierarchy

**IEntityConfigBase**

↳  [EntityConfig](entityconfig.md)

## Implemented by

* [EntityConfigBase](../classes/entityconfigbase.md)
* [ModelEntity](../classes/modelentity.md)

## Index

### Properties

* [entityConstructor](ientityconfigbase.md#entityconstructor)
* [fields](ientityconfigbase.md#fields)
* [fieldsArray](ientityconfigbase.md#fieldsarray)
* [getDefaultValue](ientityconfigbase.md#getdefaultvalue)
* [getValueById](ientityconfigbase.md#getvaluebyid)
* [hasValue](ientityconfigbase.md#hasvalue)
* [idProperty](ientityconfigbase.md#idproperty)
* [parseSaveItemsQuery](ientityconfigbase.md#parsesaveitemsquery)
* [pluralName](ientityconfigbase.md#pluralname)
* [readonly](ientityconfigbase.md#readonly)
* [serializeItem](ientityconfigbase.md#serializeitem)
* [singularName](ientityconfigbase.md#singularname)
* [supportedEntityGetMethods](ientityconfigbase.md#supportedentitygetmethods)
* [values](ientityconfigbase.md#values)

---

## Properties

<a id="entityconstructor"></a>

### `<Optional>` entityConstructor

**● entityConstructor**: *[DataEntityConstructor](dataentityconstructor.md)<`TEntity`>*

*Defined in [entity/entity-config.base.ts:86](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L86)*

___
<a id="fields"></a>

### `<Optional>` fields

**● fields**: *[EntityFields](../#entityfields)*

*Defined in [entity/entity-config.base.ts:78](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L78)*

___
<a id="fieldsarray"></a>

### `<Optional>` fieldsArray

**● fieldsArray**: *`Array`<[Field](field.md)>*

*Defined in [entity/entity-config.base.ts:82](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L82)*

___
<a id="getdefaultvalue"></a>

### `<Optional>` getDefaultValue

**● getDefaultValue**: *`function`*

*Defined in [entity/entity-config.base.ts:84](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L84)*

#### Type declaration
▸(): `TEntity`

**Returns:** `TEntity`

___
<a id="getvaluebyid"></a>

### `<Optional>` getValueById

**● getValueById**: *`function`*

*Defined in [entity/entity-config.base.ts:85](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L85)*

#### Type declaration
▸(valueId: *[EntityId](../#entityid)*): `TEntity`

**Parameters:**

| Param | Type |
| ------ | ------ |
| valueId | [EntityId](../#entityid) |

**Returns:** `TEntity`

___
<a id="hasvalue"></a>

### `<Optional>` hasValue

**● hasValue**: *`function`*

*Defined in [entity/entity-config.base.ts:83](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L83)*

#### Type declaration
▸(valueId: *[EntityId](../#entityid)*): `boolean`

**Parameters:**

| Param | Type |
| ------ | ------ |
| valueId | [EntityId](../#entityid) |

**Returns:** `boolean`

___
<a id="idproperty"></a>

### `<Optional>` idProperty

**● idProperty**: *`string`*

*Defined in [entity/entity-config.base.ts:79](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L79)*

___
<a id="parsesaveitemsquery"></a>

### `<Optional>` parseSaveItemsQuery

**● parseSaveItemsQuery**: *`function`*

*Defined in [entity/entity-config.base.ts:89](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L89)*

#### Type declaration
▸(items: *`Array`<`TEntity`>*, options?: *[HttpOptions](httpoptions.md)*, entity?: *[IEntityConfigBase](ientityconfigbase.md)<`TEntity`>*, config?: *[ParisConfig](parisconfig.md)*): [HttpOptions](httpoptions.md)

**Parameters:**

| Param | Type |
| ------ | ------ |
| items | `Array`<`TEntity`> |
| `Optional` options | [HttpOptions](httpoptions.md) |
| `Optional` entity | [IEntityConfigBase](ientityconfigbase.md)<`TEntity`> |
| `Optional` config | [ParisConfig](parisconfig.md) |

**Returns:** [HttpOptions](httpoptions.md)

___
<a id="pluralname"></a>

###  pluralName

**● pluralName**: *`string`*

*Defined in [entity/entity-config.base.ts:77](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L77)*

___
<a id="readonly"></a>

### `<Optional>` readonly

**● readonly**: *`boolean`*

*Defined in [entity/entity-config.base.ts:80](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L80)*

___
<a id="serializeitem"></a>

### `<Optional>` serializeItem

**● serializeItem**: *`function`*

*Defined in [entity/entity-config.base.ts:87](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L87)*

#### Type declaration
▸(item: *`TEntity`*, serializedItem?: *`any`*, entity?: *[IEntityConfigBase](ientityconfigbase.md)<`TEntity`>*, config?: *[ParisConfig](parisconfig.md)*, serializationData?: *`any`*): `TRawData`

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `TEntity` |
| `Optional` serializedItem | `any` |
| `Optional` entity | [IEntityConfigBase](ientityconfigbase.md)<`TEntity`> |
| `Optional` config | [ParisConfig](parisconfig.md) |
| `Optional` serializationData | `any` |

**Returns:** `TRawData`

___
<a id="singularname"></a>

###  singularName

**● singularName**: *`string`*

*Defined in [entity/entity-config.base.ts:76](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L76)*

___
<a id="supportedentitygetmethods"></a>

### `<Optional>` supportedEntityGetMethods

**● supportedEntityGetMethods**: *`Array`<[EntityGetMethod](../enums/entitygetmethod.md)>*

*Defined in [entity/entity-config.base.ts:88](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L88)*

___
<a id="values"></a>

### `<Optional>` values

**● values**: *`Array`<`TEntity`>*

*Defined in [entity/entity-config.base.ts:81](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L81)*

___

