---
version: alpha
name: WLED Canvas
description: Lighting controls for people adjusting an entire scene or a single LED strip.
colors:
  background: "#101112"
  on-background: "#f8f7f4"
  muted: "#bcbdbd"
  primary: "#ff8151"
  on-primary: "#20130d"
  surface: "#212324"
typography:
  display:
    fontFamily: system-ui
    fontSize: 1.35rem
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  headline:
    fontFamily: system-ui
    fontSize: 1.25rem
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: -0.02em
  body:
    fontFamily: system-ui
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  label:
    fontFamily: system-ui
    fontSize: 0.85rem
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0em
rounded:
  control: 10px
  container: 14px
  sheet: 12px
  thumbnail: 7px
  picker: 8px
  sample: 4px
  key: 6px
  row: 8px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-background}"
  inspector:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-background}"
  secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
  active:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
---
# WLED Canvas control page

## Overview

Operate mode. Model the control surface on a physical lighting desk. Put
the output first. A spatial view of the Office rig shows where the lights
land, while the Matrix and Strips views preserve the underlying readings.
Generic strips and matrix controllers open on their actual canvas.
The room is an illustration computed locally from four paths. Never infer
light from a strip which has its own independent effect.

## Colors

Use a charcoal case, milled graphite controls and one signal orange accent.
Use #858788 for rails, #63331f for selected keys, #dededb for secondary
labels, #ffffff16 for seams and #ffffff19 for the matrix grid.
The stage uses #090a0c and the library #171819. Key faces shade from
#36383a to #26282a, the case from #2a2c2e to #1b1c1e. Knobs grade from
#505357 through #303235 to #202022 over #17181a. Power ranges from
#ff9268 to #f56b39. Light and shadow on hardware edges use translucent
white and black. Use a 2px track radius and 3px thumb radius on the master
fader. Segmented meters show sample positions. The logo echoes the meter.
Simulated light, thumbnails and picker colors are data, independent of the theme.

## Typography

Use system-ui for control names, with 600 weight on selections. Use
ui-monospace for instrument readings, strip numbers, and small labels at
.8rem to .85rem with tabular numbers. Set the WLED mark in tight bold italic
type at 1.35rem. Minimum target size for touch is 44px.

## Layout & Spacing

    WLED   Office          master dimmer    power      save  presets  setup
    Room   Matrix   Strips              Layout    |  Effects     Palettes
                    illuminated rig               |  search and filters
    four selectable output meters                 |  reference artwork
    target                            undo redo   |  and favorites
    effect / palette    dials     color mixer     |  results count

On phones the instrument sits below the rig, with four thumb destinations
along the bottom. On short screens the two halves sit side by side.
Use 4, 8, 12, 16, 20, 24 and 32px spacing steps. Keep dialog actions visible.

## Elevation & Depth

Use recessed tracks, thin highlights and directional shadows on keys.
Knobs have a raised knurled edge, calibrated sweep and a single pointer.
The room is the only illustration. Its light changes with the scene.

## Shapes

Use 4px strip meters, 6px key corners, 8px controls, 10px thumbnails,
12px dialogs and circles on dials. Split adjacent sections with seams.

## Components

Use existing icon symbols, native range inputs for keyboard interaction
and one shared library. Keep strip selection accessible by name. Preserve
the layout editor, device capabilities, disabled states and status readback.

## Do's and Don'ts

Keep simulation explicit. Preserve every hardware ID. Avoid fetching assets
at runtime. Avoid automatic focus on phone search and tabbing through the
entire library. Keep the live readings available when viewing a room.

2026-12-19 GPT-6.3 Astra. Avoid using one icon for layout editing and expanding the mixer.
