# 🔥 Hearth

**Run a Minecraft server for your friends, on your own machine, without being a server person.**

Hearth is a small, open source home for Minecraft servers. Paste one command, open a web page, name your world and press Start. When nobody is playing, the fire dies down and the server goes to sleep. Press Start to light it again.

> [!IMPORTANT]
> **Hearth is in the design stage, and nothing here is ready to install yet.** This README describes the plan, so commands, fields and defaults may change. The [roadmap](#roadmap) shows what is done.

## Contents

- [Why Hearth](#why-hearth)
- [What it will do](#what-it-will-do)
- [Using it](#using-it)
- [How it works](#how-it-works)
- [The MinecraftServer resource](#the-minecraftserver-resource)
- [Roadmap](#roadmap)
- [Developing Hearth](#developing-hearth)
- [Questions](#questions)
- [Contributing](#contributing)
- [License](#license)
- [Legal](#legal)

## Why Hearth

Running a server for a few friends usually means one of two things: paying a hosting company every month, or learning to look after a server yourself. Kubernetes operators for Minecraft already exist, but they expect you to have a cluster and know how to use it.

Hearth is for everyone else. It uses Kubernetes because it is good at keeping things running, but you never have to see it.

Three ideas guide the project:

1. **No Kubernetes knowledge needed.** If a normal user has to open a terminal after installing, that's a bug.
2. **Your world comes first.** Sleeping, restarting or updating must never cost you a world.
3. **Small before clever.** One machine at home has to work well before anything bigger is added.

## What it will do

| Feature | What it means for you |
|---|---|
| One-command install | Everything is set up for you on a spare Linux machine |
| Web page | Create, start and stop servers from any browser at home |
| Worlds that last | Your world is stored separately from the game, so it survives restarts |
| Live status | See the address to join and who's online |
| Backups | Worlds are saved on a schedule, and you can go back to an earlier one |
| Sleep when empty | An unused server stops and frees up the machine until you press Start |
| Self-healing | If part of a server breaks or disappears, Hearth puts it back |

The first version is for your home network, so friends on the same Wi-Fi can join. Playing over the internet comes later.

## Using it

This is how it should feel once it's built.

**You will need**

- A spare Linux machine that stays on, such as an old laptop
- Enough free memory for the game. 2 GB per small server is a rough starting point, and more players or mods need more
- Minecraft: Java Edition for everyone who wants to play

**Set it up once**

1. Paste the install command on the Linux machine. It will be published here when the installer exists.
2. Wait for it to finish. It prints a link and a password.
3. Open the link in a browser on the same network and sign in.

**Make a server**

1. Choose **New server** and name your world.
2. Pick a version, a game mode and the most players you want.
3. Accept the Minecraft EULA and press **Start server**.
4. When it says Running, copy the address it shows, which looks like `192.168.1.20:25565`.
5. In Minecraft, go to **Multiplayer**, then **Add Server**, and paste the address.

**Tip:** give the machine a fixed address in your router's settings. Otherwise the address can change after a restart.

## How it works

Hearth has three parts, all on one machine:

- **The installer** sets up [k3s](https://k3s.io), a lightweight Kubernetes, and then adds the other two parts.
- **The web page** has a small Go backend. It checks your password and records what you asked for.
- **The operator** is a Go program built with [Kubebuilder](https://book.kubebuilder.io). It turns what you asked for into a running server.

```mermaid
flowchart LR
    A[Web page] -->|creates| B[MinecraftServer object]
    B -->|watched by| C[Hearth operator]
    C --> D[StatefulSet: the game]
    C --> E[Volume: the world]
    C --> F[Service: the address]
    C --> G[CronJob: backups]
    C -->|writes status| B
```

### What happens when you press Start

1. The web backend creates a `MinecraftServer` object in the Kubernetes API.
2. The operator is watching for those objects, so it picks up the new one.
3. It compares what you asked for with what exists, and creates whatever is missing.
4. The game starts in the [itzg/minecraft-server](https://github.com/itzg/docker-minecraft-server) image, with your choices passed in as environment variables.
5. The operator writes the address and player count into the object's status, and the web page shows them.

The operator repeats that comparison whenever something changes. That's why a deleted piece comes back by itself.

### Going to sleep and waking up

The operator checks how many players are online. If the server stays empty for long enough, it saves the world and scales the game down to zero. The world stays on its volume, and pressing Start brings the game back.

Waking a server when a friend tries to join would need an extra proxy that is always running. That is left out for now to keep Hearth simple.

## The MinecraftServer resource

If you know Kubernetes, you will be able to skip the web page and apply a server yourself:

```yaml
apiVersion: hearth.bhargavparmar.dev/v1alpha1
kind: MinecraftServer
metadata:
  name: friday-world
spec:
  eula: true
  version: LATEST
  type: VANILLA
  mode: survival
  maxPlayers: 10
  memory: 2G
  storage: 10Gi
  running: true
  sleepAfter: 20m
  backup:
    schedule: "0 4 * * *"
    keep: 7
```

### Spec: what you want

| Field | What it does |
|---|---|
| `eula` | Must be `true`. It means you accept the Minecraft EULA |
| `version` | The Minecraft version, or `LATEST` |
| `type` | The server software, such as `VANILLA` or `PAPER` |
| `mode` | The game mode, such as `survival` or `creative` |
| `maxPlayers` | The most players allowed at once |
| `memory` | Memory for the game |
| `storage` | Disk space for the world |
| `running` | Whether the server should be on. The Start and Stop buttons change this |
| `sleepAfter` | How long the server can be empty before it sleeps |
| `backup.schedule` | When to back up, in cron format |
| `backup.keep` | How many backups to keep |

### Status: what is happening

| Field | What it tells you |
|---|---|
| `phase` | `Starting`, `Running`, `Sleeping`, `Stopped` or `Failed` |
| `address` | Where to join |
| `playersOnline` | How many people are playing |
| `lastBackup` | When the world was last saved |
| `conditions` | Standard Kubernetes conditions, for troubleshooting |

## Roadmap

Each step has a simple test for when it's done.

- [ ] **1. Operator:** you can join a world running on a local kind cluster
- [ ] **2. Status:** `kubectl get minecraftservers` shows the address and who's online
- [ ] **3. Web page:** you can make a server without touching `kubectl`
- [ ] **4. Installer:** it works on a fresh Linux machine, and another device at home can join
- [ ] **5. Backups:** you can delete a world and get it back
- [ ] **6. Sleep when empty:** the world is still there after waking
- [ ] **7. Later:** friends can join over the internet, and servers can run cheaply on cloud spot instances

## Developing Hearth

These steps are for when the operator code is in this repository. You will need Go, Docker, `kubectl`, [kind](https://kind.sigs.k8s.io) and [Kubebuilder](https://book.kubebuilder.io/quick-start.html).

```bash
kind create cluster --name hearth
kubectl config current-context   # should say kind-hearth

make manifests   # generate the YAML from the Go types
make install     # add the MinecraftServer type to the cluster
make run         # run the operator on your machine
```

Check the context before `make install`, so nothing lands on a real cluster.

In a second terminal, create a server and connect to it:

```bash
kubectl apply -f friday-world.yaml   # the example above, saved to a file
kubectl port-forward service/friday-world 25565:25565
```

Then join `localhost` in Minecraft. The port-forward is needed because kind runs inside Docker, so the game can't reach the server directly.

### Where things will live

| Path | What's in it |
|---|---|
| `api/` | The `MinecraftServer` type |
| `internal/controller/` | The Reconcile loop |
| `cmd/` | Where the operator starts |
| `config/` | YAML for installing the operator |
| `web/` | The web page and its backend |
| `install.sh` | The installer |

## Questions

**Do I need to know Kubernetes?**
No. The installer sets it up, and the web page is all you use after that.

**Can friends join from their own homes?**
Not in the first version. Most home routers block connections from outside, and opening them safely needs its own work. It's on the roadmap.

**Does it work with phones and consoles?**
Not at first. Hearth starts with Java Edition. Phones and consoles use Bedrock Edition, which needs a different server.

**Will I lose my world when the server sleeps?**
You shouldn't. The world is stored separately, and Hearth saves it before stopping the game. Backups are there as a second safety net.

**Can I run it on Windows or a Mac?**
You can play from either. The machine that runs Hearth needs Linux.

## Contributing

Ideas and bug reports are welcome, so please open an issue. While Hearth is this young, open an issue before starting a large change, so nobody's work is wasted.

If you run a server for friends today, the most useful thing you can share is what annoys you about it.

## License

Hearth is licensed under the [Apache License 2.0](LICENSE). You can use, change and share it, including commercially, as long as you keep the license and copyright notices and say what you changed.

## Legal

To run a server you must accept the [Minecraft EULA](https://www.minecraft.net/en-us/eula). Hearth asks you to do that, and won't accept it for you.

Hearth is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft.
