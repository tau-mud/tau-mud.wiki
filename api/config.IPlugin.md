# Interface: IPlugin

[config](../wiki/config).IPlugin

A plugin is the primary way to extend the functionality of a Tau MUD process. Plugins simply extend the options
available to configure a Tau MUD process with. You can hook into the startup and shutdown of the process by
using the `created`, `started`, and `stopped` hooks. If defined on the plugin they will be called at the
appropriate time.

## Hierarchy

- `Partial`<`BrokerOptions`\>

  ↳ **`IPlugin`**

## Table of contents

### Properties

- [ContextFactory](../wiki/config.IPlugin#contextfactory)
- [Promise](../wiki/config.IPlugin#promise)
- [ServiceFactory](../wiki/config.IPlugin#servicefactory)
- [bulkhead](../wiki/config.IPlugin#bulkhead)
- [cacher](../wiki/config.IPlugin#cacher)
- [circuitBreaker](../wiki/config.IPlugin#circuitbreaker)
- [contextParamsCloning](../wiki/config.IPlugin#contextparamscloning)
- [created](../wiki/config.IPlugin#created)
- [dependencyInterval](../wiki/config.IPlugin#dependencyinterval)
- [dependencyTimeout](../wiki/config.IPlugin#dependencytimeout)
- [disableBalancer](../wiki/config.IPlugin#disablebalancer)
- [errorHandler](../wiki/config.IPlugin#errorhandler)
- [errorRegenerator](../wiki/config.IPlugin#errorregenerator)
- [heartbeatInterval](../wiki/config.IPlugin#heartbeatinterval)
- [heartbeatTimeout](../wiki/config.IPlugin#heartbeattimeout)
- [hotReload](../wiki/config.IPlugin#hotreload)
- [internalMiddlewares](../wiki/config.IPlugin#internalmiddlewares)
- [internalServices](../wiki/config.IPlugin#internalservices)
- [logLevel](../wiki/config.IPlugin#loglevel)
- [logger](../wiki/config.IPlugin#logger)
- [maxCallLevel](../wiki/config.IPlugin#maxcalllevel)
- [maxSafeObjectSize](../wiki/config.IPlugin#maxsafeobjectsize)
- [metadata](../wiki/config.IPlugin#metadata)
- [metrics](../wiki/config.IPlugin#metrics)
- [middlewares](../wiki/config.IPlugin#middlewares)
- [namespace](../wiki/config.IPlugin#namespace)
- [nodeID](../wiki/config.IPlugin#nodeid)
- [registry](../wiki/config.IPlugin#registry)
- [replCommands](../wiki/config.IPlugin#replcommands)
- [replDelimiter](../wiki/config.IPlugin#repldelimiter)
- [requestTimeout](../wiki/config.IPlugin#requesttimeout)
- [retryPolicy](../wiki/config.IPlugin#retrypolicy)
- [serializer](../wiki/config.IPlugin#serializer)
- [skipProcessEventRegistration](../wiki/config.IPlugin#skipprocesseventregistration)
- [started](../wiki/config.IPlugin#started)
- [stopped](../wiki/config.IPlugin#stopped)
- [tracing](../wiki/config.IPlugin#tracing)
- [tracking](../wiki/config.IPlugin#tracking)
- [transit](../wiki/config.IPlugin#transit)
- [transporter](../wiki/config.IPlugin#transporter)
- [uidGenerator](../wiki/config.IPlugin#uidgenerator)
- [validator](../wiki/config.IPlugin#validator)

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

### validator

• `Optional` **validator**: ``null`` \| `boolean` \| `BaseValidator` \| ``"Fastest"`` \| `ValidatorOptions`

#### Inherited from

Partial.validator

#### Defined in

node_modules/moleculer/index.d.ts:1010
