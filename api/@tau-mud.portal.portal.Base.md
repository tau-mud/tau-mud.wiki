# Class: Base

[@tau-mud/portal](../wiki/@tau-mud.portal).[portal](../wiki/@tau-mud.portal.portal).Base

The Portal mixin provides the base Portal functionality. A Portal is a server by which a game client can connect to
the game. As each Portal may be uniquely designed to talk to a different type of client, the Portal mixin requires
the implementation to override the following actions to provide the necessary functionality:

- [deleteMetadata](../wiki/@tau-mud.portal.portal.Base#deletemetadata)
- [getAllMetadata](../wiki/@tau-mud.portal.portal.Base#getallmetadata)
- [getMetadata](../wiki/@tau-mud.portal.portal.Base#getmetadata)
- [mergeMetadata](../wiki/@tau-mud.portal.portal.Base#mergemetadata)
- [setMetadata](../wiki/@tau-mud.portal.portal.Base#setmetadata)
- [write](../wiki/@tau-mud.portal.portal.Base#write)`

### Understanding Metadata
Information about the active connection is stored in the connections `metadata`. This may include information about
the user's connection, such as their ip address or their client configuration, but also includes information about
how their connection interactions should be processed .i.e. the current controller that is handling their input.

### Settings
| Setting | Type | Default | Description |
| ------- | ---- | ------- | ----------- |
| `defaultController` | `string` | `motd` | The name of the controller to use when a connection is first established. |

### Actions
| Action | Params | Override? | Privacy | Description |
| ------ | ------ | --------- | ------- | ----------- |
| {@link deleteMetadata} | {@link IDeleteMetadataActionParams} | Yes | `public` | Delete the metadata for a connection. This action will emit the `portal.metadata.deleted` event. |
| {@link getAllMetadata} | {@link IGetAllMetadataActionParams} | Yes | `public` | Get all metadata for a connection. |
| {@link getMetadata} | {@link IGetMetadataActionParams} | Yes | `public` | Get a specific metadata value for a connection. |
| {@link mergeMetadata} | {@link IMergeMetadataActionParams} | Yes | `public` | Merge metadata for a connection. This action will emit the `portal.metadata.set` event for each key that was merged. |
| {@link setMetadata} | {@link ISetMetadataActionParams} | Yes | `public` | Set metadata for a connection. This action will emit the `portal.metadata.set` event. |
| {@link onConnect} | {@link IPortalActionParams} | Yes | `private` | Called when a connection is established. This action will emit the `portal.connected` event. |
| {@link onData} | {@link IPortalOnDataActionParams} | No | `private` | Called when data is received from a connection. |

## Hierarchy

- [`Base`](../wiki/@tau-mud.core.service.Base)<[`IPortalSettings`](../wiki/@tau-mud.portal.portal.IPortalSettings)\>

  ↳ **`Base`**

## Table of contents

### Constructors

- [constructor](../wiki/@tau-mud.portal.portal.Base#constructor)

### Properties

- [Promise](../wiki/@tau-mud.portal.portal.Base#promise)
- [actions](../wiki/@tau-mud.portal.portal.Base#actions)
- [broker](../wiki/@tau-mud.portal.portal.Base#broker)
- [dependencies](../wiki/@tau-mud.portal.portal.Base#dependencies)
- [fullName](../wiki/@tau-mud.portal.portal.Base#fullname)
- [logger](../wiki/@tau-mud.portal.portal.Base#logger)
- [metadata](../wiki/@tau-mud.portal.portal.Base#metadata)
- [name](../wiki/@tau-mud.portal.portal.Base#name)
- [originalSchema](../wiki/@tau-mud.portal.portal.Base#originalschema)
- [schema](../wiki/@tau-mud.portal.portal.Base#schema)
- [settings](../wiki/@tau-mud.portal.portal.Base#settings)
- [version](../wiki/@tau-mud.portal.portal.Base#version)

### Methods

- [\_init](../wiki/@tau-mud.portal.portal.Base#_init)
- [\_start](../wiki/@tau-mud.portal.portal.Base#_start)
- [\_stop](../wiki/@tau-mud.portal.portal.Base#_stop)
- [applyMixins](../wiki/@tau-mud.portal.portal.Base#applymixins)
- [deleteMetadata](../wiki/@tau-mud.portal.portal.Base#deletemetadata)
- [emitLocalEventHandler](../wiki/@tau-mud.portal.portal.Base#emitlocaleventhandler)
- [errorHook](../wiki/@tau-mud.portal.portal.Base#errorhook)
- [getAllMetadata](../wiki/@tau-mud.portal.portal.Base#getallmetadata)
- [getMetadata](../wiki/@tau-mud.portal.portal.Base#getmetadata)
- [mergeMetadata](../wiki/@tau-mud.portal.portal.Base#mergemetadata)
- [mergeSchemaActions](../wiki/@tau-mud.portal.portal.Base#mergeschemaactions)
- [mergeSchemaDependencies](../wiki/@tau-mud.portal.portal.Base#mergeschemadependencies)
- [mergeSchemaEvents](../wiki/@tau-mud.portal.portal.Base#mergeschemaevents)
- [mergeSchemaHooks](../wiki/@tau-mud.portal.portal.Base#mergeschemahooks)
- [mergeSchemaLifecycleHandlers](../wiki/@tau-mud.portal.portal.Base#mergeschemalifecyclehandlers)
- [mergeSchemaMetadata](../wiki/@tau-mud.portal.portal.Base#mergeschemametadata)
- [mergeSchemaMethods](../wiki/@tau-mud.portal.portal.Base#mergeschemamethods)
- [mergeSchemaSettings](../wiki/@tau-mud.portal.portal.Base#mergeschemasettings)
- [mergeSchemaUniqArray](../wiki/@tau-mud.portal.portal.Base#mergeschemauniqarray)
- [mergeSchemaUnknown](../wiki/@tau-mud.portal.portal.Base#mergeschemaunknown)
- [mergeSchemas](../wiki/@tau-mud.portal.portal.Base#mergeschemas)
- [onConnect](../wiki/@tau-mud.portal.portal.Base#onconnect)
- [onData](../wiki/@tau-mud.portal.portal.Base#ondata)
- [onDisconnect](../wiki/@tau-mud.portal.portal.Base#ondisconnect)
- [onTimeout](../wiki/@tau-mud.portal.portal.Base#ontimeout)
- [parseServiceSchema](../wiki/@tau-mud.portal.portal.Base#parseserviceschema)
- [setController](../wiki/@tau-mud.portal.portal.Base#setcontroller)
- [setMetadata](../wiki/@tau-mud.portal.portal.Base#setmetadata)
- [waitForServices](../wiki/@tau-mud.portal.portal.Base#waitforservices)
- [write](../wiki/@tau-mud.portal.portal.Base#write)
- [writeLine](../wiki/@tau-mud.portal.portal.Base#writeline)
- [writeLines](../wiki/@tau-mud.portal.portal.Base#writelines)
- [getVersionedFullName](../wiki/@tau-mud.portal.portal.Base#getversionedfullname)

## Constructors

### constructor

• **new Base**(`broker`, `schema?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `broker` | `ServiceBroker` |
| `schema?` | `ServiceSchema`<[`IPortalSettings`](../wiki/@tau-mud.portal.portal.IPortalSettings)\> |

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[constructor](../wiki/@tau-mud.core.service.Base#constructor)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:759

## Properties

### Promise

• **Promise**: `PromiseConstructorLike`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[Promise](../wiki/@tau-mud.core.service.Base#promise)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:774

___

### actions

• **actions**: `ServiceActions`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[actions](../wiki/@tau-mud.core.service.Base#actions)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:773

___

### broker

• **broker**: `ServiceBroker`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[broker](../wiki/@tau-mud.core.service.Base#broker)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:771

___

### dependencies

• **dependencies**: `string` \| `ServiceDependency` \| (`string` \| `ServiceDependency`)[]

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[dependencies](../wiki/@tau-mud.core.service.Base#dependencies)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:768

___

### fullName

• **fullName**: `string`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[fullName](../wiki/@tau-mud.core.service.Base#fullname)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:764

___

### logger

• **logger**: `LoggerInstance`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[logger](../wiki/@tau-mud.core.service.Base#logger)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:772

___

### metadata

• **metadata**: `GenericObject`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[metadata](../wiki/@tau-mud.core.service.Base#metadata)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:767

___

### name

• **name**: `string` = `"portal"`

#### Overrides

[Base](../wiki/@tau-mud.core.service.Base).[name](../wiki/@tau-mud.core.service.Base#name)

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:125](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L125)

___

### originalSchema

• **originalSchema**: `ServiceSchema`<[`IPortalSettings`](../wiki/@tau-mud.portal.portal.IPortalSettings)\>

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[originalSchema](../wiki/@tau-mud.core.service.Base#originalschema)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:770

___

### schema

• **schema**: `ServiceSchema`<[`IPortalSettings`](../wiki/@tau-mud.portal.portal.IPortalSettings)\>

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[schema](../wiki/@tau-mud.core.service.Base#schema)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:769

___

### settings

• **settings**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `defaultController` | `string` |

#### Overrides

[Base](../wiki/@tau-mud.core.service.Base).[settings](../wiki/@tau-mud.core.service.Base#settings)

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:126](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L126)

___

### version

• `Optional` **version**: `string` \| `number`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[version](../wiki/@tau-mud.core.service.Base#version)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:765

## Methods

### \_init

▸ **_init**(): `void`

#### Returns

`void`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[_init](../wiki/@tau-mud.core.service.Base#_init)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:776

___

### \_start

▸ **_start**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[_start](../wiki/@tau-mud.core.service.Base#_start)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:777

___

### \_stop

▸ **_stop**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[_stop](../wiki/@tau-mud.core.service.Base#_stop)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:778

___

### applyMixins

▸ **applyMixins**(`schema`): `ServiceSchema`<`ServiceSettingSchema`\>

Apply `mixins` list in schema. Merge the schema with mixins schemas. Returns with the mixed schema

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `schema` | `ServiceSchema`<`ServiceSettingSchema`\> | Schema containing the mixins to merge |

#### Returns

`ServiceSchema`<`ServiceSettingSchema`\>

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[applyMixins](../wiki/@tau-mud.core.service.Base#applymixins)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:810

___

### deleteMetadata

▸ **deleteMetadata**(`ctx`): `void`

Override this action with the Portal specific method of deleting metadata.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ctx` | `Context`<`IDeleteMetadataActionParams`, {}, `GenericObject`\> | The delete metadata action context. |

#### Returns

`void`

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:159](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L159)

___

### emitLocalEventHandler

▸ **emitLocalEventHandler**(`eventName`, `params?`, `opts?`): `any`

Call a local event handler. Useful for unit tests.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` | The event name |
| `params?` | `any` | The event parameters |
| `opts?` | `any` | The event options |

#### Returns

`any`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[emitLocalEventHandler](../wiki/@tau-mud.core.service.Base#emitlocaleventhandler)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:787

___

### errorHook

▸ **errorHook**(`ctx`, `err`): `Promise`<`void`\>

The error hook is used to ensure the client is notified if an error occurs while processing their input.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ctx` | `Context`<[`IPortalActionParams`](../wiki/@tau-mud.portal.portal.IPortalActionParams), `IErrorMeta`, `GenericObject`\> | The context of the action that errored. |
| `err` | `Error` | The error that occurred. |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:136](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L136)

___

### getAllMetadata

▸ **getAllMetadata**(`ctx`): `Promise`<`void`\>

Override this action with the Portal specific method of getting all metadata for a connection.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ctx` | `Context`<[`IPortalActionParams`](../wiki/@tau-mud.portal.portal.IPortalActionParams), {}, `GenericObject`\> | context for the get all metadata action. |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:184](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L184)

___

### getMetadata

▸ **getMetadata**(`ctx`): `Promise`<`void`\>

Override this action with the Portal specific method of getting a specific metadata property for a connection.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ctx` | `Context`<[`IPortalActionParams`](../wiki/@tau-mud.portal.portal.IPortalActionParams), {}, `GenericObject`\> | context for the get metadata action. |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:202](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L202)

___

### mergeMetadata

▸ **mergeMetadata**(`ctx`): `Promise`<`void`\>

Override this action with the Portal specific method of merging an object into the connections metadata

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ctx` | `Context`<[`IPortalMergeMetadataActionParams`](../wiki/@tau-mud.portal.portal.IPortalMergeMetadataActionParams), {}, `GenericObject`\> | context for the merge metadata action. |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:221](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L221)

___

### mergeSchemaActions

▸ **mergeSchemaActions**(`src`, `target`): `GenericObject`

Merge `actions` property in schema

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src` | `GenericObject` | Source schema property |
| `target` | `GenericObject` | Target schema property |

#### Returns

`GenericObject`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[mergeSchemaActions](../wiki/@tau-mud.core.service.Base#mergeschemaactions)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:869

___

### mergeSchemaDependencies

▸ **mergeSchemaDependencies**(`src`, `target`): `GenericObject`

Merge `dependencies` property in schema

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src` | `GenericObject` | Source schema property |
| `target` | `GenericObject` | Target schema property |

#### Returns

`GenericObject`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[mergeSchemaDependencies](../wiki/@tau-mud.core.service.Base#mergeschemadependencies)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:853

___

### mergeSchemaEvents

▸ **mergeSchemaEvents**(`src`, `target`): `GenericObject`

Merge `events` property in schema

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src` | `GenericObject` | Source schema property |
| `target` | `GenericObject` | Target schema property |

#### Returns

`GenericObject`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[mergeSchemaEvents](../wiki/@tau-mud.core.service.Base#mergeschemaevents)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:885

___

### mergeSchemaHooks

▸ **mergeSchemaHooks**(`src`, `target`): `GenericObject`

Merge `hooks` property in schema

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src` | `GenericObject` | Source schema property |
| `target` | `GenericObject` | Target schema property |

#### Returns

`GenericObject`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[mergeSchemaHooks](../wiki/@tau-mud.core.service.Base#mergeschemahooks)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:861

___

### mergeSchemaLifecycleHandlers

▸ **mergeSchemaLifecycleHandlers**(`src`, `target`): `GenericObject`

Merge `started`, `stopped`, `created` event handler properties in schema

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src` | `GenericObject` | Source schema property |
| `target` | `GenericObject` | Target schema property |

#### Returns

`GenericObject`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[mergeSchemaLifecycleHandlers](../wiki/@tau-mud.core.service.Base#mergeschemalifecyclehandlers)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:893

___

### mergeSchemaMetadata

▸ **mergeSchemaMetadata**(`src`, `target`): `GenericObject`

Merge `metadata` property in schema

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src` | `GenericObject` | Source schema property |
| `target` | `GenericObject` | Target schema property |

#### Returns

`GenericObject`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[mergeSchemaMetadata](../wiki/@tau-mud.core.service.Base#mergeschemametadata)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:837

___

### mergeSchemaMethods

▸ **mergeSchemaMethods**(`src`, `target`): `GenericObject`

Merge `methods` property in schema

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src` | `GenericObject` | Source schema property |
| `target` | `GenericObject` | Target schema property |

#### Returns

`GenericObject`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[mergeSchemaMethods](../wiki/@tau-mud.core.service.Base#mergeschemamethods)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:877

___

### mergeSchemaSettings

▸ **mergeSchemaSettings**(`src`, `target`): `GenericObject`

Merge `settings` property in schema

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src` | `GenericObject` | Source schema property |
| `target` | `GenericObject` | Target schema property |

#### Returns

`GenericObject`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[mergeSchemaSettings](../wiki/@tau-mud.core.service.Base#mergeschemasettings)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:829

___

### mergeSchemaUniqArray

▸ **mergeSchemaUniqArray**(`src`, `target`): `GenericObject`

Merge `mixins` property in schema

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src` | `GenericObject` | Source schema property |
| `target` | `GenericObject` | Target schema property |

#### Returns

`GenericObject`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[mergeSchemaUniqArray](../wiki/@tau-mud.core.service.Base#mergeschemauniqarray)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:845

___

### mergeSchemaUnknown

▸ **mergeSchemaUnknown**(`src`, `target`): `GenericObject`

Merge unknown properties in schema

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src` | `GenericObject` | Source schema property |
| `target` | `GenericObject` | Target schema property |

#### Returns

`GenericObject`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[mergeSchemaUnknown](../wiki/@tau-mud.core.service.Base#mergeschemaunknown)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:901

___

### mergeSchemas

▸ **mergeSchemas**(`mixinSchema`, `svcSchema`): `Partial`<`ServiceSchema`<`ServiceSettingSchema`\>\>

Merge two Service schema

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `mixinSchema` | `Partial`<`ServiceSchema`<`ServiceSettingSchema`\>\> | Mixin schema |
| `svcSchema` | `Partial`<`ServiceSchema`<`ServiceSettingSchema`\>\> | Service schema |

#### Returns

`Partial`<`ServiceSchema`<`ServiceSettingSchema`\>\>

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[mergeSchemas](../wiki/@tau-mud.core.service.Base#mergeschemas)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:818

___

### onConnect

▸ **onConnect**(`ctx`): `void`

Override this action the Portal specific implementation of handling a new connection.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ctx` | `Context`<[`IPortalActionParams`](../wiki/@tau-mud.portal.portal.IPortalActionParams), {}, `GenericObject`\> | context for the set metadata action. |

#### Returns

`void`

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:253](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L253)

___

### onData

▸ **onData**(`ctx`): `Promise`<`void`\>

This action is to be called when a client sends data to the server. The Portal implementation will be
responsible for calling this action when data is received from the client socket. Data received will be passed
to the controller for processing.

#### Parameters

| Name | Type |
| :------ | :------ |
| `ctx` | `Context`<[`IPortalWriteActionParams`](../wiki/@tau-mud.portal.portal.IPortalWriteActionParams), {}, `GenericObject`\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:302](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L302)

___

### onDisconnect

▸ **onDisconnect**(`ctx`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `ctx` | `Context`<[`IPortalActionParams`](../wiki/@tau-mud.portal.portal.IPortalActionParams), {}, `GenericObject`\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:328](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L328)

___

### onTimeout

▸ **onTimeout**(`ctx`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `ctx` | `Context`<[`IPortalActionParams`](../wiki/@tau-mud.portal.portal.IPortalActionParams), {}, `GenericObject`\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:339](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L339)

___

### parseServiceSchema

▸ `Protected` **parseServiceSchema**(`schema`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `schema` | `ServiceSchema`<[`IPortalSettings`](../wiki/@tau-mud.portal.portal.IPortalSettings)\> |

#### Returns

`void`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[parseServiceSchema](../wiki/@tau-mud.core.service.Base#parseserviceschema)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:761

___

### setController

▸ **setController**(`ctx`): `Promise`<`unknown`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `ctx` | `Context`<[`IPortalSetControllerActionParams`](../wiki/@tau-mud.portal.portal.IPortalSetControllerActionParams), {}, `GenericObject`\> |

#### Returns

`Promise`<`unknown`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:349](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L349)

___

### setMetadata

▸ **setMetadata**(`ctx`): `void`

Override this action with the Portal specific method of setting a specific metadata property for a connection.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ctx` | `Context`<[`IPortalSetMetadataActionParams`](../wiki/@tau-mud.portal.portal.IPortalSetMetadataActionParams), {}, `GenericObject`\> | context for the set metadata action. |

#### Returns

`void`

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:403](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L403)

___

### waitForServices

▸ **waitForServices**(`serviceNames`, `timeout?`, `interval?`): `Promise`<`WaitForServicesResult`\>

Wait for the specified services to become available/registered with this broker.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `serviceNames` | `string` \| `string`[] \| `ServiceDependency`[] | The service, or services, we are waiting for. |
| `timeout?` | `number` | The total time this call may take. If this time has passed and the service(s) are not available an error will be thrown. (In milliseconds) |
| `interval?` | `number` | The time we will wait before once again checking if the service(s) are available (In milliseconds) |

#### Returns

`Promise`<`WaitForServicesResult`\>

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[waitForServices](../wiki/@tau-mud.core.service.Base#waitforservices)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:797

___

### write

▸ **write**(`ctx`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `ctx` | `Context`<[`IPortalWriteActionParams`](../wiki/@tau-mud.portal.portal.IPortalWriteActionParams), {}, `GenericObject`\> |

#### Returns

`void`

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:429](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L429)

___

### writeLine

▸ **writeLine**(`ctx`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `ctx` | `Context`<[`IPortalWriteActionParams`](../wiki/@tau-mud.portal.portal.IPortalWriteActionParams), {}, `GenericObject`\> |

#### Returns

`Promise`<`any`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:443](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L443)

___

### writeLines

▸ **writeLines**(`ctx`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `ctx` | `Context`<[`IPortalWriteActionParams`](../wiki/@tau-mud.portal.portal.IPortalWriteActionParams), {}, `GenericObject`\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:465](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/portal/src/portal/Base.ts#L465)

___

### getVersionedFullName

▸ `Static` **getVersionedFullName**(`name`, `version?`): `string`

Return a versioned full service name.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | The name |
| `version?` | `string` \| `number` | The version |

#### Returns

`string`

#### Inherited from

[Base](../wiki/@tau-mud.core.service.Base).[getVersionedFullName](../wiki/@tau-mud.core.service.Base#getversionedfullname)

#### Defined in

tau-mud/node_modules/moleculer/index.d.ts:909
