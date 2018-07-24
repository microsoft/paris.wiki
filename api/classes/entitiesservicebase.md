[wcdportal.paris](../README.md) > [EntitiesServiceBase](../classes/entitiesservicebase.md)

# Class: EntitiesServiceBase

## Type parameters
#### T :  [EntityConfigBase](entityconfigbase.md)
## Hierarchy

**EntitiesServiceBase**

↳  [EntitiesService](entitiesservice.md)

↳  [ValueObjectsService](valueobjectsservice.md)

## Index

### Accessors

* [allEntities](entitiesservicebase.md#allentities)

### Methods

* [addEntity](entitiesservicebase.md#addentity)
* [getEntityByName](entitiesservicebase.md#getentitybyname)
* [getEntityByType](entitiesservicebase.md#getentitybytype)

---

## Accessors

<a id="allentities"></a>

###  allEntities

getallEntities(): `Array`<`T`>

*Defined in [services/entities.service.base.ts:11](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/entities.service.base.ts#L11)*

**Returns:** `Array`<`T`>

___

## Methods

<a id="addentity"></a>

###  addEntity

▸ **addEntity**(dataEntityType: *[DataEntityType](../interfaces/dataentitytype.md)*, entity: *`T`*): `T`

*Defined in [services/entities.service.base.ts:23](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/entities.service.base.ts#L23)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataEntityType | [DataEntityType](../interfaces/dataentitytype.md) |
| entity | `T` |

**Returns:** `T`

___
<a id="getentitybyname"></a>

###  getEntityByName

▸ **getEntityByName**(entitySingularName: *`string`*): `T`

*Defined in [services/entities.service.base.ts:19](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/entities.service.base.ts#L19)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| entitySingularName | `string` |

**Returns:** `T`

___
<a id="getentitybytype"></a>

###  getEntityByType

▸ **getEntityByType**(dataEntityType: *[DataEntityType](../interfaces/dataentitytype.md)*): `T`

*Defined in [services/entities.service.base.ts:15](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/entities.service.base.ts#L15)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataEntityType | [DataEntityType](../interfaces/dataentitytype.md) |

**Returns:** `T`

___

