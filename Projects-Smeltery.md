# 🔥 Projects / Smeltery

> *A Tinkers' Construct Smeltery that runs itself, controlled from a touch monitor.*

---

## ✨ Overview

**Smeltery** runs a Tinkers' Construct 3 Smeltery with two computers:

* the **controller** sits on the Smeltery's network. It melts what arrives in the input, casts the metals
  into tables and basins, sends the results to the output, and keeps leftover fluids in reservoirs;
* the **display** shows everything on a monitor and sends your orders to the controller. It keeps no state
  of its own.

The two computers talk over rednet (wireless modems). Nothing ever needs a code change: modes, casts,
reservoirs and alloy recipes are all set from the monitor.

Tested with Minecraft 1.18.2, CC:Tweaked 1.101.3 and TConstruct 3.7.2.

---

## 🧱 Hardware

**Controller computer** (an advanced computer). Wired modems connect it to:

| Peripheral | What for |
|---|---|
| A Smeltery **drain** (any one: they all see the same fluids) | reading and pouring the molten fluids |
| The Smeltery **chute** | items going in, items melting |
| **Casting tables** (one per cast) and **casting basins** | casting; the cast goes in slot 1 |
| An **input** inventory | items to melt |
| An **output** inventory | finished items |
| Optional: a **heat output** inventory | items too hot for the fuel |
| Optional: an **unknown output** inventory | items that melt into nothing known |
| Optional: a **fuel tank** (seared tank or gauge) | its fluid gives the heat items are checked against |
| **Fluid reservoirs** (drums, tanks) | leftovers, drain and purge |

It also needs a **wireless modem**.

**Display computer** (an advanced computer). It needs an **advanced monitor** big enough for **100×52**
characters at text scale 0.5, and a **wireless modem**.

> 💧 Reservoirs must be generic `fluid_storage` blocks: `miniutilities:drum` and `mob_grinding_utils:tank`
> were tested. Mekanism tanks do **not** work with CC:Tweaked (they take nothing, without any error).

---

## 📥 Installation

Get the installer once on each computer (see [[Deployment & Installer]]):

```
pastebin get PKV47STh embercore
```

Then install **one role per computer**:

```
embercore install smeltery-controller   on the controller computer
embercore install smeltery-display      on the display computer
```

Each role installs only its own files: about 330 KB for the controller and 710 KB for the display. Both
roles together would not fit on a computer (1 MB). The installer writes a `startup.lua`, so the role starts
on its own when the computer boots. Run it by hand with:

```
projects/smeltery/main
```

`main` runs the role installed on the computer. When both roles are installed, the order is: the argument
(`main controller` / `main display`), then the role saved by a previous start, then a guess from the
peripherals (a drain means controller, a monitor means display).

> ⬆️ **Upgrading from `smeltery`** (before roles): `embercore remove smeltery`, then install the role of each
> computer as above. Your settings in `/smeltery/` are kept.

---

## ⚙️ Configuration

The controller reads `/smeltery/controller.db`, written on first start. Edit it with `edit
/smeltery/controller.db`, then restart the controller. Peripheral names are the ones the wired modems show
(`sophisticatedstorage:barrel_1`). An empty name or list means *"find it on the network"*.

| Key | Default | Meaning |
|---|---|---|
| `input`, `output` | `""` | **Must be set**: the two inventories cannot be told apart |
| `heatOutput` | `""` | where items too hot for the fuel go (empty: they stay in the input) |
| `unknownOutput` | `""` | where items that melt into nothing known go (empty: they stay in the input) |
| `drain`, `chute` | `""` | found on the network when empty |
| `casters` | `{}` | tables and basins; empty: every one on the network |
| `fuelTank` | `""` | empty: the first one found |
| `fuel` | `minecraft:lava` | fuel assumed when there is no fuel tank |
| `reservoirs` | `{}` | empty: every other fluid storage found |
| `idleSeconds` | `30` | auto, alloy and melt: after this long with nothing happening, drain and go idle (0: never) |
| `tickSeconds` | `1` | seconds between two readings |
| `activeTickSeconds` | `0.25` | seconds to the next reading after a tick that moved something |
| `heartbeatSeconds` | `5` | the state is sent at least this often |
| `logSize` | `100` | log lines kept and sent to the display |

The other keys are written by the display; there is no need to edit them by hand:

* `formatPriority`: the formats auto mode casts;
* `assignments`: reserved reservoirs;
* `capacities`: hand-set reservoir capacities;
* `smelteryCapacity` and `smelteryCapacitySource`: the Smeltery's capacity.

### Other files in `/smeltery/`

| File | Content |
|---|---|
| `mode.db` | current mode (kept across restarts) |
| `alloy.db` | alloy chosen for alloy mode, and its progress |
| `catalogue.db` | alloy recipes, cast amounts, melting temperatures (edited from the display) |
| `reservoirs.db` | reservoir capacities learnt so far |
| `controller.log` | the log, capped at 16 KB (older lines move to `controller.log.old`) |
| `role.db` | the role of this computer |

---

## 🎛️ Modes

| Mode | What it does |
|---|---|
| **IDLE** | Full stop: nothing moves. |
| **AUTO** | Melts the input and casts pure metals into the casts marked AUTO. **Never lets an alloy form**: an item that would complete an alloy recipe waits. |
| **MANUAL** | Only what you ask from the Manual tab: insert an item, cast a fluid. |
| **LOCK** | Nothing new goes in; the casts under way finish. |
| **DRAIN** | Every fluid goes to the reservoirs, then IDLE. |
| **PURGE** | Leftovers and alloys go to the reservoirs, then back to the previous mode. |
| **ALLOY** | Makes the chosen alloy only, dosing its ingredients (from the stock first). With a target amount, goes back to the previous mode once it is made. |
| **MELT** | Melts the input into the reservoirs and casts nothing. |

The mode survives a restart.

---

## 🖥️ The Display

Five tabs along the top: **OVERVIEW**, **MODES**, **MANUAL**, **STOCK**, **LOG**.

* **OVERVIEW** shows:
  * the molten fluids and the Smeltery's fill;
  * the input → output forecast;
  * the casters grouped by format, where a touch on a group turns its format AUTO on or off;
  * the alerts.

  **SET CAPACITY** sets the Smeltery's capacity. The Smeltery does not report it; the controller also
  learns it when the Smeltery refuses fluid.
* **MODES** has one card per mode. On the ALLOY card, **CHANGE ALLOY** picks the alloy, its recipe and an
  optional target amount. Alloy recipes are added, edited and deleted there too, entirely by touch.
* **MANUAL** (in manual mode) inserts an item from the input, or casts a fluid into a chosen cast. Forcing an
  insertion the controller refused (an alloy risk, too hot) asks for a double confirmation.
* **STOCK** shows the reservoirs.
  * Touch one to reserve it for a fluid (**RESERVE FOR**) or free it (**FREE**), and to set its capacity
    by hand.
  * A reservoir that holds another fluid keeps it until it is emptied, then takes the new one.
* **LOG** shows the last 100 lines, with the filters **ALL**, **IN**, **CAST**, **OUT**, **STORE**, **MODE** and
  **ALERT**, and pages.

Fluids are chosen from a full-screen picker:

* the letters jump to a part of the list;
* **KNOWN** shows the fluids present in the Smeltery, the reservoirs and the recipes;
* two fluids with the same name show their mod.

---

## 🧯 Troubleshooting

* **"… inventory not set in the controller config"**: set `input` and `output` in `/smeltery/controller.db`.
* **"… not found on the network"**: check the wired modem (right-click it: it turns red when connected)
  and the name in the configuration.
* **"fuel tank empty: input paused"**: refill the Smeltery's fuel.
* **The display shows nothing new**: both computers need a wireless modem, in range of each other, and the
  controller must be running.
* **"Out of space"**: the computer is full (1 MB). Install only one role per computer, and delete old
  programs and logs.

---

## 🧩 Built With

* [[Modules/Tinkers]]: Smeltery, casters, alloys, materials
* [[Modules/Fluids]]: reservoirs that never mix fluids
* [[Modules/Net]]: messages between the two computers
* [[Modules/UI]]: the display

---

## 🔗 Related

* [[Projects]]
* [[Deployment & Installer]]
* [[Advanced Manifests]]
