[wcdportal.paris](../README.md) > [IReadonlyRepository](../interfaces/ireadonlyrepository.md)

# Interface: IReadonlyRepository

## Type parameters
#### T :  [ModelBase](../classes/modelbase.md)
## Hierarchy

**IReadonlyRepository**

↳  [IRepository](irepository.md)

↳  [IRelationshipRepository](irelationshiprepository.md)

## Implemented by

* [ReadonlyRepository](../classes/readonlyrepository.md)
* [RelationshipRepository](../classes/relationshiprepository.md)
* [Repository](../classes/repository.md)

## Index

### Properties

* [allItems$](ireadonlyrepository.md#allitems_)
* [createItem](ireadonlyrepository.md#createitem)
* [createNewItem](ireadonlyrepository.md#createnewitem)
* [endpointName](ireadonlyrepository.md#endpointname)
* [entity](ireadonlyrepository.md#entity)
* [getEndpointUrl](ireadonlyrepository.md#getendpointurl)
* [getItemById](ireadonlyrepository.md#getitembyid)
* [query](ireadonlyrepository.md#query)
* [serializeItem](ireadonlyrepository.md#serializeitem)

---

## Properties

<a id="allitems_"></a>

###  allItems$

**● allItems$**: *`Observable`<`Array`<`T`>>*

*Defined in [repository/repository.interface.ts:15](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L15)*

___
<a id="createitem"></a>

###  createItem

**● createItem**: *`function`*

*Defined in [repository/repository.interface.ts:10](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L10)*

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

*Defined in [repository/repository.interface.ts:11](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L11)*

#### Type declaration
▸(): `T`

**Returns:** `T`

___
<a id="endpointname"></a>

###  endpointName

**● endpointName**: *`string`*

*Defined in [repository/repository.interface.ts:16](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L16)*

___
<a id="entity"></a>

###  entity

**● entity**: *[IEntityConfigBase](ientityconfigbase.md)*

*Defined in [repository/repository.interface.ts:9](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L9)*

___
<a id="getendpointurl"></a>

###  getEndpointUrl

**● getEndpointUrl**: *`function`*

*Defined in [repository/repository.interface.ts:17](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L17)*

#### Type declaration
▸(query?: *[DataQuery](dataquery.md)*): `string`

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` query | [DataQuery](dataquery.md) |

**Returns:** `string`

___
<a id="getitembyid"></a>

###  getItemById

**● getItemById**: *`function`*

*Defined in [repository/repository.interface.ts:12](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L12)*

#### Type declaration
▸(id: *`any`*, options?: *[DataOptions](dataoptions.md)*, params?: *`object`*): `Observable`<`T`>

**Parameters:**

| Param | Type |
| ------ | ------ |
| id | `any` |
| `Optional` options | [DataOptions](dataoptions.md) |
| `Optional` params | `object` |

**Returns:** `Observable`<`T`>

___
<a id="query"></a>

###  query

**● query**: *`function`*

*Defined in [repository/repository.interface.ts:13](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L13)*

#### Type declaration
▸(options?: *[DataQuery](dataquery.md)*): `Observable`<[DataSet](dataset.md)<`T`>>

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` options | [DataQuery](dataquery.md) |

**Returns:** `Observable`<[DataSet](dataset.md)<`T`>>

___
<a id="serializeitem"></a>

###  serializeItem

**● serializeItem**: *`function`*

*Defined in [repository/repository.interface.ts:14](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L14)*

#### Type declaration
▸(item: *`T`*, serializationData?: *`any`*): `Object`

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `T` |
| `Optional` serializationData | `any` |

**Returns:** `Object`

___

