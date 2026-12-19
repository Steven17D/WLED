---
version: alpha
name: WLED Canvas
description: Lighting controls for people adjusting an entire scene or a single LED strip.
colors:
  background: "#101116"
  on-background: "#f5f5f7"
  muted: "#b7b7c2"
  primary: "#c1b4ff"
  on-primary: "#18132c"
  surface: "#1a1b23"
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

Operate mode. Keep the LED frame dominant so changes in the room are easy to
compare with the preview. Use a persistent library, a central stage and a mixer. On compact screens, keep the stage visible above a switchable editor.
A quiet dot grid frames the lights without changing the pixels. Match the four strip indicators to the canvas paths.
Keep the target visible when the controls scroll.

## Colors

The lilac focus ring matches the primary action. Use #81828f for inactive
slider rails and swatch outlines, #51457d for a selected strip and #d5d5dd
for secondary text. Separators use #ffffff16 and grid points use #ffffff19.
The scene supplies the strip colors. Effect thumbnails are reference images.

## Typography

Use the existing platform font stack, compact labels, and tabular LED counts.
Give device and target names priority over metadata. Library names, tab
titles, search and selection titles use the 1rem body scale. Use 600 weight
for the active target and section titles. Filters and counts use the .85rem
label scale. Short landscape screens use .8rem tool names to fit four equal
touch targets. Use the 6px key radius for shortcut hints and library artwork.

## Layout & Spacing

Keep the header and preview fixed. Use the available preview width to choose
between one row of four strips and two rows of two. Use 44px touch controls.
The inspector starts with the selected look. Controls follow the effect on
small screens. Put four destinations within thumb reach. When space is tight
let the mixer expand over the stage. Use the same library at every size.
Reference thumbnails describe effects, while the mixer shows the selected
RGB channels. The simulator approximates the scene and identifies itself.

    device                 brightness    power     save    presets    settings
    effects / palettes   | scene / strips    layout | target     undo   redo
    search and filters   | preview                  | look and color mixer
    selectable rows      | numbered strips          | channels and parameters
    starred and recent   | simulated or live status | confirmation and errors

    compact editor     Tune     Color     Effects     Palettes

Use the lilac accent on the selected tab, the selection background at low
opacity on the playing row, and visible stars on saved browser favorites.
Use 44px controls on touch screens. Color axes use the HSV color model.
The mixer handle has a white outline over the selected color and a dark
edge for contrast. The library uses 6px thumbnail corners and 8px row corners.

## Elevation & Depth

Use thin lines between groups. Use system-ui for the device name and all controls. Reserve raised surfaces for temporary pickers.

## Shapes

Use 10px control radii, a 14px frame, 12px dialogs and numbered strip markers.
Use 7px thumbnails in the inspector and 8px thumbnails in the picker. Compact
landscape thumbnails share the 4px radius of the strip samples.

## Components

Use the built-in icon sprite, hardware capabilities, and existing focus,
disabled, loading, error and reduced-motion states. Preserve keyboard order.

## Do's and Don'ts

Keep the simulator label visible. Show sampled path colors only when fresh scene data exists. Avoid obscuring the lighting frame with
decorative graphics. Do not imply that simulated pixels represent an effect.
Avoid focusing search automatically when a phone picker opens.
Avoid wrapping the preview and its segmented controls in another rounded card.
Avoid making every action in a long results list a separate Tab stop.
