[wcdportal.paris](../README.md) > ["services/paris"](../modules/_services_paris_.md) > [Paris](../classes/_services_paris_.paris.md)

# Class: Paris

## Hierarchy

**Paris**

## Index

### Constructors

* [constructor](_services_paris_.paris.md#constructor)

### Properties

* [config](_services_paris_.paris.md#config)
* [dataStore](_services_paris_.paris.md#datastore)
* [error$](_services_paris_.paris.md#error_)
* [remove$](_services_paris_.paris.md#remove_)
* [save$](_services_paris_.paris.md#save_)

### Methods

* [apiCall](_services_paris_.paris.md#apicall)
* [callQuery](_services_paris_.paris.md#callquery)
* [createItem](_services_paris_.paris.md#createitem)
* [getItemById](_services_paris_.paris.md#getitembyid)
* [getModelBaseConfig](_services_paris_.paris.md#getmodelbaseconfig)
* [getRelatedItem](_services_paris_.paris.md#getrelateditem)
* [getRelationshipRepository](_services_paris_.paris.md#getrelationshiprepository)
* [getRepository](_services_paris_.paris.md#getrepository)
* [getValue](_services_paris_.paris.md#getvalue)
* [query](_services_paris_.paris.md#query)
* [queryForItem](_services_paris_.paris.md#queryforitem)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new Paris**(config?: *[ParisConfig](../interfaces/_config_paris_config_.parisconfig.md)*): [Paris](_services_paris_.paris.md)

*Defined in [services/paris.ts:56](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L56)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` config | [ParisConfig](../interfaces/_config_paris_config_.parisconfig.md) |

**Returns:** [Paris](_services_paris_.paris.md)

___

## Properties

<a id="config"></a>

###  config

**● config**: *[ParisConfig](../interfaces/_config_paris_config_.parisconfig.md)*

*Defined in [services/paris.ts:35](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L35)*

___
<a id="datastore"></a>

###  dataStore

**● dataStore**: *[DataStoreService](_services_data_store_service_.datastoreservice.md)*

*Defined in [services/paris.ts:34](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L34)*

___
<a id="error_"></a>

###  error$

**● error$**: *`Observable`<[EntityErrorEvent](../interfaces/_events_entity_error_event_.entityerrorevent.md)>*

*Defined in [services/paris.ts:53](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L53)*

Observable that fires whenever there is an error in Paris. Relevant both to errors parsing data and to HTTP errors

___
<a id="remove_"></a>

###  remove$

**● remove$**: *`Observable`<[RemoveEntitiesEvent](../interfaces/_events_remove_entities_event_.removeentitiesevent.md)>*

*Defined in [services/paris.ts:46](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L46)*

Observable that fires whenever an [Entity](../modules/_entity_entity_decorator_.md#entity) is removed

___
<a id="save_"></a>

###  save$

**● save$**: *`Observable`<[SaveEntityEvent](../interfaces/_events_save_entity_event_.saveentityevent.md)>*

*Defined in [services/paris.ts:40](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L40)*

Observable that fires whenever an [Entity](../modules/_entity_entity_decorator_.md#entity) is saved

___

## Methods

<a id="apicall"></a>

###  apiCall

▸ **apiCall**TResult,TInput(apiCallType: *[ApiCallType](../interfaces/_models_api_call_model_.apicalltype.md)<`TResult`, `TInput`>*, input?: *`TInput`*, dataOptions?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*): `Observable`<`TResult`>

*Defined in [services/paris.ts:143](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L143)*

Calls a backend API, which is defined by an ApiCallType.

**Type parameters:**

#### TResult 
#### TInput 
**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| apiCallType | [ApiCallType](../interfaces/_models_api_call_model_.apicalltype.md)<`TResult`, `TInput`> | - |  The class which defines the ApiCallType. Should be decorated with @ApiCall and extend [ApiCallModel](_models_api_call_model_.apicallmodel.md). |
| `Optional` input | `TInput` | - |  Any data required to be sent to the backend in the API call |
| `Default value` dataOptions | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |  General options for the call |

**Returns:** `Observable`<`TResult`>
An Observable of the api call's result data type

___
<a id="callquery"></a>

###  callQuery

▸ **callQuery**T(entityConstructor: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`>*, backendConfig: *[EntityBackendConfig](../interfaces/_entity_entity_config_.entitybackendconfig.md)*, query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*): `Observable`<[DataSet](../interfaces/_dataset_dataset_.dataset.md)<`T`>>

*Defined in [services/paris.ts:319](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L319)*

Underlying method for [query](_services_paris_.paris.md#query). Different in that it accepts an [EntityBackendConfig](../interfaces/_entity_entity_config_.entitybackendconfig.md), to configure the call.

**Type parameters:**

#### T :  [ModelBase](_models_model_base_.modelbase.md)
**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| entityConstructor | [DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`> | - |  - |
| backendConfig | [EntityBackendConfig](../interfaces/_entity_entity_config_.entitybackendconfig.md) | - |  - |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) | - |  - |
| `Default value` dataOptions | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |  - |

**Returns:** `Observable`<[DataSet](../interfaces/_dataset_dataset_.dataset.md)<`T`>>

___
<a id="createitem"></a>

###  createItem

▸ **createItem**T,TRawData(entityConstructor: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`>*, data: *`TRawData`*, dataOptions?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*, query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*): `Observable`<`T`>

*Defined in [services/paris.ts:364](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L364)*

Creates an instance of a model - given an Entity/ValueObject class and data, creates a root model, with full model tree, meaning - all sub-models are modeled as well. Sub-models that require being fetched from backend will be fetched.

**Type parameters:**

#### T :  [ModelBase](_models_model_base_.modelbase.md)<`TRawData`>
#### TRawData :  `any`
**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| entityConstructor | [DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`> | - |  - |
| data | `TRawData` | - |  The raw JSON data for creating the item, as it arrives from backend. |
| `Default value` dataOptions | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |  - |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) | - |   |

**Returns:** `Observable`<`T`>

___
<a id="getitembyid"></a>

###  getItemById

▸ **getItemById**T(entityConstructor: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`>*, itemId: * `string` &#124; `number`*, options?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*, params?: *`object`*): `Observable`<`T`>

*Defined in [services/paris.ts:383](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L383)*

Gets an item by ID from backend and returns an Observable with the model
*__example__*: 
<caption>Get a TodoItem with ID 1</caption>
```typescript
const toDo$:Observable<TodoItem> = paris.getItemById<TodoItem>(TodoItem, 1);
toDo$.subscribe((toDo:TodoItem) => console.log('Found TodoItem item: ', toDo);
```

**Type parameters:**

#### T :  [ModelBase](_models_model_base_.modelbase.md)
**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| entityConstructor | [DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`> |  - |
| itemId |  `string` &#124; `number`|  - |
| `Optional` options | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  - |
| `Optional` params | `object` |  - |

**Returns:** `Observable`<`T`>

___
<a id="getmodelbaseconfig"></a>

###  getModelBaseConfig

▸ **getModelBaseConfig**(entityConstructor: *[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md)*): [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)

*Defined in [services/paris.ts:117](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L117)*

Returns the configuration for the specified Entity/ValueObject class, if the specified class is indeed one of those.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| entityConstructor | [DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md) |   |

**Returns:** [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)

___
<a id="getrelateditem"></a>

###  getRelatedItem

▸ **getRelatedItem**TSource,TResult(relationshipConstructor: *`Function`*, item: *[ModelBase](_models_model_base_.modelbase.md)*, query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*): `Observable`<`TResult`>

*Defined in [services/paris.ts:441](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L441)*

Gets an item that's related to another item, as defined in a relationship.
*__example__*: Get an item for another item const toDoListId = 1; const toDoList$:Observable = paris.getItemById(TodoList, toDoListId);

const toDoListHistory$:Observable = toDoList$.pipe( mergeMap((toDoList:TodoList) => paris.getRelatedItem<TodoList, ToDoListHistory>(TodoListItemsRelationship, toDoList)) );

toDoListHistory$.subscribe((toDoListHistory$:ToDoListHistory) => console.log(`History for TodoList #${toDoListId}:`, toDoListHistory));

**Type parameters:**

#### TSource :  [ModelBase](_models_model_base_.modelbase.md)
#### TResult :  [ModelBase](_models_model_base_.modelbase.md)
**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| relationshipConstructor | `Function` | - |  - |
| item | [ModelBase](_models_model_base_.modelbase.md) | - |  - |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) | - |  - |
| `Default value` dataOptions | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |  - |

**Returns:** `Observable`<`TResult`>

___
<a id="getrelationshiprepository"></a>

###  getRelationshipRepository

▸ **getRelationshipRepository**T,U(relationshipConstructor: *`Function`*): [RelationshipRepository](_repository_relationship_repository_.relationshiprepository.md)<`T`, `U`>

*Defined in [services/paris.ts:96](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L96)*

Returns a [RelationshipRepository](_repository_relationship_repository_.relationshiprepository.md) for the specified relationship class.

**Type parameters:**

#### T :  [ModelBase](_models_model_base_.modelbase.md)
#### U :  [ModelBase](_models_model_base_.modelbase.md)
**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| relationshipConstructor | `Function` |  Class that has a @EntityRelationship decorator |

**Returns:** [RelationshipRepository](_repository_relationship_repository_.relationshiprepository.md)<`T`, `U`>

___
<a id="getrepository"></a>

###  getRepository

▸ **getRepository**T(entityConstructor: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`>*):  [Repository](_repository_repository_.repository.md)<`T`> &#124; `null`

*Defined in [services/paris.ts:71](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L71)*

Returns the [Repository](_repository_repository_.repository.md) for the specified class. If no Repository can be found, returns null.

**Type parameters:**

#### T :  [ModelBase](_models_model_base_.modelbase.md)
**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| entityConstructor | [DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`> |  A class, should have a decorator of either @Entity or @ValueObject. |

**Returns:**  [Repository](_repository_repository_.repository.md)<`T`> &#124; `null`

___
<a id="getvalue"></a>

###  getValue

▸ **getValue**T(entityConstructor: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`>*, valueId: *`any`*): `T`

*Defined in [services/paris.ts:462](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L462)*

Gets an entity value by its ID. The value has to be defined in the Entity's values property
*__example__*: Get the value with id === 'open' from Entity ToDoStatus const openStatusId = 'open'; const toDoStatus = paris.getValue(ToDoStatus, openStatusId);

console.log("TodoItem 'open' status: ", toDoStatus);

**Type parameters:**

#### T :  [ModelBase](_models_model_base_.modelbase.md)
**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| entityConstructor | [DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`> |  - |
| valueId | `any` |  - |

**Returns:** `T`

___
<a id="query"></a>

###  query

▸ **query**T(entityConstructor: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`>*, query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*): `Observable`<[DataSet](../interfaces/_dataset_dataset_.dataset.md)<`T`>>

*Defined in [services/paris.ts:128](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L128)*

Fetches multiple item data from backend

**Type parameters:**

#### T :  [ModelBase](_models_model_base_.modelbase.md)
**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| entityConstructor | [DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`> | - |  The [Entity](../modules/_entity_entity_decorator_.md#entity) class for which to fetch data |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) | - |  object with configuration for the backend API, such as page, page size, order, or any custom data required |
| `Default value` dataOptions | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |  General options for the query. |

**Returns:** `Observable`<[DataSet](../interfaces/_dataset_dataset_.dataset.md)<`T`>>
An Observable of DataSet<T>

___
<a id="queryforitem"></a>

###  queryForItem

▸ **queryForItem**TSource,TResult(relationshipConstructor: *`Function`*, item: *`TSource`*, query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*): `Observable`<[DataSet](../interfaces/_dataset_dataset_.dataset.md)<`TResult`>>

*Defined in [services/paris.ts:412](https://github.com/Microsoft/paris/blob/679e87d/lib/services/paris.ts#L412)*

Query items in a relationship - fetches multiple items that relate to a specified item.
*__example__*: Get all the TodoItem items in a TodoList const toDoListId = 1; const toDoList$:Observable = paris.getItemById(TodoList, toDoListId);

const toDoListItems$:Observable<DataSet\> = toDoList$.pipe( mergeMap((toDoList:TodoList) => paris.queryForItem<TodoList, Todo>(TodoListItemsRelationship, toDoList)) );

toDoListItems$.subscribe((toDoListItems:DataSet) =\> console.log(`Items in TodoList #${toDoListId}:`, toDoListItems.items));

**Type parameters:**

#### TSource :  [ModelBase](_models_model_base_.modelbase.md)
#### TResult :  [ModelBase](_models_model_base_.modelbase.md)
**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| relationshipConstructor | `Function` |  - |
| item | `TSource` |  - |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) |  - |
| `Optional` dataOptions | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  - |

**Returns:** `Observable`<[DataSet](../interfaces/_dataset_dataset_.dataset.md)<`TResult`>>

___

