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
- [write](../wiki/@tau-mud.portal.portal.Base#write)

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
| [deleteMetadata](../wiki/@tau-mud.portal.portal.Base#deletemetadata) | [IPortalDeleteMetadataActionParams](../wiki/@tau-mud.portal.portal.IPortalDeleteMetadataActionParams) | Yes | `public` | Delete the metadata for a connection. This action will emit the `portal.metadata.deleted` event. |
| [getAllMetadata](../wiki/@tau-mud.portal.portal.Base#getallmetadata) | [IPortalGetAllMetadataActionParams](../wiki/@tau-mud.portal.portal.IPortalGetAllMetadataActionParams) | Yes | `public` | Get all metadata for a connection. |
| [getMetadata](../wiki/@tau-mud.portal.portal.Base#getmetadata) | [IPortalGetMetadataActionParams](../wiki/@tau-mud.portal.portal.IPortalGetMetadataActionParams) | Yes | `public` | Get a specific metadata value for a connection. |
| [mergeMetadata](../wiki/@tau-mud.portal.portal.Base#mergemetadata) | IMergeMetadataActionParams | Yes | `public` | Merge metadata for a connection. This action will emit the `portal.metadata.set` event for each key that was merged. |
| [setMetadata](../wiki/@tau-mud.portal.portal.Base#setmetadata) | ISetMetadataActionParams | Yes | `public` | Set metadata for a connection. This action will emit the `portal.metadata.set` event. |
| [onConnect](../wiki/@tau-mud.portal.portal.Base#onconnect) | [IPortalActionParams](../wiki/@tau-mud.portal.portal.IPortalActionParams) | Yes | `private` | Called when a connection is established. This action will emit the `portal.connected` event. |
| [onData](../wiki/@tau-mud.portal.portal.Base#ondata) | [IPortalOnDataActionParams](../wiki/@tau-mud.portal.portal.IPortalOnDataActionParams) | No | `private` | Called when data is received from a connection. |
| [onDisconnect](../wiki/@tau-mud.portal.portal.Base#ondisconnect) | [IPortalActionParams](../wiki/@tau-mud.portal.portal.IPortalActionParams) | Yes | `private` | Called when a connection is terminated. This action will emit the `portal.disconnected` event. |
| [onTimeout](../wiki/@tau-mud.portal.portal.Base#ontimeout) | [IPortalActionParams](../wiki/@tau-mud.portal.portal.IPortalActionParams) | Yes | `private` | Called when a connection times out. This action will emit the `portal.timeout` event. |
| [write](../wiki/@tau-mud.portal.portal.Base#write) | IWriteActionParams | Yes | `public` | Write data to a connection. |
| [setController](../wiki/@tau-mud.portal.portal.Base#setcontroller) | [IPortalSetControllerActionParams](../wiki/@tau-mud.portal.portal.IPortalSetControllerActionParams) | Not | `public` | Set the controller for a connection. |
| [writeLine](../wiki/@tau-mud.portal.portal.Base#writeline) | [IPortalWriteActionParams](../wiki/@tau-mud.portal.portal.IPortalWriteActionParams) | No | `public` | Write a line of data to a connection. |
| [writeLines](../wiki/@tau-mud.portal.portal.Base#writelines) | [IPortalWriteActionParams](../wiki/@tau-mud.portal.portal.IPortalWriteActionParams) | No | `public` | Write multiple lines of data to a connection. |

### Emitted Events
| Event | Payload | Emit/Broadcast | Description |
| ----- | ------- | -------------- | ----------- |
| `portal.connected` | [IPortalActionParams](../wiki/@tau-mud.portal.portal.IPortalActionParams) | Emit | Emitted when a connection is established. |
| `portal.disconnected` | [IPortalActionParams](../wiki/@tau-mud.portal.portal.IPortalActionParams) | Emit | Emitted when a connection is terminated. |
| `portal.metadata.deleted` | [IPortalDeleteMetadataActionParams](../wiki/@tau-mud.portal.portal.IPortalDeleteMetadataActionParams) | Emit | Emitted when metadata is deleted. |
| `portal.metadata.set` | ISetMetadataActionParams | Emit | Emitted when metadata is set. |
| `portal.timeout` | [IPortalActionParams](../wiki/@tau-mud.portal.portal.IPortalActionParams) | Emit | Emitted when a connection times out. |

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

[tau-mud/packages/portal/src/portal/Base.ts:140](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L140)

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

[tau-mud/packages/portal/src/portal/Base.ts:141](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L141)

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

▸ **deleteMetadata**(`_ctx`): `void`

Override this action with the Portal specific method of deleting metadata.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_ctx` | `Context`<`IDeleteMetadataActionParams`, {}, `GenericObject`\> |

#### Returns

`void`

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:174](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L174)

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

[tau-mud/packages/portal/src/portal/Base.ts:151](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L151)

___

### getAllMetadata

▸ **getAllMetadata**(`_ctx`): `Promise`<`void`\>

Override this action with the Portal specific method of getting all metadata for a connection.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_ctx` | `Context`<[`IPortalActionParams`](../wiki/@tau-mud.portal.portal.IPortalActionParams), {}, `GenericObject`\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:199](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L199)

___

### getMetadata

▸ **getMetadata**(`_ctx`): `Promise`<`void`\>

Override this action with the Portal specific method of getting a specific metadata property for a connection.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_ctx` | `Context`<[`IPortalActionParams`](../wiki/@tau-mud.portal.portal.IPortalActionParams), {}, `GenericObject`\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:217](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L217)

___

### mergeMetadata

▸ **mergeMetadata**(`_ctx`): `Promise`<`void`\>

Override this action with the Portal specific method of merging an object into the connections metadata

#### Parameters

| Name | Type |
| :------ | :------ |
| `_ctx` | `Context`<[`IPortalMergeMetadataActionParams`](../wiki/@tau-mud.portal.portal.IPortalMergeMetadataActionParams), {}, `GenericObject`\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:236](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L236)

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

▸ **onConnect**(`_ctx`): `void`

Override this action the Portal specific implementation of handling a new connection.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_ctx` | `Context`<[`IPortalActionParams`](../wiki/@tau-mud.portal.portal.IPortalActionParams), {}, `GenericObject`\> |

#### Returns

`void`

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:268](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L268)

___

### onData

▸ **onData**(`ctx`): `Promise`<`void`\>

This action is to be called when a client sends data to the server. The Portal implementation will be
responsible for calling this action when data is received from the client socket. Data received will be passed
to the controller for processing.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ctx` | `Context`<[`IPortalWriteActionParams`](../wiki/@tau-mud.portal.portal.IPortalWriteActionParams), {}, `GenericObject`\> | context for the set metadata action. |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:317](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L317)

___

### onDisconnect

▸ **onDisconnect**(`ctx`): `Promise`<`void`\>

Override this action with the Portal specific implementation of handling a client disconnect.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ctx` | `Context`<[`IPortalActionParams`](../wiki/@tau-mud.portal.portal.IPortalActionParams), {}, `GenericObject`\> | context for the disconnect action. |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:348](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L348)

___

### onTimeout

▸ **onTimeout**(`ctx`): `Promise`<`void`\>

Override this action with the Portal specific implementation of handling a client timeout.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ctx` | `Context`<[`IPortalActionParams`](../wiki/@tau-mud.portal.portal.IPortalActionParams), {}, `GenericObject`\> | context for the timeout action. |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:364](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L364)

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

Sets the controller for a connection.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ctx` | `Context`<[`IPortalSetControllerActionParams`](../wiki/@tau-mud.portal.portal.IPortalSetControllerActionParams), {}, `GenericObject`\> | context for the set controller action. |

#### Returns

`Promise`<`unknown`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:379](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L379)

___

### setMetadata

▸ **setMetadata**(`_ctx`): `void`

Override this action with the Portal specific method of setting a specific metadata property for a connection.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_ctx` | `Context`<[`IPortalSetMetadataActionParams`](../wiki/@tau-mud.portal.portal.IPortalSetMetadataActionParams), {}, `GenericObject`\> |

#### Returns

`void`

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:433](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L433)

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

▸ **write**(`_ctx`): `void`

Override this action with the Portal specific implementation of writing data to the client socket.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_ctx` | `Context`<[`IPortalWriteActionParams`](../wiki/@tau-mud.portal.portal.IPortalWriteActionParams), {}, `GenericObject`\> |

#### Returns

`void`

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:464](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L464)

___

### writeLine

▸ **writeLine**(`ctx`): `Promise`<`any`\>

Writes a line of data to the client socket.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ctx` | `Context`<[`IPortalWriteActionParams`](../wiki/@tau-mud.portal.portal.IPortalWriteActionParams), {}, `GenericObject`\> | context for the write action. |

#### Returns

`Promise`<`any`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:483](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L483)

___

### writeLines

▸ **writeLines**(`ctx`): `Promise`<`void`\>

Writes multiple lines of data to the client socket.

#### Parameters

| Name | Type |
| :------ | :------ |
| `ctx` | `Context`<[`IPortalWriteActionParams`](../wiki/@tau-mud.portal.portal.IPortalWriteActionParams), {}, `GenericObject`\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[tau-mud/packages/portal/src/portal/Base.ts:510](https://github.com/tau-mud/tau-mud/blob/0518e41/packages/portal/src/portal/Base.ts#L510)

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
