# Interface: ITauOptions

[@tau-mud/core](../wiki/@tau-mud.core).[config](../wiki/@tau-mud.core.config).ITauOptions

The options to configure a Tau MUD process with. This is a superset of the
[Moleculer BrokerOptions](https://moleculer.services/docs/0.14/broker.html#Broker-options).

## Hierarchy

- `Partial`<`BrokerOptions`\>

  ↳ **`ITauOptions`**

## Table of contents

### Properties

- [ContextFactory](../wiki/@tau-mud.core.config.ITauOptions#contextfactory)
- [Promise](../wiki/@tau-mud.core.config.ITauOptions#promise)
- [ServiceFactory](../wiki/@tau-mud.core.config.ITauOptions#servicefactory)
- [bulkhead](../wiki/@tau-mud.core.config.ITauOptions#bulkhead)
- [cacher](../wiki/@tau-mud.core.config.ITauOptions#cacher)
- [circuitBreaker](../wiki/@tau-mud.core.config.ITauOptions#circuitbreaker)
- [contextParamsCloning](../wiki/@tau-mud.core.config.ITauOptions#contextparamscloning)
- [created](../wiki/@tau-mud.core.config.ITauOptions#created)
- [dependencyInterval](../wiki/@tau-mud.core.config.ITauOptions#dependencyinterval)
- [dependencyTimeout](../wiki/@tau-mud.core.config.ITauOptions#dependencytimeout)
- [disableBalancer](../wiki/@tau-mud.core.config.ITauOptions#disablebalancer)
- [errorHandler](../wiki/@tau-mud.core.config.ITauOptions#errorhandler)
- [errorRegenerator](../wiki/@tau-mud.core.config.ITauOptions#errorregenerator)
- [heartbeatInterval](../wiki/@tau-mud.core.config.ITauOptions#heartbeatinterval)
- [heartbeatTimeout](../wiki/@tau-mud.core.config.ITauOptions#heartbeattimeout)
- [hotReload](../wiki/@tau-mud.core.config.ITauOptions#hotreload)
- [internalMiddlewares](../wiki/@tau-mud.core.config.ITauOptions#internalmiddlewares)
- [internalServices](../wiki/@tau-mud.core.config.ITauOptions#internalservices)
- [logLevel](../wiki/@tau-mud.core.config.ITauOptions#loglevel)
- [logger](../wiki/@tau-mud.core.config.ITauOptions#logger)
- [maxCallLevel](../wiki/@tau-mud.core.config.ITauOptions#maxcalllevel)
- [maxSafeObjectSize](../wiki/@tau-mud.core.config.ITauOptions#maxsafeobjectsize)
- [metadata](../wiki/@tau-mud.core.config.ITauOptions#metadata)
- [metrics](../wiki/@tau-mud.core.config.ITauOptions#metrics)
- [middlewares](../wiki/@tau-mud.core.config.ITauOptions#middlewares)
- [namespace](../wiki/@tau-mud.core.config.ITauOptions#namespace)
- [nodeID](../wiki/@tau-mud.core.config.ITauOptions#nodeid)
- [plugins](../wiki/@tau-mud.core.config.ITauOptions#plugins)
- [registry](../wiki/@tau-mud.core.config.ITauOptions#registry)
- [replCommands](../wiki/@tau-mud.core.config.ITauOptions#replcommands)
- [replDelimiter](../wiki/@tau-mud.core.config.ITauOptions#repldelimiter)
- [requestTimeout](../wiki/@tau-mud.core.config.ITauOptions#requesttimeout)
- [retryPolicy](../wiki/@tau-mud.core.config.ITauOptions#retrypolicy)
- [serializer](../wiki/@tau-mud.core.config.ITauOptions#serializer)
- [settings](../wiki/@tau-mud.core.config.ITauOptions#settings)
- [skipProcessEventRegistration](../wiki/@tau-mud.core.config.ITauOptions#skipprocesseventregistration)
- [started](../wiki/@tau-mud.core.config.ITauOptions#started)
- [stopped](../wiki/@tau-mud.core.config.ITauOptions#stopped)
- [tracing](../wiki/@tau-mud.core.config.ITauOptions#tracing)
- [tracking](../wiki/@tau-mud.core.config.ITauOptions#tracking)
- [transit](../wiki/@tau-mud.core.config.ITauOptions#transit)
- [transporter](../wiki/@tau-mud.core.config.ITauOptions#transporter)
- [uidGenerator](../wiki/@tau-mud.core.config.ITauOptions#uidgenerator)
- [unique](../wiki/@tau-mud.core.config.ITauOptions#unique)
- [validator](../wiki/@tau-mud.core.config.ITauOptions#validator)

## Properties

### ContextFactory

• `Optional` **ContextFactory**: typeof `Context`

#### Inherited from

Partial.ContextFactory

#### Defined in

node_modules/moleculer/index.d.ts:1036

___

### Promise

• `Optional` **Promise**: `PromiseConstructorLike`

#### Inherited from

Partial.Promise

#### Defined in

node_modules/moleculer/index.d.ts:1037

___

### ServiceFactory

• `Optional` **ServiceFactory**: typeof `Service`

#### Inherited from

Partial.ServiceFactory

#### Defined in

node_modules/moleculer/index.d.ts:1035

___

### bulkhead

• `Optional` **bulkhead**: `BulkheadOptions`

#### Inherited from

Partial.bulkhead

#### Defined in

node_modules/moleculer/index.d.ts:1000

___

### cacher

• `Optional` **cacher**: ``null`` \| `string` \| `boolean` \| `GenericObject` \| `Base`

#### Inherited from

Partial.cacher

#### Defined in

node_modules/moleculer/index.d.ts:1008

___

### circuitBreaker

• `Optional` **circuitBreaker**: `BrokerCircuitBreakerOptions`

#### Inherited from

Partial.circuitBreaker

#### Defined in

node_modules/moleculer/index.d.ts:998

___

### contextParamsCloning

• `Optional` **contextParamsCloning**: `boolean`

#### Inherited from

Partial.contextParamsCloning

#### Defined in

node_modules/moleculer/index.d.ts:987

___

### created

• `Optional` **created**: `BrokerSyncLifecycleHandler`

#### Inherited from

Partial.created

#### Defined in

node_modules/moleculer/index.d.ts:1039

___

### dependencyInterval

• `Optional` **dependencyInterval**: `number`

#### Inherited from

Partial.dependencyInterval

#### Defined in

node_modules/moleculer/index.d.ts:1023

___

### dependencyTimeout

• `Optional` **dependencyTimeout**: `number`

#### Inherited from

Partial.dependencyTimeout

#### Defined in

node_modules/moleculer/index.d.ts:1024

___

### disableBalancer

• `Optional` **disableBalancer**: `boolean`

#### Inherited from

Partial.disableBalancer

#### Defined in

node_modules/moleculer/index.d.ts:994

___

### errorHandler

• `Optional` **errorHandler**: ``null`` \| (`err`: `Error`, `info`: `any`) => `void`

#### Inherited from

Partial.errorHandler

#### Defined in

node_modules/moleculer/index.d.ts:1006

___

### errorRegenerator

• `Optional` **errorRegenerator**: ``null`` \| `Regenerator`

#### Inherited from

Partial.errorRegenerator

#### Defined in

node_modules/moleculer/index.d.ts:1011

___

### heartbeatInterval

• `Optional` **heartbeatInterval**: `number`

#### Inherited from

Partial.heartbeatInterval

#### Defined in

node_modules/moleculer/index.d.ts:989

___

### heartbeatTimeout

• `Optional` **heartbeatTimeout**: `number`

#### Inherited from

Partial.heartbeatTimeout

#### Defined in

node_modules/moleculer/index.d.ts:990

___

### hotReload

• `Optional` **hotReload**: `boolean` \| `HotReloadOptions`

#### Inherited from

Partial.hotReload

#### Defined in

node_modules/moleculer/index.d.ts:1026

___

### internalMiddlewares

• `Optional` **internalMiddlewares**: `boolean`

#### Inherited from

Partial.internalMiddlewares

#### Defined in

node_modules/moleculer/index.d.ts:1021

___

### internalServices

• `Optional` **internalServices**: `boolean` \| { `[key: string]`: `Partial`<`ServiceSchema`\>;  }

#### Inherited from

Partial.internalServices

#### Defined in

node_modules/moleculer/index.d.ts:1016

___

### logLevel

• `Optional` **logLevel**: ``null`` \| `LogLevels` \| `LogLevelConfig`

#### Inherited from

Partial.logLevel

#### Defined in

node_modules/moleculer/index.d.ts:981

___

### logger

• `Optional` **logger**: ``null`` \| `boolean` \| `Base` \| `LoggerConfig` \| `LoggerConfig`[]

#### Inherited from

Partial.logger

#### Defined in

node_modules/moleculer/index.d.ts:980

___

### maxCallLevel

• `Optional` **maxCallLevel**: `number`

#### Inherited from

Partial.maxCallLevel

#### Defined in

node_modules/moleculer/index.d.ts:988

___

### maxSafeObjectSize

• `Optional` **maxSafeObjectSize**: `number`

#### Inherited from

Partial.maxSafeObjectSize

#### Defined in

node_modules/moleculer/index.d.ts:1049

___

### metadata

• `Optional` **metadata**: `GenericObject`

#### Inherited from

Partial.metadata

#### Defined in

node_modules/moleculer/index.d.ts:1033

___

### metrics

• `Optional` **metrics**: `boolean` \| `MetricRegistryOptions`

#### Inherited from

Partial.metrics

#### Defined in

node_modules/moleculer/index.d.ts:1013

___

### middlewares

• `Optional` **middlewares**: (`string` \| `Middleware`)[]

#### Inherited from

Partial.middlewares

#### Defined in

node_modules/moleculer/index.d.ts:1028

___

### namespace

• `Optional` **namespace**: ``null`` \| `string`

#### Inherited from

Partial.namespace

#### Defined in

node_modules/moleculer/index.d.ts:977

___

### nodeID

• `Optional` **nodeID**: ``null`` \| `string`

#### Inherited from

Partial.nodeID

#### Defined in

node_modules/moleculer/index.d.ts:978

___

### plugins

• `Optional` **plugins**: [`IPlugin`](../wiki/@tau-mud.core.config.IPlugin)[]

A list of plugins to load into the process.

#### Defined in

[packages/core/src/config/ITauOptions.ts:21](https://github.com/tau-mud/tau-mud/blob/2665f03/packages/core/src/config/ITauOptions.ts#L21)

___

### registry

• `Optional` **registry**: `BrokerRegistryOptions`

#### Inherited from

Partial.registry

#### Defined in

node_modules/moleculer/index.d.ts:996

___

### replCommands

• `Optional` **replCommands**: ``null`` \| `GenericObject`[]

#### Inherited from

Partial.replCommands

#### Defined in

node_modules/moleculer/index.d.ts:1030

___

### replDelimiter

• `Optional` **replDelimiter**: `string`

#### Inherited from

Partial.replDelimiter

#### Defined in

node_modules/moleculer/index.d.ts:1031

___

### requestTimeout

• `Optional` **requestTimeout**: `number`

#### Inherited from

Partial.requestTimeout

#### Defined in

node_modules/moleculer/index.d.ts:984

___

### retryPolicy

• `Optional` **retryPolicy**: `RetryPolicyOptions`

#### Inherited from

Partial.retryPolicy

#### Defined in

node_modules/moleculer/index.d.ts:985

___

### serializer

• `Optional` **serializer**: ``null`` \| `string` \| `GenericObject` \| `Serializer`

#### Inherited from

Partial.serializer

#### Defined in

node_modules/moleculer/index.d.ts:1009

___

### settings

• `Optional` **settings**: [`ITauSettings`](../wiki/@tau-mud.core.config.ITauSettings)

Tau MUD Engine settings. This will be loaded into the `settings` service.

#### Defined in

[packages/core/src/config/ITauOptions.ts:26](https://github.com/tau-mud/tau-mud/blob/2665f03/packages/core/src/config/ITauOptions.ts#L26)

___

### skipProcessEventRegistration

• `Optional` **skipProcessEventRegistration**: `boolean`

If true, process.on("beforeExit/exit/SIGINT/SIGTERM", ...) handler won't be registered!
You have to register this manually and stop broker in this case!

#### Inherited from

Partial.skipProcessEventRegistration

#### Defined in

node_modules/moleculer/index.d.ts:1047

___

### started

• `Optional` **started**: `BrokerAsyncLifecycleHandler`

#### Inherited from

Partial.started

#### Defined in

node_modules/moleculer/index.d.ts:1040

___

### stopped

• `Optional` **stopped**: `BrokerAsyncLifecycleHandler`

#### Inherited from

Partial.stopped

#### Defined in

node_modules/moleculer/index.d.ts:1041

___

### tracing

• `Optional` **tracing**: `boolean` \| `TracerOptions`

#### Inherited from

Partial.tracing

#### Defined in

node_modules/moleculer/index.d.ts:1014

___

### tracking

• `Optional` **tracking**: `BrokerTrackingOptions`

#### Inherited from

Partial.tracking

#### Defined in

node_modules/moleculer/index.d.ts:992

___

### transit

• `Optional` **transit**: `BrokerTransitOptions`

#### Inherited from

Partial.transit

#### Defined in

node_modules/moleculer/index.d.ts:1002

___

### transporter

• `Optional` **transporter**: ``null`` \| `string` \| `GenericObject` \| `Transporter`

#### Inherited from

Partial.transporter

#### Defined in

node_modules/moleculer/index.d.ts:983

___

### uidGenerator

• `Optional` **uidGenerator**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Inherited from

Partial.uidGenerator

#### Defined in

node_modules/moleculer/index.d.ts:1004

___

### unique

• `Optional` **unique**: `boolean`

If set to `true`, the nodeID will remain unchanged this will enforce only a single copy of the process to run on
the same cluster. If set to `false` or is not set, the nodeID will be appended with the process ID of the current
process. This will allow multiple copies of the process to run on the same cluster.

#### Defined in

[packages/core/src/config/ITauOptions.ts:16](https://github.com/tau-mud/tau-mud/blob/2665f03/packages/core/src/config/ITauOptions.ts#L16)

___

### validator

• `Optional` **validator**: ``null`` \| `boolean` \| `BaseValidator` \| ``"Fastest"`` \| `ValidatorOptions`

#### Inherited from

Partial.validator

#### Defined in

node_modules/moleculer/index.d.ts:1010
