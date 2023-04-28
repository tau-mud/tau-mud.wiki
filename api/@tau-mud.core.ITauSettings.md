# Interface: ITauSettings

[@tau-mud/core](../wiki/@tau-mud.core).ITauSettings

The Tau MUD Engine settings. This will be loaded into the `settings` service.

## Table of contents

### Properties

- [services](../wiki/@tau-mud.core.ITauSettings#services)

## Properties

### services

• **services**: `Object`

Individual services can be configured here. The values here will be deep merged into the service's `settings`.

#### Index signature

▪ [name: `string`]: `any`

#### Defined in

[packages/core/src/Configure/Configure.ts:45](https://github.com/tau-mud/tau-mud/blob/a697ecf/packages/core/src/Configure/Configure.ts#L45)
