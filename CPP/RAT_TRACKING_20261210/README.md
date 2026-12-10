# rattrack — C++ open-field tracking and analysis

`rattrack` is a stand-alone C++17 / OpenCV / Qt replacement for the MATLAB
`RATWALK` toolbox in the parent directory. It tracks a rodent in an open-field
arena from a recorded video **or a live camera**, estimates body pose (heading,
head/nose, tail), classifies posture (locomotion, rearing, grooming,
stretch-attend, crouching, freezing, stationary) and produces the same
behavioural measures as the MATLAB analysers plus several new ones. On a
640x480 recording it runs at roughly 300-500 frames per second on a
laptop-class CPU, so live analysis at camera frame rate leaves plenty of
headroom. It needs no MATLAB licence.

Three programs are built:

* **`RAT_TRACKING`** - the Qt desktop application (same workflow and panels as
  `RAT_TRACKING_GUI.m`),
* **`rattrack`** - a command line tool for scripted / batch use,
* **`rattrack_tests`** - the test suite.

The MATLAB code is untouched and still works on its own; `--legacy` (CLI) or
"legacy (MATLAB)" (GUI) reproduces the MATLAB algorithms.

## Contents

```
cpp/
  CMakeLists.txt          build (library + GUI + CLI + tests)
  gui/                    Qt desktop application (RAT_TRACKING)
  include/rattrack/       public headers of the librattrack library
  src/                    implementation
  apps/rattrack_cli.cpp   the `rattrack` command line tool
  tests/test_main.cpp     unit + end-to-end tests (CTest)
  configs/default.json    all tunable parameters with their defaults
  scripts/                build scripts for Windows (vcpkg) and Linux/macOS
```

## Building

Requirements: CMake >= 3.16, a C++17 compiler, OpenCV >= 4.2 (core, imgproc,
videoio, calib3d), FFmpeg (libavformat, libavcodec, libswscale, libavutil) and
Qt 6 (or 5) Widgets for the GUI. The CLI and library build without Qt.

**Windows: `build.bat`**

This is the route the program is built and released with.

* Visual Studio 2026 (generator "Visual Studio 18 2026", x64) with the workload
  "Desktop development with C++". Its CMake is used if none is on the PATH.
* Qt 6 from the Qt online installer, MSVC 2022 64-bit kit. `build.bat` expects
  `C:\Qt\6.11.1\msvc2022_64`.
* vcpkg in `C:\vcpkg` (`git clone https://github.com/microsoft/vcpkg C:\vcpkg`,
  then `C:\vcpkg\bootstrap-vcpkg.bat`). OpenCV 4.12 and FFmpeg 8.1.1 are not
  installed by hand: they are listed in `vcpkg.json` and built by the first
  configure into `build\vcpkg_installed` (10-30 minutes, once).

If any of these is somewhere else, change the four lines under "Toolchain
locations" at the top of `build.bat`.

| command | does |
|---|---|
| `build.bat` | configure, build, copy the Qt files next to the program, run every test |
| `build.bat build` | configure and build, no tests (after a change to `CMakeLists.txt` or `vcpkg.json`) |
| `build.bat compile` | build only (after a change to a `.cpp` / `.hpp`) |
| `build.bat gui` / `build.bat cli` | build only `RAT_TRACKING.exe` / `rattrack.exe` |
| `build.bat ctest [name]` | the tests, or those whose name matches |
| `build.bat run [video]` | start `build\Release\RAT_TRACKING.exe` |
| `package.bat` | zip the built program with everything it needs: `output\RAT_TRACKING_<yyyymmdd>.zip` |

Add `Debug` to any of them for a debug build. The programs are in
`build\Release`. Every step writes a log to `output\` (`configure.txt`,
`build.txt`, `deploy.txt`, `ctest.txt`, `package.txt`) and one line to
`output\summary.txt`; a finished, clean build reads `configure rc=0`,
`build rc=0`, `deploy rc=0`, `ctest rc=0`.

The zip made by `package.bat` runs on a PC without Visual Studio, Qt or OpenCV:
unzip it and start `RAT_TRACKING.exe`.

**Version, contact and icon of a release**

* The version number is set once, in `CMakeLists.txt` (`project(rattrack VERSION 2.2.0 ...)`;
  keep `version-string` in `vcpkg.json` the same). It appears in **Help > About**, in
  `rattrack --version` and, on Windows, in the details of `RAT_TRACKING.exe`. Run
  `build.bat` (not `build.bat compile`) after changing it, so that CMake configures again.
  Every track file records the version that tracked it, and `_summary.json` repeats it:
  raise the version whenever a change alters what the tracking or an analysis gives, so
  that every result can be traced to the program that made it (2.1.0: behaviour analyses,
  parameters shown per object, version and time of tracking recorded; 2.2.0: anisotropic
  homography pose/skeleton metrics, Viterbi head/tail disambiguation and timeline flip,
  polarity-agnostic light-floor detection, video-free offline `.rttrack` recalculation,
  built-in parametric and non-parametric group statistics, and tidy CSV export).
* The contact name and address shown in **Help > About** are in `gui/AppInfo.hpp`.
* The program icon is drawn in `gui/icons/app_icon.svg` (40 px and larger) and
  `app_icon_small.svg` (up to 32 px). From them come the PNG files in `gui/icons`, built
  into the program through `gui/resources.qrc` (window and task bar), and
  `gui/RAT_TRACKING.ico`, which `gui/RAT_TRACKING.rc.in` attaches to `RAT_TRACKING.exe`.

`scripts\build_windows.ps1` is the earlier route (Visual Studio 2019/2022, Qt
from vcpkg). It predates `build.bat` and `vcpkg.json` and is not kept up to
date.

**Linux (Ubuntu/Debian)**

```sh
sudo apt install build-essential cmake ninja-build libopencv-dev qt6-base-dev pkg-config libavformat-dev libavcodec-dev libswscale-dev
cd cpp && scripts/build_linux_macos.sh
```

**macOS**

```sh
brew install cmake ninja opencv qt ffmpeg pkg-config
cd cpp && scripts/build_linux_macos.sh
```

Binaries end up in `build/` (`RAT_TRACKING` GUI, `rattrack` CLI). The tests
take about a minute and render synthetic recordings, which also verifies that
the video codecs work on your machine.

## The desktop application (RAT_TRACKING)

`MANUAL.html` is the user manual (in the program: **Help > User manual**, or
F1). This section is the short version.

**Layout.** Left: two tabs. **Video** holds the tracking controls, the
parameters and the list of tracked objects. **Objects & analysis** holds, from top to bottom, the list of
analyses with their options, the tracked objects, the groups, and a message
box. Centre: the **video** with the **centroid track** beside it, and under
them two **timelines** (primary and secondary). Right: a **text panel** that
says what the selected analysis plots, how to read it, and lists its values;
under it the column of **result plots**. Every button carries an icon; hover
for a tool tip. Drag the dividers between the three columns to change their
widths; the program starts with the widths it was closed with.

**Tracking (Video tab)**

1. **Load Video...**, set the floor size under *Parameters*, then **Auto
   Initialise** and check the detected floor (blue outline). If the outline is
   wrong, **Manual Initialise** and click the four floor corners.
2. **Auto Contrast** decides whether the animal is brighter or darker than the
   floor and draws the animal it found. If it picked the wrong thing, **Click
   Animal** and click on the animal.
3. **Process Video** tracks the recording as fast as the computer allows, in
   parallel time segments. The name of the file is shown above the video and in
   the window title; the timelines fill with the two parameters chosen. *Play at
   recording speed* tracks at the speed of the recording instead, for watching.
   **Stop** ends the run.
4. **Batch Process...** tracks several videos one after the other with the
   parameters set, and writes a track file, `_frames.csv` and `_summary.json`
   next to each, plus one `group_summary_<date>_<time>.csv`. **Live Camera...**
   tracks from a camera.
5. **Tracking again.** The Video tab lists the tracked objects too (the same
   list, selection and buttons as on the Objects & analysis tab). Click one:
   its video is loaded again (from where it was tracked, or beside its track
   file), with the floor it was tracked with while *Keep the floor* is ticked;
   change the parameters and **Process Video**: the new track replaces the
   object's own (marked `*` until saved), nothing is added. **Reprocess
   selected** does the same for every selected object, one after the other,
   and either saves each over its track file (with `_frames.csv` and
   `_summary.json`) or leaves them unsaved.
6. **Parameters of a tracked object.** Every track file holds all the
   parameters it was tracked with (and the program version and time of the
   tracking); `_summary.json` repeats them under `parameters`. Selecting an
   object puts its parameters into the parameter panel and *Advanced
   parameters*; a line above the panel says whose they are, and which ones
   its file lacks (tracked before they existed: shown at today's defaults).
   A value you change is shown **bold**; Process Video and Reprocess selected
   track each object with its own parameters plus these changes. The changes
   belong to the objects selected when they were made (Ctrl + click adds
   objects to them); selecting other objects, or tracking with them, drops
   them, and the panel shows the selected object as tracked again. **As
   tracked** drops them at once.
   With several objects selected the line says whether they were tracked
   alike. *Meta info*, Show Details, lists every parameter of the object.

**Objects, analysis and groups (Objects & analysis tab)**

7. A tracked recording is an *object*; a new one is marked "(unsaved)" until
   **Save** writes its track file (and `_frames.csv`, `_summary.json`).
   Quitting with objects unsaved or changed (`*`) asks first: save them, quit
   without saving, or stay.
   **Load...** reopens saved tracks, several at a time. **Save as...** with
   several objects selected asks once for a folder, the format and an
   addition to the names (say `_reprocessed`), and names each file after its
   object.
8. **What is clicked is what is plotted.** Click an analysis, then objects
   (Ctrl or Shift + click for several) or groups: the plots are drawn at once
   in the right-hand column (*Plot on click*; switch it off to plot only with
   **Calculate**, which also lists the values in the message box). Plots with
   *Hold* on are kept, the others are replaced.
9. **Groups** are whatever the user makes them: select objects, **Add group**.
   Nothing is read from the file names. Clicking one group plots its subjects
   and their mean; several groups are compared as set under *Groups as*
   (means with the subjects as dots; every subject, group by group; subjects
   paired by their position in the groups). Error bars are SEM, SD or none.
   **Member up / down** and **Group up / down** set the order in the plots.
10. **Any measure** plots one measure chosen from a list, per subject or in
   consecutive time bins. **Selected interval only** restricts every analysis
   to the time range dragged on a timeline. Five analyses use the skeleton, the
   path and the posture labels together: *Stepping rhythm* (stride frequency
   and length from the hip sway, against speed), *Left / right asymmetry*
   while walking straight, *Home base and excursions*, *Head scanning* while
   still, and *Posture sequence* (which posture follows which); see *How it
   works* below.
11. **Built-in group statistics and tidy export.** Comparing two groups reports
   Welch's *t*-test (with Hedges' *g*) and exact/tie-corrected Mann-Whitney *U*
   (or paired *t*-test + Cohen's *d_z* and Wilcoxon signed-rank when *Subjects
   paired by position* is chosen); comparing 3+ groups reports one-way ANOVA
   ($\eta^2$), Kruskal-Wallis, and Holm-Bonferroni pairwise post-hocs, plus
   per-bin *p*-values on time-course tables. **Export tidy CSV...** (**File >
   Export tidy dataset (CSV, Prism / R / Python)...**) exports one long-format
   CSV across all subjects, groups, time bins, and measures; **File > Export
   report of the plots** writes the explanation, the values and all plots on
   screen into one HTML file.

**Looking at a recording**

12. Click an object: the video, the centroid track and the timelines show it.
    Play with the button left of the frame slider or Space; Left / Right step
    one frame (with Ctrl ten). *Image: brightness, shadows* make a dark video
    easier to see and never touch the tracking.
13. The timelines plot any two parameters against time (speed, posture, wall
    distance, head turn ...); **Overlay** puts both in one plot, **Link time**
    keeps their time axes together. Click a timeline to move the video there;
    drag on it to select a time range.
14. **Corrections.** With a time range selected: **Set posture** relabels it, and
    **Flip head / tail** swaps head and tail by 180° over the selected range (or
    on the current frame when no range is selected); **Process > Auto-fix head /
    tail flips (Viterbi)** repairs 180° inversions automatically across the
    recording (**Undo** reverts both posture and head/tail edits). The analysis
    *Delete frames (edit)* removes a selected range. Changed objects are marked
    `*` until saved.
15. **Linked selection.** Hold Ctrl and drag over the points of a plot that has
    one point per frame (the centroid track, the scatter plots): those frames
    are shaded on the timelines and marked in every other plot, and the message
    box lists their time intervals. Ctrl + drag draws a rectangle, or, with the
    **lasso** button of the plot on, a free-hand outline. A range dragged on a
    timeline is marked in the plots the same way. Ctrl + click clears.

**Files and settings**

16. **File > Save session / Open session** keeps everything loaded (objects by
    file name, groups, their order, the analysis options) in an `.rtsession`
    file; **Save group... / Load group...** one group in an `.rtgroup` file.
17. **File > Settings**: text size, light or dark, height of the result plots;
    what the program starts with (plot on click, error bars, playing speed,
    rectangle or lasso for Ctrl + drag); the format of new track files; the
    folders the file dialogs start in.
18. The *Parameters* box holds what changes from one set-up or animal to the
    next: floor size, the animal's mass, length and width, and its contrast.
    *Advanced parameters...* holds the rest in three columns: segmentation
    (its method, thresholds, tail width), image and floor detection (the RGB
    to grey weights, the floor contrast weights), posture, kinematics (its
    method, max speed) stacked over pose and skeleton, analysis, and, in one
    cell, the thresholds of the stepping rhythm, stops, home base and head scans
    over processing speed.
    All parameters are stored with each track when it is tracked; after changing
    offline-recalculable settings (kinematics, pose/skeleton, posture, mass, or
    analysis) in *Advanced parameters* or *Load config* — or via **Recalculate
    tracks** — the program can recalculate poses, postures, kinematics and
    summaries directly from the loaded `.rttrack` files without needing the
    source videos. *Load/Save config* stores them as JSON (the same file the CLI
    takes with `--config`). **Process > Check the posture labels...** scores the
    posture labels against your own judgement of short clips.

**Plot controls** (also under *Help > Mouse and touch controls*):

| action | mouse | touch pad / screen |
|---|---|---|
| zoom both axes | wheel over the plot | pinch |
| zoom vertically only | wheel over the numbers of the y axis (left or right of the plot) | |
| zoom horizontally only | wheel over the numbers of the x axis, or Ctrl+wheel | |
| zoom to rectangle | left drag (result plots, centroid track) | |
| pick points (linked selection) | Ctrl + left drag: rectangle, or free-hand with *lasso* on | |
| clear the picked points | Ctrl + click | |
| pan | right or middle drag | two-finger pan |
| reset | double-click or the reset button | smart zoom (two-finger double tap) |
| plot menu | right-click | long press |

Timelines zoom in time only with the wheel over the plot (over the numbers of
the y axis for the value axis; Alt+wheel for both). No gesture uses Shift.
Every panel toolbar has **log x**, **log y**, **Hold**, **Legend**, **Reset
zoom**, **Clear** and **Export** with *ASCII data* (CSV or tab separated),
*image* (PNG/JPG/BMP), *copy data to clipboard* and *copy image to clipboard*;
a map has a slider for the top of its colour scale.

## Quick start

```sh
# 1. make a synthetic test recording (no real footage needed)
./build/rattrack synth demo.mp4 --duration 30

# 2. track it, show the overlay while it runs, write an annotated video
./build/rattrack track demo.mp4 --show --save-video --out results

# 3. live tracking from a webcam (press q to stop)
./build/rattrack live --camera 0 --out results

# 4. re-run the analyses on a saved track, e.g. with the MATLAB kinematics
./build/rattrack analyse results/demo.rttrack --legacy

# 5. several recordings, one summary row each in results/group_summary.csv
./build/rattrack batch rat01.mp4 rat02.mp4 rat03.mp4 --out results
```

Commands and options:

| command | purpose |
|---|---|
| `track <video>` | track one recording and analyse it |
| `live [--camera N \| <video>]` | live tracking with overlay (file playback is paced in real time) |
| `batch <video>...` | track many recordings, append one line each to `group_summary.csv` |
| `analyse <track>...` | re-run the analyses on saved tracks, of either format (no video needed) |
| `convert <track>...` | rewrite track files in the compact format (`name_track.json` -> `name.rttrack`); with `--json` the other way |
| `synth <out.mp4>` | render a synthetic recording with ground truth CSV |
| `config <out.json>` | write the default configuration file |

| option | meaning |
|---|---|
| `--config f.json` | load parameters (see below) |
| `--out dir` | output directory (default: next to the input) |
| `--corners x0,y0,...,x3,y3` | manual floor corners in full-frame pixels (replaces auto-detection) |
| `--pick-arena` | click the four floor corners in a window (manual initialisation, as in MATLAB) |
| `--legacy` | MATLAB-compatible segmentation and kinematics |
| `--dark` | dark animal on a light floor |
| `--show` / `--realtime` / `--save-video` | overlay window / real-time pacing / annotated mp4 |
| `--clean` | drop undetected frames and implausible frame intervals (op_autocleantrack) |
| `--delete t0,t1` | delete frames in a time range and close the gap (op_delframes) |
| `--json` | write the track as JSON (`name_track.json`) instead of the compact `name.rttrack` |
| `--no-track` | do not write the track file |
| `--threads N` | track a recording in N parallel time segments (0 = one per CPU core, the default; 1 = a single pass) |

## Outputs

For an input `name.mp4` the tool writes to the output directory:

* `name_frames.csv` — one row per frame: time, detection flag, position (m, floor centre origin),
  pixel centroid, area, perimeter, tortuosity, speed, acceleration, cumulative distance,
  heading and heading rate, head/nose positions, tail visibility, body length/width/area,
  elongation, posture label and confidence, the posture features used for the decision,
  the skeleton measures (spine and tail length, widths, head turn, bend, tail angle and
  curvature) and every key point of the ball-and-stick model (x, y in metres, confidence).
* `name_summary.json` — all analysis results (see *Analyses*).
* `name.rttrack` — the full track including the animal outline of every frame, the arena
  geometry and the configuration. This is the equivalent of the MATLAB `.rwm` file:
  `rattrack analyse` and the GUI re-compute everything from it without the video. It is a
  compact binary file of about 13 MB for a ten-minute recording at 17 frames per second,
  read in a fraction of a second. With `--json` (CLI) or the JSON choice under *File >
  Settings* / in the *Save as...* dialog (GUI) the same content is written as plain text,
  `name_track.json`: about seven times the size and slower to read, but readable by other
  programs. Both formats hold exactly the same data, every number at full precision, and
  both are always accepted for loading; `rattrack convert` and *Save as...* turn one into
  the other. The layout of the compact file is described at the top of the compact-format
  section of `src/track.cpp`.
* `name_annotated.mp4` (with `--save-video`) — the overlay video, equivalent of
  `export_abstract_video`.
* `group_summary.csv` (batch mode) — one row per recording for group statistics.

Coordinates follow the image convention: x to the right, y **downwards**, origin at the
floor centre, metres. Headings are in degrees in the same frame (0° = +x, 90° = +y).

## How it works

### Arena initialisation (`initial_process.m`)

Automatic mode uses the first second of video exactly as the MATLAB code does: the
per-pixel minimum over the stack removes the bright animal, the dark floor is the
largest region below the mean grey level, and its convex hull is reduced to four
corners (polygon approximation, falling back to the MATLAB extremal-corner rule).
Manual mode takes the corners from `--corners`, `--pick-arena` or the config file.

**Improvement:** the four corners define a *homography* from image pixels to the metric
floor plane, so a camera that is not perfectly overhead no longer distorts distances.
The MATLAB code used a single isotropic scale (`pixel_res` = floor diagonal / pixel diagonal);
the same quantity is still computed and used for size thresholds, and the synthetic
test shows the positional error dropping from about 9 mm to 1 mm with a mildly
tilted camera. Rectangular arenas are supported (`floor_width_m` / `floor_height_m`).

### Segmentation (`process_frames.m`)

* `legacy` mode is a faithful port: zero outside the floor polygon, stretch to 255,
  threshold at `floor_val*scale*0.37 + 255*0.37`, pick the blob with
  `ratsize/10 < area < ratsize` using the same fallback rules.
* `adaptive` mode (default) keeps a background model (stack minimum, slowly updated
  outside the animal), thresholds the foreground difference with Otsu's method
  restricted to the floor (never below `min_contrast`), cleans the mask with a
  morphological opening/closing scaled to 1 cm, gates candidates by area, and picks
  the candidate nearest to the Kalman-predicted position. The floor mask is grown by
  one body width so a rat rearing against the wall is not cut off.
* A constant-velocity Kalman filter predicts the position through short detection
  gaps instead of freezing the last outline as the MATLAB code did; longer gaps hold
  the last position and are flagged `detected = 0` so they can be removed with `--clean`.

### Pose (new)

From the silhouette: a morphological opening scaled to `tail_width_m` strips the tail;
the body axis comes from the second-order moments of the remaining body mask; the
tail is the removed component attached to the body. The head end of the axis is chosen
by a weighted vote of (1) the tail being at the opposite end, (2) the direction of
motion from the Kalman velocity, (3) continuity with the previous heading. The nose is
the body boundary point furthest along the heading and the head centre is the mean of
the front 40 % of the body. Body length, width, area and elongation (length/width) are
reported in metres via the local homography scale.

### Skeleton model (new)

A ball-and-stick model is fitted to every silhouette. The tail-stripped body
mask is thinned to its medial axis (Zhang-Suen), spurs are pruned, the longest
path is taken as the spine and extended to the nose and the tail base, and six
spine nodes are placed by arc length (nose, head, shoulder, mid back, hip, tail
base). The silhouette width across the spine gives the head, neck (width
minimum), shoulder and hip widths and the lateral shoulder and hip points; the
tail component is thinned separately into a polyline from the tail base to the
tip. The named key points are: nose, ear left/right, neck, shoulder centre/
left/right, front paw left/right, mid back, hip centre/left/right, hind paw
left/right, tail base, tail mid, tail tip, each with a confidence. Ears are
detected as convex bumps of the head outline (best effort, often absent at low
resolution); paws cannot be located from a top-view silhouette and are reserved
for a learned detector, so their slots stay empty.

Derived measures per frame: spine length, geodesic tail length and whether
the tail is complete, head/neck/shoulder/hip widths, body heading (hip to
shoulder), head heading (shoulder to nose), signed head turn, spine bend angle
(front versus rear tangent) and chord ratio, tail root angle and tail
curvature. They are written to the frames CSV (with every key point in metres
and its confidence), summarised in the JSON (`skeleton` section, including a
95th-percentile tail length as the robust estimate of the true length and the
mean hip width, which are the per-animal signature for multi-animal identity),
drawn in the overlay, available as timeline parameters and in the *Skeleton
model* analyser. The posture rules use the spine bend (grooming when curled
and moving, stretch-attend only with a straight spine).

The segmentation keeps thin structures: noise is removed with a 3x3 median and
a closing instead of an opening, which would erase the tail. In adaptive mode
the animal position is the centre of the tail-stripped body; legacy mode keeps
MATLAB's whole-silhouette centroid.

### Posture (new)

A rule-based classifier with a modal filter over `min_bout_s` and a minimum bout
duration. Features: windowed speed, body area relative to a running baseline (median
over locomotion frames of the last `baseline_window_s`), elongation relative to the
baseline, and *jitter* (silhouette change between consecutive frames after aligning
centroids, averaged over `jitter_window_s`). Rules, in order:

| posture | rule |
|---|---|
| locomotion | speed > `stationary_speed` |
| rearing | area ratio < `rearing_area_ratio` and elongation < `rearing_max_elongation` |
| stretch_attend | elongation ratio > `stretch_elongation_ratio` |
| grooming | jitter > `grooming_jitter` |
| freezing | still (low jitter, no speed) for >= `freezing_min_s` |
| crouching | elongation ratio < `crouch_elongation_ratio` |
| stationary | otherwise |

The thresholds in `configs/default.json` were set on synthetic footage and are a
starting point only: **validate them against manual scoring of a few of your own
recordings** (the `feat_*` columns of the frames CSV make this easy to do in a
spreadsheet) and adjust the config. The decision rules live in one function
(`PostureClassifier::decide`) so a learned classifier can replace them later.

### Kinematics (`op_rangedspeedtrack.m`, `op_forcetrack.m`)

* `legacy_moving_average`: speed = step / dt clipped at `max_speed`, causal moving
  average over `smoothing_window_s` (MATLAB `filter`), acceleration by finite difference.
* `savitzky_golay` (default): velocity components as the Savitzky-Golay derivative of
  position (window `2*savgol_half_width+1`, order 2, proper one-sided fits at the ends),
  speed = |v| clipped, acceleration = SG derivative of speed. Less noisy and without the
  half-window lag of the causal average.

Distance travelled counts a move only once the animal is 5 mm
(`kinematics.distance_deadband_m`, 0 = off) from where it was last counted, so that the
tracking noise of an animal sitting still does not add up; the sum of every step, as in
MATLAB, is kept as `raw_distance_m`. The legacy kinematics always sum every step.

### Analyses (`ANALYSER/op_*.m`)

| MATLAB | rattrack summary field(s) |
|---|---|
| `op_centroidtrack` | `total_distance_m`, `projected_distance_m` (10 min), `shape.area_hist`, `shape.area_m2` |
| `op_rangedspeedtrack` | `running_time_s`, `running_fraction`, `running_speed_m_s`, `acceleration_positive/negative_running` |
| `op_forcetrack` | `force_N`, `total_work_J`, `acceleration_hist` (log-spaced bins) |
| `op_radialpos` | `location.zone_time_pct` (Centre/Edge/Corner), `radial_hist`, `angular_hist_deg` |
| `op_tortuositytrack` | `shape.tortuosity`, `tortuosity_hist` |
| `op_delframes` / `op_autocleantrack` | `--delete t0,t1` / `--clean` |

New: `thigmotaxis_fraction` and `wall_distance_m` (distance to the nearest wall),
`occupancy_grid_pct` (10x10 position histogram), `path_straightness` (net
displacement / path length per 2 s), `heading_rate_deg_s`, posture time budget and
bouts (`posture.time_pct`, `posture.bouts`, `rearing_count`, `grooming_count`,
`freezing_count`), `body_length_m`, `body_width_m`, and the open-field events:
`centre_entries`, `centre_latency_s`, `rearing_latency_s`, `rearing_wall_pct`, body turns.

`rearing_wall_pct` is the share of the rearing time with the **nose at a wall**: within
`analysis.rearing_wall_nose_m` (1.5 cm) of the edge between floor and wall, or beyond it.
Seen from above, the head of an animal standing up against a wall lies on that edge or
past it, while the nose of one rearing free stays a few centimetres inside; in the four
test recordings the nose distances of the rearing frames form those two groups with a gap
between 1 and 2 cm. (The earlier definition, centroid within the 10 cm thigmotaxis band,
gave 100 % in every recording.) The measure depends on the head end being told from the
tail end and on the rearing label itself, both least certain for a hunched animal.

### Behaviour from the skeleton, the path and the posture labels (new)

`src/behaviour.cpp`, in the summary as `stepping_rhythm`, `asymmetry_walking_straight`,
`home_base`, `head_scanning` and `posture_sequence`; in the GUI as five analyses; their
thresholds are in the `analysis` section of the configuration. Sides: + is the animal's
right as seen from above in the video (a mirrored image swaps them).

* **Stepping rhythm.** From above the paws are hidden, so the steps are read from the
  hips: the side-to-side velocity of the hip node across the body axis (tail base to
  shoulder; timeline parameter *Hip sway*) swings once a stride. In walking bouts (faster
  than 0.08 m/s for at least 1.2 s, skeleton throughout) the signal is resampled on the
  frame time stamps (WMV frame intervals are uneven), its trend removed, and the
  autocorrelation pooled over the bouts; the stride period is its highest local maximum
  between 0.18 and 0.55 s. Also per speed bin (8 cm/s wide, at least 8 s each). Stride
  length = mean speed / frequency; hip sway amplitude from the RMS sideways speed and the
  frequency. Less than 20 s of walking, or no rhythm, flags the recording and leaves it out
  of the plots. Checked on the four test recordings: the rhythm is there while walking
  (autocorrelation 0.18 to 0.27 one period later) and absent while still (about 0); odd and
  even bouts agree within 0.1 to 0.3 Hz; and the frequency rises with speed (all bouts in
  thirds of speed: 2.2 Hz at 0.18 m/s, 2.9 Hz at 0.25 m/s, 3.2 Hz at 0.30 m/s), as stepping
  does and noise does not. Results: 3.0, 2.5, 3.1 Hz and 7 to 9 cm strides; Rat61 has 11 s
  of walking and is flagged. That one sway is one stride was inferred, not checked against
  footfalls. At about 16 fps a stride is about 5 frames, so trotting above 5 Hz is not resolved.
* **Left / right asymmetry while walking straight** (body axis turning slower than 45
  deg/s): spine bend, head turn, tail angle (sign turned so that + is right), body axis
  against the direction of travel, and a hip sway bias (sideways speed to the right against
  the left, around each bout's mean). Mean over the bouts with its standard error. In the
  four test recordings no offset common to all of them showed (the signs differ), so the
  method adds no side of its own; Rat110_1d held its body 3.4 +/- 0.8 deg to the right of
  its path.
* **Home base and excursions** (Eilam & Golani 1989). Stops: slower than 0.04 m/s for at
  least 1 s. Home base: centred on the stops holding the most stopping time within 10 cm of
  each other. Excursions: from one stop at the home base to the next, reaching beyond 1.5
  radii; the way back starts where the last stop away from home ends. Also time there
  against the share of floor it covers, grooming and rearing there, and the home base of
  each half of the recording. Test recordings: home bases in corners, 28 to 87 % of the time
  on 3 to 4 % of the floor, and the way back 2 to 4 times faster than the way out.
* **Head scanning while still**: sweeps of at least 30 deg of the head turn smoothed over
  0.3 s, while stopped and not grooming, rearing or freezing; per minute (from 20 s still),
  median size, share to the right, and the same count while freezing as the noise floor.
  The head turn jitters by about 6 deg a frame; test recordings: 4 to 12 scans a minute
  still against 1 to 3 while freezing (Rat61: 3.7 against 3.3, i.e. hardly any).
* **Posture sequence**: transitions between posture bouts (frames without a posture left
  out), as a row-normalised map; changes per minute; conditional entropy of the next
  posture (bits); median bout length per posture. It inherits the errors of the labels.

Note: the MATLAB histograms weighted each frame by its *time stamp*
(`accumarray(bin, time)`), which skews them towards the end of the recording; the port
weights by frame *duration* so values are true "% of time".

## Configuration

`rattrack config my.json` writes every parameter with its default; edit and pass
`--config my.json`. Sections: `arena` (floor size, manual corners, init frames),
`animal` (mass, max speed, max body size, tail width, bright/dark/auto contrast),
`segmentation`, `kinematics`, `posture`, `analysis` (zone edges, thigmotaxis band,
nose distance for rearing at a wall, grid/histogram bins, projection duration, and the
thresholds of the stepping rhythm, stops, home base and head scans),
`performance` (parallel segments). Legacy MATLAB fields map as follows:
`mass` -> `animal.mass_g`, `max_speed` -> `animal.max_speed`, `max_floorlength`
(diagonal) -> `arena.floor_width_m`/`floor_height_m` (sides), `max_ratlength` ->
`animal.max_length_m`, `max_ratwidth` -> `animal.max_width_m`, `rgb2gray_ratio` ->
`segmentation.rgb_weights`.

## Using the library

Everything the CLI does is available from `librattrack` (`#include <rattrack/rattrack.hpp>`):

```cpp
rattrack::Config cfg;                       // or Config::load("my.json")
rattrack::VideoSource src;  src.openCamera(0);
rattrack::Pipeline pipe(cfg);
std::string err;
if (!pipe.initialise(src, {}, &err)) throw std::runtime_error(err);
rattrack::Track track = pipe.run(src, [](const rattrack::LiveUpdate& u) {
    // u.frame->position, u.speed, u.frame->posture ... available every frame
    return true;                            // false stops
});
auto kin = rattrack::computeKinematics(track.frames, cfg);
auto summary = rattrack::analyse(track, kin);
```

`Pipeline::processFrame` can also be fed frames one at a time from any other source
(e.g. a GUI or an acquisition SDK), which is how a Qt front end would embed it.

## Tests

`ctest` runs geometry, kinematics, Kalman tracker, configuration and track file
round-trips (JSON and compact, including files cut short), posture smoothing, the analysis suite, the behaviour measures
(a synthetic animal with a known stride, side bias, home base, head sweeps and posture sequence), and an end-to-end test that
renders a synthetic 20 s recording (walking, stationary, rearing and grooming phases,
tilted camera, sensor noise) and checks detection rate, position error, heading
agreement, posture recognition and distance against the ground truth, for both the
adaptive and the legacy pipeline.

## Known limitations

* Posture rules are heuristic and tuned on synthetic footage; expect to adjust the
  thresholds for your camera height, lighting and animal size.
* Dark-animal and live-camera paths are implemented but were not exercised on real
  footage in this environment (no camera, no sample recordings).
* The gestures of the GUI (wheel over an axis, Ctrl + drag with the lasso) were
  tested by sending the mouse events to the plots in a headless build, not with a
  hand on a mouse.
