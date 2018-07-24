[wcdportal.paris](../README.md) > ["repository/repository.interface"](../modules/_repository_repository_interface_.md) > [IReadonlyRepository](../interfaces/_repository_repository_interface_.ireadonlyrepository.md)

# Interface: IReadonlyRepository

## Type parameters
#### T :  [ModelBase](../classes/_models_model_base_.modelbase.md)
## Hierarchy

**IReadonlyRepository**

↳  [IRepository](_repository_repository_interface_.irepository.md)

↳  [IRelationshipRepository](_repository_relationship_repository_.irelationshiprepository.md)

## Implemented by

* [ReadonlyRepository](../classes/_repository_readonly_repository_.readonlyrepository.md)
* [RelationshipRepository](../classes/_repository_relationship_repository_.relationshiprepository.md)
* [Repository](../classes/_repository_repository_.repository.md)

## Index

### Properties

* [allItems$](_repository_repository_interface_.ireadonlyrepository.md#allitems_)
* [createItem](_repository_repository_interface_.ireadonlyrepository.md#createitem)
* [createNewItem](_repository_repository_interface_.ireadonlyrepository.md#createnewitem)
* [endpointName](_repository_repository_interface_.ireadonlyrepository.md#endpointname)
* [entity](_repository_repository_interface_.ireadonlyrepository.md#entity)
* [getEndpointUrl](_repository_repository_interface_.ireadonlyrepository.md#getendpointurl)
* [getItemById](_repository_repository_interface_.ireadonlyrepository.md#getitembyid)
* [query](_repository_repository_interface_.ireadonlyrepository.md#query)
* [serializeItem](_repository_repository_interface_.ireadonlyrepository.md#serializeitem)

---

## Properties

<a id="allitems_"></a>

###  allItems$

**● allItems$**: *`Observable`<`Array`<`T`>>*

*Defined in [repository/repository.interface.ts:15](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L15)*

___
<a id="createitem"></a>

###  createItem

**● createItem**: *`function`*

*Defined in [repository/repository.interface.ts:10](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L10)*

#### Type declaration
▸(itemData: *`any`*): `Observable`<`Readonly`<`T`>>

**Parameters:**

| Param | Type |
| ------ | ------ |
| itemData | `any` |

**Returns:** `Observable`<`Readonly`<`T`>>

___
<a id="createnewitem"></a>

###  createNewItem

**● createNewItem**: *`function`*

*Defined in [repository/repository.interface.ts:11](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L11)*

#### Type declaration
▸(): `T`

**Returns:** `T`

___
<a id="endpointname"></a>

###  endpointName

**● endpointName**: *`string`*

*Defined in [repository/repository.interface.ts:16](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L16)*

___
<a id="entity"></a>

###  entity

**● entity**: *[IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md)*

*Defined in [repository/repository.interface.ts:9](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L9)*

___
<a id="getendpointurl"></a>

###  getEndpointUrl

**● getEndpointUrl**: *`function`*

*Defined in [repository/repository.interface.ts:17](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L17)*

#### Type declaration
▸(query?: *[DataQuery](_dataset_data_query_.dataquery.md)*): `string`

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` query | [DataQuery](_dataset_data_query_.dataquery.md) |

**Returns:** `string`

___
<a id="getitembyid"></a>

###  getItemById

**● getItemById**: *`function`*

*Defined in [repository/repository.interface.ts:12](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L12)*

#### Type declaration
▸(id: *`any`*, options?: *[DataOptions](_dataset_data_options_.dataoptions.md)*, params?: *`object`*): `Observable`<`T`>

**Parameters:**

| Param | Type |
| ------ | ------ |
| id | `any` |
| `Optional` options | [DataOptions](_dataset_data_options_.dataoptions.md) |
| `Optional` params | `object` |

**Returns:** `Observable`<`T`>

___
<a id="query"></a>

###  query

**● query**: *`function`*

*Defined in [repository/repository.interface.ts:13](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L13)*

#### Type declaration
▸(options?: *[DataQuery](_dataset_data_query_.dataquery.md)*): `Observable`<[DataSet](_dataset_dataset_.dataset.md)<`T`>>

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` options | [DataQuery](_dataset_data_query_.dataquery.md) |

**Returns:** `Observable`<[DataSet](_dataset_dataset_.dataset.md)<`T`>>

___
<a id="serializeitem"></a>

###  serializeItem

**● serializeItem**: *`function`*

*Defined in [repository/repository.interface.ts:14](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L14)*

#### Type declaration
▸(item: *`T`*, serializationData?: *`any`*): `Object`

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `T` |
| `Optional` serializationData | `any` |

**Returns:** `Object`

___

