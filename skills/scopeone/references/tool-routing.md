# ScopeOne tool routing

Use `capabilities` and the live MCP schemas as the complete API reference. This
file records workflow choices that are easy to get wrong; it does not duplicate
the full tool catalog.

## Contents

- [Start every runtime task](#start-every-runtime-task)
- [Route compound requests efficiently](#route-compound-requests-efficiently)
- [Configuration and preview](#configuration-and-preview)
- [Hardware control](#hardware-control)
- [Focus, exposure, calibration, and drift](#focus-exposure-calibration-and-drift)
- [Layers and markups](#layers-and-markups)
- [Processing and frames](#processing-and-frames)
- [Acquisition and persistence](#acquisition-and-persistence)
- [Events](#events)
- [Halt, light budget, and watchdog](#halt-light-budget-and-watchdog)
- [Recordings in Python and napari](#recordings-in-python-and-napari)
- [Failure routing](#failure-routing)

## Start every runtime task

1. Take the IDs you need from `state_snapshot`: configuration, camera, device,
   layer, markup, experiment, and session. Use `status` for progress.
2. Check `apiAccess`, `haltReason`, `lightBudgetS`, and `watchdogS` in `status`
   before planning. `calibrate_stage`, loading a configuration, the processing
   pipeline, and triggers need `configure` access.
3. One connection answers one call at a time. A call that blocks, such as
   `record` or `autofocus`, also blocks status, cancel, and halt from you.

## Route compound requests efficiently

- Resolve identifiers once for a planned sequence. Refresh only after an operation
  invalidates them or a call reports stale state.
- Use an operation's returned applied value as its readback when available.
- Execute dependent operations in order and stop at the first failure.
- For “load this cfg, use half ROI, preview, then auto levels,” use
  `load_config`, resolve the camera, `set_half_roi`, `start_preview`,
  `list_layers`, and `auto_layer_levels`.

## Configuration and preview

### Load, switch, or unload configuration

1. Resolve an absolute `.cfg` path before calling `load_config`. Do not open the
   desktop file dialog.
2. After loading, use the returned camera IDs, and report devices that failed.
3. Call `set_config` only with a group and preset listed by `config_groups` and
   `configs`, then read `current_config`.
4. Treat `unload_config` as destructive because it stops acquisition and
   invalidates device, camera, preview, and layer identifiers.

### Start or stop preview

1. Select one concrete camera unless the user explicitly requests `All`.
2. Read `state_snapshot.preview.runningCameraIds` for running cameras, or
   `list_layers` when the next action targets an image layer.
3. Do not infer that changing one camera should change every camera.

## Hardware control

### Change a property or exposure

1. Resolve the device with `loaded_devices`; use `device_property_names` or
   `device_properties` to inspect valid properties and metadata.
2. Read the current value with `get_property` or `read_exposure` before deciding
   on a change.
3. Submit property values without display units.
4. Report the applied value rather than only the requested one.
5. When targeting `All`, preserve and report per-camera results.

### Distinguish camera ROI from an ROI markup

- `set_roi`, `set_half_roi`, and `clear_roi` change the camera and future frames.
  Report the returned rectangle when `readBack=true`, and call `get_roi`
  otherwise and after `clear_roi`.
- `create_rect_markup(role="roi")` creates a visual image-space annotation. It
  does not crop the camera or change acquired pixels.
- Never translate one into the other without explicit user intent.

### Move an XY or Z stage

1. Resolve the target with `xy_stage_devices` or `z_stage_devices`. Ask when
   multiple devices make it ambiguous.
2. Read the current position immediately before movement.
3. Move once, then verify with `read_xy_position` or `read_z_position` and report
   the actual result.
4. Do not blindly retry a failed or partially completed movement.

## Focus, exposure, calibration, and drift

Each of these functions runs in Core, starts the preview it needs, and returns
when it ends. `ok` says that it ran, `status.result` whether it worked:

| Function | Use it | Check in the result |
| --- | --- | --- |
| `auto_exposure` | Before focusing a dark or saturated image, and again after | `saturated` and `atMaxExposure` false |
| `autofocus` | When the focus is within `rangeUm` / 2 of the current z | `atEdge` false |
| `calibrate_stage` | Once per camera and objective, in focus, on a sample with structure | `returnErrorPx` well below the shifts |
| `center` | To bring a feature you located to the middle | The feature in a new `snap` |
| `correct_drift` | To return to the field of a reference frame | `residualPx` near 0 |
| `acquire_background` | For a dark frame or flat field, before the experiment | `mean`, `std` |

1. Order: light on, `auto_exposure`, `autofocus`, `auto_exposure`, then
   `calibrate_stage`, then `center` or `correct_drift`. ScopeOne opens only the
   shutter of the Shutter role by itself, for these functions and for every
   picture. Switch any other light on by its preset or property, and off after.
2. `auto_exposure` lets the brightest 0.1 % of the pixels saturate. When those
   matter, check `saturatedPixels` and lower `target`.
3. `atEdge=true` means the peak may lie outside. Run `autofocus` again from the z
   it reached, or with a larger `rangeUm` if the objective has the room. For one
   target, `center` it and give `regionPx`.
4. `calibrate_stage` moves the sample by up to a quarter of the frame and writes
   the result into the loaded cfg file, so tell the user. It lasts across
   restarts. `correct_drift` with `newReference=true` does not move and fails with
   `Calibrate the stage first` when a calibration is missing.
5. `center` takes camera pixels. Returned images are at most 512 pixels on a side,
   so multiply a position read from one by the larger of `width` and `height`
   divided by 512 when that is above 1.
6. `correct_drift` compares with the reference of this camera, which another
   client may have taken. Call it with `newReference=true` at the field to hold,
   then without it after the drift. A shift beyond half the frame, or a changed
   field, exposure, or focus gives a wrong move, which `residualPx` shows.
   `reference=true` means it kept a new reference, as after a ROI change, and did
   not move.
7. None of them runs during an experiment, recording, or mosaic. For focus during
   an experiment use `plan.autofocus` and `plan.autofocusEveryFrames`; correct
   drift between experiments.
8. A call longer than 120 s times out while the function runs on. Follow it in
   `status` under `operation` and end it with `cancel_operation`. Earlier, only
   another connection or the operator can cancel it. A canceled or failed run puts
   the stage or exposure back.

## Layers and markups

### Manage image layers and source alignment

1. Call `list_layers` before using a `layerKey` or `sourceId`; use
   `layer_options` before selecting layouts, colormaps, or blending modes.
2. Display settings and `set_source_display_transform` change only what is shown.
   A `sourceId` is not interchangeable with a `layerKey`.
3. After `move_layer`, refresh `list_layers` because order is positional.
4. Never pass a live camera layer to `remove_static_layer`, and refresh layers and
   markups after it or `clear_static_layers`.

### Adjust display levels

- Call `auto_layer_levels` directly for one-shot levels, without
  `get_layer_histogram` first, and `set_layer_auto_stretch` only when levels
  should follow new frames.

### Manage markups

1. Bind every markup to an existing `layerKey`, and keep the returned markup ID.
2. Use the line role `cross_section` for a persistent visible profile and
   `measurement` for a measurement line.
3. When clearing one layer, always give `clear_markups` its `layerKey`; without it
   all markups go.

### Inspect an image

- Use `get_line_profile` for a one-shot profile; use a cross-section markup when
  the profile should remain visible and follow scene updates.
- Detection, tracking, and measurement belong in Python, on a saved recording.

## Processing and frames

### Configure the processing pipeline

1. Read `processing_modules` and remember whether real-time processing is
   running.
2. Stop real-time processing before changing bit depth, adding or removing
   modules, changing parameters, or resetting accumulated module state.
3. `set_processing_module_parameters` takes the full set, so start from the current
   values.
4. Treat module indexes as positional. Refresh `processing_modules` after every
   add or remove before issuing another index-based operation.
5. Restore real-time processing with `set_realtime_processing` only if it was
   previously running or the user requests it.

### Choose the correct frame source

- Use `snap` for one new picture, and `session_save` to keep it.
- Use `latest_raw_frame` to look at a running preview or experiment.
- Use `layer_frame` for the image of a layer.
- Returned images are stretched in contrast, and a fully saturated one looks
  black. Judge the exposure by `saturatedPixels`, which `session_frame` gives for
  a `snap`.
- To run a retained recording through the processing pipeline, use
  `open_image_window`, `process_image_window`, then `save_image_window`.
- Every connection has a frame memory of its own, which the image tools above do
  not fill. `process_frame_mapping` and `save_frame_mapping` therefore serve
  clients that write pixels, such as the Python client.

## Acquisition and persistence

### Run an experiment or recording

1. Give `start_experiment` only the fields that differ from a new document. Use
   `experiment_document` when the user wants the plan set up in ScopeOne, and
   `validate_experiment` to check a plan without starting it.
2. Before a run, switch the light on and take a `snap` with the exposure of the
   plan. Read its `saturatedPixels` with `session_frame`.
3. `saveDir` and `baseName` in the plan write the frames during the run;
   `streamToDisk=false` keeps them in memory until `session_save`.
4. `load_experiment` replaces the current document, so treat it as destructive.
5. An existing name is not overwritten: ScopeOne adds a number, so report the
   returned path.
6. Follow the run as under [Events](#events), then report errors, dropped frames,
   and output paths from `experiment_status` and `status`.
7. Call `cancel_experiment` or `pause_experiment` only on request.
8. Use `record` only for a short capture, since it blocks the connection.
9. An experiment ID is also its session ID. Save before `session_close`, which
   discards frames that are only in memory.

### Run a Stage Mosaic

1. Read the current XY position. The camera needs a pixel size, from the
   configuration or `calibrate_stage`.
2. Settle rows, columns, step sizes, and whether to return to the start.
3. Call `start_stage_mosaic`, then follow `stage_mosaic_status` until completed,
   canceled, or failed. Call `cancel_stage_mosaic` only on request.

## Events

- `wait_event` sees only events after the call starts. Start the run, read its
  status, and wait only while it is not terminal; after each event or timeout read
  the status again. A short run can end before the wait begins.
- Name the events you need, always with `halted`: `experiment_state` for the end
  of an experiment and its files, `time_point` during it, `trigger_fired` for
  triggers.
- `operation_finished` is for a function that somebody else started or whose call
  timed out; your own call returns the result.
- `property_changed`, `exposure_changed`, `config_group_changed`,
  `pixel_size_changed`, and `image_snapped` also tell what the operator or another
  client did. After one you did not cause, refresh the state before going on.
- `action_log` tells who did what in between.

## Halt, light budget, and watchdog

- After a halt, what starts or moves something is refused until the operator
  resets it in ScopeOne. Report `haltReason`, save what was taken, and wait.
  After the reset read the state again; nothing restarts by itself.
- `lightBudgetS` bounds the exposure of the sample since the configuration was
  loaded. Compare the planned frames times exposure with `lightBudgetS` minus
  `lightExposureS` first, and stop a preview you no longer need: it counts too.
- `watchdogS` halts what you started when no request comes for that long. A
  waiting `wait_event` is no request, so keep `timeout_s` well below it, and do
  not end your turn while a run depends on you. A blocking call is safe. Ask the
  operator who watches a run that outlives the conversation.

## Recordings in Python and napari

```python
from scopeone import open_recording          # pip install "scopeone[xarray]"
stack = open_recording("PATH_FROM_SCOPEONE")  # xarray with axes p, t, c, z, y, x
from napari_scopeone import show              # pip install "napari[all]" napari-scopeone
viewer = show(stack)                          # in a script, then napari.run()
```

- `open_recording` takes the `.ome.tiff`, OME-Zarr, TIFF, or `_metadata.json` path
  and needs no running ScopeOne. Keep the `_metadata.json` beside the images: it
  holds the axes. Only axes the recording has appear; frames are read when used.
- Full scale follows the bit depth of the camera: 4095 for 12 bit in `uint16`.
- For a session still in memory, `session_save` it first, or use
  `RecordingSession(ScopeOne(), sessionId).to_xarray()`.
- The `scopeone` package must be of the same release as ScopeOne.

## Failure routing

- Unknown or stale camera, device, layer, markup, module, experiment, or session:
  refresh `state_snapshot` and the relevant list operation; do not guess IDs.
- File save failed: report the destination and error; do not select another path
  without approval.
- User approval denied: stop without attempting another route.
