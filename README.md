# Walk-Adaptive Targets (WalkTap)

**Abinanth Chandrasekaran · Stony Brook University · CSE 518.01 – Human-Computer Interaction**

WalkTap investigates whether motion-aware touch target sizing can preserve compact targets during sitting while providing larger targets during walking. Fitts's Law motivates the design: for a given movement distance D, increasing target width W reduces nominal pointing difficulty, ID = log2(1 + D/W).

- [Live prototype](https://abinanth12.github.io/WalkAdaptiveTargets/)
- [Motion calibration page](https://abinanth12.github.io/WalkAdaptiveTargets/motion-test.html)

## Repository structure

| File | Purpose |
|---|---|
| `index.html` | Experiment controls, live motion display, tap surface, trial counters, and CSV download button. |
| `style.css` | Responsive visual styling, fixed-height tap area, circular targets, and touch interaction styles. |
| `script.js` | Sensor permission, motion classification, seeded target sequence, target sizing, timing, missed-tap tracking, and CSV export. |
| `motion-test.html` | Standalone sensor calibration utility. Displays accelerometer and rotation readings and exports 15-second labeled recordings. |
| `README.md` | Setup, implementation, experiment, and limitations (this file). |

The prototype uses plain HTML, CSS, and JavaScript. It does not require dependencies, a backend, a database, or a native mobile app.

## Running the prototype

1. Open the live HTTPS GitHub Pages link on an iPhone in Safari (the tested platform).
2. Tap **Enable Motion Sensors**, grant permission when prompted, and wait for a detected activity.
3. Enter an anonymous ID, select the actual activity, and select the interface mode.
4. Tap **Start Controlled Block**. Complete 3 practice taps (not recorded), then 20 measured target selections.
5. Download the block CSV before starting another block. Keep the phone orientation and viewport consistent.
6. For walking, use a clear controlled indoor area and stop if distracted or uncomfortable.

For desktop testing, serve the repository root with `python -m http.server 8000` and open `http://localhost:8000`. Fixed and Always Large modes can run without a motion sensor; adaptive mode requires valid live motion data. Deploy to an HTTPS host to test on a phone. Android browsers with compatible motion APIs may work, but Android compatibility and calibration were not validated.

## Design and implementation

**Sensor → RMS → activity estimate → target size → trial log**

The main application uses gravity-excluded three-axis acceleration (`DeviceMotionEvent.acceleration`). It calculates the magnitude of each valid sample and its RMS over a rolling 2-second window. The window needs at least five samples spanning at least 1.5 seconds. To enter walking, RMS must be at least 0.70 m/s²; to leave walking, RMS must fall below 0.50 m/s². A change must persist for 800 ms. Readings are considered stale at 2.5 seconds. The separate calibration page also captures rotation; the deployed classifier itself uses acceleration only.

The selected actual activity is a reference label, not the input to the adaptive sizing rule. Adaptive target size is chosen at appearance and stays fixed until selection. An interrupted or sensor-invalid adaptive block is aborted rather than exported as a complete block.

| Mode | Sitting | Walking |
|---|---|---|
| Fixed | 44 CSS px | 44 CSS px |
| Always Large | 72 CSS px | 72 CSS px |
| Sensor-Adaptive | 44 CSS px when classified sitting | 72 CSS px when classified walking |

The seed derived from the entered ID generates a sequence of 23 target centers from eight normalized positions. Centers are mapped using a 40 CSS px margin independent of target size. For a fixed viewport and ID, the three modes and two activities have identical target-center distances. Recorded time starts at target insertion and ends at a successful pointer-down. Touches on the empty tap area count as misses; the target remains visible until selected.

## Evaluation

The final exploratory dataset contains **one participant (the author), four repeated sessions, six blocks per session, 20 recorded trials per block = 480 trials**. The values pilot01–pilot04 identify repeated sessions, not distinct people. No synthetic participant records were used. The six block orders vary by session. The earlier calibration and development pilots are not included in these 480 trials.

| Mode | Sitting mean (ms) | Walking mean (ms) | Sitting misses | Walking misses |
|---|---:|---:|---:|---:|
| Fixed | 517.63 | 515.41 | 3 | 4 |
| Always Large | 481.28 | 474.46 | 0 | 1 |
| Adaptive | 510.70 | 474.39 | 1 | 0 |

During walking, adaptive was 7.96% faster in mean time than fixed and nearly identical to Always Large. All 480 trial snapshots contained fresh motion data. Classifier agreement was 402/480 (83.75%): 240/240 walking and 162/240 sitting. Adaptive mode used 72 px on all 80 walking trials and 44 px on 57/80 sitting trials. These are descriptive single-user results, not proof of significance or equivalence.

## CSV schema

One row is a successful measured target selection, including any misses before that selection.

| Field | Meaning |
|---|---|
| participant | Anonymous ID; session identifier in the final dataset |
| block_started_at | Block start, UTC ISO timestamp |
| trial, sequence_index | Measured trial number (1–20), zero-based sequence index (3–22) |
| mode, actual_activity | Assigned interface and self-reported activity |
| detected_activity, sensor_rms, sensor_fresh | Sensor estimate, RMS in m/s², and freshness at target appearance |
| target_size_px | Circular target diameter in CSS pixels |
| target_center_x_px, target_center_y_px | Target center within the tap surface |
| distance_px | Nominal distance from previous target center in CSS pixels |
| fitts_id_bits | log2(1 + distance_px / target_size_px) |
| time_ms | Time from target insertion until successful tap, including any retry time |
| misses_before_hit | Number of background taps before the successful tap |

## Limitations and future work

- The classifier detects motion intensity, not steps; hand movement may cause false walking detections. The thresholds are calibrated only on the author's iPhone.
- The evaluation is a single-user case study; trial snapshots are correlated. No population-level inference is claimed.
- Only a single target is shown at a time. A smaller circle has less area but information-density and layout benefits were not empirically tested.
- Walking pace, fatigue, grip, and learning may influence results. Multiple participants, independently sampled activity validation, and realistic multi-control interfaces are future work.

## References

- I. S. MacKenzie, “Fitts' law as a research and design tool in human-computer interaction,” HCI, 1992. DOI: 10.1207/s15327051hci0701_3.
- M. Lin et al., “How do people tap when walking? An empirical investigation of nomadic data entry,” IJHCS, 2007. DOI: 10.1016/j.ijhcs.2007.04.001.
