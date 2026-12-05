---
title: "Obstacle detection and avoidance"

author: "gabriel"
date: "2026-11-19"
tags: [drone, obstacle avoidance, obstacle detection, robotics, autonomous vehicle]
# draft: true     # uncomment to skip this story when building
---

<!--
  Writing guide (this comment is never published)
  - Front matter above = notes for you; it is not pasted into Medium.
  - Images: put files in ./assets and use  ![alt](assets/name.png)  or  <div align="center"><img src="assets/name.png" alt="..."/></div>
    An *italic-only line* right after an image becomes its caption.
  - Equations: write  $$ ... $$  then run  npm run equations -- <this-folder>
    and paste each embed.fun URL into equations.json.
  - Code blocks: write them normally, blank lines are fine.
  - Tables become bullet lists (Medium has no tables).
-->


# Three Obstacles, Three Kinds of Perception

*One obstacle course, three levels of perception: how we flew Mission 1 at IMAV 2026.*

**Missão realizada por ...**

---

### How Black Bee Drones flew Mission 1 of the IMAV 2026 indoor competition

![Black Bee Drones at IMAV 2026](https://raw.githubusercontent.com/Black-Bee-Drones/imav-2026/master/assets/overview/blackbee-imav.jpeg)

In September 2026, Strasbourg hosted the International Micro Air Vehicle Conference and Competition (IMAV). This year's theme was rescue operations in fire conditions, and the indoor missions were inspired by firefighter training courses. Mission 1 is the one that opens the run: an **obstacle course** with a window, a set of bars and a cluster of tubes, flown fully autonomously with no GPS and no pilot.

We did not build one big obstacle-avoidance model. The course has three kinds of obstacles, so we used three different levels of sensing:

- **Windows** get the heaviest treatment: a YOLO detector fused with depth, driving a closed-loop controller.
- **Bars** get a lighter one: a detector on the downward camera, plus a geometric fallback from the known bar spacing.
- **Tubes** get no neural network at all: pure depth analysis finds the obstacle, and a short geometric dodge gets around it.

Everything below comes from the code we flew and the training artifacts we published. The code is open source in the [`indoor/` package of our IMAV 2026 repository](https://github.com/Black-Bee-Drones/imav-2026/tree/master/indoor).

---

## The vehicle and the course

The aircraft runs ArduPilot on a Pixhawk 6C, with an NVIDIA Jetson Orin Nano Super as the onboard computer. Localization comes from visual SLAM (a vision pose fed to the flight controller), so the drone knows where it is relative to takeoff without GPS. For Mission 1 we use two cameras:

- a **front RealSense D435i** (RGB + depth, 640×480) for the windows;
- a **downward-facing camera** for the bars.

The software stack is ROS 2, our own [Nectar SDK](https://github.com/Black-Bee-Drones/nectar-sdk) for vehicle and vision interfaces, Ultralytics YOLO and OpenCV for perception, and [Yasmin](https://github.com/uleroboticsgroup/yasmin) to run every mission as a hierarchical state machine.

The course, in order: **first window → red bar → gap → blue bars → tubes → second window.**

![The full indoor course](https://raw.githubusercontent.com/Black-Bee-Drones/imav-2026/master/assets/indoor/indoor-map.png)

In the state machine, that sequence is literally the list of states: `GO_TO_OBSTACLES`, `FIRST_WINDOW`, `TO_BAR_CORRIDOR`, `FIND_CENTER_DESCEND_BARS`, `PASS_BLUE`, `TUBES`, `SECOND_WINDOW`. Each one is a small class with one job.

---

## 1. Windows: YOLO + depth, and why we sample the frame, not the hole

![Drone aligning on a window](https://raw.githubusercontent.com/Black-Bee-Drones/imav-2026/master/assets/indoor/gate.png)

The window is a roughly 0.60 × 0.50 m opening, so there is very little margin. The `Window` state is a vision-servoed crossing in two phases: **align**, then **creep and commit**. The detector behind it is a YOLO26n fine-tuned on about 10,000 labeled window images, and we come back to how we validated it after the three obstacles.

### Two range estimates are better than one

To convert pixels into meters we need to know how far the window is. We get that two ways and fuse them.

**From the bounding box.** We know the window is 0.60 m wide, so the pinhole model gives the range directly from the detection width:

```python
def z_from_bbox(w_px, fx, width_m):
    return fx * width_m / w_px
```

**From depth.** Here is the trap: a window is a hole. If you read the depth *inside* the bounding box, you often measure the wall behind it, not the window. So we ignore the inside entirely. We grow the box by 27 %, mask out the original box, and take the **median depth of the ring around it**, which is the panel the window is cut into:

```python
band = depth[oy1:oy2, ox1:ox2]                    # bbox grown by 27 %
valid = np.isfinite(band) & (band >= z_min) & (band <= z_max)
valid[inner_box] = False                          # ignore the hole itself
return float(np.median(band[valid]))              # needs at least 16 samples
```

The two estimates are then fused. If they agree within 0.4 m we average them; if they disagree, we trust depth. A light exponential filter smooths the result:

```python
def fuse_z(z_box, z_depth, max_delta=0.3):
    if z_box is None:   return z_depth
    if z_depth is None: return z_box
    if abs(z_depth - z_box) < max_delta:
        return 0.5 * (z_box + z_depth)
    return z_depth
```

Either source can disappear (depth can be invalid, the box can be clipped by the image edge) and the controller keeps working with whichever remains.

### From pixels to meters

With a range in hand, the pixel error becomes a metric error, and the PID loops work in meters per second rather than in pixels:

```python
def px_to_m(px, range_m, focal):
    return px * range_m / focal

err_y_m = px_to_m(cx_sp - cx, range_m, fx)
err_z_m = px_to_m(cy_sp - cy, range_m, fy)
```

Note `cx_sp` and `cy_sp`: the target point is not the image center. The camera is mounted off the vehicle's center, so we shift the target in the image by the camera's physical offset, converted to pixels at the current range. The drone aligns the *body* with the window, not the lens. We also aim the body about 9 cm below the window's center. That offset is small, but the margin is small too.

### Align, then creep

- **Align.** The controller drives lateral (`y`) and vertical (`z`) velocity from the metric errors, with outputs clamped to ±0.18 m/s. The drone counts as aligned after the error stays under 5 cm on both axes for 10 consecutive frames.
- **Creep.** Once aligned, the drone records its altitude and switches the vertical loop from "follow the detection" to "hold this altitude". As the drone gets closer, the box grows, touches the image border and its vertical center stops being trustworthy, so we stop listening to it. Lateral correction continues, and the drone moves forward at about 7 cm/s only while it is laterally centered.
- **Commit.** Creeping stops when the box fills 75 % of the image width or the fused range drops below the 0.79 m standoff. Then the drone flies the last stretch open-loop: the remaining range plus 0.65 m, clamped between 0.7 and 1.8 m. If the window is lost during the creep while already close, the drone commits anyway, because at that point the window is simply too close to see.

### When the window disappears

If the detector loses the window for 15 frames, the state hands over to `ReacquireWindow`, which sweeps right for 4 s and then left for 8 s at 0.12 m/s while holding altitude. It needs five consecutive detections before it gives control back. If it never finds the window, it gives up and the mission moves on to the next obstacle instead of hovering forever.

---

## 2. Bars: graceful degradation when a detection drops

After the first window, the drone climbs to the altitude needed to clear the red bar, moves forward to the gap, and then needs to find the middle of the gap between the red and blue bars so it can descend there.

This time the downward camera does the work. A compact YOLO model (`red` and `blue` classes, confidence 0.70) finds the bars. It was trained on a much smaller dataset than the window detector and its test numbers are weaker, which matters below. A PID loop moves the drone along the flight direction until the **midpoint of the gap** sits on the target line in the image.

The interesting part is what happens when the camera sees only one bar. Near the end of the approach, one bar often slips out of the frame. A naive "average the two centers" would jump at exactly the wrong moment. Two details make this robust:

1. A detection only counts if its center is at least 16 px away from the image border. A box cut by the border has a biased center, so we treat it as not seen.
2. If only one bar is trusted, we **infer the gap center from the known bar spacing** (1.0 m), converted to pixels at the current altitude:

```python
if use_red and use_blue:
    mid_y = 0.5 * (cy_r + cy_b)
elif use_blue:
    mid_y = cy_b + half_gap_px      # red is out of frame: step half a gap
elif use_red:
    mid_y = cy_r - half_gap_px      # blue is out of frame: step half a gap
else:
    hover                           # nothing trusted: stop, don't guess
```

The rulebook geometry becomes a deterministic backup for a probabilistic detector. If neither bar is trusted, the drone hovers rather than guessing. After the midpoint has been inside a 30 px tolerance for five consecutive frames, the drone descends to the altitude for the blue bars and `PassBlue` flies 2.3 m forward to clear them.

There are also two safety valves. If no bar is found within 30 s, the state stops searching and descends anyway. And a config flag skips the centering completely, which we used to test the other states in isolation.

---

## 3. Tubes: no network, just a careful reading of depth

The windows and the bars have a detector because they have an appearance we could train for. For the tubes we skipped the neural network entirely. A depth camera already measures the one thing we need, which is how far the nearest obstacle is, so the `Tubes` state is built on depth analysis alone. It runs in two stages: an **approach** guided by depth, then a short **dodge**.

### Stage 1: find the nearest surface, not the nearest pixel

Each cycle, the state reads the front depth frame and keeps only a **central region of interest**: rows from 25 % to 75 % of the image height, and columns from 30 % to 70 % of the width. That is the part of the image the drone is about to fly into, so things at the edge of the frame do not matter. Inside that region:

1. **Invalid readings are discarded.** Non-finite values and anything outside 0.15 to 5.0 m are thrown away.
2. **No data means no answer.** If fewer than 16 valid pixels remain, there is no reading at all. The code never invents a distance.
3. **"Closest" is a percentile, not a minimum.** The distance used is the 15th percentile of the valid depths. A single speckle pixel can sit arbitrarily close in a depth image, so the minimum is the least trustworthy number in it.
4. **Then we take the surface, not the percentile.** We keep every depth within 0.3 m of that percentile, which is the nearest surface, and report its median. If that band has fewer than 8 pixels, the percentile itself is the answer.

```python
roi = depth[int(0.25 * h):int(0.75 * h), int(0.30 * w):int(0.70 * w)]
valid = roi[np.isfinite(roi) & (roi > 0.15) & (roi < 5.0)]
if valid.size < 16:
    return None                               # not enough depth to trust
closest = np.percentile(valid, 15)            # robust "nearest", not the min
band = valid[valid <= closest + 0.3]          # the nearest surface
return np.median(band) if band.size >= 8 else closest
```

The output is one stable number: the distance to the nearest surface straight ahead.

### Closing the loop: creep until the standoff

That number feeds a very small controller with three outcomes:

- **No reading, or nothing within 3 m:** skip the creep. There is nothing to approach.
- **Closest at or below the 0.60 m standoff:** command zero velocity and move on to the dodge.
- **Anything else:** creep forward at 0.12 m/s and measure again.

```python
if closest is None or closest > 3.0:   # nothing nearby: skip the creep
    return
if closest <= standoff:                # 0.60 m: stop here
    stop(); return
move_velocity(vx=0.12)                 # otherwise keep creeping
```

Two guards keep it from running away. The usual flight and obstacle-task clocks stop the drone and time the state out. And the creep has its own 60 s cap, after which the drone stops and carries on with the dodge.

Every cycle also saves a debug frame: the depth image on a turbo color map (invalid pixels in black), the region of interest as a rectangle, and the measured distance as a label. When the drone stopped at the wrong place, that frame told us what it had been looking at.

### Stage 2: a dodge anchored to the obstacle

Once the drone sits at the standoff, it corrects its altitude to 1.2 m relative to takeoff and flies three short legs in the body frame, each to within 10 cm:

```python
points = [
    (0.0, y_avoid, 0.0),                # sidestep (0.9 m)
    (x_avoid, 0.0, 0.0),                # pass the tubes (1.6 m)
    (0.0, -y_avoid + 0.30, 0.0),        # back across the line, with a 0.30 m correction
]
```

This is what the depth stage buys. The leg lengths are fixed numbers, but they are now measured from a known point, 0.60 m from the obstacle, and not from wherever the previous maneuver happened to end. The fixed geometry stays simple to verify, and the depth reading removes the uncertainty about where it starts.

One note on the published code: in the repository as it stands, the call to the creep stage inside `Tubes.execute` is commented out, so the state currently flies only stage 2. Re-enabling stage 1 is a matter of uncommenting that block.

This completes the progression of the mission: closed-loop fusion of a detector and depth for the windows, a detector plus geometry for the bars, and pure depth for the tubes.

---

## Trusting the detectors: from training results to flight tests

Both detectors are public in our [IMAV 2026 collection on Hugging Face](https://huggingface.co/collections/blackbeedrones/imav-2026), together with their datasets, training logs and evaluation reports. They are very different models, and that difference shaped how we used each one.

### The window detector

[`gate-imav26-last`](https://huggingface.co/blackbeedrones/gate-imav26-last) detects a single class, `blue`. It was trained on [`gate-imav26-dataset`](https://huggingface.co/datasets/blackbeedrones/gate-imav26-dataset): 10,048 labeled images, split into 9,135 for training, 460 for validation and 453 for testing.

The model is a YOLO26n fine-tuned at 640 px for up to 100 epochs, with early stopping (patience 14), a cosine learning-rate schedule, mosaic augmentation switched off for the last 10 epochs and a fixed seed. Validation mAP50 was already above 0.99 at the second epoch, but the stricter mAP50-95 kept climbing from 0.92 to about 0.98 as the boxes got tighter. That is the number that matters for us, because a box edge becomes a metric offset in the controller. Training stopped at epoch 89, 14 epochs after its best one (epoch 75).

On the held-out test split (confidence 0.25, IoU 0.5), the evaluation report gives mAP50 of 0.989, mAP50-95 of 0.970, precision of 0.988 and recall of 0.994. The error analysis is the part we cared about most: 12 errors in total, 9 false positives and 3 missed windows. The false positives were not timid ones. Their average confidence was 0.76 and the highest was 0.97.

A near-perfect detector still makes confident mistakes, and that is why a detection score is never the only evidence the drone acts on:

- The bench tool shows the box-based range and the depth-based range side by side, so a false positive is visible as a disagreement between them.
- The flight threshold is 0.5, stricter than the 0.25 used in the report.
- Nothing irreversible happens on a single frame. Alignment needs 10 consecutive good frames before the drone creeps forward, and reacquiring needs 5 consecutive detections.

### The bar detector

[`barras-imav26`](https://huggingface.co/blackbeedrones/barras-imav26) detects `red` and `blue` bars, and its dataset ([`barras-imav26`](https://huggingface.co/datasets/blackbeedrones/barras-imav26)) is far smaller: 1,040 images, split into 728 for training, 208 for validation and 104 for testing. The weights file is only 5.4 MB.

Its evaluation report is much less flattering than the window detector's: mAP50 of 0.773, mAP50-95 of 0.509, precision of 0.786 and recall of 0.780. By class, red does better (AP50 0.866, recall 0.901, precision 0.727) and blue does worse (AP50 0.680, recall 0.724, precision 0.813). It is also much lighter, at about 14 ms per image in its saved evaluation against about 46 ms for the window model in its own run.

Those numbers are the quantitative case for the design in section 2. With blue bars missed roughly one time in four at evaluation, "both bars visible" cannot be the normal case the algorithm depends on. So the flight threshold is a strict 0.70, and the geometry has to absorb the misses that come with it: clipped boxes are ignored, and the known bar spacing fills in for the bar that is not there.

### From a number in a report to a flown maneuver

The path from an evaluation file to a flown maneuver had four steps:

1. **Offline report.** Held-out images, confusion matrix, precision-recall and F1 curves, and the error analysis above.
2. **Bench check.** `gate_depth_check` runs the exact detection and range-fusion code on the live camera stream and publishes annotated frames with a HUD: range from the box, range from depth, the fused and smoothed range, and whether the controller would stop. Its `--model` and `--confidence` flags let us drop in new weights and check them against real depth data before any flight logic runs.
3. **Flight presets that climb a ladder.** `TESTGATE` (detection only), `TESTGATEALIGN` (align, no commit), `TESTGATEPASS` (cross the first window), `TESTUAU` (both windows) and finally `M1P` (the whole obstacle course plus landing).
4. **Simulation.** The same code runs against the Gazebo arena with `--sitl`, which lowers the window threshold to 0.2 to match the simulated imagery.

---

## What holds it together

Three more design decisions mattered as much as the perception:

- **A mission never gets stuck.** Every state checks two clocks, one for the whole flight and one for the obstacle task. A timeout or a failed reacquire does not end the flight: the task is cancelled and the next one starts. Only a failure in setup, takeoff or landing aborts.
- **Everything is a parameter.** Gains, standoffs, altitudes and detector thresholds live in one `Config` dataclass. Named presets (for example `TESTGATE`, `M1PSKIPBAR`, `M1PSKIPGATE`) switch stages on and off, so we could tune the gate without flying the bars, or the bars without the gates.
- **The same code runs in simulation.** A Gazebo model of the arena plus ArduPilot SITL let us run the mission with a single `--sitl` flag.

---

## Results and what's next

[VIDEO: add the Mission 1 flight clip here]

The models, datasets and evaluation reports are in the [IMAV 2026 collection on Hugging Face](https://huggingface.co/collections/blackbeedrones/imav-2026). You can read, run and fork the flight code in the [`indoor/` package](https://github.com/Black-Bee-Drones/imav-2026/tree/master/indoor), which also covers the other indoor missions and the SITL setup.

The obstacle course is only the first of four tasks in our indoor run. In the next article we go into the dark: **Mission 2, inspecting a room and counting the babies**, with a very different set of perception problems.

*Black Bee Drones is the drone team of the Federal University of Itajubá (UNIFEI).*
