[wcdportal.paris](../README.md) > [RelationshipRepository](../classes/relationshiprepository.md)

# Class: RelationshipRepository

## Type parameters
#### TSource :  [ModelBase](modelbase.md)
#### TResult :  [ModelBase](modelbase.md)
#### TRawData 
## Hierarchy

 [ReadonlyRepository](readonlyrepository.md)<`TResult`>

**↳ RelationshipRepository**

## Implements

* [IReadonlyRepository](../interfaces/ireadonlyrepository.md)<`TResult`>
* [IRelationshipRepository](../interfaces/irelationshiprepository.md)<`TSource`, `TResult`>

## Index

### Constructors

* [constructor](relationshiprepository.md#constructor)

### Properties

* [allowedTypes](relationshiprepository.md#allowedtypes)
* [dataEntityType](relationshiprepository.md#dataentitytype)
* [entity](relationshiprepository.md#entity)
* [entityBackendConfig](relationshiprepository.md#entitybackendconfig)
* [entityConstructor](relationshiprepository.md#entityconstructor)
* [error$](relationshiprepository.md#error_)
* [relationshipConfig](relationshiprepository.md#relationshipconfig)
* [sourceEntityType](relationshiprepository.md#sourceentitytype)
* [sourceItem](relationshiprepository.md#sourceitem)

### Accessors

* [allItems$](relationshiprepository.md#allitems_)
* [endpointName](relationshiprepository.md#endpointname)

### Methods

* [clearAllValues](relationshiprepository.md#clearallvalues)
* [clearCache](relationshiprepository.md#clearcache)
* [createItem](relationshiprepository.md#createitem)
* [createNewItem](relationshiprepository.md#createnewitem)
* [getEndpointUrl](relationshiprepository.md#getendpointurl)
* [getItemById](relationshiprepository.md#getitembyid)
* [getRelatedItem](relationshiprepository.md#getrelateditem)
* [getRelatedItemById](relationshiprepository.md#getrelateditembyid)
* [query](relationshiprepository.md#query)
* [queryForItem](relationshiprepository.md#queryforitem)
* [queryForItemId](relationshiprepository.md#queryforitemid)
* [queryItem](relationshiprepository.md#queryitem)
* [serializeItem](relationshiprepository.md#serializeitem)
* [getModelData](relationshiprepository.md#getmodeldata)
* [serializeItem](relationshiprepository.md#serializeitem-1)
* [validateItem](relationshiprepository.md#validateitem)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new RelationshipRepository**(sourceEntityType: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TSource`>*, dataEntityType: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TResult`>*, relationTypes: *`Array`<[RelationshipType](../enums/relationshiptype.md)>*, config: *[ParisConfig](../interfaces/parisconfig.md)*, dataStore: *[DataStoreService](datastoreservice.md)*, paris: *[Paris](paris.md)*): [RelationshipRepository](relationshiprepository.md)

*Overrides [ReadonlyRepository](readonlyrepository.md).[constructor](readonlyrepository.md#constructor)*

*Defined in [repository/relationship-repository.ts:25](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L25)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| sourceEntityType | [DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TSource`> |
| dataEntityType | [DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TResult`> |
| relationTypes | `Array`<[RelationshipType](../enums/relationshiptype.md)> |
| config | [ParisConfig](../interfaces/parisconfig.md) |
| dataStore | [DataStoreService](datastoreservice.md) |
| paris | [Paris](paris.md) |

**Returns:** [RelationshipRepository](relationshiprepository.md)

___

## Properties

<a id="allowedtypes"></a>

###  allowedTypes

**● allowedTypes**: *`Set`<[RelationshipType](../enums/relationshiptype.md)>*

*Implementation of [IRelationshipRepository](../interfaces/irelationshiprepository.md).[allowedTypes](../interfaces/irelationshiprepository.md#allowedtypes)*

*Defined in [repository/relationship-repository.ts:25](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L25)*

___
<a id="dataentitytype"></a>

###  dataEntityType

**● dataEntityType**: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TResult`>*

*Implementation of [IRelationshipRepository](../interfaces/irelationshiprepository.md).[dataEntityType](../interfaces/irelationshiprepository.md#dataentitytype)*

*Defined in [repository/relationship-repository.ts:28](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L28)*

___
<a id="entity"></a>

###  entity

**● entity**: *[IEntityConfigBase](../interfaces/ientityconfigbase.md)*

*Implementation of [IRelationshipRepository](../interfaces/irelationshiprepository.md).[entity](../interfaces/irelationshiprepository.md#entity)*

*Inherited from [ReadonlyRepository](readonlyrepository.md).[entity](readonlyrepository.md#entity)*

*Defined in [repository/readonly-repository.ts:38](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L38)*

___
<a id="entitybackendconfig"></a>

###  entityBackendConfig

**● entityBackendConfig**: *[EntityBackendConfig](../interfaces/entitybackendconfig.md)<`TResult`, `TRawData`>*

*Inherited from [ReadonlyRepository](readonlyrepository.md).[entityBackendConfig](readonlyrepository.md#entitybackendconfig)*

*Defined in [repository/readonly-repository.ts:39](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L39)*

___
<a id="entityconstructor"></a>

###  entityConstructor

**● entityConstructor**: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TResult`>*

*Inherited from [ReadonlyRepository](readonlyrepository.md).[entityConstructor](readonlyrepository.md#entityconstructor)*

*Defined in [repository/readonly-repository.ts:41](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L41)*

___
<a id="error_"></a>

###  error$

**● error$**: *`Observable`<[EntityErrorEvent](../interfaces/entityerrorevent.md)>*

*Inherited from [ReadonlyRepository](readonlyrepository.md).[error$](readonlyrepository.md#error_)*

*Defined in [repository/readonly-repository.ts:36](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L36)*

___
<a id="relationshipconfig"></a>

###  relationshipConfig

**● relationshipConfig**: *[EntityRelationshipConfig](../interfaces/entityrelationshipconfig.md)*

*Implementation of [IRelationshipRepository](../interfaces/irelationshiprepository.md).[relationshipConfig](../interfaces/irelationshiprepository.md#relationshipconfig)*

*Defined in [repository/relationship-repository.ts:22](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L22)*

___
<a id="sourceentitytype"></a>

###  sourceEntityType

**● sourceEntityType**: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TSource`>*

*Implementation of [IRelationshipRepository](../interfaces/irelationshiprepository.md).[sourceEntityType](../interfaces/irelationshiprepository.md#sourceentitytype)*

*Defined in [repository/relationship-repository.ts:27](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L27)*

___
<a id="sourceitem"></a>

###  sourceItem

**● sourceItem**: *`TSource`*

*Defined in [repository/relationship-repository.ts:24](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L24)*

___

## Accessors

<a id="allitems_"></a>

###  allItems$

getallItems$(): `Observable`<`Array`<`TResult`>>

*Inherited from [ReadonlyRepository](readonlyrepository.md).[allItems$](readonlyrepository.md#allitems_)*

*Defined in [repository/readonly-repository.ts:66](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L66)*

An Observable for all the items of this entity. If the Entity has already loaded all possible items (if `loadAll` is set to `true`, for example), those items are returned. Otherwise, a query with no DataQuery will be performed to the backend and the data will be fetched.

**Returns:** `Observable`<`Array`<`TResult`>>

___
<a id="endpointname"></a>

###  endpointName

getendpointName(): `string`

*Inherited from [ReadonlyRepository](readonlyrepository.md).[endpointName](readonlyrepository.md#endpointname)*

*Defined in [repository/readonly-repository.ts:88](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L88)*

The base URL for this Repository's API calls (not including base URL - the domain)

**Returns:** `string`

___

## Methods

<a id="clearallvalues"></a>

###  clearAllValues

▸ **clearAllValues**(): `void`

*Inherited from [ReadonlyRepository](readonlyrepository.md).[clearAllValues](readonlyrepository.md#clearallvalues)*

*Defined in [repository/readonly-repository.ts:222](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L222)*

Clears the cached values in the Repository, if they were set as a result of using allItems$ or `loadAll: true`.

**Returns:** `void`

___
<a id="clearcache"></a>

###  clearCache

▸ **clearCache**(): `void`

*Inherited from [ReadonlyRepository](readonlyrepository.md).[clearCache](readonlyrepository.md#clearcache)*

*Defined in [repository/readonly-repository.ts:215](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L215)*

Clears all cached data in this Repository

**Returns:** `void`

___
<a id="createitem"></a>

###  createItem

▸ **createItem**(rawData: *`TRawData`*, options?: *[DataOptions](../interfaces/dataoptions.md)*, query?: *[DataQuery](../interfaces/dataquery.md)*): `Observable`<`TResult`>

*Inherited from [ReadonlyRepository](readonlyrepository.md).[createItem](readonlyrepository.md#createitem)*

*Defined in [repository/readonly-repository.ts:140](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L140)*

Creates a full model of this Repository's Entity. Any sub-models that need to be fetched from backend will be fetched (if options.availability === DataAvailability.deep). This method is used internally when modeling entities and value objects, but may be used externally as well, in case an item should be created programmatically from raw data.

**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| rawData | `TRawData` | - |  The raw data for the entity, as it arrives from backend |
| `Default value` options | [DataOptions](../interfaces/dataoptions.md) |  { allowCache: true, availability: DataAvailability.available } |  - |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) | - |  - |

**Returns:** `Observable`<`TResult`>

___
<a id="createnewitem"></a>

###  createNewItem

▸ **createNewItem**(): `TResult`

*Inherited from [ReadonlyRepository](readonlyrepository.md).[createNewItem](readonlyrepository.md#createnewitem)*

*Defined in [repository/readonly-repository.ts:120](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L120)*

Creates a new instance of the Repository's entity. All fields will be undefined, except those that have defaultValue or those that are arrays, which will have an empty array as value.

**Returns:** `TResult`

___
<a id="getendpointurl"></a>

###  getEndpointUrl

▸ **getEndpointUrl**(query?: *[DataQuery](../interfaces/dataquery.md)*): `string`

*Inherited from [ReadonlyRepository](readonlyrepository.md).[getEndpointUrl](readonlyrepository.md#getendpointurl)*

*Defined in [repository/readonly-repository.ts:97](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L97)*

Returns the full URL for an API call

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) |  - |

**Returns:** `string`

___
<a id="getitembyid"></a>

###  getItemById

▸ **getItemById**(itemId: *[EntityId](../#entityid)*, options?: *[DataOptions](../interfaces/dataoptions.md)*, params?: *`object`*): `Observable`<`TResult`>

*Inherited from [ReadonlyRepository](readonlyrepository.md).[getItemById](readonlyrepository.md#getitembyid)*

*Defined in [repository/readonly-repository.ts:233](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L233)*

Fetches an item from backend, for the specified ID, or from cache, if it's available.

**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| itemId | [EntityId](../#entityid) | - |  - |
| `Default value` options | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |  - |
| `Optional` params | `object` | - |  - |

**Returns:** `Observable`<`TResult`>

___
<a id="getrelateditem"></a>

###  getRelatedItem

▸ **getRelatedItem**(item: *[ModelBase](modelbase.md)*, query?: *[DataQuery](../interfaces/dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/dataoptions.md)*): `Observable`<`TResult`>

*Defined in [repository/relationship-repository.ts:103](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L103)*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| item | [ModelBase](modelbase.md) | - |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) | - |
| `Default value` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |

**Returns:** `Observable`<`TResult`>

___
<a id="getrelateditembyid"></a>

###  getRelatedItemById

▸ **getRelatedItemById**(itemId: *[EntityId](../#entityid)*, query?: *[DataQuery](../interfaces/dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/dataoptions.md)*): `Observable`<`TResult`>

*Defined in [repository/relationship-repository.ts:127](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L127)*

Returns a related item by an item ID Note: there has to be a foreignKey set in the RelationshipRepository config, otherwise this will not work.

**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| itemId | [EntityId](../#entityid) | - |  - |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) | - |  - |
| `Default value` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |  - |

**Returns:** `Observable`<`TResult`>

___
<a id="query"></a>

###  query

▸ **query**(query?: *[DataQuery](../interfaces/dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/dataoptions.md)*): `Observable`<[DataSet](../interfaces/dataset.md)<`TResult`>>

*Overrides [ReadonlyRepository](readonlyrepository.md).[query](readonlyrepository.md#query)*

*Defined in [repository/relationship-repository.ts:52](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L52)*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) | - |
| `Default value` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |

**Returns:** `Observable`<[DataSet](../interfaces/dataset.md)<`TResult`>>

___
<a id="queryforitem"></a>

###  queryForItem

▸ **queryForItem**(item: *`TSource`*, query?: *[DataQuery](../interfaces/dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/dataoptions.md)*): `Observable`<[DataSet](../interfaces/dataset.md)<`TResult`>>

*Defined in [repository/relationship-repository.ts:67](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L67)*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| item | `TSource` | - |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) | - |
| `Default value` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |

**Returns:** `Observable`<[DataSet](../interfaces/dataset.md)<`TResult`>>

___
<a id="queryforitemid"></a>

###  queryForItemId

▸ **queryForItemId**(itemId: *[EntityId](../#entityid)*, query?: *[DataQuery](../interfaces/dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/dataoptions.md)*): `Observable`<[DataSet](../interfaces/dataset.md)<`TResult`>>

*Defined in [repository/relationship-repository.ts:89](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L89)*

Queries the relationship for an item ID instead of sourceItem or entity/valueObject. Note: there has to be a foreignKey set in the RelationshipRepository config, otherwise this will not work.

**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| itemId | [EntityId](../#entityid) | - |  - |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) | - |  - |
| `Default value` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |  - |

**Returns:** `Observable`<[DataSet](../interfaces/dataset.md)<`TResult`>>

___
<a id="queryitem"></a>

###  queryItem

▸ **queryItem**(query?: *[DataQuery](../interfaces/dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/dataoptions.md)*): `Observable`<`TResult`>

*Overrides [ReadonlyRepository](readonlyrepository.md).[queryItem](readonlyrepository.md#queryitem)*

*Defined in [repository/relationship-repository.ts:60](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L60)*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) | - |
| `Default value` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |

**Returns:** `Observable`<`TResult`>

___
<a id="serializeitem"></a>

###  serializeItem

▸ **serializeItem**(item: *`TResult`*, serializationData?: *`any`*): `TRawData`

*Inherited from [ReadonlyRepository](readonlyrepository.md).[serializeItem](readonlyrepository.md#serializeitem)*

*Defined in [repository/readonly-repository.ts:293](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L293)*

Creates a JSON object that can be saved to server, with the reverse logic of getItemModelData

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | `TResult` |  - |
| `Optional` serializationData | `any` |

**Returns:** `TRawData`

___
<a id="getmodeldata"></a>

### `<Static>` getModelData

▸ **getModelData**T,TRawData(rawData: *`TRawData`*, entity: *[IEntityConfigBase](../interfaces/ientityconfigbase.md)*, config: *[ParisConfig](../interfaces/parisconfig.md)*, paris: *[Paris](paris.md)*, options?: *[DataOptions](../interfaces/dataoptions.md)*, query?: *[DataQuery](../interfaces/dataquery.md)*): `Observable`<`T`>

*Inherited from [ReadonlyRepository](readonlyrepository.md).[getModelData](readonlyrepository.md#getmodeldata)*

*Defined in [repository/readonly-repository.ts:310](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L310)*

Populates the item dataset with any sub-model. For example, if an ID is found for a property whose type is an entity, the property's value will be an instance of that entity, for the ID, not the ID. This method does the actual heavy lifting required for modeling an Entity or ValueObject - parses the fields, models sub-models, etc.

**Type parameters:**

#### T :  [ModelBase](modelbase.md)
#### TRawData :  `any`
**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| rawData | `TRawData` | - |  - |
| entity | [IEntityConfigBase](../interfaces/ientityconfigbase.md) | - |  - |
| config | [ParisConfig](../interfaces/parisconfig.md) | - |  - |
| paris | [Paris](paris.md) | - |  - |
| `Default value` options | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |  - |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) | - |

**Returns:** `Observable`<`T`>

___
<a id="serializeitem-1"></a>

### `<Static>` serializeItem

▸ **serializeItem**TRawData(item: *`__type`*, entity: *[IEntityConfigBase](../interfaces/ientityconfigbase.md)*, paris: *[Paris](paris.md)*, serializationData?: *`any`*): `TRawData`

*Inherited from [ReadonlyRepository](readonlyrepository.md).[serializeItem](readonlyrepository.md#serializeitem-1)*

*Defined in [repository/readonly-repository.ts:512](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L512)*

Serializes an an entity into raw data, so it can be sent back to backend.

**Type parameters:**

#### TRawData :  `any`
**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | `__type` |  - |
| entity | [IEntityConfigBase](../interfaces/ientityconfigbase.md) |
| paris | [Paris](paris.md) |
| `Optional` serializationData | `any` |

**Returns:** `TRawData`

___
<a id="validateitem"></a>

### `<Static>` validateItem

▸ **validateItem**(item: *`__type`*, entity: *[IEntityConfigBase](../interfaces/ientityconfigbase.md)*): `boolean`

*Inherited from [ReadonlyRepository](readonlyrepository.md).[validateItem](readonlyrepository.md#validateitem)*

*Defined in [repository/readonly-repository.ts:496](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L496)*

Validates that the specified item is valid, according to the requirements of the entity (or value object) it belongs to. Meaning, that it can be used as data for creating an instance of T.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | `__type` |  - |
| entity | [IEntityConfigBase](../interfaces/ientityconfigbase.md) |  - |

**Returns:** `boolean`

___

