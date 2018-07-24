[Paris](../README.md) > [Paris](../classes/paris.md)

# Class: Paris

## Hierarchy

**Paris**

## Index

### Constructors

* [constructor](paris.md#constructor)

### Properties

* [config](paris.md#config)
* [dataStore](paris.md#datastore)
* [error$](paris.md#error_)
* [remove$](paris.md#remove_)
* [save$](paris.md#save_)

### Methods

* [apiCall](paris.md#apicall)
* [callQuery](paris.md#callquery)
* [createItem](paris.md#createitem)
* [getItemById](paris.md#getitembyid)
* [getModelBaseConfig](paris.md#getmodelbaseconfig)
* [getRelatedItem](paris.md#getrelateditem)
* [getRelationshipRepository](paris.md#getrelationshiprepository)
* [getRepository](paris.md#getrepository)
* [getValue](paris.md#getvalue)
* [query](paris.md#query)
* [queryForItem](paris.md#queryforitem)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new Paris**(config?: *[ParisConfig](../interfaces/parisconfig.md)*): [Paris](paris.md)

*Defined in [services/paris.ts:56](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L56)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` config | [ParisConfig](../interfaces/parisconfig.md) |

**Returns:** [Paris](paris.md)

___

## Properties

<a id="config"></a>

###  config

**● config**: *[ParisConfig](../interfaces/parisconfig.md)*

*Defined in [services/paris.ts:35](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L35)*

___
<a id="datastore"></a>

###  dataStore

**● dataStore**: *[DataStoreService](datastoreservice.md)*

*Defined in [services/paris.ts:34](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L34)*

___
<a id="error_"></a>

###  error$

**● error$**: *`Observable`<[EntityErrorEvent](../interfaces/entityerrorevent.md)>*

*Defined in [services/paris.ts:53](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L53)*

Observable that fires whenever there is an error in Paris. Relevant both to errors parsing data and to HTTP errors

___
<a id="remove_"></a>

###  remove$

**● remove$**: *`Observable`<[RemoveEntitiesEvent](../interfaces/removeentitiesevent.md)>*

*Defined in [services/paris.ts:46](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L46)*

Observable that fires whenever an [Entity](../#entity) is removed

___
<a id="save_"></a>

###  save$

**● save$**: *`Observable`<[SaveEntityEvent](../interfaces/saveentityevent.md)>*

*Defined in [services/paris.ts:40](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L40)*

Observable that fires whenever an [Entity](../#entity) is saved

___

## Methods

<a id="apicall"></a>

###  apiCall

▸ **apiCall**<TResult,TInput>(apiCallType: *[ApiCallType](../interfaces/apicalltype.md)<`TResult`, `TInput`>*, input?: *`TInput`*, dataOptions?: *[DataOptions](../interfaces/dataoptions.md)*): `Observable`<`TResult`>

*Defined in [services/paris.ts:143](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L143)*

Calls a backend API, which is defined by an ApiCallType.

**Type parameters:**

#### TResult 
#### TInput 
**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| apiCallType | [ApiCallType](../interfaces/apicalltype.md)<`TResult`, `TInput`> | - |  The class which defines the ApiCallType. Should be decorated with @ApiCall and extend [ApiCallModel](apicallmodel.md). |
| `Optional` input | `TInput` | - |  Any data required to be sent to the backend in the API call |
| `Default value` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |  General options for the call |

**Returns:** `Observable`<`TResult`>
An Observable of the api call's result data type

___
<a id="callquery"></a>

###  callQuery

▸ **callQuery**<T>(entityConstructor: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`T`>*, backendConfig: *[EntityBackendConfig](../interfaces/entitybackendconfig.md)*, query?: *[DataQuery](../interfaces/dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/dataoptions.md)*): `Observable`<[DataSet](../interfaces/dataset.md)<`T`>>

*Defined in [services/paris.ts:319](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L319)*

Underlying method for [query](paris.md#query). Different in that it accepts an [EntityBackendConfig](../interfaces/entitybackendconfig.md), to configure the call.

**Type parameters:**

#### T :  [ModelBase](modelbase.md)
**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| entityConstructor | [DataEntityConstructor](../interfaces/dataentityconstructor.md)<`T`> | - |  - |
| backendConfig | [EntityBackendConfig](../interfaces/entitybackendconfig.md) | - |  - |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) | - |  - |
| `Default value` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |  - |

**Returns:** `Observable`<[DataSet](../interfaces/dataset.md)<`T`>>

___
<a id="createitem"></a>

###  createItem

▸ **createItem**<T,TRawData>(entityConstructor: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`T`>*, data: *`TRawData`*, dataOptions?: *[DataOptions](../interfaces/dataoptions.md)*, query?: *[DataQuery](../interfaces/dataquery.md)*): `Observable`<`T`>

*Defined in [services/paris.ts:364](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L364)*

Creates an instance of a model - given an Entity/ValueObject class and data, creates a root model, with full model tree, meaning - all sub-models are modeled as well. Sub-models that require being fetched from backend will be fetched.

**Type parameters:**

#### T :  [ModelBase](modelbase.md)<`TRawData`>
#### TRawData :  `any`
**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| entityConstructor | [DataEntityConstructor](../interfaces/dataentityconstructor.md)<`T`> | - |  - |
| data | `TRawData` | - |  The raw JSON data for creating the item, as it arrives from backend. |
| `Default value` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |  - |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) | - |   |

**Returns:** `Observable`<`T`>

___
<a id="getitembyid"></a>

###  getItemById

▸ **getItemById**<T>(entityConstructor: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`T`>*, itemId: * `string` &#124; `number`*, options?: *[DataOptions](../interfaces/dataoptions.md)*, params?: *`object`*): `Observable`<`T`>

*Defined in [services/paris.ts:381](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L381)*

Gets an item by ID from backend and returns an Observable with the model
*__example__*: Get a TodoItem with ID 1 const toDo$:Observable = paris.getItemById(TodoItem, 1); toDo$.subscribe((toDo:TodoItem) => console.log('Found TodoItem item: ', toDo);

**Type parameters:**

#### T :  [ModelBase](modelbase.md)
**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| entityConstructor | [DataEntityConstructor](../interfaces/dataentityconstructor.md)<`T`> |  - |
| itemId |  `string` &#124; `number`|  - |
| `Optional` options | [DataOptions](../interfaces/dataoptions.md) |  - |
| `Optional` params | `object` |  - |

**Returns:** `Observable`<`T`>

___
<a id="getmodelbaseconfig"></a>

###  getModelBaseConfig

▸ **getModelBaseConfig**(entityConstructor: *[DataEntityType](../interfaces/dataentitytype.md)*): [EntityConfigBase](entityconfigbase.md)

*Defined in [services/paris.ts:117](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L117)*

Returns the configuration for the specified Entity/ValueObject class, if the specified class is indeed one of those.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| entityConstructor | [DataEntityType](../interfaces/dataentitytype.md) |   |

**Returns:** [EntityConfigBase](entityconfigbase.md)

___
<a id="getrelateditem"></a>

###  getRelatedItem

▸ **getRelatedItem**<TSource,TResult>(relationshipConstructor: *`Function`*, item: *[ModelBase](modelbase.md)*, query?: *[DataQuery](../interfaces/dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/dataoptions.md)*): `Observable`<`TResult`>

*Defined in [services/paris.ts:439](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L439)*

Gets an item that's related to another item, as defined in a relationship.
*__example__*: Get an item for another item const toDoListId = 1; const toDoList$:Observable = paris.getItemById(TodoList, toDoListId);

const toDoListHistory$:Observable = toDoList$.pipe( mergeMap((toDoList:TodoList) => paris.getRelatedItem<TodoList, ToDoListHistory>(TodoListItemsRelationship, toDoList)) );

toDoListHistory$.subscribe((toDoListHistory$:ToDoListHistory) => console.log(`History for TodoList #${toDoListId}:`, toDoListHistory));

**Type parameters:**

#### TSource :  [ModelBase](modelbase.md)
#### TResult :  [ModelBase](modelbase.md)
**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| relationshipConstructor | `Function` | - |  - |
| item | [ModelBase](modelbase.md) | - |  - |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) | - |  - |
| `Default value` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |  - |

**Returns:** `Observable`<`TResult`>

___
<a id="getrelationshiprepository"></a>

###  getRelationshipRepository

▸ **getRelationshipRepository**<T,U>(relationshipConstructor: *`Function`*): [RelationshipRepository](relationshiprepository.md)<`T`, `U`>

*Defined in [services/paris.ts:96](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L96)*

Returns a [RelationshipRepository](relationshiprepository.md) for the specified relationship class.

**Type parameters:**

#### T :  [ModelBase](modelbase.md)
#### U :  [ModelBase](modelbase.md)
**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| relationshipConstructor | `Function` |  Class that has a @EntityRelationship decorator |

**Returns:** [RelationshipRepository](relationshiprepository.md)<`T`, `U`>

___
<a id="getrepository"></a>

###  getRepository

▸ **getRepository**<T>(entityConstructor: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`T`>*):  [Repository](repository.md)<`T`> &#124; `null`

*Defined in [services/paris.ts:71](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L71)*

Returns the [Repository](repository.md) for the specified class. If no Repository can be found, returns null.

**Type parameters:**

#### T :  [ModelBase](modelbase.md)
**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| entityConstructor | [DataEntityConstructor](../interfaces/dataentityconstructor.md)<`T`> |  A class, should have a decorator of either @Entity or @ValueObject. |

**Returns:**  [Repository](repository.md)<`T`> &#124; `null`

___
<a id="getvalue"></a>

###  getValue

▸ **getValue**<T>(entityConstructor: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`T`>*, valueId: *`any`*): `T`

*Defined in [services/paris.ts:460](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L460)*

Gets an entity value by its ID. The value has to be defined in the Entity's values property
*__example__*: Get the value with id === 'open' from Entity ToDoStatus const openStatusId = 'open'; const toDoStatus = paris.getValue(ToDoStatus, openStatusId);

console.log("TodoItem 'open' status: ", toDoStatus);

**Type parameters:**

#### T :  [ModelBase](modelbase.md)
**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| entityConstructor | [DataEntityConstructor](../interfaces/dataentityconstructor.md)<`T`> |  - |
| valueId | `any` |  - |

**Returns:** `T`

___
<a id="query"></a>

###  query

▸ **query**<T>(entityConstructor: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`T`>*, query?: *[DataQuery](../interfaces/dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/dataoptions.md)*): `Observable`<[DataSet](../interfaces/dataset.md)<`T`>>

*Defined in [services/paris.ts:128](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L128)*

Fetches multiple item data from backend

**Type parameters:**

#### T :  [ModelBase](modelbase.md)
**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| entityConstructor | [DataEntityConstructor](../interfaces/dataentityconstructor.md)<`T`> | - |  The [Entity](../#entity) class for which to fetch data |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) | - |  object with configuration for the backend API, such as page, page size, order, or any custom data required |
| `Default value` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  defaultDataOptions |  General options for the query. |

**Returns:** `Observable`<[DataSet](../interfaces/dataset.md)<`T`>>
An Observable of DataSet<T>

___
<a id="queryforitem"></a>

###  queryForItem

▸ **queryForItem**<TSource,TResult>(relationshipConstructor: *`Function`*, item: *`TSource`*, query?: *[DataQuery](../interfaces/dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/dataoptions.md)*): `Observable`<[DataSet](../interfaces/dataset.md)<`TResult`>>

*Defined in [services/paris.ts:410](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.ts#L410)*

Query items in a relationship - fetches multiple items that relate to a specified item.
*__example__*: Get all the TodoItem items in a TodoList const toDoListId = 1; const toDoList$:Observable = paris.getItemById(TodoList, toDoListId);

const toDoListItems$:Observable<DataSet\> = toDoList$.pipe( mergeMap((toDoList:TodoList) => paris.queryForItem<TodoList, Todo>(TodoListItemsRelationship, toDoList)) );

toDoListItems$.subscribe((toDoListItems:DataSet) =\> console.log(`Items in TodoList #${toDoListId}:`, toDoListItems.items));

**Type parameters:**

#### TSource :  [ModelBase](modelbase.md)
#### TResult :  [ModelBase](modelbase.md)
**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| relationshipConstructor | `Function` |  - |
| item | `TSource` |  - |
| `Optional` query | [DataQuery](../interfaces/dataquery.md) |  - |
| `Optional` dataOptions | [DataOptions](../interfaces/dataoptions.md) |  - |

**Returns:** `Observable`<[DataSet](../interfaces/dataset.md)<`TResult`>>

___

