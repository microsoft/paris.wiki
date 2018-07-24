[wcdportal.paris](../README.md) > [Repository](../classes/repository.md)

# Class: Repository

## Type parameters
#### TEntity :  [ModelBase](modelbase.md)
#### TRawData 
## Hierarchy

 [ReadonlyRepository](readonlyrepository.md)<`TEntity`>

**↳ Repository**

## Implements

* [IReadonlyRepository](../interfaces/ireadonlyrepository.md)<`TEntity`>
* [IRepository](../interfaces/irepository.md)<`TEntity`>

## Index

### Constructors

* [constructor](repository.md#constructor)

### Properties

* [entity](repository.md#entity)
* [entityBackendConfig](repository.md#entitybackendconfig)
* [entityConstructor](repository.md#entityconstructor)
* [error$](repository.md#error_)
* [remove$](repository.md#remove_)
* [save$](repository.md#save_)

### Accessors

* [allItems$](repository.md#allitems_)
* [endpointName](repository.md#endpointname)

### Methods

* [clearAllValues](repository.md#clearallvalues)
* [clearCache](repository.md#clearcache)
* [createItem](repository.md#createitem)
* [createNewItem](repository.md#createnewitem)
* [getEndpointUrl](repository.md#getendpointurl)
* [getItemById](repository.md#getitembyid)
* [query](repository.md#query)
* [queryItem](repository.md#queryitem)
* [remove](repository.md#remove)
* [removeItem](repository.md#removeitem)
* [save](repository.md#save)
* [saveItems](repository.md#saveitems)
* [serializeItem](repository.md#serializeitem)
* [getModelData](repository.md#getmodeldata)
* [serializeItem](repository.md#serializeitem-1)
* [validateItem](repository.md#validateitem)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new Repository**(entity: *[EntityConfig](../interfaces/entityconfig.md)<`TEntity`>*, config: *[ParisConfig](../interfaces/parisconfig.md)*, entityConstructor: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TEntity`>*, dataStore: *[DataStoreService](datastoreservice.md)*, paris: *[Paris](paris.md)*): [Repository](repository.md)

*Overrides [ReadonlyRepository](readonlyrepository.md).[constructor](readonlyrepository.md#constructor)*

*Defined in [repository/repository.ts:25](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.ts#L25)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| entity | [EntityConfig](../interfaces/entityconfig.md)<`TEntity`> |
| config | [ParisConfig](../interfaces/parisconfig.md) |
| entityConstructor | [DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TEntity`> |
| dataStore | [DataStoreService](datastoreservice.md) |
| paris | [Paris](paris.md) |

**Returns:** [Repository](repository.md)

___

## Properties

<a id="entity"></a>

###  entity

**● entity**: *[IEntityConfigBase](../interfaces/ientityconfigbase.md)*

*Implementation of [IRepository](../interfaces/irepository.md).[entity](../interfaces/irepository.md#entity)*

*Inherited from [ReadonlyRepository](readonlyrepository.md).[entity](readonlyrepository.md#entity)*

*Defined in [repository/readonly-repository.ts:38](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L38)*

___
<a id="entitybackendconfig"></a>

###  entityBackendConfig

**● entityBackendConfig**: *[EntityBackendConfig](../interfaces/entitybackendconfig.md)<`TEntity`, `TRawData`>*

*Inherited from [ReadonlyRepository](readonlyrepository.md).[entityBackendConfig](readonlyrepository.md#entitybackendconfig)*

*Defined in [repository/readonly-repository.ts:39](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L39)*

___
<a id="entityconstructor"></a>

###  entityConstructor

**● entityConstructor**: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TEntity`>*

*Inherited from [ReadonlyRepository](readonlyrepository.md).[entityConstructor](readonlyrepository.md#entityconstructor)*

*Defined in [repository/readonly-repository.ts:41](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L41)*

___
<a id="error_"></a>

###  error$

**● error$**: *`Observable`<[EntityErrorEvent](../interfaces/entityerrorevent.md)>*

*Inherited from [ReadonlyRepository](readonlyrepository.md).[error$](readonlyrepository.md#error_)*

*Defined in [repository/readonly-repository.ts:36](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L36)*

___
<a id="remove_"></a>

###  remove$

**● remove$**: *`Observable`<[RemoveEntitiesEvent](../interfaces/removeentitiesevent.md)>*

*Defined in [repository/repository.ts:22](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.ts#L22)*

___
<a id="save_"></a>

###  save$

**● save$**: *`Observable`<[SaveEntityEvent](../interfaces/saveentityevent.md)>*

*Defined in [repository/repository.ts:21](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.ts#L21)*

___

## Accessors

<a id="allitems_"></a>

###  allItems$

getallItems$(): `Observable`<`Array`<`TEntity`>>

*Inherited from [ReadonlyRepository](readonlyrepository.md).[allItems$](readonlyrepository.md#allitems_)*

*Defined in [repository/readonly-repository.ts:66](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L66)*

An Observable for all the items of this entity. If the Entity has already loaded all possible items (if `loadAll` is set to `true`, for example), those items are returned. Otherwise, a query with no DataQuery will be performed to the backend and the data will be fetched.

**Returns:** `Observable`<`Array`<`TEntity`>>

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

▸ **createItem**(rawData: *`TRawData`*, options?: *[DataOptions](../interfaces/dataoptions.md)*, query?: *[DataQuery](../interfaces/dataquery.md)*): `Observable`<`TEntity`>

*Inherited from [ReadonlyRepository](readonlyrepository.md).[createItem](readonlyrepository.md#createitem)*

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

*Inherited from [ReadonlyRepository](readonlyrepository.md).[createNewItem](readonlyrepository.md#createnewitem)*

*Defined in [repository/readonly-repository.ts:120](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L120)*

Creates a new instance of the Repository's entity. All fields will be undefined, except those that have defaultValue or those that are arrays, which will have an empty array as value.

**Returns:** `TEntity`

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

▸ **getItemById**(itemId: *[EntityId](../#entityid)*, options?: *[DataOptions](../interfaces/dataoptions.md)*, params?: *`object`*): `Observable`<`TEntity`>

*Inherited from [ReadonlyRepository](readonlyrepository.md).[getItemById](readonlyrepository.md#getitembyid)*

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

*Inherited from [ReadonlyRepository](readonlyrepository.md).[query](readonlyrepository.md#query)*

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

*Inherited from [ReadonlyRepository](readonlyrepository.md).[queryItem](readonlyrepository.md#queryitem)*

*Defined in [repository/readonly-repository.ts:174](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/readonly-repository.ts#L174)*

Same as {@link ReadonlyRepository#query|query}, but returns a single item rather than a {DataSet}. Useful for when we require to fetch a single model from backend, but it's either a ValueObject (so we can't refer to it by ID) or it's fetched by a more complex data query.

**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| query | [DataQuery](../interfaces/dataquery.md) | - |  - |
| `Default value` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |  - |

**Returns:** `Observable`<`TEntity`>

___
<a id="remove"></a>

###  remove

▸ **remove**(items: *`Array`<`TEntity`>*, options?: *[HttpOptions](../interfaces/httpoptions.md)*): `Observable`<`Array`<`TEntity`>>

*Defined in [repository/repository.ts:213](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.ts#L213)*

Sends a DELETE request to the backend for deleting multiple entities.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| items | `Array`<`TEntity`> |  - |
| `Optional` options | [HttpOptions](../interfaces/httpoptions.md) |  - |

**Returns:** `Observable`<`Array`<`TEntity`>>

___
<a id="removeitem"></a>

###  removeItem

▸ **removeItem**(item: *`TEntity`*, options?: *[HttpOptions](../interfaces/httpoptions.md)*): `Observable`<`TEntity`>

*Defined in [repository/repository.ts:165](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.ts#L165)*

Sends a DELETE request to the backend for deleting an item.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | `TEntity` |  - |
| `Optional` options | [HttpOptions](../interfaces/httpoptions.md) |  - |

**Returns:** `Observable`<`TEntity`>

___
<a id="save"></a>

###  save

▸ **save**(item: *`TEntity`*, options?: *[HttpOptions](../interfaces/httpoptions.md)*, serializationData?: *`any`*): `Observable`<`TEntity`>

*Defined in [repository/repository.ts:51](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.ts#L51)*

Saves an entity to the server

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | `TEntity` |  - |
| `Optional` options | [HttpOptions](../interfaces/httpoptions.md) |
| `Optional` serializationData | `any` |  Any data to pass to serialize or serializeItem |

**Returns:** `Observable`<`TEntity`>

___
<a id="saveitems"></a>

###  saveItems

▸ **saveItems**(items: *`Array`<`TEntity`>*, options?: *[HttpOptions](../interfaces/httpoptions.md)*): `Observable`<`Array`<`TEntity`>>

*Defined in [repository/repository.ts:94](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.ts#L94)*

Saves multiple items to the server, all at once

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| items | `Array`<`TEntity`> |  - |
| `Optional` options | [HttpOptions](../interfaces/httpoptions.md) |

**Returns:** `Observable`<`Array`<`TEntity`>>

___
<a id="serializeitem"></a>

###  serializeItem

▸ **serializeItem**(item: *`TEntity`*, serializationData?: *`any`*): `TRawData`

*Inherited from [ReadonlyRepository](readonlyrepository.md).[serializeItem](readonlyrepository.md#serializeitem)*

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

