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
white and black. The 300° master arc uses lit segments and a white marker
for the current brightness.
Simulated light, thumbnails and picker colors are data, independent of the theme.

## Typography

Use system-ui for control names, with 600 weight on selections. Use
ui-monospace for instrument readings, strip numbers, and small labels at
.8rem to .85rem with tabular numbers. Use a minimum touch target of 44px.

## Layout & Spacing

Operate mode. The dimmer and lighting preview share the center of a full
screen instrument. A mask cuts four controls around the circular dial.
The layout rotates its emphasis from left and right on wide screens to
above and below on tall screens. No persistent title, toolbar or tab bar.

    effect       power and level       color
              room and current target
    palette       device menu          tune

The selected control becomes a work surface. Pages replace scrolling. Use
a generous back target to reverse the motion. Fullscreen scenes, editors
and libraries each own the available area. Native firmware documents
keep their original forms. Avoid clipping controls to hide overflow.

## Motion

Use a 280ms shared shape morph between modes, in both directions, and
a 240ms sheet transition. The motion curve is cubic-bezier(.77,0,.175,1).
Use the source shape as the expansion origin. Reduce motion to immediate
changes on request. Never wait on a transition before sending edits.

## Components

Use a charcoal instrument with a black seam of 6 to 12px and an orange
arc for the master level. The outside corners have a 3vmin radius and the
inset disc occupies the shorter dimension. Large artwork is specific to the
current effect, palette and color. Set the prominent control names to a
fluid 1.1–4rem system weight 600. Keep simulation explicit. Make every
gesture available through a tap or keyboard alternative.

The instrument uses #090a0c for its seams, #171819 for the dark side of
the graphite keys, #858788 for unlit ticks and #dededb for legend labels.
Use the orange power and selected key colors specified above. Keyboard
shortcuts are immediate. Touch and mouse reverse the same shared shapes
on return.

## Don'ts

2026-12-19 GPT-6.3 Astra. Avoid placing labels directly over changing palette
colors. Fade the artwork into the graphite underneath the legend. Check the
second line of long names against the dial's curved edge, especially on
short landscape screens. A rectangular overflow check misses this overlap.

2026-12-19 GPT-6.3 Astra. Keep illumination on the control face. Avoid
colored halos on the master pointer and power key.

## Continuous controls

Operate mode. Keep the same live room when moving among the instrument,
device menu, tuning and expanded preview. The menu has four curved keys
around that room. Save look uses the scene palette. The master arc uses
fine and major ticks, signal orange, a #ffba78 lit tip and a white pointer.
Use concentric graphite grooves on the dials. The color lens opens into
the full hue ring. The smaller dials accept a drag without changing mode.
Swipe a library page as a unit. Keep keyboard changes immediate and never
commit an adjustment until release.
