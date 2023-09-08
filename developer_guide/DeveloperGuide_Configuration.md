Configuration of the Tau MUD Engine is done by editing the `src/config/*.config.ts` files. The configuration files are
written in [TypeScript](https://www.typescriptlang.org/), and compiled when the game is built. The configuration is a 
superset of the [Moleculer BrokerOptions](https://moleculer.services/docs/0.14/broker.html#Broker-options) with
some additions specific to the Tau MUD Engine.

## Settings
The `settings` property is where you place game specific settings. 
