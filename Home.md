**tempestas** controls a greenhouse's climate. Sensors on small Raspberry Pi nodes report
temperature, humidity and CO2. A server runs the rules that switch the lights, the exhaust fans
and a CO2 generator. You watch and adjust it all from a web app on your own network.

## How it fits together

- **Nodes** are Raspberry Pis (or a Pico W) with sensors, relays, or both. Each runs the tempestas
  agent and talks to the server over MQTT.
- **The leader** is the one box that runs the rules and commands the relays. It also serves the
  web app.
- **A follower** records everything the leader sees and commands nothing, so the history has a
  second copy and another box is ready to take over.

Safety comes first. Every node turns its relays off on its own if the leader goes quiet, and only
one controller may command a relay.

## Start here

- **[[Installation]]**: install the server and the agent with `apt`, and keep them updated.

## More

- The [repository](https://github.com/gregunderwood/tempestas) holds the code, and its
  [docs](https://github.com/gregunderwood/tempestas/blob/main/docs/Home.md) explain how
  everything works.
- Before wiring anything that can switch power, read
  [Safety](https://github.com/gregunderwood/tempestas/blob/main/docs/Safety.md).

## License

tempestas is source available under the Business Source License 1.1. You may run it at no
charge, including for your own business's greenhouses. Selling it as a service, or selling
support, installation or hardware with it, needs a commercial license; see the
[README](https://github.com/gregunderwood/tempestas#license) for the details and exceptions.