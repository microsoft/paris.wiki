[wcdportal.paris](../README.md) > [IRepository](../interfaces/irepository.md)

# Interface: IRepository

## Type parameters
#### T :  [ModelBase](../classes/modelbase.md)
## Hierarchy

 [IReadonlyRepository](ireadonlyrepository.md)<`T`>

**↳ IRepository**

## Implemented by

* [Repository](../classes/repository.md)

## Index

### Properties

* [allItems$](irepository.md#allitems_)
* [createItem](irepository.md#createitem)
* [createNewItem](irepository.md#createnewitem)
* [endpointName](irepository.md#endpointname)
* [entity](irepository.md#entity)
* [getEndpointUrl](irepository.md#getendpointurl)
* [getItemById](irepository.md#getitembyid)
* [query](irepository.md#query)
* [save](irepository.md#save)
* [serializeItem](irepository.md#serializeitem)

---

## Properties

<a id="allitems_"></a>

###  allItems$

**● allItems$**: *`Observable`<`Array`<`T`>>*

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[allItems$](ireadonlyrepository.md#allitems_)*

*Defined in [repository/repository.interface.ts:15](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L15)*

___
<a id="createitem"></a>

###  createItem

**● createItem**: *`function`*

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[createItem](ireadonlyrepository.md#createitem)*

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

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[createNewItem](ireadonlyrepository.md#createnewitem)*

*Defined in [repository/repository.interface.ts:11](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L11)*

#### Type declaration
▸(): `T`

**Returns:** `T`

___
<a id="endpointname"></a>

###  endpointName

**● endpointName**: *`string`*

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[endpointName](ireadonlyrepository.md#endpointname)*

*Defined in [repository/repository.interface.ts:16](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L16)*

___
<a id="entity"></a>

###  entity

**● entity**: *[IEntityConfigBase](ientityconfigbase.md)*

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[entity](ireadonlyrepository.md#entity)*

*Defined in [repository/repository.interface.ts:9](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L9)*

___
<a id="getendpointurl"></a>

###  getEndpointUrl

**● getEndpointUrl**: *`function`*

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[getEndpointUrl](ireadonlyrepository.md#getendpointurl)*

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

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[getItemById](ireadonlyrepository.md#getitembyid)*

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

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[query](ireadonlyrepository.md#query)*

*Defined in [repository/repository.interface.ts:13](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L13)*

#### Type declaration
▸(options?: *[DataQuery](dataquery.md)*): `Observable`<[DataSet](dataset.md)<`T`>>

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` options | [DataQuery](dataquery.md) |

**Returns:** `Observable`<[DataSet](dataset.md)<`T`>>

___
<a id="save"></a>

###  save

**● save**: *`function`*

*Defined in [repository/repository.interface.ts:21](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L21)*

#### Type declaration
▸(item: *`T`*): `Observable`<`T`>

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `T` |

**Returns:** `Observable`<`T`>

___
<a id="serializeitem"></a>

###  serializeItem

**● serializeItem**: *`function`*

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[serializeItem](ireadonlyrepository.md#serializeitem)*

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

