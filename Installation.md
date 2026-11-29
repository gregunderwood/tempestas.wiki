tempestas installs with `apt`, from two Debian packages:

| Package            | What it is                                                 | Goes on                         |
| ------------------ | ---------------------------------------------------------- | ------------------------------- |
| `tempestas-server` | The server, the rules engine and the web app, with Node 22 | the leader, and any followers   |
| `tempestas-agent`  | The node agent: reads sensors and drives relays over MQTT  | every Pi with sensors or relays |

One box is the **leader**. It runs the rules, commands the relays, and usually hosts the MQTT
broker. A **follower** records everything the leader sees and commands nothing, so you have a
second copy of the history and a box ready to take over. Only one box may lead.

> **Status.** There is no apt repository yet, so packages are built from the repository and copied
> to each box. A repository on your own network, which every box installs and updates from, is
> next. Until then, every step below works the same way with a copied `.deb`.

## What you need

- A Raspberry Pi 4 or 5 running 64-bit **Debian trixie** or Raspberry Pi OS based on it, for the
  server. The agent also runs on bookworm, and on any Pi.
- An **MQTT broker** that every box can reach, normally Mosquitto on the leader, set up as
  [Provisioning](https://github.com/gregunderwood/tempestas/blob/main/docs/Infrastructure/Provisioning.md)
  describes. Anonymous access must be off.
- A **broker login for each box**, made on the broker. A follower's server gets a read-only one.
- To build the packages: a checkout of the repository with Node, `uv` and `dpkg-deb`.

## 1. Build the packages

On your computer, in the checkout:

```bash
tools/build-server-deb.sh arm64     # dist/packages/tempestas-server_<version>_arm64.deb
tools/build-agent-deb.sh            # dist/packages/tempestas-agent_<version>_all.deb
```

The server package carries its own Node 22, so the Pi needs no Node of its own. The agent package
works on every Pi.

## 2. Make the broker logins

On the broker, for each box, add a block to `/etc/mosquitto/tempestas.acl` (copy the one in the
repository's
[tempestas.acl](https://github.com/gregunderwood/tempestas/blob/main/apps/broker/mosquitto/tempestas.acl)
that matches its job), then make its password. `mosquitto_passwd` asks for the password, so it
never lands in your shell history:

```bash
sudo mosquitto_passwd /etc/mosquitto/tempestas.passwd <login>
sudo chown mosquitto:mosquitto /etc/mosquitto/tempestas.passwd /etc/mosquitto/tempestas.acl
sudo systemctl reload mosquitto
```

Keep both files owned by `mosquitto`, whatever `mosquitto_passwd` says. If root owns them, the
next reload locks every client out.

## 3. Install the server

Copy the package over and install it:

```bash
scp dist/packages/tempestas-server_*_arm64.deb <box>:
ssh -t <box> sudo apt install ./tempestas-server_*_arm64.deb
```

The install asks four questions:

| Question        | Answer                                                         |
| --------------- | -------------------------------------------------------------- |
| Role            | `leader` for the one box in charge, `follower` for every other |
| Broker URL      | for example `mqtt://192.168.1.10:1883`                         |
| Broker username | the server login from step 2, such as `<box>-server`           |
| Broker password | its password; it is not shown as you type                      |

Then it installs Postgres if it is missing, creates the database, writes the settings to
`/etc/tempestas/server.env` (readable by root only), starts the server, and waits until it reports
a healthy database. It ends with the address of the web app:

```
The server is up: http://<box>:7000/
```

## 4. Install the agent

On each Pi with sensors or relays:

```bash
scp dist/packages/tempestas-agent_*_all.deb <node>:
ssh <node> sudo apt install ./tempestas-agent_*_all.deb
```

Then write its config and broker login, and start it:

```bash
sudo install -m 0640 -o root -g tempestas /usr/share/doc/tempestas-agent/agent.example.toml /etc/tempestas/agent.toml
sudoedit /etc/tempestas/agent.toml     # node_id, the broker URL, the sensor
sudoedit /etc/tempestas/agent.env      # MQTT_USERNAME=... and MQTT_PASSWORD=...
sudo chmod 0600 /etc/tempestas/agent.env
sudo systemctl restart tempestas-agent
```

Leave `lines = []` in `agent.toml` until you mean the agent to drive a relay: a node claims no relay
line until a person names it there. The node then appears on the web app's **Nodes** page, waiting
to be admitted.

A guided version of this step, with a one-time code from the web app, is on its way.

## Updating

Install the newer package the same way:

```bash
sudo apt install ./tempestas-server_<new version>_arm64.deb
```

An update asks nothing. If the new version changes the database, it takes a backup first, then
migrates, then restarts the server. If a change could not be undone, the update stops before it
and the old version keeps running, and the message says how to go ahead once you mean it.

Backups are kept in `/var/backups/tempestas`, the newest ten.

## Changing an answer

```bash
sudo dpkg-reconfigure tempestas-server
```

It asks the four questions again, with the current settings as the answers. Leave the password
empty to keep the one already set. To move a box between leader and follower, change its broker
login too: a follower's is read-only, so promoting it needs a login that may send commands.

## Installing without questions

To install with nobody at the keyboard, give the answers first:

```bash
sudo debconf-set-selections <<'ANSWERS'
tempestas-server tempestas-server/role select follower
tempestas-server tempestas-server/broker-url string mqtt://192.168.1.10:1883
tempestas-server tempestas-server/broker-username string <box>-server
tempestas-server tempestas-server/broker-password password <password>
ANSWERS
sudo DEBIAN_FRONTEND=noninteractive apt install -y ./tempestas-server_*_arm64.deb
```

Without the answers, the install still succeeds but leaves the server stopped, and says to run
`sudo dpkg-reconfigure tempestas-server`.

## Checking it

```bash
curl -s http://<box>:7000/api/health              # "db": true, and the version
systemctl status tempestas-server tempestas-agent
journalctl -u tempestas-server -n 50
```

## Removing it

| Command                            | Removes                      | Keeps                               |
| ---------------------------------- | ---------------------------- | ----------------------------------- |
| `sudo apt remove tempestas-server` | the program                  | the settings, the database, backups |
| `sudo apt purge tempestas-server`  | the program and the settings | the database and backups            |

The database is never deleted by a package: it holds the only copy of the history.

## More detail

- [Packages](https://github.com/gregunderwood/tempestas/blob/main/docs/Infrastructure/Packages.md): what each package installs, and why
- [Provisioning](https://github.com/gregunderwood/tempestas/blob/main/docs/Infrastructure/Provisioning.md): setting up a box and its broker
- [Multi-Controller](https://github.com/gregunderwood/tempestas/blob/main/docs/Multi-Controller.md): leaders and followers
- [Safety](https://github.com/gregunderwood/tempestas/blob/main/docs/Safety.md): broker logins and what each may do
