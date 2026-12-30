# palletizer-102

Python Viam module that provides a generic service for palletizing. The service picks boxes from a pick station and packs them onto a pallet in a configurable `columns` x `rows` x `layers` pattern. Moves go through the motion service and plan around boxes already on the pallet.

Model: [`khan2mk:palletizer-102:palletizer`](khan2mk_palletizer-102_palletizer.md)

## Features

- Configurable pack pattern: `columns`, `rows`, `layers`, and `box_height_mm`
- `pick`, `place`, `pack`, and `autopack` through `DoCommand`
- Motion planning around boxes already placed on the pallet
- Optional `pallet-empty` and `tray-dock` sensors so `autopack` can swap a full tray

## How it works

The service looks up these resources by name:

| Resource | Role |
| --- | --- |
| `gripper-1` | Gripper the motion service moves |
| `pick-station` | Grasp pose, hover pose, and `take` |
| `pallet` | Pallet pose and thickness |
| `pack-sequencer` | Draws, attaches, and clears boxes in the scene |
| `builtin` | Motion service |
| `pallet-empty` | Optional. Reports `pallet_full` |
| `tray-dock` | Optional. Dispatches a tray and reports `tray_present` |

`pick` reads the hover and grasp poses from the pick station, moves the gripper, grabs the box, and lifts it. `place` picks the next box and sets it in the next slot. `pack` clears the pallet and fills every slot in the pattern. `autopack` keeps placing until `max_boxes_to_pack`. When the pallet is full it clears the tray, and if `tray-dock` is present it waits for the next tray.

## Configuration

| Name | Type | Inclusion | Description |
| --- | --- | --- | --- |
| `columns` | int | Required | Boxes across the pallet. Positive whole number. |
| `rows` | int | Required | Boxes deep. Positive whole number. |
| `layers` | int | Required | Stacked layers. Positive whole number. |
| `box_height_mm` | float | Required | Box height in millimeters. Must be greater than zero. |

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

The machine also needs `gripper-1`, `pick-station`, `pallet`, `pack-sequencer`, and `builtin`.

## DoCommand

Send a JSON object with a `command` key.

| Verb | Does | Answers |
| --- | --- | --- |
| `status` | Reports resolved resources and the packed count | `{ "resources": {...}, "boxes_packed": <int> }` |
| `clear` | Empties the pallet, the scene, and the record | `{ "cleared": true }` |
| `pick` | Picks the next box off the pick station | `{ "picked": true }` |
| `place` | Picks the next box and places it in the next slot | `{ "slot": <int> }` |
| `pack` | Packs the whole pattern, from empty | `{ "placed": <int> }` |
| `autopack` | Places boxes up to `max_boxes_to_pack`, swapping full trays | `{ "Number Packed": <int>, "Max Boxes": <int> }` |

If `max_boxes_to_pack` is omitted, `autopack` uses one full pallet (`columns` x `rows` x `layers`). A value that cannot be converted to an integer answers `{ "error": "max_boxes_to_pack must be a number" }`. An unknown verb answers `{ "error": "unknown command: <verb>" }`.

```json
{
  "command": "pack"
}
```

```json
{
  "command": "autopack",
  "max_boxes_to_pack": 8
}
```

## Build and run

```sh
./setup.sh
./build.sh
```

`setup.sh` creates `venv/` and installs `requirements.txt`. `build.sh` builds `dist/main` and packages `meta.json` with that binary as `dist/archive.tar.gz`.

To run it, add a local module whose `executable_path` points at `dist/main`, then add the service configuration above.

```json
{
  "type": "local",
  "name": "palletizer-102",
  "executable_path": "/absolute/path/to/palletizer-102/dist/main"
}
```

Built for the Viam 102: Modules and Control Logic course.
