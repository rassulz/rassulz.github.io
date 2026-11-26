---
title: "QORGAN Security Robot: Navigation and Computer Vision"
excerpt: "Autonomous patrol and on-board person tracking for the QORGAN security robot, an AgiBot D1 Ultra-W wheeled-legged robot: Nav2 navigation with AprilTag localization to ±1 cm, and person detection, tracking and re-identification on the robot's own NPU. <br/> ![QORGAN security robot](/images/qorgan/qorgan_cover.jpg)
"
collection: portfolio
---

**QORGAN** is a security robot by **Qazbot**, built on the **AgiBot D1 Ultra-W** wheeled-legged platform. It patrols a site on its own and watches for people. My part: **navigation** and **computer vision** on the robot.

**±1 cm** AprilTag localization · **15 FPS** person detection on the robot's NPU · **7 / 7** returns re-identified, **0** ID swaps

<div style="max-width: 340px; margin: 0 auto;">
<iframe src="https://www.instagram.com/reel/DfO3L7uurWE/embed" width="326" height="620" frameborder="0" scrolling="no" allowtransparency="true" title="QORGAN security robot video"></iframe>
</div>

### Navigation

![Navigation stack](/images/qorgan/qorgan_nav_flow.png)

- **Mapping:** slam_toolbox builds the map; in the same drive the robot records where each printed AprilTag is.
- **First fix:** one look at an AprilTag gives the robot's pose to **±1 cm / ±0.2°**; a laser scan match is the fallback.
- **Tracking:** AMCL keeps the pose; a supervisor checks it and re-localizes when it drifts.
- **Patrol:** routes recorded by driving them, replayed point by point as Nav2 goals; keepout zones drawn on the map.

![Patrol route on the QORGAN web panel](/images/qorgan/qorgan_patrol_map.png)

*Patrol route on the QORGAN web panel: the map the robot built, recorded waypoints, and the AprilTag marker for the first fix.*

### Computer vision

![Perception pipeline](/images/qorgan/qorgan_cv_flow.png)

- **Detect:** YOLO11m quantized to INT8 for the RK3588 NPU (RKNN); only people leave the node.
- **Track and re-identify:** each person keeps one number; OSNet embeddings recognise a person who leaves and comes back.
- **On the robot:** no frames go to a server; boxes are drawn on the exact frame the detector saw.

<iframe width="560" height="315" src="https://www.youtube.com/embed/VY8rzyEkyhk" title="QORGAN person detection, tracking and re-identification" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

![Person tracking and re-identification on the robot camera](/images/qorgan/qorgan_tracking.jpg)

![Detection pipeline timing](/images/qorgan/qorgan_timing.png)

### Platform and sensors

- **QORGAN web platform:** the live map, patrol routes and robot video with detection boxes appear in the operator's browser.
- **Server-side vision (in progress):** YOLO26x detection + pose with TensorRT on a GPU server for people, fallen persons, backpacks and knives; 30 fps at ~50 ms per frame.
- **Ultrasonic sensors:** side sensors mark glass, which the LiDAR cannot see, in its own costmap layer; a front sensor adds close obstacles.

**Tech stack:** ROS 2 Humble · Nav2 · slam_toolbox · AMCL · AprilTag · OpenCV · YOLO11 (RKNN INT8) · OSNet · TensorRT · Rockchip RK3588 · Python

*Company project: the source code is private.*
