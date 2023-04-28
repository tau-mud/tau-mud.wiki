# Class: Base<S\>

[@tau-mud/core](../wiki/@tau-mud.core).[service](../wiki/@tau-mud.core.service).Base

A Tau MUD Service is a Moleculer Service designed to be loaded within a Tau MUD Engine based game.

### Settings
Defining the settings for a Tau MUD Engine `Service` defines the default settings. They can be overridden by
overriding the `settings.services.<service-name>` object in the Tau MUD Engine configuration, and the service
`settings` object will be extended using `defaultsDeep`. Example:

```typescript
import {Service} from "@tau-mud/core";

export class MyService extends Service {
   name = "my-service";
   settings = {
     mySetting: "default value"
     myOtherSetting: "default value"
   }
}

// portal.config.ts
import { Configure } from "@tau-mud/core";

export default Configure("portal", {
    settings: {
      services: {
        "my-service": {
           mySetting: "overridden value"
        }
     }
  }
}
```

## Type parameters

| Name | Type |
| :------ | :------ |
| `S` | `ServiceSettingSchema` |

## Hierarchy

- `Service`<`S`\>

  ↳ **`Base`**

  ↳↳ [`Base`](../wiki/@tau-mud.portal.portal.Base)

## Table of contents

### Constructors

- [constructor](../wiki/@tau-mud.core.service.Base#constructor)

### Properties

- [Promise](../wiki/@tau-mud.core.service.Base#promise)
- [actions](../wiki/@tau-mud.core.service.Base#actions)
- [broker](../wiki/@tau-mud.core.service.Base#broker)
- [dependencies](../wiki/@tau-mud.core.service.Base#dependencies)
- [fullName](../wiki/@tau-mud.core.service.Base#fullname)
- [logger](../wiki/@tau-mud.core.service.Base#logger)
- [metadata](../wiki/@tau-mud.core.service.Base#metadata)
- [name](../wiki/@tau-mud.core.service.Base#name)
- [originalSchema](../wiki/@tau-mud.core.service.Base#originalschema)
- [schema](../wiki/@tau-mud.core.service.Base#schema)
- [settings](../wiki/@tau-mud.core.service.Base#settings)
- [version](../wiki/@tau-mud.core.service.Base#version)

### Methods

- [\_init](../wiki/@tau-mud.core.service.Base#_init)
- [\_start](../wiki/@tau-mud.core.service.Base#_start)
- [\_stop](../wiki/@tau-mud.core.service.Base#_stop)
- [applyMixins](../wiki/@tau-mud.core.service.Base#applymixins)
- [emitLocalEventHandler](../wiki/@tau-mud.core.service.Base#emitlocaleventhandler)
- [mergeSchemaActions](../wiki/@tau-mud.core.service.Base#mergeschemaactions)
- [mergeSchemaDependencies](../wiki/@tau-mud.core.service.Base#mergeschemadependencies)
- [mergeSchemaEvents](../wiki/@tau-mud.core.service.Base#mergeschemaevents)
- [mergeSchemaHooks](../wiki/@tau-mud.core.service.Base#mergeschemahooks)
- [mergeSchemaLifecycleHandlers](../wiki/@tau-mud.core.service.Base#mergeschemalifecyclehandlers)
- [mergeSchemaMetadata](../wiki/@tau-mud.core.service.Base#mergeschemametadata)
- [mergeSchemaMethods](../wiki/@tau-mud.core.service.Base#mergeschemamethods)
- [mergeSchemaSettings](../wiki/@tau-mud.core.service.Base#mergeschemasettings)
- [mergeSchemaUniqArray](../wiki/@tau-mud.core.service.Base#mergeschemauniqarray)
- [mergeSchemaUnknown](../wiki/@tau-mud.core.service.Base#mergeschemaunknown)
- [mergeSchemas](../wiki/@tau-mud.core.service.Base#mergeschemas)
- [parseServiceSchema](../wiki/@tau-mud.core.service.Base#parseserviceschema)
- [waitForServices](../wiki/@tau-mud.core.service.Base#waitforservices)
- [getVersionedFullName](../wiki/@tau-mud.core.service.Base#getversionedfullname)

## Constructors

### constructor

• **new Base**<`S`\>(`broker`, `schema?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | `ServiceSettingSchema` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `broker` | `ServiceBroker` |
| `schema?` | `ServiceSchema`<`S`\> |

#### Inherited from

MoleculerService<S\>.constructor

#### Defined in

node_modules/moleculer/index.d.ts:759

## Properties

### Promise

• **Promise**: `PromiseConstructorLike`

#### Inherited from

MoleculerService.Promise

#### Defined in

node_modules/moleculer/index.d.ts:774

___

### actions

• **actions**: `ServiceActions`

#### Inherited from

MoleculerService.actions

#### Defined in

node_modules/moleculer/index.d.ts:773

___

### broker

• **broker**: `ServiceBroker`

#### Inherited from

MoleculerService.broker

#### Defined in

node_modules/moleculer/index.d.ts:771

___

### dependencies

• **dependencies**: `string` \| `ServiceDependency` \| (`string` \| `ServiceDependency`)[]

#### Inherited from

MoleculerService.dependencies

#### Defined in

node_modules/moleculer/index.d.ts:768

___

### fullName

• **fullName**: `string`

#### Inherited from

MoleculerService.fullName

#### Defined in

node_modules/moleculer/index.d.ts:764

___

### logger

• **logger**: `LoggerInstance`

#### Inherited from

MoleculerService.logger

#### Defined in

node_modules/moleculer/index.d.ts:772

___

### metadata

• **metadata**: `GenericObject`

#### Inherited from

MoleculerService.metadata

#### Defined in

node_modules/moleculer/index.d.ts:767

___

### name

• `Abstract` `Readonly` **name**: `string`

#### Overrides

MoleculerService.name

#### Defined in

[packages/core/src/Service/Base.ts:40](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/core/src/Service/Base.ts#L40)

___

### originalSchema

• **originalSchema**: `ServiceSchema`<`S`\>

#### Inherited from

MoleculerService.originalSchema

#### Defined in

node_modules/moleculer/index.d.ts:770

___

### schema

• **schema**: `ServiceSchema`<`S`\>

#### Inherited from

MoleculerService.schema

#### Defined in

node_modules/moleculer/index.d.ts:769

___

### settings

• **settings**: `S`

#### Overrides

MoleculerService.settings

#### Defined in

[packages/core/src/Service/Base.ts:41](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/core/src/Service/Base.ts#L41)

___

### version

• `Optional` **version**: `string` \| `number`

#### Inherited from

MoleculerService.version

#### Defined in

node_modules/moleculer/index.d.ts:765

## Methods

### \_init

▸ **_init**(): `void`

#### Returns

`void`

#### Inherited from

MoleculerService.\_init

#### Defined in

node_modules/moleculer/index.d.ts:776

___

### \_start

▸ **_start**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Inherited from

MoleculerService.\_start

#### Defined in

node_modules/moleculer/index.d.ts:777

___

### \_stop

▸ **_stop**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Inherited from

MoleculerService.\_stop

#### Defined in

node_modules/moleculer/index.d.ts:778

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

MoleculerService.applyMixins

#### Defined in

node_modules/moleculer/index.d.ts:810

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

MoleculerService.emitLocalEventHandler

#### Defined in

node_modules/moleculer/index.d.ts:787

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

MoleculerService.mergeSchemaActions

#### Defined in

node_modules/moleculer/index.d.ts:869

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

MoleculerService.mergeSchemaDependencies

#### Defined in

node_modules/moleculer/index.d.ts:853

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

MoleculerService.mergeSchemaEvents

#### Defined in

node_modules/moleculer/index.d.ts:885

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

MoleculerService.mergeSchemaHooks

#### Defined in

node_modules/moleculer/index.d.ts:861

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

MoleculerService.mergeSchemaLifecycleHandlers

#### Defined in

node_modules/moleculer/index.d.ts:893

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

MoleculerService.mergeSchemaMetadata

#### Defined in

node_modules/moleculer/index.d.ts:837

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

MoleculerService.mergeSchemaMethods

#### Defined in

node_modules/moleculer/index.d.ts:877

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

MoleculerService.mergeSchemaSettings

#### Defined in

node_modules/moleculer/index.d.ts:829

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

MoleculerService.mergeSchemaUniqArray

#### Defined in

node_modules/moleculer/index.d.ts:845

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

MoleculerService.mergeSchemaUnknown

#### Defined in

node_modules/moleculer/index.d.ts:901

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

MoleculerService.mergeSchemas

#### Defined in

node_modules/moleculer/index.d.ts:818

___

### parseServiceSchema

▸ `Protected` **parseServiceSchema**(`schema`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `schema` | `ServiceSchema`<`S`\> |

#### Returns

`void`

#### Inherited from

MoleculerService.parseServiceSchema

#### Defined in

node_modules/moleculer/index.d.ts:761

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

MoleculerService.waitForServices

#### Defined in

node_modules/moleculer/index.d.ts:797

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

MoleculerService.getVersionedFullName

#### Defined in

node_modules/moleculer/index.d.ts:909
