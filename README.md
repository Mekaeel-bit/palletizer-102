# palletizer-102

A Python [Viam](https://www.viam.com/) module that provides a generic service for robot-arm palletizing. The service picks boxes from a pick station and packs them onto a pallet in a configurable `rows × columns × layers` pattern, using the motion service to plan paths around boxes already on the stack.

Model: [`khan2mk:palletizer-102:palletizer`](khan2mk_palletizer-102_palletizer.md)

## Features

- Configurable pack pattern: `columns`, `rows`, `layers`, and `box_height_mm`
- Pick, place, full-pattern pack, and autopack through `DoCommand`
- Motion planning that treats placed boxes as obstacles and carries the held box with the gripper
- Optional `pallet-empty` and `tray-dock` sensors so autopack can swap a full tray for an empty one
- Scene updates through the pack sequencer so boxes appear at the pick station, on the gripper, and on the pallet
- RPC retries for occasional connection blips

## How it works

This module registers one generic service. On configure, `viam-server` starts the service only after every required resource is up. The service then drives a work cell whose resource names match the Viam 102 work-cell fragment:

| Resource | API | Role |
| --- | --- | --- |
| `gripper-1` | gripper | Vacuum gripper the motion service moves |
| `pick-station` | generic component | Reports grasp and hover poses; accepts `take` |
| `pallet` | generic component | Reports pallet pose and thickness |
| `pack-sequencer` | world state store | Draws, attaches, and clears boxes in the scene |
| `builtin` | motion | Plans and executes gripper moves |
| `pallet-empty` | sensor (optional) | Reports `pallet_full` |
| `tray-dock` | sensor (optional) | Dispatches a full tray and reports `tray_present` |

Box footprint is fixed at 200 mm × 150 mm. Height comes from `box_height_mm`. The vacuum gripper presses 10 mm onto the top of each box.

Each `DoCommand` names a verb. The flows are:

1. **`pick`** — Asks the pick station for a hover pose and a grasp pose, moves the gripper to the hover (routing around placed boxes), draws the box at the pick station, descends onto the box, grabs, tells the pick station the box is taken, and lifts back to the hover with the box held.
2. **`place`** — Computes the next slot from the current packed count and the pallet’s top-face center, calls `pick`, lifts the held box high enough to clear the stack, descends to the slot, opens the gripper, and records the box as a placed obstacle.
3. **`pack`** — Clears the pallet and the scene, then calls `place` once for every slot in the configured pattern (`columns × rows × layers`).
4. **`autopack`** — Places boxes while the pallet has room. When the pattern is full, or `pallet-empty` reports `pallet_full`, it clears the tray. If `tray-dock` is present, it dispatches the full tray and waits for the next empty tray to dock, then continues. The loop stops at `max_boxes_to_pack`, which defaults to one full pallet.

Slot `i` lands on layer `i // (columns × rows)`. Within a layer, columns fill first. The grid is centered on the pallet. The gripper tip stops one box-height above the layer below.

`status` reports which required resources resolved and how many boxes are currently recorded on the pallet. `clear` empties the scene, the packed-box record, and the sequencer cursor.

## Configuration

Add the module to a machine, then add a generic service with this model.

### Attributes

| Name | Type | Inclusion | Description |
| --- | --- | --- | --- |
| `columns` | int | Required | Boxes across the pallet. Positive whole number. |
| `rows` | int | Required | Boxes deep. Positive whole number. |
| `layers` | int | Required | Stacked layers. Positive whole number. |
| `box_height_mm` | float | Required | Box height in millimeters. Must be greater than zero. |

JSON numbers arrive as floats, so a configured `2` is accepted as `2.0` when it is a whole number.

### Example configuration

```json
{
  "name": "palletizer",
  "api": "rdk:service:generic",
  "model": "khan2mk:palletizer-102:palletizer",
  "attributes": {
    "columns": 2,
    "rows": 2,
    "layers": 2,
    "box_height_mm": 100
  }
}
```

The work cell must already provide the required resources listed above, using those exact names.

## DoCommand

Call the service with a JSON object whose `command` key names the verb.

| Verb | Does | Answers |
| --- | --- | --- |
| `status` | Reports the resources it resolved and the packed count | `{ "resources": {...}, "boxes_packed": <int> }` |
| `clear` | Empties the pallet, the scene, and the record | `{ "cleared": true }` |
| `pick` | Picks the next box off the pick station | `{ "picked": true }` |
| `place` | Picks the next box and places it in the next slot | `{ "slot": <int> }` |
| `pack` | Packs the whole pattern, from empty | `{ "placed": <int> }` |
| `autopack` | Places while there is room and swaps full trays, up to `max_boxes_to_pack` | `{ "Number Packed": <int>, "Max Boxes": <int> }` |

`autopack` accepts an optional `max_boxes_to_pack`. When it is omitted, the limit is one full pallet (`columns × rows × layers`). A value that cannot be converted to an integer answers `{ "error": "max_boxes_to_pack must be a number" }`.

An unrecognized verb answers `{ "error": "unknown command: <verb>" }`.

### Examples

Pack one pallet:

```json
{
  "command": "pack"
}
```

Autopack with a box limit:

```json
{
  "command": "autopack",
  "max_boxes_to_pack": 8
}
```

## Build and run

Requires Python 3.10 or newer, `pip`, and `virtualenv`.

Install dependencies into a local virtualenv:

```sh
./setup.sh
```

Build a standalone executable and the upload archive:

```sh
./build.sh
```

`setup.sh` creates `venv/` and installs `requirements.txt` (`viam-sdk` and `typing-extensions`). `build.sh` installs PyInstaller into that virtualenv, builds `dist/main`, and packages `meta.json` with the binary as `dist/archive.tar.gz`.

To run the built module on a machine, add a local module whose `executable_path` points at `dist/main` (or at the archive):

```json
{
  "type": "local",
  "name": "palletizer-102",
  "executable_path": "/absolute/path/to/palletizer-102/dist/main"
}
```

Then add the service configuration above. `viam-server` starts the module from that executable.

## Built for Viam 102

Mekaeel Khan, a first-year computer science student at the University of Cincinnati, built this module for Viam 102: Modules and Control Logic.
