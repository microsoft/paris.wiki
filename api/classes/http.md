[wcdportal.paris](../README.md) > [Http](../classes/http.md)

# Class: Http

## Hierarchy

**Http**

## Index

### Methods

* [addParamsToUrl](http.md#addparamstourl)
* [delete](http.md#delete)
* [get](http.md#get)
* [getParamsQuery](http.md#getparamsquery)
* [httpOptionsToRequestInit](http.md#httpoptionstorequestinit)
* [patch](http.md#patch)
* [post](http.md#post)
* [put](http.md#put)
* [request](http.md#request)

---

## Methods

<a id="addparamstourl"></a>

### `<Static>` addParamsToUrl

▸ **addParamsToUrl**(url: *`string`*, params?: *[UrlParams](../#urlparams)*, separateArrayParams?: *`boolean`*): `string`

*Defined in [services/http.service.ts:77](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/http.service.ts#L77)*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| url | `string` | - |
| `Optional` params | [UrlParams](../#urlparams) | - |
| `Default value` separateArrayParams | `boolean` | false |

**Returns:** `string`

___
<a id="delete"></a>

### `<Static>` delete

▸ **delete**(url: *`string`*, options?: *[HttpOptions](../interfaces/httpoptions.md)*, httpConfig?: *`AjaxRequest`*): `Observable`<`any`>

*Defined in [services/http.service.ts:22](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/http.service.ts#L22)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| url | `string` |
| `Optional` options | [HttpOptions](../interfaces/httpoptions.md) |
| `Optional` httpConfig | `AjaxRequest` |

**Returns:** `Observable`<`any`>

___
<a id="get"></a>

### `<Static>` get

▸ **get**(url: *`string`*, options?: *[HttpOptions](../interfaces/httpoptions.md)*, httpConfig?: *`AjaxRequest`*): `Observable`<`any`>

*Defined in [services/http.service.ts:10](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/http.service.ts#L10)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| url | `string` |
| `Optional` options | [HttpOptions](../interfaces/httpoptions.md) |
| `Optional` httpConfig | `AjaxRequest` |

**Returns:** `Observable`<`any`>

___
<a id="getparamsquery"></a>

### `<Static>` getParamsQuery

▸ **getParamsQuery**(params: *[UrlParams](../#urlparams)*, separateArrayParams?: *`boolean`*): `string`

*Defined in [services/http.service.ts:84](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/http.service.ts#L84)*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| params | [UrlParams](../#urlparams) | - |
| `Default value` separateArrayParams | `boolean` | false |

**Returns:** `string`

___
<a id="httpoptionstorequestinit"></a>

### `<Static>` httpOptionsToRequestInit

▸ **httpOptionsToRequestInit**(options?: *[HttpOptions](../interfaces/httpoptions.md)*, httpConfig?: *`AjaxRequest`*): `AjaxRequest`

*Defined in [services/http.service.ts:65](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/http.service.ts#L65)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` options | [HttpOptions](../interfaces/httpoptions.md) |
| `Optional` httpConfig | `AjaxRequest` |

**Returns:** `AjaxRequest`

___
<a id="patch"></a>

### `<Static>` patch

▸ **patch**(url: *`string`*, options?: *[HttpOptions](../interfaces/httpoptions.md)*, httpConfig?: *`AjaxRequest`*): `Observable`<`any`>

*Defined in [services/http.service.ts:26](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/http.service.ts#L26)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| url | `string` |
| `Optional` options | [HttpOptions](../interfaces/httpoptions.md) |
| `Optional` httpConfig | `AjaxRequest` |

**Returns:** `Observable`<`any`>

___
<a id="post"></a>

### `<Static>` post

▸ **post**(url: *`string`*, options?: *[HttpOptions](../interfaces/httpoptions.md)*, httpConfig?: *`AjaxRequest`*): `Observable`<`any`>

*Defined in [services/http.service.ts:14](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/http.service.ts#L14)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| url | `string` |
| `Optional` options | [HttpOptions](../interfaces/httpoptions.md) |
| `Optional` httpConfig | `AjaxRequest` |

**Returns:** `Observable`<`any`>

___
<a id="put"></a>

### `<Static>` put

▸ **put**(url: *`string`*, options?: *[HttpOptions](../interfaces/httpoptions.md)*, httpConfig?: *`AjaxRequest`*): `Observable`<`any`>

*Defined in [services/http.service.ts:18](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/http.service.ts#L18)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| url | `string` |
| `Optional` options | [HttpOptions](../interfaces/httpoptions.md) |
| `Optional` httpConfig | `AjaxRequest` |

**Returns:** `Observable`<`any`>

___
<a id="request"></a>

### `<Static>` request

▸ **request**T(method: *[RequestMethod](../#requestmethod)*, url: *`string`*, options?: *[HttpOptions](../interfaces/httpoptions.md)*, httpConfig?: *`AjaxRequest`*): `Observable`<`any`>

*Defined in [services/http.service.ts:30](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/http.service.ts#L30)*

**Type parameters:**

#### T 
**Parameters:**

| Param | Type |
| ------ | ------ |
| method | [RequestMethod](../#requestmethod) |
| url | `string` |
| `Optional` options | [HttpOptions](../interfaces/httpoptions.md) |
| `Optional` httpConfig | `AjaxRequest` |

**Returns:** `Observable`<`any`>

___

