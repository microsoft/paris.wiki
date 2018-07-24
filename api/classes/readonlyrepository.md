[wcdportal.paris](../README.md) > [ReadonlyRepository](../classes/readonlyrepository.md)

# Class: ReadonlyRepository

A Repository is a service through which all of an Entity's data is fetched, cached and saved back to the backend `ReadonlyRepository` is the base class for all Repositories, and the class used for Repositories that are readonly.

## Type parameters
#### TEntity :  [ModelBase](modelbase.md)<`TRawData`>
#### TRawData 
## Hierarchy

**ReadonlyRepository**

↳  [Repository](repository.md)

↳  [RelationshipRepository](relationshiprepository.md)

## Implements

* [IReadonlyRepository](../interfaces/ireadonlyrepository.md)<`TEntity`>

## Index

### Constructors

* [constructor](readonlyrepository.md#constructor)

### Properties

* [entity](readonlyrepository.md#entity)
* [entityBackendConfig](readonlyrepository.md#entitybackendconfig)
* [entityConstructor](readonlyrepository.md#entityconstructor)
* [error$](readonlyrepository.md#error_)

### Accessors

* [allItems$](readonlyrepository.md#allitems_)
* [endpointName](readonlyrepository.md#endpointname)

### Methods

* [clearAllValues](readonlyrepository.md#clearallvalues)
* [clearCache](readonlyrepository.md#clearcache)
* [createItem](readonlyrepository.md#createitem)
* [createNewItem](readonlyrepository.md#createnewitem)
* [getEndpointUrl](readonlyrepository.md#getendpointurl)
* [getItemById](readonlyrepository.md#getitembyid)
* [query](readonlyrepository.md#query)
* [queryItem](readonlyrepository.md#queryitem)
* [serializeItem](readonlyrepository.md#serializeitem)
* [getModelData](readonlyrepository.md#getmodeldata)
* [serializeItem](readonlyrepository.md#serializeitem-1)
* [validateItem](readonlyrepository.md#validateitem)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ReadonlyRepository**(entity: *[IEntityConfigBase](../interfaces/ientityconfigbase.md)*, entityBackendConfig: *[EntityBackendConfig](../interfaces/entitybackendconfig.md)<`TEntity`, `TRawData`>*, config: *[ParisConfig](../interfaces/parisconfig.md)*, entityConstructor: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TEntity`>*, dataStore: *[DataStoreService](datastoreservice.md)*, paris: *[Paris](paris.md)*): [ReadonlyRepository](readonlyrepository.md)

*Defined in [repository/readonly-repository.ts:36](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L36)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| entity | [IEntityConfigBase](../interfaces/ientityconfigbase.md) |
| entityBackendConfig | [EntityBackendConfig](../interfaces/entitybackendconfig.md)<`TEntity`, `TRawData`> |
| config | [ParisConfig](../interfaces/parisconfig.md) |
| entityConstructor | [DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TEntity`> |
| dataStore | [DataStoreService](datastoreservice.md) |
| paris | [Paris](paris.md) |

**Returns:** [ReadonlyRepository](readonlyrepository.md)

___

## Properties

<a id="entity"></a>

###  entity

**● entity**: *[IEntityConfigBase](../interfaces/ientityconfigbase.md)*

*Implementation of [IReadonlyRepository](../interfaces/ireadonlyrepository.md).[entity](../interfaces/ireadonlyrepository.md#entity)*

*Defined in [repository/readonly-repository.ts:38](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L38)*

___
<a id="entitybackendconfig"></a>

###  entityBackendConfig

**● entityBackendConfig**: *[EntityBackendConfig](../interfaces/entitybackendconfig.md)<`TEntity`, `TRawData`>*

*Defined in [repository/readonly-repository.ts:39](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L39)*

___
<a id="entityconstructor"></a>

###  entityConstructor

**● entityConstructor**: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TEntity`>*

*Defined in [repository/readonly-repository.ts:41](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L41)*

___
<a id="error_"></a>

###  error$

**● error$**: *`Observable`<[EntityErrorEvent](../interfaces/entityerrorevent.md)>*

*Defined in [repository/readonly-repository.ts:36](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L36)*

___

## Accessors

<a id="allitems_"></a>

###  allItems$

getallItems$(): `Observable`<`Array`<`TEntity`>>

*Defined in [repository/readonly-repository.ts:66](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L66)*

An Observable for all the items of this entity. If the Entity has already loaded all possible items (if `loadAll` is set to `true`, for example), those items are returned. Otherwise, a query with no DataQuery will be performed to the backend and the data will be fetched.

**Returns:** `Observable`<`Array`<`TEntity`>>

___
<a id="endpointname"></a>

###  endpointName

getendpointName(): `string`

*Defined in [repository/readonly-repository.ts:88](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L88)*

The base URL for this Repository's API calls (not including base URL - the domain)

**Returns:** `string`

___

## Methods

<a id="clearallvalues"></a>

###  clearAllValues

▸ **clearAllValues**(): `void`

*Defined in [repository/readonly-repository.ts:222](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L222)*

Clears the cached values in the Repository, if they were set as a result of using allItems$ or `loadAll: true`.

**Returns:** `void`

___
<a id="clearcache"></a>

###  clearCache

▸ **clearCache**(): `void`

*Defined in [repository/readonly-repository.ts:215](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L215)*

Clears all cached data in this Repository

**Returns:** `void`

___
<a id="createitem"></a>

###  createItem

▸ **createItem**(rawData: *`TRawData`*, options?: *[DataOptions](../interfaces/dataoptions.md)*, query?: *[DataQuery](../interfaces/dataquery.md)*): `Observable`<`TEntity`>

*Defined in [repository/readonly-repository.ts:140](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L140)*

Creates a full model of this Repository's Entity. Any sub-models that need to be fetched from backend will be fetched (if options.availability === DataAvailability.deep). This method is used internally when modeling entities and value objects, but may be used externally as well, in case an item should be created programmatically from raw data.

**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| rawData | `TRawData` | - |  The raw data for the entity, as it arrives from backend |
| `Default value` options | [DataOptions](../interfaces/dataoptions.md) |  { allowCache: true, availability: DataAvailability.available } |  - |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) | - |  - |

**Returns:** `Observable`<`TEntity`>

___
<a id="createnewitem"></a>

###  createNewItem

▸ **createNewItem**(): `TEntity`

*Defined in [repository/readonly-repository.ts:120](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L120)*

Creates a new instance of the Repository's entity. All fields will be undefined, except those that have defaultValue or those that are arrays, which will have an empty array as value.

**Returns:** `TEntity`

___
<a id="getendpointurl"></a>

###  getEndpointUrl

▸ **getEndpointUrl**(query?: *[DataQuery](../interfaces/dataquery.md)*): `string`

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

▸ **getItemById**(itemId: *[EntityId](../#entityid)*, options?: *[DataOptions](../interfaces/dataoptions.md)*, params?: *`object`*): `Observable`<`TEntity`>

*Defined in [repository/readonly-repository.ts:233](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L233)*

Fetches an item from backend, for the specified ID, or from cache, if it's available.

**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| itemId | [EntityId](../#entityid) | - |  - |
| `Default value` options | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |  - |
| `Optional` params | `object` | - |  - |

**Returns:** `Observable`<`TEntity`>

___
<a id="query"></a>

###  query

▸ **query**(query?: *[DataQuery](../interfaces/dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/dataoptions.md)*): `Observable`<[DataSet](../interfaces/dataset.md)<`TEntity`>>

*Defined in [repository/readonly-repository.ts:160](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L160)*

Gets multiple items from backend. The backend may add paging information, such as count, page, etc, so a DataSet object is returned rather than just an Array.
*__example__*: Get all Todo items repository.query() .subscribe((todoItems:DataSet) =\> console.log('Current items: ', todoItems.items));

*__example__*: Get all Todo items, sorted by name repository.query({ sortBy: { field: 'name' }}) .subscribe((todoItems:DataSet) =\> console.log('Items by name: ', todoItems.items));

**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) | - |  - |
| `Default value` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |  - |

**Returns:** `Observable`<[DataSet](../interfaces/dataset.md)<`TEntity`>>

___
<a id="queryitem"></a>

###  queryItem

▸ **queryItem**(query: *[DataQuery](../interfaces/dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/dataoptions.md)*): `Observable`<`TEntity`>

*Defined in [repository/readonly-repository.ts:174](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L174)*

Same as {@link ReadonlyRepository#query|query}, but returns a single item rather than a {DataSet}. Useful for when we require to fetch a single model from backend, but it's either a ValueObject (so we can't refer to it by ID) or it's fetched by a more complex data query.

**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| query | [DataQuery](../interfaces/dataquery.md) | - |  - |
| `Default value` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |  - |

**Returns:** `Observable`<`TEntity`>

___
<a id="serializeitem"></a>

###  serializeItem

▸ **serializeItem**(item: *`TEntity`*, serializationData?: *`any`*): `TRawData`

*Defined in [repository/readonly-repository.ts:293](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L293)*

Creates a JSON object that can be saved to server, with the reverse logic of getItemModelData

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | `TEntity` |  - |
| `Optional` serializationData | `any` |

**Returns:** `TRawData`

___
<a id="getmodeldata"></a>

### `<Static>` getModelData

▸ **getModelData**T,TRawData(rawData: *`TRawData`*, entity: *[IEntityConfigBase](../interfaces/ientityconfigbase.md)*, config: *[ParisConfig](../interfaces/parisconfig.md)*, paris: *[Paris](paris.md)*, options?: *[DataOptions](../interfaces/dataoptions.md)*, query?: *[DataQuery](../interfaces/dataquery.md)*): `Observable`<`T`>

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

*Defined in [repository/readonly-repository.ts:496](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L496)*

Validates that the specified item is valid, according to the requirements of the entity (or value object) it belongs to. Meaning, that it can be used as data for creating an instance of T.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | `__type` |  - |
| entity | [IEntityConfigBase](../interfaces/ientityconfigbase.md) |  - |

**Returns:** `boolean`

___

