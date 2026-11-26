---
title: "Rock-Paper-Scissors Humanoid Robot: Custom Gesture Recognition"
excerpt: "Computer vision for an AgiBot G2 humanoid that plays rock-paper-scissors with exhibition visitors: my own dataset from the robot's cameras and a gesture model I trained, raising accuracy on real players from 0.86 to 0.99 in real time on the robot's GPU. <br/> ![Rock-paper-scissors robot at the exhibition stand](https://img.youtube.com/vi/RYDDanHcr8Y/maxresdefault.jpg)
"
collection: portfolio
---

An **AgiBot G2 humanoid** at **Qazbot** plays rock-paper-scissors with exhibition visitors. My part is the **computer vision**: I collected the dataset, trained the gesture model, and deployed it on the robot.

**0.99** accuracy on real players · **40,864** labelled hand crops · **30 fps**, **28 ms** camera → verdict

<div style="max-width: 340px; margin: 0 auto;">
<iframe width="315" height="560" src="https://www.youtube.com/embed/RYDDanHcr8Y" title="Rock-paper-scissors humanoid robot demonstration" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

### How it works

![Vision pipeline on the robot](/images/rps/rps_pipeline.png)

- Head cameras see the visitor; **depth** picks the player and the hand held out to play.
- The robot's own arm is masked out, so its hand never counts.
- **My classifier** reads the gesture; the first stable result after "3" wins.

### Dataset

![How the gesture model was made](/images/rps/rps_model_flow.png)

![Sample hand crops from the dataset](/images/rps/rps_dataset_hands.jpg)

- **Data:** 26,120 frame sets from 373 sessions, recorded by the robot itself.
- **Labels:** 40,864 hand crops (rock, paper, scissors, other shapes, non-hands).
- **Fair test:** split by whole recording runs, plus a fully unseen day.

### Training

![Training curve](/images/rps/rps_training_curve.png)

- **EfficientNet-B0** (ImageNet weights) → 3 classes on 224×224 hand crops.
- Class-balanced sampling; real playing hands weighted ×3; strong augmentation.
- Best epoch chosen by validation macro-F1, then exported to TensorRT.

### Results

![Gesture accuracy: HaGRIDv2 vs landmark MLP vs our EfficientNet-B0](/images/rps/rps_model_comparison.png)

- Public gesture models fail from the robot's top-down view: a fist reads as "point".
- My model stays at **0.98** on a day it never saw.

![Confusion matrices of the deployed classifier](/images/rps/rps_confusion.png)

![Before and after on the live robot](/images/rps/rps_before_after.png)

### Real time on the robot

![GPU time per pipeline stage](/images/rps/rps_latency.png)

- All on the GPU: only 3 of 14 CPU cores are free on the robot.
- ~10 % GPU load, a third of one CPU core.

### Also built by me

- **Motion control:** taught Cartesian waypoints streamed to both 7-DOF arms at 50 Hz through the AgiBot GDK (`trajectory_tracking_control`, IK on the robot's controller), with speed and acceleration ramps and safety checks (encoder agreement, workspace box, lag stop). The "1, 2, 3" count lands within ~40–80 ms of the voice.
- **OmniHand O10 (10 DOF):** ROS 2 hand driver; finger poses from the AgiLink SDK kinematics solver, sent through the robot's HAL (`move_ee_pos`, `o10_t2`) or over USB as a fallback. During arm motion the hand target rides inside the 50 Hz arm stream, so the gesture is formed before "3".
- **Voice and face:** ROS 2 link to the head computer (RK3588, separate DDS domain); 83 voice lines in Kazakh and English and 2670×1200 face animations, with the speaker's 0.3 s latency compensated. A heart 🫶 or okay 👌 sign picks the language.

**Tech stack:** PyTorch · EfficientNet-B0 · YOLO11-pose · YOLOv10 · MediaPipe · TensorRT · CUDA · ONNX · OpenCV · ROS 2 · NVIDIA Jetson AGX Thor
