[wcdportal.paris](../README.md) > [EntitiesService](../classes/entitiesservice.md)

# Class: EntitiesService

## Hierarchy

 [EntitiesServiceBase](entitiesservicebase.md)<[ModelEntity](modelentity.md)>

**↳ EntitiesService**

## Index

### Accessors

* [allEntities](entitiesservice.md#allentities)

### Methods

* [addEntity](entitiesservice.md#addentity)
* [getEntityByName](entitiesservice.md#getentitybyname)
* [getEntityByType](entitiesservice.md#getentitybytype)

---

## Accessors

<a id="allentities"></a>

###  allEntities

getallEntities(): `Array`<[ModelEntity](modelentity.md)>

*Inherited from [EntitiesServiceBase](entitiesservicebase.md).[allEntities](entitiesservicebase.md#allentities)*

*Defined in [services/entities.service.base.ts:11](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/entities.service.base.ts#L11)*

**Returns:** `Array`<[ModelEntity](modelentity.md)>

___

## Methods

<a id="addentity"></a>

###  addEntity

▸ **addEntity**(dataEntityType: *[DataEntityType](../interfaces/dataentitytype.md)*, entity: *[ModelEntity](modelentity.md)*): [ModelEntity](modelentity.md)

*Inherited from [EntitiesServiceBase](entitiesservicebase.md).[addEntity](entitiesservicebase.md#addentity)*

*Defined in [services/entities.service.base.ts:23](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/entities.service.base.ts#L23)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataEntityType | [DataEntityType](../interfaces/dataentitytype.md) |
| entity | [ModelEntity](modelentity.md) |

**Returns:** [ModelEntity](modelentity.md)

___
<a id="getentitybyname"></a>

###  getEntityByName

▸ **getEntityByName**(entitySingularName: *`string`*): [ModelEntity](modelentity.md)

*Inherited from [EntitiesServiceBase](entitiesservicebase.md).[getEntityByName](entitiesservicebase.md#getentitybyname)*

*Defined in [services/entities.service.base.ts:19](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/entities.service.base.ts#L19)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| entitySingularName | `string` |

**Returns:** [ModelEntity](modelentity.md)

___
<a id="getentitybytype"></a>

###  getEntityByType

▸ **getEntityByType**(dataEntityType: *[DataEntityType](../interfaces/dataentitytype.md)*): [ModelEntity](modelentity.md)

*Inherited from [EntitiesServiceBase](entitiesservicebase.md).[getEntityByType](entitiesservicebase.md#getentitybytype)*

*Defined in [services/entities.service.base.ts:15](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/entities.service.base.ts#L15)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataEntityType | [DataEntityType](../interfaces/dataentitytype.md) |

**Returns:** [ModelEntity](modelentity.md)

___

