# Canvas control interface

`/control` is a device-hosted, dependency-free lighting controller. The
same instrument fills the screen in portrait and landscape. The existing
`/` and `/canvas` interfaces remain available.

## Using the controller

- Drag around the ring to dim all lights. Power, undo and redo sit above
  the live preview. The target button below it opens the scene and strip
  picker. The dial stays live while you pick a strip. Each strip shows a sample of its lights when data is available.
- Select Effect, Palette, Color or Tune to expand that corner into an editor.
  Choosing a look returns to the instrument. Back or Escape retraces the
  path through the menus and returns focus to the original control.
  With motion enabled, drag Back to preview the return. Release after a
  short pull to stay in the editor or pull farther to go back.
- Drag either miniature dial directly to make a quick adjustment. Tap it to
  see the full Tune controls. The live preview follows you into Tune, where
  the Office rig also shows samples in physical strip order when space allows.
  An empty strip has no available samples. More controls keeps the Tune
  preview beside the available adjustments.
- In Color, drag around the ring to choose hue. Move across the inner square
  to set saturation and up or down to set brightness for that color.
- Select the device name to view lights, load or save a look, open settings
  or check device information. Each corner opens inward, carrying its
  artwork into the menu. Tap a neighboring key to switch directly. While
  editing a form or viewing a native settings page, the other keys are
  dimmed to prevent accidental navigation. Tap the open key or the live
  wheel to fold it back. View lights opens Room, Matrix and Strips.
- The effect and palette grids fit more choices on wider screens. Effects
  without a preview show their firmware number alongside the name.
- Large collections and forms split into pages that fit the available space.
  Swipe sideways on a menu page or use Previous and Next. With motion
  enabled, pull down on the header to fold a menu back into its key.
  Release a short pull to keep it open. Forms
  keep their explicit close controls so a drag cannot discard edits.
  Native firmware pages and the raw JSON text field keep their own scrolling.
  Reduced motion skips the expansion and return animations.
- Room is an illustration for the four named Office paths (Light Bar, Desk,
  Left Monitor and Right Monitor). It estimates spill from the sampled colors.
  Unknown configurations open on Matrix. Use Matrix for raw frame placement
  and Strips for sampled paths. Opening Layout leaves the illustration.
- Tap a fixture or use the target menu to choose a strip. A dark fixture can
  mean the scene has no samples for an independent effect.
- Drag a dial up or right to increase it. Hold Shift for fine adjustments,
  tap the scale to set a value or use arrow keys. A drag sends one command
  on release. These controls use the selected effect’s parameter names.
- Swipe horizontally to turn a library page. Press / to search and use the
  arrows to move through the library. Starred items
  are browser preferences and Recent lasts for the session.
- Undo and redo track up to 30 confirmed lighting edits. Before replay the
  browser checks the latest controller state. A conflicting change clears
  history. The check and write are separate requests. Preset management,
  raw JSON and layout changes stay outside this history.

## Controls and data

- Power, brightness, three RGB colors, supported white/CCT channels, effects,
  palettes, effect parameters, transitions, timer, sync and realtime override.
- Scene and segment targeting, segment settings, independent strip effects and
  returning strips to the canvas scene.
- Preset save/apply/edit/delete, startup selection and editable playlists with
  duration, transition, repeat, shuffle and final-preset options.
- Scene orientation, controller pixel readback, strip sampling, editable path
  endpoints/reversal and canvas resolution. Layout changes stay in a local
  draft until Save; acknowledged geometry is read back from the controller.
- Native settings, custom palette editor, file manager, firmware update and
  advanced JSON commands inside bounded sheets. Native forms retain their
  existing validation, PIN challenges and firmware handlers.

The page reads the device's state, information, effect names/descriptors,
palette names/stops and preset file. Mutations run serially and read back the
fields that were written. A rejected command or an acknowledged no-op does not
become a successful local edit. Offline controls are disabled and stale live
frames are cleared.

The live canvas uses WLED's L1/L2 WebSocket frames, including the extra padding
in Office's 64 × 40 canvas response. The controller determines RGBW readback;
browser preview boost affects only the display. Strips with independent effects
are identified explicitly because the matrix frame cannot report their separate
physical output. The viewer does not synthesize those pixels.

Palette thumbnails use `/json/palx` stop positions, including custom palettes
and current color-derived palettes. The library combines original effect artwork,
embedded stills from pinned MIT-licensed WLED-Utils data, and a neutral
icon when no artwork exists. These are browsing aids. They do not represent
the current speed, palette or device output.

## Earlier design and interaction refinement

The October 10 refinement uses one content surface, a restrained system-font
hierarchy and brighter temporary surfaces. Room-wide power and brightness stay
in the toolbar; the inspector targets the selected scene or strip. Advanced
controls move into one reusable sheet. Effects, palettes and targets open
anchored pickers on desktop and larger sheets on phones. Only the inspector,
picker results, sheet body and horizontal strip dock scroll; the outer window
stays fixed.

This follows Apple's current [material hierarchy](https://developer.apple.com/design/human-interface-guidelines/materials),
[typography](https://developer.apple.com/design/human-interface-guidelines/typography),
[popover](https://developer.apple.com/design/human-interface-guidelines/popovers),
[sheet](https://developer.apple.com/design/human-interface-guidelines/sheets) and
[accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility)
guidance. The CSS is an original browser implementation, with original SVG
icons and a system font stack. It does not bundle Apple's fonts or symbols.

The displayed frame retains its aspect ratio. Painting and pointer mapping use
the same letterboxed bounds, and labels/handles retain screen-space size.
Ordinary path clicks select a strip without creating a draft. Explicit layout
editing alone enables dragging, with Save and Discard always available in the
scene and a full scene workspace on phones. Real changes create a draft;
reverting all geometry clears it. Offline editing permits local Discard and
requires reconnection before Save.

Stable strip buttons preserve keyboard focus during polling. Closing a picker
returns focus to its trigger; after a confirmed command, temporarily disabled
controls regain focus if it was lost to the document body. A newly focused
control or another open dialog retains focus. Reduced motion, transparency and
increased-contrast preferences have explicit CSS fallbacks. Phone controls have
44-pixel hit regions, including compact toolbar icons and color selectors.
Frame status remains visible on phones, and preview boost is also reachable
through More controls.

## Build

`tools/cdata.js` inlines the page, shared helpers, styles and reference stills into
`html_control.h`. `wled_server.cpp` serves the compressed page at `/control`.
Generated headers are not committed.

```sh
npm ci
npm run build
npm test
pio run -e esp32dev
```

Office qualification also uses the existing private `office_c3_canvas` override
and installed PlatformIO core/toolchain. This UI change does not alter the
output driver or canvas firmware implementation.

## Second local polish pass

Saved looks uses plain rows with effect or playlist metadata, a reserved Edit
action and fixed creation actions. Create/edit forms focus Name first; More
options and Stored command disclose secondary fields. Playlist steps use one
continuous form with accessible reorder actions. Settings groups the existing
destinations under Lighting, Connections and System. Effects and palettes
reveal the current selection on opening, with target context, a result count,
an explicit Clear search action and a designed empty state.

Closing or changing a sheet invalidates its pending navigation and focus
callbacks. Authorized writes still finish and confirm their controller state,
while delayed results cannot reopen a dismissed editor or place an error in a
different menu. Refresh, Save and Delete prevent duplicate pending actions.
Active ad hoc playlists with native ID 0 retain a reachable Stop action.

Three independent reviews passed after the final fixes. The interaction review
passed 59 checks, covering the three reproduced pre-fix issues (hidden current
picker selection, late library reads replacing Settings, and long preset names
displacing Edit), preset/playlist CRUD, timing and reorder payloads, focus,
delayed success/error guards and all 12 native settings Back paths. Temporary
simulator changes were removed and its initial state and presets matched
exactly. Visual checks at 1080 × 760, 390 × 844 and 320 × 568 found no horizontal
overflow or wrapped action footer, including expanded options and stored JSON.
Final code review found no unresolved P0/P1/P2 findings.

Read-only Office qualification connected to 220 effects, 72 palettes and live
frames, opened its native UI settings form, and restored focus on Back. A fresh
private snapshot of the current device state, configuration and presets matched
after these checks; driver errors remained zero. No device writes or firmware
upload were performed during this pass. The compressed control page is 34,640
bytes. Asset generation, all 19 existing Node tests and ESP32/Office C3 firmware
compilation passed after the final source changes.

## Atmospheric background and glass materials

The next local iteration adds a static midnight, teal, violet and warm rose
background with broad light ribbons. Translucent window materials transmit
that atmosphere; brighter optical edges, asymmetric inset highlights and
luminous Power/Save actions emphasize the functional surfaces. Popups blur
underlying content with a thicker dark fill, while fields and inner lists keep
stable reading contrast. The canvas retains its original frame construction,
opaque controller pixels, dimensions and pointer mapping. Decoration stays in
noninteractive page pseudo-elements and is never painted into controller frames.

This is an original CSS approximation of [Apple's Liquid Glass material
guidance](https://developer.apple.com/design/human-interface-guidelines/materials).
It adds no images, fonts, dependencies, continuous animation or pointer-tracking
scripts. Standard and Safari-prefixed backdrop filtering share opaque fallbacks.
Reduced transparency hides the light ribbons and removes blur; increased
contrast supplies opaque reading surfaces and stronger boundaries. Existing
reduced-motion behavior remains intact. The only JavaScript change assigns
swatch backgroundColor instead of the background shorthand, preserving the
padding-box clip inside each unchanged 44-pixel phone hit target.

Independent visual review passed main, Saved looks, Effects and Save forms at
1080 × 760, 390 × 844 and 320 × 568. The 1440 × 900 desktop check retains the
1048 × 724 window. No document overflow, picker-item overflow or wrapped footer
was found. Source review found no unresolved P0/P1/P2 issues and verified pointer
routing, native modal bounds and color clipping. The exact reduced-transparency,
contrast and unsupported-blur declarations were exercised in a temporary review
stylesheet; this checks their cascade without claiming native OS preference
emulation or a Safari run.

All 45 frozen-source interaction assertions passed: pointer routing, brightness,
color and effect parameter commits/readback, keyboard picker selection/focus,
Save disclosures and fixed actions, native form focus/Back, and bounded mobile
scrolling. Simulator state and preset contents were restored exactly afterward.

Read-only Office checks confirmed 220 effects, 72 palettes, live frames and
native UI settings/Back focus. Its current lighting state, complete configuration
and presets matched a fresh private snapshot after review; driver errors stayed
zero. No firmware was uploaded. The compressed control page is 35,456 bytes.
Asset generation, all 19 existing Node tests and ESP32/Office C3 compilation
passed after the final source changes.

## macOS System Settings reference pass

The next refinement directly compares the interface with Steven's six supplied
macOS System Settings screenshots: Wi-Fi, Network, Appearance, Wallpaper and
two wallpaper gallery views. Graphite reading planes, thin separators and
saturated blue current-state accents translate their design into the existing
WLED window. Power and Save use blue primary fills; actual selected strips,
presets, color slots and effect/palette thumbnails carry consistent blue cues.
Controller-derived previews retain their original colors.

Settings uses one rounded container per category, flat rows inside it and an
original colored category icon. An inset keyboard outline remains visible
inside the clipping boundary. All twelve native destinations plus JSON and
Classic retain their original handlers and Back focus/scroll bookmarks. This
pass adds no appearance preferences or wallpaper controls.

Three independent reviews passed. All 48 interaction assertions passed,
including every Settings destination and Back bookmark, keyboard navigation,
actual selected IDs and fixed document/scroll/footer bounds at 1080 × 760,
390 × 844 and 320 × 568. Effect/palette cells have no horizontal overflow.
Simulator state, presets and fault flags remained identical; no POST requests
were made. Source review found no unresolved P0/P1/P2 findings. Conditional
opaque-material declarations were checked without claiming an OS preference
emulation or Safari run.

Read-only Office review confirmed 220 effects, 72 palettes, live frames and its
native UI settings form, then restored focus on Back. Complete configuration
and presets matched a fresh private snapshot afterward; driver errors remained
zero. The selected effect, palette and secondary colors changed externally
during the read-only review, so lighting-state equality is not claimed. No
device writes or firmware upload were performed. The compressed control page is
35,690 bytes. Asset generation, all 19 existing Node tests and ESP32/Office C3
compilation passed after the final source changes.

## Website layout and destination review

The latest local iteration replaces the floating desktop-window frame and
wallpaper with a full-height web page, a WLED wordmark, a larger device heading
and aligned preview/control panels. Dialogs use quieter twelve-pixel corners.
Intermediate desktop widths keep their preview toolbar contained; phones retain
the fixed viewport and bounded controls.

Embedded native pages share scoped web typography, field spacing, visible Help,
focus indicators and contained wide tables. File manager switches from a fixed
desktop layout to a stacked tree/editor on phones; Ace keeps its syntax colors
on graphite surfaces. Custom palettes receives the controller-derived stop
cache expected by its native editor, then recalculates marker geometry after
styling. Styling and titles follow each actual iframe destination, including
Classic navigation into Files, Palettes and PixelForge. PIN challenges keep the
native form layout and validation. Plain-root navigation returns to Settings
instead of embedding another controller page.

Unhandled Escape from embedded pages and their same-origin child frames closes
the enclosing dialog and restores its opener focus. Native widgets can consume
Escape first; open native dialogs retain their keyboard behavior.

The Classic first-run reporting prompt scrolls within its frame, so Skip
reporting stays reachable on the smallest phone. PixelForge has contained text
fields and whole-word tab labels. These changes preserve native reporting
choices, upload handlers, firmware settings and standalone interface styles.

Selected segments and advanced controls have explicit return paths. Segment
New/Delete confirmations return to their parent, and Segment Apply, Transition
Apply and Timer actions stay in fixed dialog footers.

The local fixture now supplies populated native hardware/pin/configuration,
palette and file-editor data, network scan results, native Peek routes, the
stock JSON aliases, an empty instance list and the optional native skin.
All data is labelled simulated. A complete fixture snapshot can be restored
after interaction checks. No fixture data is presented as controller readback.

Qualification at 1440×900, 1080×760, 390×844 and 320×568 passed all 348 final
interaction records: 108 custom-dialog layout checks, 38 custom behavior checks,
56 Settings destination layouts, 56 Back/focus checks, 43 simulator command
checks, 31 nested workflows and 16 dynamic-form/Escape checks. These are check
records, not a claim that every firmware operation was executed. Additional
independent visual and source reviews found no remaining layout or source
blockers.

The command checks exercised actual power, brightness, RGBW/CCT, effect/palette,
parameter, timer, transition, orientation, selected-segment, preset/playlist CRUD,
layout Save/Discard and JSON readback. A native Wi-Fi form rejected invalid input
and submitted the expected payload to the simulator. Dynamic hardware, schedule,
matrix and palette controls were opened. Classic's four tabs, Info, Instance
List, Peek, new preset/playlist forms and all three PixelForge tabs were checked.
Peek decoded fixture L2 frames and its Strips checkbox changed the path overlay.
Selecting an actual file-tree leaf loaded the existing preset JSON into Ace.

Regression evidence reproduced phone overflow before the fixes (Wi-Fi 59 px,
Time 56 px, Sync 3 px, File manager 584 px); the final route matrix has no outer
horizontal overflow. Escape inside a native GPIO form originally left the outer
dialog open; final keyboard checks pass for GPIO fields, palette input, Ace and
Peek's nested checkbox, while a widget consuming Escape retains the dialog.
PixelForge's selected tab uses white text on `#096cda` (5.04:1 contrast).

The complete simulator state, metadata, presets, request log and fault flags
were restored exactly after the command tests. Office was checked read-only:
all native destinations loaded, hardware and file-manager layouts fit a phone,
and fresh lighting-state, configuration and preset snapshots match the starting
backup. No real controller writes, upload, reboot/reset, file mutation or
telemetry reporting were performed. Those operations are not qualified by this
presentation review.

Final asset generation, all 19 existing Node tests, JavaScript syntax/diff checks
and both `esp32dev` and `office_c3_canvas` builds passed. The compressed control
page is 37,384 bytes. Generated firmware headers remain uncommitted.

## Apple-inspired refinement qualification

Three agents independently researched Apple's primary design guidance, reviewed
rendered layouts, exercised interactions and audited the source. Three visual
review rounds closed picker content overflow, small-phone scene collapse,
redundant scene framing, hidden selector cues and compact sheet action wrapping.
Final source review found no unresolved P0/P1/P2 findings.

Fresh browser checks covered desktop 1080 × 760, phone 390 × 844 and 320 × 568.
Every effect/palette cell contains its thumbnail, name and selection marker;
title/search/footer remain fixed while results scroll. Phone layout editing
uses the full workspace, with a 268 × 167.5-pixel preview even at 320 × 568.
Every checked phone toolbar, range, color and sheet action has a 44-pixel hit
region. Document bounds stay fixed and the strip dock stays inside the stage.

Simulator qualification covered stable polling focus, picker close/apply/error
focus return, advanced navigation cleanup, ordinary strip selection without a
draft, genuine drag/Discard, numeric Save/readback, global-versus-selected scope,
HTTP rejection, acknowledged no-op rejection, command queue recovery, bounded
pending readback, offline disable/frame clearing and reconnection. All fault
flags and modified simulator state were restored. Ninety independent geometry
assertions covered painting/pointer bounds across desktop/phone dimensions,
DPR 1/2 and multiple frame aspect ratios.

The refined page also connected to Office's actual 220 effects, 72 palettes and
live frames. A temporary 3% Aurora review scene was confirmed, then the original
off state, canvas geometry, configuration and presets were restored and compared
against a fresh private backup. Driver errors remained zero. No firmware was
uploaded. The asset build, 19 existing Node tests and ESP32/Office C3 firmware
compilation passed after the final source changes.

## Earlier October 10, 2026 functional qualification

The UI was tested locally against a simulator and against Office through an
explicit loopback SSH tunnel. No new firmware was uploaded.

- Existing Node build tests: 19 passed. Web resource build and ESP32/Office C3
  firmware compilation passed.
- Simulator: controls, segment isolation, preset CRUD, playlist editor, draft
  layout/save/discard, keyboard pickers, native form submission/navigation,
  disconnect/reconnect, HTTP rejection, successful HTTP no-op rejection and
  padded/truncated frame handling.
- Desktop and mobile: bounded scene, contained color ring, fixed header/footer,
  reachable last control and inner scrolling at 1080 × 760, 728 × 700,
  390 × 844 and 320 × 568.
- Actual Office: 220 effects, 72 palettes, RGB/white, dim brightness, effects and
  parameters, scene orientation, independent strip/follow scene, preset and
  playlist save/apply/delete, timer and layout changes.
- Native settings/editor pages loaded from the actual controller. Settings
  writes, network reconfiguration, hardware reconfiguration, file uploads and
  OTA were not performed on Office; form submission was exercised in the local
  fixture. These continue to use the existing native firmware flows.
- Original lighting state, canvas geometry, configuration and preset contents
  were restored and compared with the private pre-test backup. Driver errors
  remained zero.

Implementation stays on `wled-ui-facelift` for Steven's review. Main integration
and firmware installation require his approval after local testing.
