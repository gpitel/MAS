# MAS-RFC 0026 — Termination and installation of a wound coil

- **Status:** Draft (gpitel fork, pre-release 3.2.0-gpitel.1; not yet proposed upstream)
- **Type:** Additive (new optional fields on `coil` and on `coil.json#/$defs/connection`)
- **Author:** Grant Pitel (drafted 2026-12-20)
- **Created:** 2026-12-20
- **Depends on:** PEAS `connectionType: junction` (PEAS 49266a5 or later), RFC 0012 (terminal
  details on `connection`), RFC 0013 (lead-to-pin assignment)

## Summary

A coil's `connections` say which terminal each winding end lands on. They do not say what a
winding shop needs to terminate and install the coil: the order the ends are terminated in, where
along the coil each lead leaves, the name of a lead that lands on no bobbin pin, which ends are
left open on purpose, which ends are joined by a jumper wire, and which way up each coil goes onto
the core. This RFC adds six optional fields for those facts:

| Field | Where | What it states |
|---|---|---|
| `benchSequence` | `connection` | Bench order of termination, 1 first. |
| `exitPosition` | `connection` | Where along the flange the lead leaves: `side` and `level` on a bare tube, `afterPin` on a pinned bobbin. |
| `terminalTag` | `connection` | Shop name of a lead or shield node on a bobbin with no such pin. |
| `unterminated` | `connection` | This winding end is not connected, on purpose. |
| `jumpers[]` | `coil` | Jumper wires, each joining two winding ends, given as `{winding, end}` pairs. |
| `installation[]` | `coil` | One entry per bobbin: `flipped` (goes onto the core turned over from how it was wound) and `windingSense` (clockwise or counter-clockwise, seen from the pin side as wound). |

## Motivation

A termination drawing and a bench list are made from these facts, and today a MAS file holds none
of them, so a tool that draws them keeps a second file beside the MAS one. Each field below was
needed to rebuild a real drawing from MAS alone:

- **Order.** A bench list terminates the ends one at a time, in an order chosen so that a lead is
  not trapped under a later one. `connections` is an array per winding, so its order says nothing
  across windings.
- **Exit position.** On a bare tube (no pins), the drawing must say at which end of the coil, and
  how far up the build, each lead leaves. On a pinned bobbin, it must say between which pins the
  lead comes out of the winding. `exit` (`radial` or `axial`, RFC 0012) says the path, not the
  place.
- **Lead names.** A flying lead or a shield foil's lead is named by the shop ("3", "S"), and that
  name is printed on the drawing. Writing it in `pinName` is wrong: the engine looks a `pinName` up
  on the bobbin and refuses one the bobbin lacks.
- **Open ends.** An end left unconnected on purpose (an unused tap, a spare winding) differs from an
  end whose connection is not yet stated. Without a flag the two cannot be told apart.
- **Jumpers.** A jumper is a wire, added at termination, that joins two winding ends (for example
  two halves of a winding wound on different bobbins). It is not a `junction`: a junction is a
  splice inside the part with no wire of its own. A jumper names two ends; it has no terminal.
- **Installation.** On a core with one coil per leg, the coils are often wound the same way and
  one is turned over as it goes onto the core, so that both coils' ends meet at the same end. The
  winding sense, seen from the pin side, decides the polarity marks. MAS has no field for either.

## Proposed change

On `coil.json#/$defs/connection`:

```json
"benchSequence": {"type": "integer", "minimum": 1},
"exitPosition": {"title": "exitPosition", "type": "object", "additionalProperties": false,
  "properties": {
    "side": {"$ref": "#/$defs/coilSide"},
    "level": {"type": "integer", "minimum": 1, "maximum": 5},
    "afterPin": {"type": "number"}}},
"terminalTag": {"type": "string"},
"unterminated": {"type": "boolean", "default": false}
```

On `coil.json` (the coil):

```json
"jumpers": {"type": "array", "items": {"title": "jumper", "type": "object",
  "additionalProperties": false, "required": ["ends"], "properties": {
    "ends": {"type": "array", "minItems": 2, "maxItems": 2, "items": {"title": "jumperEnd",
      "type": "object", "additionalProperties": false, "required": ["winding", "end"],
      "properties": {"winding": {"type": "string"},
                     "end": {"title": "jumperWindingEnd", "enum": ["start", "finish"]}}}}}}},
"installation": {"type": "array", "items": {"title": "installation", "type": "object",
  "additionalProperties": false, "properties": {
    "flipped": {"type": "boolean", "default": false},
    "windingSense": {"$ref": "#/$defs/turnOrientation"}}}}
```

Two shared definitions in `coil.json#/$defs`, so that generated code has one type for each:

- `coilSide` (`left`, `right`): the end of the coil as wound on the winder. `exitPosition.side`
  uses it (and `constructionStep.startSide`, outside this RFC).
- `turnOrientation` (`clockwise`, `counterClockwise`): the enum of `turn.orientation`, moved to
  `$defs` with the same title, so the generated `TurnOrientation` keeps its name.
  `installation.windingSense` reuses it.

Rules:

- `exitPosition` gives `side` and `level` on a bare tube, or `afterPin` on a pinned bobbin.
  `level` is one of five positions along the flange, 1 the lowest and 5 the highest, as a
  five-zone exit legend draws them; zone "5L" is side left, level 5. `afterPin` 10.5 is between
  pins 10 and 11. Absent means not stated.
- `terminalTag` is never a pin name, and the engine does not read it. A connection with a
  `terminalTag` and no `type` is a shield's lead.
- `unterminated` is not used for a shield foil's free end: a shield is connected at one end only
  by design, and its other end carries only `end` (and `benchSequence`).
- `jumpers[].ends[].winding` is the winding's `name`, as in `functionalDescription`.
- `installation[i]` belongs to `coil.bobbin[i]`; a scalar bobbin is entry 0. Absent means
  installed as wound, with the sense unknown.

## Compatibility

- Additive: every MAS document that validated before still validates. Every new object is closed.
- Generated types: `TurnOrientation` keeps its name and values. New types are named by their
  titles (`ExitPosition`, `CoilSide`, `Jumper`, `JumperEnd`, `JumperWindingEnd`, `Installation`);
  none is named by position.
- Engines: none of the six fields changes a calculation. MKF reads `connection.end`, `exit`,
  `length`, `pinName` and `type`, and keeps reading them as before.

## Alternatives considered

- **One `coil.fabrication` object holding all six.** Fewer top-level keys, but the four connection
  fields describe one connection each and belong beside its `pinName` and `exit`.
- **`pinName` for lead names.** Refused by the engine's pin lookup on a bobbin without that pin,
  and it would make a lead look like a pin.
- **A splice (`junction`) for a jumper.** A junction has no wire and no length; a jumper is a wire
  added at termination, and the bench list must show it.
- **Install flip on the bobbin record.** The record is a catalogue part; the flip belongs to one
  design's assembly, so it lives on the coil.

## Open questions for the Working Group

- Should `exitPosition.level` allow more than five levels?
- Should `windingSense` move to the winding, for coils whose windings are wound opposite ways on
  one bobbin?
