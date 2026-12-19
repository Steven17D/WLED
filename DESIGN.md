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
compare with the preview. Use one uninterrupted work surface and a separate control rail.
A quiet dot grid frames the lights without changing the pixels. Match the four strip indicators to the canvas paths.
Keep the target visible when the controls scroll.

## Colors

The lilac focus ring matches the primary action. Use #81828f for inactive
slider rails and swatch outlines, #51457d for a selected strip and #d5d5dd
for secondary text. Separators use #ffffff16 and grid points use #ffffff19.
The scene supplies the strip colors. Effect thumbnails are reference images.

## Typography

Use the existing platform font stack, compact labels, and tabular LED counts.
Give device and target names priority over metadata.

## Layout & Spacing

Keep the header and preview fixed. Use the available preview width to choose
between one row of four strips and two rows of two. Use 44px touch controls.
The inspector should start with the scene choices even at narrow widths.

    device               brightness   power   presets   settings
    scene / strips    paths    layout | target
    LED frame                         | effect    palette
                                      | color     channels
    named strip controls              | parameters
    preview status                    | command status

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
