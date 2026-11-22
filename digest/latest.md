# Digest arXiv SLAM/Navigation — 2026-W47
_Tạo lúc 2026-11-22 20:11 UTC · 70 bài mới · 40 bài điểm cao nhất bên dưới (ngưỡng ≥ 3)_

## Số bài theo topic
| Topic | Tuần này | TB 4 tuần trước | Δ |
|---|---:|---:|---:|
| SLAM | 16 | 19.0 | -16% |
| Localization | 15 | 22.0 | -32% |
| Navigation | 19 | 14.0 | +36% |
| Semantic & Language Maps | 6 | 17.0 | -65% |
| VLN & Embodied Nav | 13 | 8.0 | +62% |
| Failure & Safety | 2 | 5.0 | -60% |
| Mobile Manipulation | 6 | 11.0 | -45% |


## Bài điểm cao (đọc kỹ)
### 1. Vision-Language Grounded Semantic Navigation for Autonomous Mobile Robots
- **2611.20558** · 2026-11-16 · score 23.0 · topics: Navigation, Semantic & Language Maps
- Ravindran Vasoor Saravanan, Chittin Varunav Ravi, Madhumita Singh et al.
- match: semantic map, ros2, indoor, autonomous mobile robot, vision-language, navigation
- https://arxiv.org/abs/2611.20558
- comment: 7 pages, 4 figures
> Language-guided navigation enables mobile robots to interpret natural language commands and navigate toward user-specified targets in unstructured environments. However, integrating open-vocabulary visual perception with classical robotics pipelines for mapping and navigation remains a challenging problem. In this work, we present a complete ROS2-based system that combines frontier-based exploration, open-vocabulary object detection using Grounding DINO, depth-based 3D localization, and semantic mapping to enable end-to-end vision-language grounded navigation in simulation. The system accepts natural language commands such as ``go to the yellow box,'' detects candidate objects from RGB …

### 2. DGV-DLIVO: Degeneracy-Guided Visual Fusion for Direct LiDAR-Inertial-Visual Odometry in Degenerate Tunnel Environments
- **2611.22385** · 2026-11-17 · score 20.0 · topics: SLAM
- Junrui Zhang
- match: degenera, lidar, odometry, real-world
- https://arxiv.org/abs/2611.22385 · code: https://github.com/0RayZhang0/DGV-DLIVO
> Reliable localization in long underground infrastructures remains a major challenge for autonomous inspection robots. In hydropower spillway tunnels and drainage galleries, repetitive geometric structures provide insufficient constraints along the tunnel axis, while weak texture and illumination variations further degrade visual estimation. Under this coupled degradation, existing LiDAR-inertial and visual-inertial odometry systems may lose the ability to recover continuous longitudinal motion. This paper presents DGV-DLIVO, a degeneracy-guided visual fusion for direct LiDAR-inertial-visual odometry for extreme tunnel environments. Instead of treating vision as a general complementary …

### 3. Technical Report of Mobile Manipulator Robot for Industrial Environments
- **2611.22852** · 2026-11-17 · score 18.0 · topics: SLAM, Navigation, Mobile Manipulation
- Aria Dadnavi, Matin Jamshidi, Kian Khatibi et al.
- match: industrial, mobile manipulat, jetson, slam, navigation, planning
- https://arxiv.org/abs/2611.22852
- comment: 25 pages, 22 figures, 4 tables. Technical report of Team Auriga's 2025 mobile manipulator (@Work) platform (Robotics and Intelligent Automation Laboratory, Shah
> This paper presents the design and implementation of Auriga Robotics' mobile manipulator robot, developed at the Robotics and Intelligent Automation Laboratory, Department of Electrical Engineering, Shahid Beheshti University. Hereafter, this platform is referred to as the @Work Robot. The robot targets industrial tasks, with an emphasis on improving efficiency in repetitive or hazardous work environments. It uses a 4-wheel Mecanum drive for omnidirectional movement and a 5-degree-of-freedom manipulator arm with a 3D-printed gripper for object handling and navigation. The electronics consist of custom PCB boards built around ESP32 microcontrollers, together with an NVIDIA Jetson Orin NX …

### 4. SE(3)-LIVOM: Adaptive Multi-LiDAR-Inertial-Visual Odometry and Mapping
- **2611.22047** · 2026-11-17 · score 18.0 · topics: SLAM
- Gunhee Shin, Seungjae Lee, Daebeom Kim et al.
- match: pose graph, lidar, ros 2, odometry, dataset
- https://arxiv.org/abs/2611.22047 · code: https://github.com/url-kaist/se3-livom-comfort
- comment: 3 pages, 2 figures, 2 tables. Overall winner of the COMFORT Challenge, IROS 2026 Workshop on Data in Field Robotics. Code: https://github.com/url-kaist/se3-livo
> This paper presents SE(3)-LIVOM, the overall winner of the COMFORT Challenge at IROS 2026. The challenge asks for the trajectory of a legged robot in the GrandTour dataset, whose scenes include collapsed buildings, construction sites and snowfields. SE(3)-LIVOM runs in real time on two LiDARs, one camera and an IMU. Its frontend extends SE(3)-LIO to multiple LiDARs and a camera. Adaptive downsampling keeps the time per scan near 35 ms within and across scenes. An online backend corrects drift with a plane bundle adjustment over submaps and an incremental pose graph. With a single configuration for all scenes, the system reaches an average ATE of 1.40 cm on the six test scenes. The code is …

### 5. Polygraph: Large-Scale Multi-Session Trajectory Optimization using Pose Graphs
- **2611.21163** · 2026-11-16 · score 14.0 · topics: SLAM
- Petar Lukovic, Tian Yi Lim, Marc Pollefeys et al.
- match: pose graph, indoor, odometry
- https://arxiv.org/abs/2611.21163
> Robots, vehicles, and wearable devices often traverse the same environment many times. Each pass produces its own trajectory from onboard visual or visual-inertial odometry. These trajectories are locally accurate but drift over time and live in unrelated coordinate frames. Turning many such independent trajectories into one globally consistent set is the large-scale multi-session trajectory optimization problem. Existing solutions largely work offline. All sessions must be available up front, one session is fixed as the reference frame, and a single fused map is then optimized. This paper presents Polygraph, a multi-session trajectory optimization pipeline that processes sessions online, …

### 6. High-Precision Docking of Differential-Drive Mobile Robots Through LiDAR and Vision Collaboration
- **2611.24191** · 2026-11-18 · score 12.0 · topics: Localization
- Zaide Zhang, Zheyuan Zhang
- match: apriltag, lidar, navigation
- https://arxiv.org/abs/2611.24191
> Precise docking requires a differential-drive robot to correct lateral offset through coupled rotation and translation within a short approach distance. We combine global navigation with terminal control using complementary LiDAR and visual observations. A line fitted to the cabinet front gives normal distance and heading. An AprilTag identifies the workstation; intersecting its center ray with the LiDAR plane determines tangential position. Taught observations define the docking reference and can cancel repeatable fixed biases under unchanged mounting and geometry. Lateral pre-alignment and continuous visual servoing coordinate the approach, with predictive stopping to account for …

### 7. EasyNav: A Modular Architecture for Real-Time Navigation Across Heterogeneous Robot Environments
- **2611.19894** · 2026-11-15 · score 12.0 · topics: Navigation
- Francisco Martín Rico, Francisco Miguel Moreno, Juan Sebastián Cely Gutiérrez et al.
- match: lidar, ros 2, indoor, navigation, planning
- https://arxiv.org/abs/2611.19894
- comment: 9 pages, 4 figures, 3 tables. Code: https://github.com/EasyNavigation
> Most robot navigation stacks implicitly bind mapping, localization, planning, and control to specific representations and data flows, yielding architectures hard to extend, compare experimentally, or reason about end-to-end timing. This is critical in heterogeneous scenarios, where multiple spatial representations, sensing modalities, and coordinate frames coexist and evolve at different rates. This paper presents a navigation architecture centered on an explicit, shared navigation state that serves as the sole interaction interface between modular components. Constraining mapping, localization, planning, and control to operate over this shared state enables interchangeable, …

### 8. Fly as Instructed: Refining World-Action Policies for UAV Vision-Language Navigation
- **2611.22883** · 2026-11-17 · score 12.0 · topics: VLN & Embodied Nav
- Zhexuan Zhou, Yanke Sun, Yuhan Zong et al.
- match: indoor, vision-language, navigation, real-world
- https://arxiv.org/abs/2611.22883
> Natural language-guided UAV navigation enables intuitive human-robot interaction and flexible autonomous flight in complex environments. However, reliable navigation requires accurate instruction following, continuous task progress tracking, and safe obstacle avoidance, which remain challenging for existing world-action models that primarily focus on action prediction. To address these limitations, we propose a world-action learning framework that integrates three complementary mechanisms: a language-conditioned action interface with targeted post-training for instruction-responsive motion, recurrent instruction-consumption prediction to track task progress and determine termination, and …

### 9. Learning and Verifying Progress: Closed-Loop Agentic Planning with Progress-Enhanced Execution for Long-Horizon Vision-Language Navigation
- **2611.20676** · 2026-11-16 · score 12.0 · topics: VLN & Embodied Nav
- Kangjie Zhou, Sukai Wang, Yuhan Xiao et al.
- match: vision-language, navigation, planning, dataset, real-world
- https://arxiv.org/abs/2611.20676
> Long-horizon vision-language navigation (VLN) requires agents to track instruction progress and recover from local errors before they propagate across subtasks. However, executors trained on expert trajectories encounter policy-induced state shifts during deployment, and their stop signals do not reliably indicate subtask completion. We introduce Learning and Verifying Progress for VLN (LeaP-VLN), an agentic VLN system that couples progress-aware execution with independent progress verification through plan--execute--verify--recover cycles. LeaP-VLN leverages progress both explicitly, through a progress verifier that verifies subtask completion before the agent advances and triggers …

### 10. CoSphere-SLAM: Multi-Agent Panoramic Gaussian Splatting SLAM with Spherical Loop Closure
- **2611.22235** · 2026-11-17 · score 11.0 · topics: SLAM
- Qi Shao, Zhihao Cao, Shuhao Zhai et al.
- match: pose graph, warehouse, slam, benchmark
- https://arxiv.org/abs/2611.22235
- comment: 9 pages, 4 figures, 7 tables. Project website: https://cosphere-slam.github.io
> Dense collaborative mapping is essential for search and rescue, building inspection, and warehouse automation, where panoramic cameras capture the entire surroundings in a single frame. Unlike pinhole agents that share views only at similar headings, panoramic agents observe overlapping scenes at any 3D orientation, yet searching full rotations also produces mutually consistent false loop closures across distinct symmetric rooms. Moreover, continuous monocular scale drift splits rigidly merged maps at revisited surfaces, while depth noise at short baselines distorts loop translation directions. To address these challenges, we propose CoSphere-SLAM, the first multi-agent Gaussian splatting …

### 11. Improving Zero-shot 3D Semantic Mapping in Offroad with Geometric Priors
- **2611.24696** · 2026-11-18 · score 11.0 · topics: Navigation, Semantic & Language Maps
- Eerik Alamikkotervo, Risto Ojala
- match: semantic map, foundation model, navigation, dataset
- https://arxiv.org/abs/2611.24696
> Semantic 3D mapping is a powerful representation that enables platform agnostic mobile robot navigation in challenging offroad conditions. Current vision foundation models can accurately predict semantics zero-shot on structured scenes but performance is compromised in natural environments. On the other hand, 3D point clouds encode valuable information for discriminating semantics in scenarios where vision foundation models fail. In this work, we propose fitting a sphericity-elevation distribution for each semantic class to act as geometric anchor. Only the points with the most confident vision foundation model predictions are considered when fitting to produce high quality geometric prior …

### 12. Bridging vision-language reasoning and learned control for legged navigation in the wild
- **2611.25215** · 2026-11-18 · score 10.0 · topics: Navigation
- Takahiro Miki, Robin Schmid, Manthan Patel et al.
- match: vision-language, navigation, planning, real-world
- https://arxiv.org/abs/2611.25215
- comment: 42 pages, 6 figures, 15 supplementary figures. Author's version of the article published in Science Robotics. Project page: https://roam-hiking.github.io
> Autonomous navigation in diverse real-world environments remains one of the greatest challenges in robotics. It demands both robust low-level motion control to handle diverse terrain and high-level reasoning to interpret environmental cues. We present ROAM (Robust Open-world Autonomous Mobility), a system that enables legged robots to perform kilometer-scale navigation in complex alpine and urban settings. ROAM combines the world knowledge of a Vision-Language Model (VLM), pre-trained on internet-scale data, with robust locomotion and local planning policies learned in simulation via reinforcement learning (RL). The VLM provides common-sense reasoning and semantic interpretation of the …

### 13. Sim-to-Real Room-Mediated Object-Goal Navigation with ROS 2 and Nav2
- **2611.19720** · 2026-11-15 · score 10.0 · topics: Navigation, VLN & Embodied Nav
- Matthew Chua, Adam Scicluna, Gavin Paul
- match: ros 2, navigation, real-world
- https://arxiv.org/abs/2611.19720 · code: https://github.com/Matthew-K-Chua/rpv-ros2-bridge
- comment: 9 pages. Accepted to ACRA (Australasian Conference on Robotics and Automation) 2026
> Although object-goal navigation (ObjectNav) approaches are usually evaluated in simulation, which offers scale and repeatable environments, real-world deployments are rarely examined beyond feasibility demonstrations. This paper presents the deployment of Room-Mediated Co-occurrence, an ObjectNav policy that reasons over Room Probability Vectors (RPVs), on two robotic platforms (Boston Dynamics Spot and Clearpath Robotics TurtleBot 4) through a robot-agnostic ROS 2 bridge. We study how these semantic priors generalise to physical environments and describe the adaptations required to transfer RPV from simulation to hardware, covering sensing, localisation, and the action interface. Across 66 …

### 14. AeroRSI: Recursive Self-Improvement for Aerial Vision-Language Navigation
- **2611.24077** · 2026-11-18 · score 10.0 · topics: VLN & Embodied Nav
- Shiwei Wu, Yuwen Pan, Zhi Li et al.
- match: vision-language, navigation, planner
- https://arxiv.org/abs/2611.24077 · code: https://github.com/starsholic/AeroRSI
- comment: 8-page main paper with references and supplementary material (15 pages); 5 figures, 13 tables. Code: https://github.com/starsholic/AeroRSI Project page: https:/
> Vision-language-action (VLA) models enable unmanned aerial vehicles (UAVs) to follow natural-language instructions, yet still fail frequently in closed-loop flight. Correcting these failures requires repairs, i.e., actions that avoid them at the states the policy itself reaches, which human pilots cannot label at scale and rule-based planners cannot supply reliably. In this paper, we present AeroRSI, a recursive self-improvement framework in which an aerial navigation policy iteratively learns from its own failures. Our key insight is that a failing policy should judge its own repairs by flying on from them. Judged in this way, its sampled actions and even rule-based proposals that hurt it …

### 15. VLAN: Vision-Language Accessible Navigation
- **2611.18346** · 2026-11-13 · score 10.0 · topics: VLN & Embodied Nav
- Jie Hu, Yu Zheng, Wenzhi Wu et al.
- match: vision-language, navigation, benchmark
- https://arxiv.org/abs/2611.18346 · code: https://github.com/InSAI-Lab/VLAN
- comment: Accepted to NeurIPS 2026 Evaluations and Datasets Track. 25 pages, 17 tables, 6 figures. Code: https://github.com/InSAI-Lab/VLAN
> Accessible mobility is user-conditioned rather than scene-intrinsic, as walkable paths for one embodiment are inaccessible to another. Yet, existing benchmarks evaluate traversability under a fixed and limited embodiment. We present Vision-Language Accessible Navigation (VLAN), containing 1,000 scenes, 20K navigation trajectories, and 160K keyframes across diverse lighting, environmental conditions, scene semantics, and path geometries. For each trajectory, VLAN provides embodiment-specific actions and accessibility features for legged and wheeled agents, including humanoid and quadruped robots and people with visual or mobility impairments, while everyday obstacles and accessibility labels …

### 16. sqrtVINS-Based 360 Visual-Inertial SLAM Systems: Hilti-Trimble SLAM Challenge 2026 Entry
- **2611.20568** · 2026-11-16 · score 9.0 · topics: SLAM
- Jungwoo Lee, Hogyun Kim, Jiwon Choi et al.
- match: ros2, indoor, slam, odometry
- https://arxiv.org/abs/2611.20568
- comment: 2026 Hilti x Trimble SLAM Challenge at ICRA 2026 (2nd Place in the SLAM Category)
> This report describes our submission to the 2026 Hilti-Trimble SLAM Challenge. The system is a 360-camera visual-inertial pipeline that uses only the provided dual-fisheye image streams and IMU measurements. First, raw images are preprocessed with low-light enhancement and static/dynamic masking, and then fed into a $\sqrt{\text{VINS}}$ frontend as the local odometry, with deep learning-based SuperPoint features, ELSED line segments, and LightGlue matching. The resulting trajectory is refined using a GTSAM-based backend that performs tightly-coupled factor graph optimization with SALAD global descriptor and visual bundle adjustment (BA). The backend performs local-to-global structureless …

### 17. Beyond Appearance: Where Forest Visual Place Recognition Actually Fails
- **2611.21996** · 2026-11-16 · score 9.0 · topics: Localization, Semantic & Language Maps
- Blake Matheson, Ben McShanag, Isabella Moffat et al.
- match: lidar, vision-language, place recognition, benchmark
- https://arxiv.org/abs/2611.21996
- comment: 10 pages, 6 figures, accepted to the Australasian Conference on Robotics and Automation (ACRA)
> Visual place recognition (VPR) in forest environments remains challenging because repetitive vegetation, and changes in illumination, season, and viewpoint can make distinct places appear similar and revisited places appear substantially different. In this paper, we investigate whether temporal, linguistic, structural, and geometric context can improve on an appearance-only descriptor, and what limits each representation when it does not. Using MegaLoc as the appearance-based baseline on the WildCross benchmark, we evaluate score-space and descriptor-space sequence matching, vision-language captions and reranking, scene-graph representations, and depth-derived stem graphs across …

### 18. BEV-Diffusion: Camera-Only Traversability Navigation with BEV Memory and Efficient Cross-Robot Adaptation
- **2611.24155** · 2026-11-18 · score 9.0 · topics: Navigation
- Iana Zhura, Timofei Kozlov, Dmitrii Plotnikov et al.
- match: lidar, indoor, navigation, planner
- https://arxiv.org/abs/2611.24155
> Robot navigation requires both an understanding of the scene and an efficient adaptation to new robots, yet current methods rely on expensive LiDAR sensors, long mapping and modular pipelines. We present BEV-Diffusion, a camera-only model that learns a bird's-eye view (BEV) traversability map, its uncertainty and the path in a single network. A frozen DINOv2 backbone encodes consecutive RGB frames, which inverse perspective mapping and Bayesian fusion lift into the BEV, and a ranking loss keeps outdoor traversability graded rather than binary, separating asphalt from grass (median 0.94 vs. 0.75). On this map, a transformer denoiser generates polar waypoints in a few DDIM steps, and …

### 19. A Hierarchical Onboard Vision-Language-Navigation Framework for Aerial Robots in Complex Environments
- **2611.23930** · 2026-11-18 · score 9.0 · topics: VLN & Embodied Nav
- Yuze Wu, Mo Zhu, Xingxing Li et al.
- match: vision-language, navigation, real-world
- https://arxiv.org/abs/2611.23930
- comment: 20 pages, 14 figures
> Unmanned Aerial Vehicles (UAVs) are expected to achieve semantic reasoning, intelligent decision-making, and long-horizon navigation under strict onboard constraints. While recent foundation-model-driven approaches have shown promising progress toward this goal, existing methods remain limited by challenges in 3D data availability, trajectory feasibility, long-horizon reasoning, and computational efficiency in complex environments. To bridge these gaps, we propose VLN-AR, a hierarchical vision-language-navigation (VLN) framework for aerial robots. VLN-AR decouples multimodal reasoning and low-level control, enabling structured prediction of 3D pose commands and navigation intentions that …

### 20. ZeroVLN: Learning to Navigate without Supervised Fine-Tuning of the VLM Brain
- **2611.26414** · 2026-11-19 · score 8.0 · topics: VLN & Embodied Nav
- Zixuan Huang, Yang Zhou, Guli Zhang et al.
- match: vlm, navigation, benchmark
- https://arxiv.org/abs/2611.26414
> Representative vision-language navigation (VLN) methods typically couple a vision-language model (VLM) brain with a learnable action head and fine-tune the VLM brain on navigation-domain data to predict geometric goals. However, such adaptation can substantially alter base VLM weights and degrade general visual capabilities. We introduce ZeroVLN, a slow-fast navigation framework that achieves effective navigation with zero navigation-domain SFT of the VLM brain. Rather than teaching the brain to predict geometric goals, we equip it with a semantic tool-calling interface for conveying movement decisions to an action expert in natural language. We first adapt the action expert to carry out …

### 21. Single-Controller Teleoperation and Multimodal Dataset Generation for a Mobile Manipulator
- **2611.24499** · 2026-11-18 · score 8.0 · topics: Mobile Manipulation
- Fardien Azizi, Sitor Sla, Christiaan Peppelman et al.
- match: mobile manipulat, dataset
- https://arxiv.org/abs/2611.24499
> Robot learning systems require synchronized, high-quality demonstrations that combine visual, proprioceptive, and action data. However, collecting such datasets with mobile manipulators is often slowed down by fragmented teleoperation interfaces and manual post-processing workflows. This paper presents an integrated framework for teleoperated multimodal data collection on a Clearpath Dingo-O mobile base equipped with a Kinova Gen3 Lite manipulator and an Intel RealSense RGB-D camera. The framework combines single-controller operation of the base, arm, and recording process with an automated ROS-based pipeline for data capture, image-quality filtering, temporal synchronization, …

### 22. M-CROSS: A Multisensor Simulation Dataset for SLAM across Water--Land Transitions
- **2611.19765** · 2026-11-15 · score 7.0 · topics: SLAM
- Yan Dong, Tianyi Wu, Junyu Yang et al.
- match: lidar, slam, dataset
- https://arxiv.org/abs/2611.19765
- comment: Submitted to ICRA 2027
> Water--land cross-domain robots require continuous localization across land, transition and underwater phases, where sensor characteristics and availability change abruptly. Existing datasets and conventional metrics are not designed to capture transition-induced degradation and failures. We present \textbf{M-CROSS}, to the best of our knowledge, the first multisensor simulation dataset and benchmark for SLAM across continuous water--land transitions. It provides synchronized LiDAR, sonar, stereo camera, IMU, DVL, and depth measurements; 6DoF pose ground truth; sensor-wise medium-state annotations; and medium-dependent sensor degradation models. We establish a transition-aware protocol …

### 23. Leaning Over to Reach Far-Away Objects
- **2611.19100** · 2026-11-14 · score 7.0 · topics: Localization
- Allen Devaraj, William Xie, Nikolaus Correll
- match: fiducial, planning, real-world
- https://arxiv.org/abs/2611.19100
- comment: 8 pages, 9 figures, 1 table. Under review at ICRA 2027. Videos and code at https://h12leaner.github.io/
> We study supported reaching to extend a humanoid robot's workspace by bracing against the environment for stabilization using a straightforward yet capable whole-body model predictive control (MPC) approach, exclusively with local sensing and fiducial markers. While typical solutions for whole body humanoid control aim at avoiding or accommodating contact, contact is explicitly required to reach objects placed on surfaces far out of normal reach. We employ sampling-based MPC for whole-body leaning, bracing, reaching, and recovery on a Unitree H1-2 humanoid. The controller runs in real-time at 34 Hz on a laptop, transfers sim-to-real, extends reach by about 50 cm beyond the unbraced standing …

### 24. Cognitive-Horizon Action Chunking: Memory-Guided Adaptive Reasoning for Embodied Navigation
- **2611.25587** · 2026-11-19 · score 7.0 · topics: VLN & Embodied Nav
- Weile Gong, Zijian Lu, Jiahao Zheng et al.
- match: foundation model, navigation, benchmark
- https://arxiv.org/abs/2611.25587 · code: https://github.com/phare111/chac
- comment: Code: https://github.com/phare111/chac
> Multimodal foundation models are advancing embodied navigation, but frequent inference incurs substantial computational cost. We present Cognitive-Horizon Action Chunking (CHAC), a training-free framework for memory-guided adaptive reasoning with a frozen navigation policy. Retained visual context, completion cues, and controller feedback determine the cognitive horizon, or how many cached waypoints the robot executes before refreshing its prediction. At the policy's stop request, local visitation history guides a bounded correction with at most one extra movement and no additional model calls. CHAC reduces vision-language model calls by 33.4% on HM3D-OVON and 64.7% on R2R-CE, with …

### 25. Learning to Move from and for Manipulation Policies: Spatializing Latent Action Representations for Goal-Pose-Free Mobile Manipulation
- **2611.25366** · 2026-11-19 · score 7.0 · topics: Mobile Manipulation
- Siyuan Zheng, Zhong Cao, Henry X. Liu
- match: mobile manipulat, navigation
- https://arxiv.org/abs/2611.25366
- comment: 11 pages, 6 figures. Project website: https://zsiyuan-eng.github.io/M4M/
> The success of manipulation policies is closely tied to the spatial relationship between the robot and the target object, as well as the task being performed, making the ability to adjust the robot's pose critical for successful execution. When the robot starts away from the task, such adjustments require coordinating navigation with local manipulation. Jointly training these capabilities incurs substantial computational and data costs, while navigating toward a predefined goal pose limits the flexibility needed to adapt to task-specific manipulation requirements. To address these challenges, we propose Learning to Move from and for Manipulation Policies (M4M), a framework that learns …

### 26. Accord: Universal Online Metric Localization and Dense Mapping from one Camera and an IMU
- **2611.25279** · 2026-11-18 · score 6.0 · topics: SLAM
- Jaafar Mahmoud, Arthur Movsesyan, Cuong Huynh et al.
- match: foundation model, slam, odometry, dataset
- https://arxiv.org/abs/2611.25279
> Dense metric mapping from a single camera and IMU remains challenging: visual-inertial odometry (VIO) provides metric motion but sparse geometry, whereas feed-forward depth models predict dense structure without ensuring metric scale. We present Accord, which constructs an accurate online dense metric map from any camera with an IMU. A VIO filter publishes metric poses, a depth foundation model conditioned on them predicts depth for short keyframe windows, and a factor graph fuses the resulting submaps. Recent work has explored several approaches to this problem. What is essential is the multi-view agreement (Accord), which is considered in SLAM as a source of geometric self-consistency. …

### 27. Facet-SLAM: Real-Time Triangle Splatting SLAM
- **2611.23935** · 2026-11-18 · score 6.0 · topics: SLAM
- Edward Beng Wai Tan, Siew-Kei Lam
- match: jetson, slam
- https://arxiv.org/abs/2611.23935 · code: https://github.com/edward62740/Facet-SLAM
> Dense SLAM systems based on 3D Gaussian splatting build maps that render photorealistically, but their surface geometry is poor, and obtaining a mesh requires extraction or fusion stages. Triangle splatting avoids this with surface primitives whose vertices can be triangulated directly into a connected mesh, yet SLAM with this representation has so far relied on photometric tracking, which is too slow for localization at sensor rate. We present Facet-SLAM, the first real-time triangle splatting SLAM system for RGB-D cameras. Fast geometric registration is the natural alternative, but it is not sufficient alone, since the mapper's optimization displaces triangles from the observed surface …

### 28. OrthoMark: Place Recognition with Point-Anchored Orthographic Height Mark
- **2611.20570** · 2026-11-16 · score 6.0 · topics: SLAM, Localization
- Haichuan Li
- match: lidar, slam, place recognition
- https://arxiv.org/abs/2611.20570
> LiDAR place recognition provides the loop closures of Simultaneous Localization and Mapping(SLAM). Perspective from Z-axis, a gravity-aligned scan is an orthographic map of the scene, and a revisit from another position and heading moves this map rigidly in the plane, a motion that a polar Fourier spectrum ignores and phase correlation recovers. Along the vertical, the heights of the returns describe the structures, but which heights are observed depends on the range, because the sensor's vertical field of view cuts nearby structures low; height thus misleads a global key, yet is decisive once two scans are aligned and compared cell by cell where they overlap. We present \method, a …

### 29. RecallFlow: Episodic Memory as the Source Distribution of Generative Robot Policies
- **2611.23731** · 2026-11-18 · score 6.0 · topics: Localization
- Xuji Zhang, Qilin Zhong, Zichen Zhang et al.
- match: relocalization, benchmark
- https://arxiv.org/abs/2611.23731
- comment: 17 pages, 7 figures, 17 tables
> Diffusion and flow-matching policies have become a standard choice for visuomotor imitation learning, owing to their ability to model multimodal action distributions. In memory-dependent manipulation, the robot must act on information that is no longer visible. Existing methods feed the observation history to the policy as an additional condition, while action generation still starts from Gaussian noise. However, the policy must then pick out the relevant target from a long and redundant history, leading to spurious correlations and unreliable decisions as the memory load grows. Additionally, the initial noise carries no information about what the robot has seen, leaving generation without …

### 30. CRA: Continuous Risk Assessment for Safety-critical Visual Navigation
- **2611.22080** · 2026-11-17 · score 6.0 · topics: Navigation
- Lihao Zheng, Ying Wu, Chen Jiang et al.
- match: lidar, navigation, real-world
- https://arxiv.org/abs/2611.22080
- comment: Project page: https://isaac-restaurant-cra.cra-demos.workers.dev
> Traditional safety-critical control methods often rely on predefined constraints that separate states into safe and unsafe regions. While recent studies have extended geometric safety toward semantic safety, real-world safety is rarely purely binary. The risk associated with an object or human can vary continuously with its physical properties, like motion, and interaction context; for example, a person carrying a heavy object or a hot object moving at high speed may require a different safety response from an ordinary static obstacle. In this paper, we propose a vision-based continuous risk assessment framework for safety-critical visual navigation. Our method uses RGB and LiDAR …

### 31. Hierarchical Admittance-Impedance Control for Mobile Manipulator Load Transfer
- **2611.24771** · 2026-11-18 · score 6.0 · topics: Mobile Manipulation
- Minghao Xu, Thushara Sandakalum, Christina Dao Wen Lee et al.
- match: mobile manipulat
- https://arxiv.org/abs/2611.24771
- comment: Accepted at the International Symposium on Robotics Research (ISRR 2026); 5 figures
> This paper presents a hierarchical admittance-impedance controller that combines an inner Cartesian impedance controller, an outer 6D admittance supervisor, and workspace-aware mobile-base assistance for guided load transfer. The method is motivated by assistive tasks such as airport baggage handling, where a robot should support a payload while a human worker guides its motion through small physical forces. Following an interaction-role interpretation of admittance and impedance, the torque-controlled Franka Research 3 manipulator behaves as a Cartesian impedance at the robot-object interface, providing compliant load support around a commanded equilibrium pose. At the human-facing …

### 32. Body Schema Policy: Body as the Vision-Action Interface for Efficient Robot Loco-Manipulation
- **2611.22713** · 2026-11-17 · score 6.0 · topics: Mobile Manipulation
- Lechen Zhang, Chenyuan Chen, Muxin Zhou et al.
- match: mobile manipulat, foundation model
- https://arxiv.org/abs/2611.22713
> Currently, robots can learn whole-body loco-manipulation through scale: the strongest policies have billions of parameters and still need task-specific fine-tuning. Humans have limited processing capacity, yet learn and act efficiently through a body schema that organizes what they see and how they move. We introduce Body Schema Policy (BSP), an imitation learning policy that builds such a schema into the vision-action interface. Its latent body schema places joint and link tokens on the robot's kinematic tree, where learned screw motions carry features between links. Through body-queried vision, each body part retrieves its own visual evidence, which conditions the denoising of its …

### 33. Cooperative Mobile Manipulation using Learned Dynamical Systems
- **2611.21198** · 2026-11-16 · score 6.0 · topics: Mobile Manipulation
- Saray Bakker, Wendelin Böhmer, Javier Alonso-Mora
- match: mobile manipulat
- https://arxiv.org/abs/2611.21198
- comment: Preprint version, 15 pages, 4 figures, 2 tables
> Cooperative mobile manipulation requires robots to coordinate their motions while ensuring whole-body collision avoidance and preserving task-relevant behaviors. We propose CALDS (Cooperative Adaptation of Learned Dynamical Systems), a framework that enables mobile manipulators to adapt learned single-agent behaviors for coordinated execution. Building on individual dynamical systems (DSs) learned from demonstrations, CALDS enables cooperative adaptation through two key components: Cooperative Policy Selection, which identifies compatible combinations of learned policies, and Temporal Adaptation, which ensures collision-free cooperation while preserving the spatial structure and convergence …

### 34. DEFDVO: Deformable Deep Visual Odometry for Equirectangular Images
- **2611.19095** · 2026-11-14 · score 5.0 · topics: SLAM
- Burak Sevsay, Egor Bondarev, Erkut Akdag
- match: odometry, benchmark, real-world
- https://arxiv.org/abs/2611.19095 · code: https://github.com/BurakSevsay/DEFDVO
- comment: Accepted to WACV 2027
> Omnidirectional ($360^\circ$) cameras capture the full surrounding scene in every frame, providing a strong advantage for visual odometry (VO) over pinhole sensors with a limited field of view. However, their equirectangular projection (ERP) introduces latitude-dependent distortion, an artificial seam at the image border, and a sampling bias toward the poles. Existing $360^\circ$ VO methods address these challenges only partially. DEFDVO closes this gap with a patch-based deep VO method that operates directly on ERP imagery, combining spherically initialized deformable feature extraction, end-to-end seam-aware estimation, and spherical-gradient patch selection. The deformable feature …

### 35. One Affinity, Two Axes: Bidirectional Slot Attention for Iterative Aggregation across the Structure--Detail Spectrum in Visual Retrieval
- **2611.24371** · 2026-11-18 · score 5.0 · topics: Localization
- Zihang Wang, Wenkai Zhu, Lingdong Kong et al.
- match: foundation model, place recognition, benchmark
- https://arxiv.org/abs/2611.24371
> Aggregating dense patch tokens into compact and discriminative global descriptors is central to visual retrieval. Although foundation models provide rich local features, existing aggregation heads still rely on single-pass mappings and lack an explicit mechanism to coordinate structural and fine-grained cues. Therefore, we propose Bidirectional Slot Attention (BiSA), which reformulates aggregation as an iterative coupled system. Cross-Axis Consensus (CAC) progressively refines learnable slots by interpreting a single shared token--slot affinity along two complementary axes. Along the competition axis, slots vie for each token under a temperature shared across all of them, determining token …

### 36. Beyond Easy Clients: Difficulty- and Improvement-Aware Aggregation for Federated Reinforcement Learning in Robot Navigation
- **2611.25637** · 2026-11-19 · score 5.0 · topics: Navigation
- Ye Lin Tun, Chu Myaet Thwal, Eui-Nam Huh et al.
- match: warehouse, navigation
- https://arxiv.org/abs/2611.25637
- comment: 12 pages, 8 figures, 5 tables
> Federated reinforcement learning enables a fleet of robots to jointly learn a shared navigation policy without exchanging raw experience. In practice, however, the robots rarely operate in the same conditions: an open aisle is far easier to navigate than a cluttered room, and takes less learning to master. Standard federated aggregation rules ignore this. Uniform averaging weights every client equally, whether or not it is still learning, and weighting by episode return is worse, since easy environments permit high returns by construction. Both failures stem from what we call the \emph{plateau problem}: once a client masters its environment, its updates carry little new information even …

### 37. Navigating Robots from Unknown and Uncalibrated Exocentric Cameras via Map Estimation
- **2611.23894** · 2026-11-18 · score 5.0 · topics: Navigation
- Raul Steinmetz, Raphael Druon, Yusuke Yoshiyasu et al.
- match: indoor, navigation, benchmark
- https://arxiv.org/abs/2611.23894
- comment: 8 pages, 4 figures
> Exocentric cameras, mounted on walls or ceilings in indoor environments, offer wider vantage points and are less easily occluded than robot-mounted cameras, making them an appealing alternative for perception in robot navigation algorithms. Previous methods that use such cameras, however, require their pose and intrinsics to be known before deployment, demanding calibration that is time-consuming, requires specialized personnel, and must be repeated whenever a camera moves or a new room is navigated. We propose Robot-centric Obstacle Maps from Unknown and uncalibrated eXocentric cameras (ROMUX), an agent that navigates a robot toward point goals while avoiding obstacles using exocentric …

### 38. Beyond Episodic Recall: Experience-to-Knowledge Evolution for Lifelong Embodied Navigation
- **2611.22321** · 2026-11-17 · score 5.0 · topics: VLN & Embodied Nav
- Weitao An, Chenghao Xu, Xu Yang et al.
- match: multi-floor, navigation
- https://arxiv.org/abs/2611.22321
> Lifelong embodied navigation requires agents to accumulate experience through continuous interaction and reuse it for subsequent goal searches. Existing memory-enhanced methods typically retain historical observations or construct structured scene representations. However, storing observations or high-dimensional semantic embeddings incurs growing storage costs. Meanwhile, structured representations support retrieval and semantic reasoning but do not explicitly evolve accumulated experience into environment-specific knowledge. To address these limitations, we propose Experience-Evolving Memory (EvoNav), a novel two-timescale memory framework. It organizes semantic observations, spatial …

### 39. Evaluating Language Models as Spatial Priors for Object-Goal Navigation
- **2611.18123** · 2026-11-13 · score 5.0 · topics: VLN & Embodied Nav
- Jun Miura
- match: llm, navigation
- https://arxiv.org/abs/2611.18123
> Semantic exploration methods for object-goal navigation use large language models (LLMs) to score how strongly a target object is associated with a room type or with a nearby object. This paper considers obtaining from the LLM a spatial prior instead: a distribution over the position of the target in a room. We evaluate whether two open-weight LLMs, Qwen3.5-27B and Gemma-4-31B-it, can provide such a prior. Using real room layouts from CubiCasa5K and ScanNet, we measure the likelihood the models assign to real and perturbed layouts, and the layouts they generate. The object frequencies and room sizes of the generated rooms follow the room type, but the proximity of the objects to the walls …

### 40. WinDEX: Metric 3D Hand Motion Reconstruction in the Wild for Dexterous Teleoperation and Policy Learning
- **2611.21143** · 2026-11-16 · score 4.0 · topics: SLAM
- Hongyu Ma, Hairong Qu, Shiqi Zhao et al.
- match: slam, odometry, dataset, real-world
- https://arxiv.org/abs/2611.21143
> Human manipulation data are widely used to train robots for human-like dexterity. However, low-cost, large-scale collection in the wild remains challenging. Existing methods remain limited in geometrically grounded metric-scale reconstruction, real-world generalization and inference speed. We present WinDEX, integrating (1) geometric-temporal optimization for metric 3D hand annotation from in-the-wild egocentric stereo videos, combined with visual-inertial SLAM for world-frame reconstruction; (2) WinDEX-Net, an end-to-end, fisheye-native network combining calibrated stereo, local detail and temporal context, with a data-model flywheel of model-assisted annotation and retraining; (3) …

## Các bài còn lại (chỉ tiêu đề)
- [4.0] Mapping the Wind to Find the Source: Online Physics-Informed Gas Source Localization with Mobile Robots — 2611.25067
- [4.0] FlowRow: Learning Navigation Behaviors in Agricultural Environments with Long-Horizon Goal-Conditioned Flow Matching Policies — 2611.21035
- [4.0] Technical Report of Auriga's 1:10 Scale Autonomous Vehicle Robot — 2611.18855
- [4.0] JointGV: Structure-Aware Correction of Visual World Models with Parallel Graph Dynamics for Long-Horizon Modeling — 2611.22543
- [3.3] FG-GraphBench: Benchmarking and Enhancing Fine-Grained Visual Understanding with Multimodal Scene Graphs — 2611.25408
- [3.0] Stereo Visual Odometry with In-the-Loop Geometric Feed-Forward Models Towards Dense Metric Mapping — 2611.25445
- [3.0] JEPA4R: Embodied JEPA World Models with 4D Point Planning — 2611.19771
- [3.0] Passage-Focused Soft Coordination for Hierarchical Multi-Robot Navigation in Bottleneck Environments — 2611.18877
- [3.0] Remember, Replay, Adapt: Learning from Past Experience in Online Vision-and-Language Navigation — 2611.19901
- [3.0] Toward Planning Representations That Separate Task Structure from Visual Content — 2611.19621
- [2.0] Proprioceptive Simultaneous Base and Terrain Elevation Estimation for Legged Robot Locomotion — 2611.24310
- [2.0] A Geometric Observer for Visual-Inertial Odometry using Optical-Flow Constraints — 2611.20098
- [2.0] Fuzzy Explainable Continual Hierarchical Reinforcement Learning for Robotic Navigation — 2611.20427
- [2.0] VLN-Flash: Parallel Action Decoding with Adaptive Execution for Vision-and-Language Navigation — 2611.19287
- [1.5] Emerging Vertical Power Delivery in AI Data Centers: Challenges and Solutions — 2611.21982
- [1.5] MaskSCD: Bitemporal Mask Classification for Semantic Change Detection in Remote Sensing Images — 2611.18350
- [1.0] Pressure Drop: Gravity Vector Estimation from a Distributed Barometric Pressure Sensor Array — 2611.23120
- [1.0] RoboDx: Repair and Diagnosis of Faults in Robot Software — 2611.23816
- [1.0] AlphaTruck: A Platform for High-Speed Off-Road Autonomy on Unstructured Terrain — 2611.19730
- [1.0] PSK: A Matrix-Free Single-Loop Method for K-Level Physics-Based Control — 2611.19660
- [0.9] EfficientVPR: Toward Efficient Visual Place Recognition via Scene-Aware Prompt Tuning and Adaptive Feature Enhancement — 2611.22506
- [0.9] Selective Sensor Acquisition for Multimodal Place Recognition — 2611.20730
- [0.3] SoU-RHS: Bayesian Structured Sparsity for Compact Architecture Recovery in CNNs — 2611.24166
- [0.3] Explainable Federated Learning via Global-Local Attribution Alignment — 2611.20445
- [0.0] Fixing the Last Mile: Failure-Aware Image Restoration with Region-Specific Guidance — 2611.26456
- [0.0] Efficient Multi-View Generation with Iterative Global-Local Proxy Attention — 2611.20703
- [0.0] Cooperative Transport of Unknown Objects by Distributed Effort Regulation in Multi-agent Systems — 2611.19731
- [0.0] Hydrodynamics of robotic micro-swimmers in confinement — 2611.24631
- [0.0] Continuous Noisy-Loop Models — 2611.24213
- [0.0] Training Language Models for Introspective Oversight — 2611.23365
