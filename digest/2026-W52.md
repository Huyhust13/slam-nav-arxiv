# Digest arXiv SLAM/Navigation — 2026-W52
_Tạo lúc 2026-12-27 18:22 UTC · 84 bài mới · 40 bài điểm cao nhất bên dưới (ngưỡng ≥ 3)_

## Số bài theo topic
| Topic | Tuần này | TB 4 tuần trước | Δ |
|---|---:|---:|---:|
| SLAM | 21 | 25.5 | -18% |
| Localization | 12 | 19.8 | -39% |
| Navigation | 13 | 18.2 | -29% |
| Semantic & Language Maps | 10 | 18.2 | -45% |
| VLN & Embodied Nav | 22 | 22.0 | +0% |
| Failure & Safety | 3 | 3.2 | -8% |
| Mobile Manipulation | 7 | 12.5 | -44% |


## Bài điểm cao (đọc kỹ)
### 1. Can NVIDIA Alpamayo2-Edge-Robotics Replace Nav2? Lessons from Testing a Vision-Language-Action Model for Indoor Navigation
- **2612.31680** · 2026-12-18 · score 24.0 · topics: Navigation, VLN & Embodied Nav
- Pablo Valle, Paola Roggero, Julio Sebastian Zevallos et al.
- match: lidar, nav2, indoor, vision-language, navigation, benchmark
- https://arxiv.org/abs/2612.31680
> Vision-Language-Action (VLA) models aim to guide autonomous robots directly from RGB observations and natural-language instructions without requiring prebuilt maps. NVIDIA recently introduced Alpamayo 2 Edge for Robotics and reported strong results on indoor route-following and object-goal navigation benchmarks. However, independent closed-loop evaluations comparing foundation VLA navigation against conventional modular stacks in realistic robotic setups remain limited. To this end, this paper presents an empirical comparison of zero-shot Alpamayo, Alpamayo wrapped with a reactive LiDAR safety shield (Alpamayo + shield), and a modular ROS 2 Nav2 baseline across two legged robots (the …

### 2. STORM: Semantic Topological Object Retrieval and Mapping using Vision-Language Models
- **2612.35226** · 2026-12-21 · score 17.0 · topics: Semantic & Language Maps
- Iván del Pino, Anaís Garrell, Alberto Sanfeliu
- match: open-vocabulary 3d, scene graph, vision-language, navigation, benchmark, real-world
- https://arxiv.org/abs/2612.35226
- comment: 9 pages, 2 figures
> Open-vocabulary 3D scene graphs enable rich semantic querying, yet while they excel in simulation, they remain fragile in physical deployments. Dense geometric-semantic fusion tightly couples open-set features with metric geometry, leaving representations vulnerable to real-world localization noise, depth artifacts, and segmentation errors. These unmodeled perturbations trigger cascading metric failures, such as depth smearing and entity duplications, compromising map reliability under non-ideal conditions. To address these limitations, we present Semantic Topological Object Retrieval and Mapping (STORM), a novel viewpoint-centric paradigm that shifts focus from noise-sensitive 3D object …

### 3. NeuROAM: A Dataset for Large-Scale, Heterogeneous, Multi-Robot SLAM with Real Communication Measurements
- **2612.40204** · 2026-12-24 · score 16.0 · topics: SLAM
- Aniket Gupta, Zihao Dong, Ajinkya Bhandare et al.
- match: degenera, lidar, elevator, slam, odometry, dataset
- https://arxiv.org/abs/2612.40204
- comment: 24 pages (20 + 4 supplementary), 14 figures, 6 tables
> Reliable collaborative SLAM (C-SLAM) requires robots to perceive robustly enough to remain localized independently, associate observations across viewpoints and platforms while rejecting false matches from perceptual aliasing, and communicate over intermittent, bandwidth-limited links. Existing multi-robot datasets capture only subsets of these challenges. We present the Northeastern University Robotic Observation and Mapping (NeuROAM) dataset, collected simultaneously by five heterogeneous robots on Northeastern University's Boston campus. NeuROAM comprises 67 sequences spanning 3.95 h and 12.7 km across 14 floors of two buildings and outdoor routes, including 28 elevator rides. The robots …

### 4. TriNav-UAV: Benchmarking Task-Dependent Behavior in Aerial Vision-Language Navigation
- **2612.32189** · 2026-12-19 · score 16.0 · topics: VLN & Embodied Nav
- Jie Qiu, Xun Huang, Linwei Dai et al.
- match: lidar, indoor, vision-language, navigation, benchmark
- https://arxiv.org/abs/2612.32189
- comment: 14 pages, 6 figures, 7 tables. Jie Qiu and Xun Huang contributed equally. Corresponding author: Chenglu Wen
> Indoor aerial Vision-and-Language Navigation (Aerial VLN) is a fundamental capability for autonomous drones operating in complex 3D environments. It encompasses three distinct tasks: Category ObjectNav (CatON), Instance ObjectNav (InsON), and Route-following VLN (RfVLN). The same object may play different roles across these tasks, leading to different navigation decisions. However, existing benchmarks typically evaluate these tasks independently in different scenes, making it difficult to disentangle the effects of target semantics from those of scene variations on agent actions. To address this limitation, we introduce TriNav-UAV, a unified benchmark connecting the three tasks through …

### 5. Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions
- **2612.41457** · 2026-12-24 · score 13.0 · topics: Semantic & Language Maps
- Shengqiong Wu, Michael Ying Yang, Long Chen et al.
- match: scene graph, foundation model, navigation
- https://arxiv.org/abs/2612.41457
- comment: 74 pages, 29 figures, 13 tables. Project page: https://scene-graph.github.io/survey/
> Scene graphs were introduced to describe the objects in an image and the relations between them. Researchers have since extended them to environments observed from many viewpoints, to scenes that change over time, and to states over which embodied agents plan and act. Multimodal foundation models are trained to answer questions about objects, their attributes, and their relations without explicit scene graphs, so it is not evident when an explicit scene graph is worth building. This survey examines that question for scene graphs extracted at test time to reason or act, and for those used in training. We study scene graphs of images, text, videos, 3D scenes, and 4D sequences, how they …

### 6. MARO: Bounding Heading Drift in Single-Chip Radar Odometry with Indoor Walls
- **2612.39231** · 2026-12-23 · score 12.0 · topics: SLAM
- Tingwei Chen, Yunxiao Shi, Pengshuo Li et al.
- match: lidar, indoor, odometry, dataset
- https://arxiv.org/abs/2612.39231
- comment: 16 pages
> Single-chip millimeter-wave radars keep working in smoke, dust and darkness, but their odometry drifts, mostly in heading. Doppler measures translation but not rotation, so heading is integrated from frame-to-frame rotations and its error grows without bound. Existing systems add an inertial measurement unit (IMU) or remove the accumulated error afterwards through loop closure. We observe that indoor walls provide a heading reference that does not drift. Most indoor buildings are laid out along two orthogonal wall directions, so a scan that sees such walls measures the heading up to a $90^\circ$ ambiguity. In three test buildings of the IQ1M dataset, 91% of the lidar frames show such walls. …

### 7. Fast-CogNav: Efficient Cognitive Process Modeling for Object Goal Navigation with LLMs
- **2612.38771** · 2026-12-23 · score 12.0 · topics: Semantic & Language Maps, VLN & Embodied Nav
- Yihan Cao, Jiazhao Zhang, Zhinan Yu et al.
- match: scene graph, llm, navigation, planning
- https://arxiv.org/abs/2612.38771
> Object goal navigation (ObjectNav) requires an agent to find an object of a specified category in an unfamiliar environment. Visual foundation models have improved object recognition, but agents often rely on policies learned in simulation or hand-crafted rules to decide where to search next. Large language models (LLMs) can guide these decisions, yet repeated visual inference and LLM queries introduce delays at each navigation step. Inspired by how humans update their cognitive states during object search, CogNav models navigation as transitions among five states. We present Fast-CogNav, which preserves this formulation while reducing the cost of perception, scene graph construction, and …

### 8. ResetGuard: Preparing Context Resets Ahead of Demand in On-Device Streaming Vision-Language Navigation
- **2612.38133** · 2026-12-23 · score 12.0 · topics: VLN & Embodied Nav
- Seungtae Hong, Seongjin Yun, Jeong-Si Kim
- match: jetson, vision-language, navigation, benchmark
- https://arxiv.org/abs/2612.38133
- comment: 8 pages, 3 figures, 6 tables
> A streaming vision-language navigation policy can meet its average decision budget yet stall whenever it reconstructs bounded context. ResetGuard's Exact lifecycle reuses visual features by observation identity without retraining. Its Early lifecycle prepares the deterministic reset prefix in isolated future key-value state. Preparation resumes between transformer blocks on the live worker, and only a complete plan matching the reset request activates. Across two official StreamVLN checkpoints and 32- and 64-step resets, both match the actions and generated tokens of full recomputation on common inputs. On a Jetson AGX Orin, the benchmark checkpoint's 32-step reset round trip falls from 2.1 …

### 9. Embodied Agents of Chaos: Characterizing Interaction Vulnerabilities in Foundation-Model-Driven Robots through Situated Red Teaming
- **2612.35217** · 2026-12-21 · score 11.0 · topics: Mobile Manipulation
- Tuğçe Nur Pekçetin, Michael F. Xu, Bilge Mutlu
- match: integrity, mobile manipulat, foundation model
- https://arxiv.org/abs/2612.35217
- comment: Accepted at the 2027 ACM/IEEE International Conference on Human-Robot Interaction (HRI '27). 9 pages, 3 figures. Supplementary materials and adjudicated dataset
> Multimodal foundation models enable open-ended human-robot interaction, yet their sensitivity to conversational, perceptual, and environmental cues can expose interaction vulnerabilities with physical consequences. We investigate these vulnerabilities through situated red teaming, an auditing methodology where human adversaries iteratively probe deployed robots during live tasks. In a two-week deployment, eight teams conducted 78 annotated adversarial trials across three embodiments: a desktop robot, a wheeled assistant, and a mobile manipulator. Testers elicited constraint violations in 70.5% (55/78) of trials, spanning task integrity, authorization, information handling, safety, and …

### 10. HyViGS-SLAM: Hybrid Gaussian Splatting SLAM with Classical Visual-Inertial Estimation and Geometric Foundation Model
- **2612.41122** · 2026-12-24 · score 10.0 · topics: SLAM
- Junxiang Pang, Lipu Zhou
- match: foundation model, slam, dataset, real-world
- https://arxiv.org/abs/2612.41122
> Gaussian Splatting (GS) enables SLAM systems to construct dense maps with high-quality rendering, but balancing localization accuracy, rendering quality, and computational efficiency remains challenging. Classical sparse SLAM provides efficient localization but limited geometric priors for Gaussian mapping, while learning-based dense visual estimation introduces substantial computational costs. Geometric foundation models (GFMs) offer an alternative by providing dense geometric priors through feed-forward inference. Therefore, we propose HyViGS-SLAM, an efficient hybrid GS-SLAM system that combines classical visual-inertial estimation with GFM in an asynchronous architecture. A classical …

### 11. Anytime Spatio-Semantic 3D Grounding for Online Navigation
- **2612.38041** · 2026-12-22 · score 10.0 · topics: Navigation
- Andrew Jong, Omar Alama, Junyang Zhang et al.
- match: warehouse, llm, navigation, planner, real world
- https://arxiv.org/abs/2612.38041
- comment: In-review
> Safe robot navigation often requires satisfying semantic and spatial constraints disclosed via natural language, beyond the capabilities of existing works that focus on collision avoidance and goal reaching. A quadrotor told not to fly under a bridge or a quadruped instructed to avoid coned-off regions must be able to reason about spatially referenced regions. In this work, we present Quarry; an embodiment-agnostic online perception and grounding system that models semantic and spatial constraints explicitly as continuously-scored 3D volumes in an evolving map, abstracting away complex perception into artifacts understood by traditional planners. Quarry maintains an open-vocabulary feature …

### 12. Learning-Based Cost Functions for Improved Autonomous Navigation in Confined Terrains
- **2612.31010** · 2026-12-18 · score 10.0 · topics: Navigation
- Anton Pollak, Fabio Hübel, Pascal Roth et al.
- match: planners depend on carefully tun, navigation, planner, dataset, real-world
- https://arxiv.org/abs/2612.31010
- comment: Project page: https://acpoll.github.io/research/learning-based-cost-functions/
> Navigation through confined terrains, such as narrow corridors or cluttered environments, poses a significant challenge for trajectory planners. Both gradient- and sampling-based planners depend on carefully tuned, terrain-aware cost functions to avoid local minima. However, designing such terms manually is brittle, environment-specific, and hard to scale. In this work, we present a gradient-based planner that backpropagates through a learned, differentiable Forward Dynamics Model (FDM) to optimize finite-horizon action sequences for a legged robot. To reduce sensitivity to local minima without manual cost design, we introduce an Iterations-to-go (I2G) model, a small neural network that …

### 13. Reactive Control for Discrete Action Vision-Language Navigation: Bridging CoT-VLN Planners and Safe Execution
- **2612.35640** · 2026-12-21 · score 10.0 · topics: VLN & Embodied Nav
- Lakmina Gamage, Vishwani Geeganage, B. H. Sudantha et al.
- match: vision-language, navigation, planner
- https://arxiv.org/abs/2612.35640
- comment: Presented at IEEE International Conference on Responsible Artificial Intelligence (IRAI) 2026
> Discrete vision-language navigation systems face a critical planning-execution gap as planners predict action chunks while agents execute commands step-by-step, unable to respond to obstacles appearing during execution. This problem is amplified in modern Chain-of-Thought Vision-Language Navigation (VLN) systems where inference takes several seconds. We address this with a hierarchical architecture that inserts a learned low-level controller between a frozen Vision-Language Model (VLM) planner (FantasyVLN) and the Habitat simulator. The controller operates at every action step, receiving depth observations and VLM commands, deciding whether to execute, override, or hold position. Our …

### 14. Canvas-VLN: From Future Plans to Execution-Grounded Memories for Vision-Language Navigation
- **2612.29957** · 2026-12-18 · score 10.0 · topics: VLN & Embodied Nav
- Hansheng Liang, Junyuan Liang, Yakun Fang et al.
- match: vision-language, navigation, planning
- https://arxiv.org/abs/2612.29957 · code: https://github.com/Haidarshow/Canvas-VLN
- comment: 23 pages, 7 figures, 7 tables
> Vision-and-Language Navigation (VLN) requires an agent to make long-horizon, closed-loop decisions in continuous environments by following natural-language instructions. Existing trajectory-based approaches typically treat trajectories as disposable action outputs, while representing historical context using sequences of raw observations or textual action chunks. Consequently, future planning and past execution experience reside in different representation spaces. We present Canvas-VLN, a unified canvas-trajectory navigation framework in which pixel trajectories serve three roles: supervision targets, online plans, and navigation memory. The model predicts a future pixel trajectory on the …

### 15. LEVEL: Calibrating the LiDAR Elevation Offset to Suppress Vertical Drift in LiDAR Odometry
- **2612.34621** · 2026-12-21 · score 9.0 · topics: SLAM
- Lingtong Zhong
- match: lidar, odometry, dataset
- https://arxiv.org/abs/2612.34621
- comment: 13 pages, 10 figures, 8 tables
> Vertical drift, the growth of pitch and height errors with travelled distance, is a well-known weakness of LiDAR odometry on road vehicles. Several open-source pipelines rotate the KITTI beams upward by a hard-coded 0.205 deg, but how this intrinsic calibration constant is obtained, how it affects the odometry and whether other sensors require one have not been explained. For spinning multi-beam LiDARs, we show that it compensates an effective elevation offset common to all beams. An offset of 0.05 deg to 0.2 deg bends flat ground into a shallow cone in every scan, which scan-to-map registration converts into a pitch drift of 17 to 35 deg/km per degree of offset. We present LEVEL, a plug-in …

### 16. StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render
- **2612.39090** · 2026-12-23 · score 9.0 · topics: Semantic & Language Maps
- Yanzuo Lu, Tian Ye, Yitong Li et al.
- match: semantic map, amr
- https://arxiv.org/abs/2612.39090
- comment: Project Page: https://nvlabs.github.io/Sana/Sol-Engine/StreamRender-H3/
> Interactive worlds must maintain deterministic state transitions under user input while synthesizing coherent, photorealistic video in real time. Purely neural world models offer flexible visual appearance, while struggling with exact geometry, physics, and persistent map consistency over long play sessions. Conventional game engines enforce executable rules and reliable state, though visual fidelity still relies on bespoke 3D assets and shaders. We present StreamRender-H3, a real-time interactive rendering framework that decouples world simulation from visual synthesis across a flat semantic map interface. A code game engine maintains maps, physics, collisions, and camera poses, sending …

### 17. MAC-Nav: Multi-Agent Collaborative Navigation via Text-Based Reasoning Trace Sharing
- **2612.40565** · 2026-12-24 · score 9.0 · topics: VLN & Embodied Nav
- Li Wang, Yi Gao, Yasin Yazicioglu
- match: indoor, vlm, navigation, planning
- https://arxiv.org/abs/2612.40565
> Embodied navigation requires autonomous agents to perceive, reason, and act within unseen 3D environments, yet existing approaches either rely on pre-built maps without semantic understanding or operate as single-agent VLM systems with no mechanism for inter-agent collaboration. We present MAC-Nav, a training-free multi-agent collaborative navigation framework that repurposes Chain-of-Thought (CoT) reasoning traces as an inter-agent communication channel, consisting of a negation-aware CoT Parser that extracts structured five-field messages (location, explored areas, observed objects, target status, and navigational intent) and a Coordinator that periodically injects these messages into the …

### 18. AeroDive: Skydive as a Zero-Shot Pilot for Aerial Vision-Language Navigation
- **2612.30655** · 2026-12-18 · score 9.0 · topics: VLN & Embodied Nav
- Jiabin Lou, Chenxi Sang, Haobo Zhou et al.
- match: vision-language, navigation
- https://arxiv.org/abs/2612.30655 · code: https://github.com/Admire-ljb/AeroDive
> In aerial vision-language navigation, a landmark that distinguishes a target may leave the camera's field of view before the target's finer details become visible. We present AeroDive, a zero-shot framework that enables Skydive to pilot a simulated drone as a robot-use agent. Given a language instruction, Skydive combines five synchronized views with motion feedback to plan short paths, select a site for depth-guided descent and decide whether to stop after a closer look. For continuous flight, we derive a speed bound from the earliest position at which the pilot can combine the required views and the distance needed for inference and braking. We relate the choice of descent site to the …

### 19. Whole-Body Coordination in Mobile Manipulation: When, How, and to What End?
- **2612.37522** · 2026-12-22 · score 9.0 · topics: Mobile Manipulation
- Douyu Wu, Yinghua Hong, Gengxiong Zhuang et al.
- match: mobile manipulat, planning, benchmark, real-world
- https://arxiv.org/abs/2612.37522
> We focus on whole-body coordination, a central problem in mobile manipulation. Body motion shapes what the hands can reach and exert, while physical interaction constrains how the body can move. For example, a good position for reaching a door handle may leave little room to pull it open, so the robot must start off to one side or move back as it pulls. Prior surveys largely study mobile manipulation by embodiment, planning method, or learning paradigm in isolation rather than comparing how systems coordinate. That comparison is pressing as module boundaries blur: robot-use agents issue motion commands via tools or code, learned policies assist task planning, and whole-body controllers …

### 20. Blink: Efficient Egocentric Video Labeling for Robot Foundation Models
- **2612.40092** · 2026-12-23 · score 8.0 · topics: SLAM
- Runyu Lu, Shenggui Li, Ang Chen et al.
- match: foundation model, slam, dataset
- https://arxiv.org/abs/2612.40092
- comment: 27 pages, 15 figures
> Robot foundation models are increasingly trained on egocentric video, recorded by people who wear head-mounted cameras while performing everyday tasks. The largest corpora already exceed a million hours. Before such video can be used for training, every frame must be labeled with the poses of the wearer's head and hands. Existing labeling pipelines obtain the head pose by running visual Simultaneous Localization and Mapping (SLAM) on every frame, which accounts for 74%-85% of their end-to-end time and makes their GPU cost grow linearly with the size of the corpus. We observe that SLAM is designed for arbitrary video, whereas egocentric manipulation video is much narrower: the head moves …

### 21. LiZARD: Probabilistic Implicit LiDAR Mapping with Non-Carving Distance Priors
- **2612.39901** · 2026-12-23 · score 8.0 · topics: SLAM
- Matthew McDermott
- match: lidar, real-world
- https://arxiv.org/abs/2612.39901 · code: https://github.com/mcdermatt/LiZARD
- comment: 18 pages, 9 figures, 14 tables
> Robust 3D mapping across structured and unstructured environments remains a critical bottleneck for autonomous systems, as existing LiDAR representations struggle to balance sharp surfaces, porous foliage, compact memory, and loop-closable scaling. We present LiZARD (Implicit LiDAR Mapping with Probabilistic Hazard Fields), pairing a coarse, non-carving unsigned distance field (UDF) with a continuous local hazard field via a multi-resolution hash grid and frozen zero-shot decoder. The UDF eliminates empty-space search and free-space hash collisions without carving thin structures, while the hazard field captures sub-voxel solid surfaces, porous multi-return foliage, and ray drop. Anchoring …

### 22. HeLi-Loc: Heterogeneous LiDAR Global Localization for Autonomous Driving Systems
- **2612.29948** · 2026-12-18 · score 8.0 · topics: Localization
- Ziyue Wang, Chenghao Shi, Junpeng Xu et al.
- match: lidar, place recognition, dataset
- https://arxiv.org/abs/2612.29948
- comment: 13 pages, 5 figures
> LiDAR-based localization is a fundamental capability for autonomous driving systems. End-to-end LiDAR localization methods have emerged as a promising paradigm, as they directly regress vehicle poses from raw LiDAR scans without relying on pre-built maps or extensive storage. Among these, Scene Coordinate Regression approaches have recently achieved notable success by regressing per-point world coordinates instead of predicting global poses directly, thereby effectively arrowing the domain gap and improving localization accuracy. However, despite their progress, existing SCR methods generalize poorly to heterogeneous LiDAR sensors, as they must simultaneously memorize scene structures and …

### 23. OpenXNav: A Generalist Physical Agent for Any Open-World Navigation
- **2612.39195** · 2026-12-23 · score 8.0 · topics: Navigation
- Han Zheng, Zhe Chen, Yijian Li et al.
- match: indoor, foundation model, navigation
- https://arxiv.org/abs/2612.39195
- comment: https://zyt-aim.github.io/OpenXNav
> How much navigational intelligence must we build into a robot, and how much do foundation models already possess? We introduce OpenXNav, a generalist physical agent for open-world navigation across any environments and any tasks. Without predefined task categories or explicit subtask decomposition, the model decides what information to seek and where to move. It uses a history of panoramic views and robot poses as context, queries digital maps and guides motion through pixel goals. Across 16 field trials totalling 5.270 km, the robot navigated at night using daytime photographs, independently found and read a site map to locate multiple buildings, negotiated stairs, escalators, lifts and …

### 24. Propose, then Execute: A Fine-Tuned VLM Navigator with a Lattice Map Executor for Human-Aware VLN
- **2612.38127** · 2026-12-23 · score 8.0 · topics: VLN & Embodied Nav
- Hoseong Kim, Jay Shim, Junwon Son et al.
- match: vlm, navigation, planning
- https://arxiv.org/abs/2612.38127
- comment: RoboWorld Challenge 2026 Technical Report, Track 2 (HA-VLN 2.0), Focus AI x Safe AI. 7 pages, 2 figures, 1 table
> In human-aware vision-and-language navigation, an agent must follow route instructions while avoiding people in motion. We separate route interpretation from motion planning. A Qwen3-VL-4B navigator initialized from SimpleVLN proposes short moves. A map executor uses onboard RGB-D and the agent's pose to plan each move with lattice A*, accounting for nearby people and learned collision risk. We train the navigator with rejection-sampling fine-tuning (RFT) and group relative policy optimization (GRPO) with the executor in the loop. On the 300 val_unseen episodes used for model selection, adding only the map executor raised SimpleVLN's local score from 20.58 to 38.57. Our final system scored …

### 25. Litchi: A Multiscale Agentic Simulator for Physical AI
- **2612.38163** · 2026-12-23 · score 8.0 · topics: Mobile Manipulation
- Wanqi Zhong, Tianyu Xin, Jiankun Zhong et al.
- match: indoor, mobile manipulat, navigation, real-world
- https://arxiv.org/abs/2612.38163
- comment: Litchi AI Team
> Simulation is to physical AI what a coding environment is to software agents: the place where ideas are run, checked, and improved. Simulators for embodied AI have gone through three generations (hand-crafted physics engines, GPU-parallel and photorealistic platforms, and data-grounded or generative simulation), and we argue a fourth has begun. In an agentic simulator, coding agents build the world, add physics, calibrate it against measurements, and develop policies, with every step recorded so it can be checked by people and on hardware. The physics a task needs is set by the scale at which the robot interacts and the frequency at which it must decide: crossing a city spans kilometers at …

### 26. RewriteSLAM: Rewriting Visual Memory for a Changing World
- **2612.34614** · 2026-12-21 · score 7.0 · topics: SLAM, Localization
- Chang Sun, Yijun Yuan, Zhijian Fang et al.
- match: relocalization, slam
- https://arxiv.org/abs/2612.34614
- comment: Website: https://tsinghua-mars-lab.github.io/RewriteSLAM
> When the world changes, sparse new observations reveal outdated geometry but cover only part of the previously mapped scene. Existing SLAM systems may retain obsolete geometry or discard valid structure when updating the map. We introduce RewriteSLAM, a visual SLAM framework that maintains a compact, evolving map by rewriting historical visual memory in place. Rather than accumulating redundant keyframes, it updates stored view features from new observations and relative poses while keeping the image encoder and SLAM backbone frozen. The rewritten memory continuously supports localization and mapping without revisiting historical viewpoints. RewriteSLAM updates both new foreground and …

### 27. Toward Autonomous Navigation for Agriculture Robots in Orchard Farming
- **2612.33983** · 2026-12-21 · score 7.0 · topics: SLAM, Navigation
- Cong-Thanh Vu, Hsin-Chia Chen, Yen-Chen Liu
- match: ros2, odometry, navigation, real-world
- https://arxiv.org/abs/2612.33983
- comment: Accepted and presented at the 2024 IEEE International Conference on Recent Advances in Systems Science and Engineering (RASSE)
> The agricultural sector is increasingly embracing automation for key operations such as planting, harvesting, and pesticide spraying. However, the effectiveness of these systems often depends on specific environmental conditions. Navigating through orchards with automated systems using RTK-GNSS or row tracking can be challenging due to factors such as uneven crop distribution, environmental obstacles, and signal instability under tree canopies. In this study, we present the design and development of an autonomous agricultural robot intended to navigate orchards and assist with pesticide spraying tasks. We propose an innovative navigation framework that utilizes visual information from two …

### 28. Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness
- **2612.30218** · 2026-12-18 · score 7.0 · topics: VLN & Embodied Nav
- Yuxuan Yan, Shiqi Jiang, Siru Chen et al.
- match: vision-language, navigation, benchmark
- https://arxiv.org/abs/2612.30218 · code: https://github.com/I-ESC/Etak
- comment: updated results, clarified evaluation details, and corrected minor errors
> General embodied navigation requires a robot to understand requests in any form and reach the right place in any environment. We present Etak, which combines an off-the-shelf vision-language model (VLM) and an off-the-shelf VLN model. At its core is Evolving Associative Memory (EAM), built on the insight that environment knowledge should stay close to raw experience and evolve with every task. EAM keeps the robot's trajectories, raw frames, and task outcomes. It associates fragments from different trajectories by semantic region to infer routes the robot has never traveled in full, and each new task confirms or corrects these associations. An agentic navigation harness lets the VLM …

### 29. GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents
- **2612.41331** · 2026-12-24 · score 7.0 · topics: Mobile Manipulation
- Yuanshuai Li, Yuping Yan, Yunqi Zhao et al.
- match: mobile manipulat, foundation model, navigation
- https://arxiv.org/abs/2612.41331
> Long-horizon mobile manipulation requires sustaining physical progress across coupled actions. Existing robot-use agents close the loop over vision and controller status, but these signals alone fail to expose coupled feasibility, realized physical effects, or how local repairs disturb prior progress. Rather than perfecting every motion, reliable long-horizon robot use requires grounding this closed loop in physical execution so recovery targets the missing physical effect. We introduce GroundedRUA, which equips a frozen foundation model with lightweight, deterministic physical computation derived solely from onboard observations and local robot state, without policy training, privileged …

### 30. From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation
- **2612.31068** · 2026-12-18 · score 7.0 · topics: Mobile Manipulation
- Chenxin Ma, Xin Liu, Hao Jing et al.
- match: mobile manipulat, navigation
- https://arxiv.org/abs/2612.31068
- comment: Initial submission
> General-purpose robot-use agents (RUAs) offer a flexible way to perform mobile manipulation by composing perception and control skills through tool interfaces without task-specific pipelines. However, conventional RUAs remain episodic: turn-based, request-response interaction decouples agent reasoning from continuous perception, asynchronous execution, and persistent physical state. When sequential mobile manipulation tasks arrive online without prior knowledge of future goals, this mismatch causes excessive decision overhead, redundant physical travel, and cross-task failures. To move from episodic to continual RUAs without changing the model or robot executor, we identify complementary …

### 31. TerraPlan: An Agentic Terrain Adaptation Framework for Robot Navigation Across Platforms
- **2612.34900** · 2026-12-21 · score 6.0 · topics: Navigation
- Zhenfeng Gan, ZhongYang Wu, Zilong Chen et al.
- match: lidar, navigation, planner
- https://arxiv.org/abs/2612.34900
> Planners often use LiDAR elevation maps to assess terrain. A shrub can look as tall as a rock, yet pushing through flexible branches may cost less energy than a detour. TerraPlan learns crossing costs from experience, preserves local slopes and can replan after probing uncertain ground. We test this framework on a wheeled vehicle, a quadruped and an Articulate Tracked Robot (ATR). For the ATR, our Path-Flipper Policy (PF-Policy) learns paths from linked quasi-static poses and flipper motions from recorded commands aligned by distance. One selected expert predicts both angles along the path. On 272 simulated goals used for model selection, PF-Policy achieves 93.75% success, versus 87.50% for …

### 32. Autonomous Navigation for Human-Following Robots Based on Optimized Position Tracking
- **2612.33989** · 2026-12-21 · score 6.0 · topics: Navigation
- Cong-Thanh Vu, Hsin-Hui Huang, Yen-Chen Liu
- match: ros2, navigation, real-world
- https://arxiv.org/abs/2612.33989
- comment: Accepted and presented at the 2025 International Conference on Control and Robotics Engineering (ICCRE)
> In the field of human-robot interaction, achieving flexibility in following and companionship with humans in real-world environments presents numerous challenges. Traditional methods typically restrict robots to fixed positions relative to humans, such as tracking from behind, in front, or side-by-side, limiting their adaptability in various workspaces. This study introduces a novel navigation framework designed to enhance the flexibility of mobile robots in adjusting their tracking positions to accommodate workspace constraints. Initially, a virtual workspace is established, including the tracking point, combined with the human-robot interaction space to define a non-collision tracking …

### 33. FS-Nav: A Parallel Fast-Slow Dual-System Framework for Large-Model-Based Zero-Shot Object Navigation
- **2612.34800** · 2026-12-21 · score 6.0 · topics: Semantic & Language Maps
- Enze Zhu, Xiaoxuan Liu, Zhan Chen et al.
- match: scene graph, navigation, benchmark
- https://arxiv.org/abs/2612.34800
- comment: 16 pages, 7 figures; Pattern Recognition
> Zero-Shot Object Navigation (ZSON) requires embodied agents to locate goal objects in unfamiliar environments without task-specific training. Existing Large-Model-based (LM-based) ZSON methods can incorporate high-level understanding through commonsense reasoning, but their accuracy gains and practical utility are often offset by high latency. To reconcile this long-standing conflict, we propose FS-Nav, a Fast-Slow dual-system Navigation framework inspired by the dual-process theory of human cognition. This framework decouples the ZSON process into two parallel systems: a fast System 1 for LM-free task execution, and a slow System 2 for LM-based scene reasoning. Specifically, we design an …

### 34. OrbitVLN: Circular Spatial Reasoning for Panoramic Vision-and-Language Navigation
- **2612.34840** · 2026-12-21 · score 6.0 · topics: VLN & Embodied Nav
- Zihao Xin, Wentong Li, Ning Zhang et al.
- match: vision-language, navigation, planning
- https://arxiv.org/abs/2612.34840
- comment: 23 pages, 6 figures
> Most Vision-and-Language Navigation (VLN) methods rely on limited forward-facing views, requiring robots to move to observe other directions and risking missed navigation cues outside the field of view. Panoramic vision captures the circumferential coverage at a single robot pose yet introduces visual redundancy, computational overhead, semantic ambiguity across directions, and discrepancies between visual and geometric representations. To address these challenges, we propose OrbitVLN, a skill-orchestrated, edge-deployable panoramic VLN framework that integrates circular spatial reasoning, active panoramic perception, and modular skill execution. Specifically, OrbitVLN organizes the …

### 35. WorldWalker: Embodied Navigation as a Subtask for General-Purpose Agents
- **2612.30215** · 2026-12-18 · score 6.0 · topics: VLN & Embodied Nav
- Yang Zhou, Zixuan Huang, Sunzhu Li et al.
- match: vision-language, navigation, benchmark
- https://arxiv.org/abs/2612.30215
> Recent advances in embodied AI demonstrate the navigation capabilities of vision-language models (VLMs). However, many specialized vision-and-language navigation (VLN) systems use fixed, task-specific interaction loops, limiting their ability to adapt to complex, long-horizon navigation and to general-purpose tasks beyond navigation. Even with a harness designed to help them complete navigation tasks, frontier VLMs still exhibit failures such as losing their bearings during extended exploration or stopping prematurely after mistaking a visually similar candidate for the intended target. We introduce WorldWalker, an approach for equipping general-purpose agents with embodied navigation …

### 36. LociNav: Pose-Indexed Visual Caching and Retrieval for Iterative Object-Goal Navigation
- **2612.30051** · 2026-12-18 · score 6.0 · topics: VLN & Embodied Nav
- Shuyao Shi, Kang G. Shin
- match: vision-language, navigation, dataset
- https://arxiv.org/abs/2612.30051
- comment: 20 pages, 9 figures
> Vision-language model (VLM) driven navigation agents process streaming egocentric video to find objects in unseen environments, yet they discard the visual features computed at each step, thus losing access to useful observations as the context budget fills. When the agent pursues consecutive goals in the same scene, this per-step forgetting wastes both the information and the computation that earlier exploration has produced. We propose LociNav, which maintains a pose-indexed store of computed visual features that grows as the agent explores. The store is organized by spatial landmarks and viewing direction, keeping it compact without discarding distinct viewpoints. When a new object goal …

### 37. Neuro-Symbolic AI-Augmented BIM Framework for View-Conditioned Element Selection
- **2612.29801** · 2026-12-18 · score 5.1 · topics: Semantic & Language Maps
- Meng-Ju Hsieh, Suhyung Jang, Sylvain Hellin et al.
- match: bim, scene graph, llm, benchmark, -no-robot-context
- https://arxiv.org/abs/2612.29801
- comment: 30 pages, 10 figures, 9 tables, plus 5 pages of supplementary material. Dataset: https://huggingface.co/datasets/ifc-bench/ifc-bench-VG
> Building information modeling (BIM) system users refer to building objects through viewports, whereas artificial intelligence (AI) agents operate on BIM data structures. This egocentric-referential and allocentric-context mismatch remains unresolved in interactive element selection, a fundamental step in agent-augmented BIM authoring. We propose the ReferBIM framework, a neuro-symbolic framework for view-conditioned element selection combining (1) large language model (LLM)-based semantic parsing, (2) view-conditioned scene graph (VCSG)-based symbolic candidate formation, (3) vision-language model (VLM)-based visual assessment, and (4) grammatical-number-aware selection and abstention. We …

### 38. GeoMo: Geometry Is Enough for Camera-Motion Recognition
- **2612.41154** · 2026-12-24 · score 5.0 · topics: SLAM
- Zeteng Lin, Xihui Wu, Mengyuan Ding
- match: vision-language, slam, benchmark
- https://arxiv.org/abs/2612.41154
- comment: 18 pages
> Camera motion was first recognised by measuring it, with structure from motion and SLAM. On CameraBench the best of these, MegaSaM, reaches only 58.2 mAP. The field then moved to vision-language models (VLMs) fine-tuned on camera-motion questions. Since then, feed-forward 3D models have learned to recover depth and camera pose from ordinary video. Recent benchmarks also provide fine-grained labelled clips to train on. The VLMs use these tools only indirectly. They can still confuse motions distinguished by parallax. On rendered pairs that differ only in parallax, such as a pan and a truck, they answer with the look-alike twin on 34 to 41% of questions. We therefore drop the language model. …

### 39. Tell Me What You See: AR-enhanced Quadruped Load-Aware Transportation System
- **2612.33957** · 2026-12-21 · score 5.0 · topics: Navigation
- Qi Yin, Yuhai Wang, Xiaoli Zhang et al.
- match: vision-language, navigation, real-world
- https://arxiv.org/abs/2612.33957
- comment: 9 pages, 7 figures, 5 tables
> Quadruped robots are promising solutions for payload transportation tasks. However, varying oversized payloads could dynamically change the robot's geometric boundary and challenge existing payload navigation methods that assume a fixed robot footprint. To address this challenge, we propose an AR-enhanced load-aware quadruped transportation system in which a novel load-aware navigation policy is trained through reinforcement learning that uses the estimated geometry to autonomously navigate with payloads of varying shapes and sizes. In addition, we integrate human input into the robot's perception loop using a vision-language model (VLM) that uses the robot as a scale reference to estimate …

### 40. NavInOne: Joint Capability Learning for Sequential Multi-Object Navigation
- **2612.37792** · 2026-12-22 · score 5.0 · topics: VLN & Embodied Nav
- Jing Zuo, Hongcan Xiao, Wanqi Yin et al.
- match: indoor, navigation
- https://arxiv.org/abs/2612.37792
- comment: 25 pages, including appendices
> Completing a sequence of object searches requires more than choosing the next movement: an agent must carry useful experience from one search to the next and decide whether each target has been reached. Learning these decisions separately can overlook their dependence on the same evolving observations and task context. We present NavInOne, an all-in-one agentic navigation framework built around joint supervision of action selection, spatial understanding, goal organization, and completion assessment. These capabilities share a single multimodal model, whose predictions guide subsequent searches through persistent spatial memory and a visual check before each proposed stop is accepted. A …

## Các bài còn lại (chỉ tiêu đề)
- [5.0] Situating Memory for Embodied Navigation — 2612.37020
- [5.0] A Recursive Self-Improving Harness for Training-Free Generalist Navigation — 2612.34244
- [5.0] Adaptability-Aware Task and Motion Planning for Reliable Execution under Uncertainty — 2612.35510
- [4.0] Navigate on the Fly: Efficient Graph-Based Visual Navigation in Complex Scenes from Monocular Video Without a Map — 2612.36778
- [4.0] MPGS-SLAM: Robust Metric Gaussian Splatting SLAM from a Single Plenoptic Camera — 2612.33696
- [4.0] Enhancing 3D Visual SLAM via Roadside Infrastructure and Cloud-aggregated References — 2612.32457
- [4.0] PiP-X revisited: Online global feedback motion planning in dynamic workspaces using forward reachable funnels — 2612.40079
- [4.0] Collaborative Embodied Question Answering via Scene-Graph Augmented Memory Probing — 2612.33028
- [4.0] SkyWard: Learning Visual Lookahead Risk When Local Geometry Fails in UAV-VLN — 2612.36200
- [4.0] ConfluxNav: Unifying RL Specialists via On-Policy Distillation for Generalist Embodied Navigation — 2612.34907
- [4.0] Let Tokens Compete Across Frames: Event-Structured Visual Memory Compression for VLN — 2612.33969
- [3.0] Semi-Supervised Inverse Dynamics Models: Labeling Human Videos with Robot Actions — 2612.40520
- [3.0] DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction — 2612.35478
- [3.0] MiND-SLAM: A Microcontroller-deployable Neural Dense SLAM — 2612.30703
- [3.0] Learning Symbolic Control Barrier Functions for Efficient and Safe Navigation in Geometrically Irregular Environments — 2612.36621
- [3.0] LSM-VLM: Combining Long- and Short-Term Memory with a World Model for 3D Spatial Reasoning — 2612.30223
- [3.0] NaviWAM: Coupled World-Action Prediction for Embodied Navigation — 2612.30565
- [3.0] AnchorPoint: Approach, Verify, and Commit for Zero-Shot Goal Navigation — 2612.30018
- [3.0] LoopRUA: A Self-Improving Robot-Use Agent: the Winning Solution to PhyRC 2027 Phase 1 — 2612.40549
- [2.7] Task and Motion Planning on Scene Graphs for Long-Horizon Object Rearrangement — 2612.38731
- [2.0] AdaFF-SLAM: Dense Monocular SLAM with Adaptive Feed-forward Mapping — 2612.41073
- [2.0] Certified Evidence Reuse for 3D Scene Memory Under SLAM Pose Revisions — 2612.36775
- [2.0] HistGeo-SLAM: Reliable Historical Geometry Fusion for Underwater Gaussian Splatting SLAM — 2612.34292
- [2.0] OmniCone: Beyond Dense Depth with Compact Panoramic Geometry for Lightweight Omnidirectional Autonomous Flight — 2612.33360
- [2.0] When Debiasing Relocates Shortcuts: Orthogonal Interaction Fine-Tuning for 3D Large Multimodal Models — 2612.30240
- [2.0] Memor: Scaling Flexible Memory Decoding for Spatial Intelligence — 2612.38632
- [2.0] ConRobo-Nav: A Quadruped Robot Navigation System for Construction Sites via End-to-End Reinforcement Learning — 2612.33888
- [2.0] ViT4CD: A Simple Baseline for Change Detection with Frozen Vision Transformers — 2612.32889
- [2.0] Angular Low-Frequency Modeling and Action Refinement for General Vision-and-Language Navigation — 2612.34667
- [1.8] Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection — 2612.40396
- [1.0] Inspect-IL: Memory-Augmented Imitation Learning for Autonomous Infrastructure Inspection — 2612.32036
- [1.0] When does sequence alignment still matter? Exact coarse-to-fine alignment of repeated vehicle drives, from HOG to foundation-model descriptors — 2612.32570
- [1.0] ShiftBack: Coordinated Spatial and Visual Correction for Imitation-Learned Robot Manipulation — 2612.32225
- [0.9] Where Does the Error Live? A Three-Level Framework for Evaluating Multi-Agent Workflows in Production — 2612.38007
- [0.9] SpecGround: Agentic Visual Grounding via Dual-Graph Reasoning and Spectral Candidate Modeling — 2612.33199
- [0.6] Attention-Guided Multimodal Physiological Signal Fusion Network for Driver Cognitive Workload Recognition — 2612.40852
- [0.6] GLDNet: Lightweight Thermal Image Super-Resolution via Efficient Global-Local Decoupled Modeling — 2612.32323
- [0.3] Text-Guided Protein Region Retrieval and Grounding via Residue-Level Matching — 2612.31546
- [0.3] Language Models as Observers of Their Own Bias — 2612.34280
- [0.0] MemoryRoPE: Camera-Ray Rotary Position Embedding with Memory for View-Consistent Video Generation — 2612.35659
- [0.0] Physical intelligence through interaction and unified belief-grounded reasoning — 2612.37187
- [0.0] DAGL: Direction-Aware Global-Local Modeling for Atmospheric Temporal Super-Resolution — 2612.36570
- [0.0] Reasoning as Alibi: Introspective Blindness and Observer Collapse in Emergent AI Defeat Devices — 2612.34295
- [0.0] Certified Taps: Private White-Box Monitoring for Agentic Supply Chains — 2612.31144
