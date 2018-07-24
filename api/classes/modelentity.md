[wcdportal.paris](../README.md) > [ModelEntity](../classes/modelentity.md)

# Class: ModelEntity

## Type parameters
#### TEntity :  [ModelBase](modelbase.md)<`TRawData`>
#### TRawData 
#### TRawData 
## Hierarchy

 [EntityConfigBase](entityconfigbase.md)<`TEntity`>

**↳ ModelEntity**

## Implements

* [IEntityConfigBase](../interfaces/ientityconfigbase.md)<`TEntity`, `TRawData`>
* [EntityConfig](../interfaces/entityconfig.md)<`TEntity`, `TRawData`>

## Index

### Constructors

* [constructor](modelentity.md#constructor)

### Properties

* [allItemsEndpoint](modelentity.md#allitemsendpoint)
* [allItemsEndpointTrailingSlash](modelentity.md#allitemsendpointtrailingslash)
* [allItemsProperty](modelentity.md#allitemsproperty)
* [baseUrl](modelentity.md#baseurl)
* [cache](modelentity.md#cache)
* [endpoint](modelentity.md#endpoint)
* [entityConstructor](modelentity.md#entityconstructor)
* [fields](modelentity.md#fields)
* [getRemoveData](modelentity.md#getremovedata)
* [idProperty](modelentity.md#idproperty)
* [loadAll](modelentity.md#loadall)
* [parseDataQuery](modelentity.md#parsedataquery)
* [parseItemQuery](modelentity.md#parseitemquery)
* [parseRemoveQuery](modelentity.md#parseremovequery)
* [parseSaveQuery](modelentity.md#parsesavequery)
* [pluralName](modelentity.md#pluralname)
* [readonly](modelentity.md#readonly)
* [serializeItem](modelentity.md#serializeitem)
* [singularName](modelentity.md#singularname)
* [values](modelentity.md#values)

### Accessors

* [fieldsArray](modelentity.md#fieldsarray)

### Methods

* [getDefaultValue](modelentity.md#getdefaultvalue)
* [getValueById](modelentity.md#getvaluebyid)
* [hasValue](modelentity.md#hasvalue)
* [supportsGetMethod](modelentity.md#supportsgetmethod)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ModelEntity**(config: *[EntityConfig](../interfaces/entityconfig.md)<`TEntity`, `TRawData`>*, entityConstructor: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TEntity`>*): [ModelEntity](modelentity.md)

*Overrides [EntityConfigBase](entityconfigbase.md).[constructor](entityconfigbase.md#constructor)*

*Defined in [entity/entity.config.ts:24](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity.config.ts#L24)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| config | [EntityConfig](../interfaces/entityconfig.md)<`TEntity`, `TRawData`> |
| entityConstructor | [DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TEntity`> |

**Returns:** [ModelEntity](modelentity.md)

___

## Properties

<a id="allitemsendpoint"></a>

### `<Optional>` allItemsEndpoint

**● allItemsEndpoint**: *`string`*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[allItemsEndpoint](../interfaces/entityconfig.md#allitemsendpoint)*

*Defined in [entity/entity.config.ts:17](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity.config.ts#L17)*

___
<a id="allitemsendpointtrailingslash"></a>

### `<Optional>` allItemsEndpointTrailingSlash

**● allItemsEndpointTrailingSlash**: *`boolean`*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[allItemsEndpointTrailingSlash](../interfaces/entityconfig.md#allitemsendpointtrailingslash)*

*Defined in [entity/entity.config.ts:18](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity.config.ts#L18)*

___
<a id="allitemsproperty"></a>

### `<Optional>` allItemsProperty

**● allItemsProperty**: *`string`*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[allItemsProperty](../interfaces/entityconfig.md#allitemsproperty)*

*Defined in [entity/entity.config.ts:16](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity.config.ts#L16)*

___
<a id="baseurl"></a>

### `<Optional>` baseUrl

**● baseUrl**: *[EntityConfigFunctionOrValue](../#entityconfigfunctionorvalue)*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[baseUrl](../interfaces/entityconfig.md#baseurl)*

*Defined in [entity/entity.config.ts:15](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity.config.ts#L15)*

___
<a id="cache"></a>

### `<Optional>` cache

**● cache**: * `boolean` &#124; [ModelEntityCacheConfig](../interfaces/modelentitycacheconfig.md)<`TEntity`>
*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[cache](../interfaces/entityconfig.md#cache)*

*Defined in [entity/entity.config.ts:14](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity.config.ts#L14)*

___
<a id="endpoint"></a>

###  endpoint

**● endpoint**: *[EntityConfigFunctionOrValue](../#entityconfigfunctionorvalue)*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[endpoint](../interfaces/entityconfig.md#endpoint)*

*Defined in [entity/entity.config.ts:12](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity.config.ts#L12)*

___
<a id="entityconstructor"></a>

###  entityConstructor

**● entityConstructor**: *[DataEntityConstructor](../interfaces/dataentityconstructor.md)<`TEntity`>*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[entityConstructor](../interfaces/entityconfig.md#entityconstructor)*

*Inherited from [EntityConfigBase](entityconfigbase.md).[entityConstructor](entityconfigbase.md#entityconstructor)*

*Defined in [entity/entity-config.base.ts:44](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L44)*

___
<a id="fields"></a>

### `<Optional>` fields

**● fields**: *[EntityFields](../#entityfields)*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[fields](../interfaces/entityconfig.md#fields)*

*Inherited from [EntityConfigBase](entityconfigbase.md).[fields](entityconfigbase.md#fields)*

*Defined in [entity/entity-config.base.ts:15](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L15)*

___
<a id="getremovedata"></a>

### `<Optional>` getRemoveData

**● getRemoveData**: *`function`*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[getRemoveData](../interfaces/entityconfig.md#getremovedata)*

*Defined in [entity/entity.config.ts:24](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity.config.ts#L24)*

#### Type declaration
▸(items: *`Array`<`TEntity`>*): `any`

**Parameters:**

| Param | Type |
| ------ | ------ |
| items | `Array`<`TEntity`> |

**Returns:** `any`

___
<a id="idproperty"></a>

### `<Optional>` idProperty

**● idProperty**: *`string`*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[idProperty](../interfaces/entityconfig.md#idproperty)*

*Inherited from [EntityConfigBase](entityconfigbase.md).[idProperty](entityconfigbase.md#idproperty)*

*Defined in [entity/entity-config.base.ts:16](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L16)*

___
<a id="loadall"></a>

### `<Optional>` loadAll

**● loadAll**: *`boolean`* = false

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[loadAll](../interfaces/entityconfig.md#loadall)*

*Defined in [entity/entity.config.ts:13](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity.config.ts#L13)*

___
<a id="parsedataquery"></a>

### `<Optional>` parseDataQuery

**● parseDataQuery**: *`function`*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[parseDataQuery](../interfaces/entityconfig.md#parsedataquery)*

*Defined in [entity/entity.config.ts:19](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity.config.ts#L19)*

#### Type declaration
▸(dataQuery: *[DataQuery](../interfaces/dataquery.md)*): `object`

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataQuery | [DataQuery](../interfaces/dataquery.md) |

**Returns:** `object`

___
<a id="parseitemquery"></a>

### `<Optional>` parseItemQuery

**● parseItemQuery**: *`function`*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[parseItemQuery](../interfaces/entityconfig.md#parseitemquery)*

*Defined in [entity/entity.config.ts:20](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity.config.ts#L20)*

#### Type declaration
▸(itemId: *[EntityId](../#entityid)*, entity?: *[IEntityConfigBase](../interfaces/ientityconfigbase.md)<`TEntity`>*, config?: *[ParisConfig](../interfaces/parisconfig.md)*, params?: *`object`*): `string`

**Parameters:**

| Param | Type |
| ------ | ------ |
| itemId | [EntityId](../#entityid) |
| `Optional` entity | [IEntityConfigBase](../interfaces/ientityconfigbase.md)<`TEntity`> |
| `Optional` config | [ParisConfig](../interfaces/parisconfig.md) |
| `Optional` params | `object` |

**Returns:** `string`

___
<a id="parseremovequery"></a>

### `<Optional>` parseRemoveQuery

**● parseRemoveQuery**: *`function`*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[parseRemoveQuery](../interfaces/entityconfig.md#parseremovequery)*

*Defined in [entity/entity.config.ts:22](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity.config.ts#L22)*

#### Type declaration
▸(items: *`Array`<`TEntity`>*, entity?: *[IEntityConfigBase](../interfaces/ientityconfigbase.md)*, config?: *[ParisConfig](../interfaces/parisconfig.md)*): `string`

**Parameters:**

| Param | Type |
| ------ | ------ |
| items | `Array`<`TEntity`> |
| `Optional` entity | [IEntityConfigBase](../interfaces/ientityconfigbase.md) |
| `Optional` config | [ParisConfig](../interfaces/parisconfig.md) |

**Returns:** `string`

___
<a id="parsesavequery"></a>

### `<Optional>` parseSaveQuery

**● parseSaveQuery**: *`function`*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[parseSaveQuery](../interfaces/entityconfig.md#parsesavequery)*

*Defined in [entity/entity.config.ts:21](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity.config.ts#L21)*

#### Type declaration
▸(item: *`TEntity`*, entity?: *[IEntityConfigBase](../interfaces/ientityconfigbase.md)*, config?: *[ParisConfig](../interfaces/parisconfig.md)*): `string`

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `TEntity` |
| `Optional` entity | [IEntityConfigBase](../interfaces/ientityconfigbase.md) |
| `Optional` config | [ParisConfig](../interfaces/parisconfig.md) |

**Returns:** `string`

___
<a id="pluralname"></a>

###  pluralName

**● pluralName**: *`string`*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[pluralName](../interfaces/entityconfig.md#pluralname)*

*Inherited from [EntityConfigBase](entityconfigbase.md).[pluralName](entityconfigbase.md#pluralname)*

*Defined in [entity/entity-config.base.ts:14](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L14)*

___
<a id="readonly"></a>

###  readonly

**● readonly**: *`boolean`* = false

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[readonly](../interfaces/entityconfig.md#readonly)*

*Inherited from [EntityConfigBase](entityconfigbase.md).[readonly](entityconfigbase.md#readonly)*

*Defined in [entity/entity-config.base.ts:17](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L17)*

___
<a id="serializeitem"></a>

### `<Optional>` serializeItem

**● serializeItem**: *`function`*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[serializeItem](../interfaces/entityconfig.md#serializeitem)*

*Overrides [EntityConfigBase](entityconfigbase.md).[serializeItem](entityconfigbase.md#serializeitem)*

*Defined in [entity/entity.config.ts:23](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity.config.ts#L23)*

#### Type declaration
▸(item: *`TEntity`*, serializedItem?: *`any`*, entity?: *[IEntityConfigBase](../interfaces/ientityconfigbase.md)*, config?: *[ParisConfig](../interfaces/parisconfig.md)*, serializationData?: *`any`*): `any`

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `TEntity` |
| `Optional` serializedItem | `any` |
| `Optional` entity | [IEntityConfigBase](../interfaces/ientityconfigbase.md) |
| `Optional` config | [ParisConfig](../interfaces/parisconfig.md) |
| `Optional` serializationData | `any` |

**Returns:** `any`

___
<a id="singularname"></a>

###  singularName

**● singularName**: *`string`*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[singularName](../interfaces/entityconfig.md#singularname)*

*Inherited from [EntityConfigBase](entityconfigbase.md).[singularName](entityconfigbase.md#singularname)*

*Defined in [entity/entity-config.base.ts:13](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L13)*

___
<a id="values"></a>

###  values

**● values**: *`Array`<`TEntity`>*

*Implementation of [EntityConfig](../interfaces/entityconfig.md).[values](../interfaces/entityconfig.md#values)*

*Inherited from [EntityConfigBase](entityconfigbase.md).[values](entityconfigbase.md#values)*

*Defined in [entity/entity-config.base.ts:24](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L24)*

___

## Accessors

<a id="fieldsarray"></a>

###  fieldsArray

getfieldsArray(): `Array`<[Field](../interfaces/field.md)>

*Inherited from [EntityConfigBase](entityconfigbase.md).[fieldsArray](entityconfigbase.md#fieldsarray)*

*Defined in [entity/entity-config.base.ts:20](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L20)*

**Returns:** `Array`<[Field](../interfaces/field.md)>

___

## Methods

<a id="getdefaultvalue"></a>

###  getDefaultValue

▸ **getDefaultValue**(): `TEntity`

*Inherited from [EntityConfigBase](entityconfigbase.md).[getDefaultValue](entityconfigbase.md#getdefaultvalue)*

*Defined in [entity/entity-config.base.ts:62](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L62)*

**Returns:** `TEntity`

___
<a id="getvaluebyid"></a>

###  getValueById

▸ **getValueById**(valueId: *[EntityId](../#entityid)*): `TEntity`

*Inherited from [EntityConfigBase](entityconfigbase.md).[getValueById](entityconfigbase.md#getvaluebyid)*

*Defined in [entity/entity-config.base.ts:58](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L58)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| valueId | [EntityId](../#entityid) |

**Returns:** `TEntity`

___
<a id="hasvalue"></a>

###  hasValue

▸ **hasValue**(valueId: *[EntityId](../#entityid)*): `boolean`

*Inherited from [EntityConfigBase](entityconfigbase.md).[hasValue](entityconfigbase.md#hasvalue)*

*Defined in [entity/entity-config.base.ts:66](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L66)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| valueId | [EntityId](../#entityid) |

**Returns:** `boolean`

___
<a id="supportsgetmethod"></a>

###  supportsGetMethod

▸ **supportsGetMethod**(getMethod: *[EntityGetMethod](../enums/entitygetmethod.md)*): `boolean`

*Inherited from [EntityConfigBase](entityconfigbase.md).[supportsGetMethod](entityconfigbase.md#supportsgetmethod)*

*Defined in [entity/entity-config.base.ts:70](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-config.base.ts#L70)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| getMethod | [EntityGetMethod](../enums/entitygetmethod.md) |

**Returns:** `boolean`

___

