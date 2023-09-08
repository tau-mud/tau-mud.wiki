# Namespace: service

[@tau-mud/core](../wiki/@tau-mud.core).service

## Table of contents

### Classes

- [Base](../wiki/@tau-mud.core.service.Base)

### Functions

- [action](../wiki/@tau-mud.core.service#action)
- [after](../wiki/@tau-mud.core.service#after)
- [before](../wiki/@tau-mud.core.service#before)
- [error](../wiki/@tau-mud.core.service#error)

## Functions

### action

▸ **action**(`schema?`): (`_target`: `any`, `propertyKey`: `string`, `descriptor`: `PropertyDescriptor`) => `void`

Decorator to designate the method as an action. By default, if the action name is not specified, the method name will
be used as the action name.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `schema` | `Partial`<`ActionSchema`\> | The [Moleculer ActionSchema](https://moleculer.services/docs/0.14/actions.html#Action-schema). of the action. |

#### Returns

`fn`

▸ (`_target`, `propertyKey`, `descriptor`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `_target` | `any` |
| `propertyKey` | `string` |
| `descriptor` | `PropertyDescriptor` |

##### Returns

`void`

#### Defined in

[packages/core/src/service/action.ts:14](https://github.com/tau-mud/tau-mud/blob/2665f03/packages/core/src/service/action.ts#L14)

___

### after

▸ **after**(`name`): (`_target`: `any`, `_propertyKey`: `string`, `descriptor`: `PropertyDescriptor`) => `void`

This decorator adds an after hook for provided action name to the service.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the action to add the hook for |

#### Returns

`fn`

▸ (`_target`, `_propertyKey`, `descriptor`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `_target` | `any` |
| `_propertyKey` | `string` |
| `descriptor` | `PropertyDescriptor` |

##### Returns

`void`

#### Defined in

[packages/core/src/service/after.ts:13](https://github.com/tau-mud/tau-mud/blob/2665f03/packages/core/src/service/after.ts#L13)

___

### before

▸ **before**(`name`): (`_target`: `any`, `_propertyKey`: `string`, `descriptor`: `PropertyDescriptor`) => `void`

This decorator adds a before hook for provided action name to the service.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the action to add the hook for |

#### Returns

`fn`

▸ (`_target`, `_propertyKey`, `descriptor`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `_target` | `any` |
| `_propertyKey` | `string` |
| `descriptor` | `PropertyDescriptor` |

##### Returns

`void`

#### Defined in

[packages/core/src/service/before.ts:13](https://github.com/tau-mud/tau-mud/blob/2665f03/packages/core/src/service/before.ts#L13)

___

### error

▸ **error**(`name`): (`_target`: `any`, `_propertyKey`: `string`, `descriptor`: `PropertyDescriptor`) => `void`

This decorator adds a error hook for provided action name to the service.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the action to add the hook for |

#### Returns

`fn`

▸ (`_target`, `_propertyKey`, `descriptor`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `_target` | `any` |
| `_propertyKey` | `string` |
| `descriptor` | `PropertyDescriptor` |

##### Returns

`void`

#### Defined in

[packages/core/src/service/error.ts:13](https://github.com/tau-mud/tau-mud/blob/2665f03/packages/core/src/service/error.ts#L13)
