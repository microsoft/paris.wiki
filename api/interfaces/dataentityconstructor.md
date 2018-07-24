[wcdportal.paris](../README.md) > [DataEntityConstructor](../interfaces/dataentityconstructor.md)

# Interface: DataEntityConstructor

## Type parameters
#### TEntity :  [ModelBase](../classes/modelbase.md)<`TRawData`>
#### TRawData 
## Hierarchy

 [DataEntityType](dataentitytype.md)<`TEntity`, `TRawData`>

**↳ DataEntityConstructor**

## Index

### Constructors

* [constructor](dataentityconstructor.md#constructor)

### Properties

* [entityConfig](dataentityconstructor.md#entityconfig)
* [pluralName](dataentityconstructor.md#pluralname)
* [singularName](dataentityconstructor.md#singularname)
* [valueObjectConfig](dataentityconstructor.md#valueobjectconfig)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DataEntityConstructor**(data?: *`any`*, rawData?: *`TRawData`*): `TEntity`

*Overrides [DataEntityType](dataentitytype.md).[constructor](dataentitytype.md#constructor)*

*Defined in [entity/data-entity.base.ts:6](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/data-entity.base.ts#L6)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` data | `any` |
| `Optional` rawData | `TRawData` |

**Returns:** `TEntity`

___

## Properties

<a id="entityconfig"></a>

### `<Optional>` entityConfig

**● entityConfig**: *[ModelEntity](../classes/modelentity.md)<`TEntity`, `TRawData`>*

*Inherited from [DataEntityType](dataentitytype.md).[entityConfig](dataentitytype.md#entityconfig)*

*Defined in [entity/data-entity.base.ts:14](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/data-entity.base.ts#L14)*

___
<a id="pluralname"></a>

### `<Optional>` pluralName

**● pluralName**: *`string`*

*Inherited from [DataEntityType](dataentitytype.md).[pluralName](dataentitytype.md#pluralname)*

*Defined in [entity/data-entity.base.ts:13](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/data-entity.base.ts#L13)*

___
<a id="singularname"></a>

### `<Optional>` singularName

**● singularName**: *`string`*

*Inherited from [DataEntityType](dataentitytype.md).[singularName](dataentitytype.md#singularname)*

*Defined in [entity/data-entity.base.ts:12](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/data-entity.base.ts#L12)*

___
<a id="valueobjectconfig"></a>

### `<Optional>` valueObjectConfig

**● valueObjectConfig**: *[EntityConfigBase](../classes/entityconfigbase.md)*

*Inherited from [DataEntityType](dataentitytype.md).[valueObjectConfig](dataentitytype.md#valueobjectconfig)*

*Defined in [entity/data-entity.base.ts:15](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/data-entity.base.ts#L15)*

___

