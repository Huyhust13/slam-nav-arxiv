# Digest arXiv SLAM/Navigation — 2026-W51
_Tạo lúc 2026-12-20 17:38 UTC · 166 bài mới · 40 bài điểm cao nhất bên dưới (ngưỡng ≥ 3)_

## Số bài theo topic
| Topic | Tuần này | TB 4 tuần trước | Δ |
|---|---:|---:|---:|
| SLAM | 45 | 19.0 | +137% |
| Localization | 23 | 19.5 | +18% |
| Navigation | 20 | 16.8 | +19% |
| Semantic & Language Maps | 35 | 13.8 | +155% |
| VLN & Embodied Nav | 34 | 15.5 | +119% |
| Failure & Safety | 7 | 2.8 | +155% |
| Mobile Manipulation | 20 | 10.2 | +95% |


## Bài điểm cao (đọc kỹ)
### 1. QR Code Relocalization of Mobile Robots in 2D LiDAR Maps Using Depth-Based SVD Plane Normal Estimation
- **2612.24430** · 2026-12-15 · score 30.0 · topics: Localization
- M. Karnekar, G. Ramkumar
- match: relocalization, 2d lidar, lidar, indoor, raspberry, odometry, navigation
- https://arxiv.org/abs/2612.24430
> Mobile robots in large indoor facilities lose their pose after power cycling, repositioning, or odometry drift, and AMCL reconverges slowly in symmetric airport corridors. This paper recovers it in a pre-built 2D LiDAR map from a wall-mounted QR code viewed by an Intel RealSense D435i RGB-D camera. Nine QR feature pixels are deprojected to 3D using the factory-calibrated depth intrinsics reported by the sensor, with a three-direction diagonal spiral search covering depth holes at QR boundaries. Singular Value Decomposition of the point set yields the QR plane normal and atan2 the heading. Reading the heading from a direction in the point set rather than from image reprojection frees it of …

### 2. Evaluating Foundation Models and Language Reasoning over Explicit and Implicit Command Understanding for Indoor Navigation
- **2612.27440** · 2026-12-16 · score 20.0 · topics: Semantic & Language Maps
- Wei Liu, Jianyang Tang, Leia Stirling
- match: scene graph, semantic map, indoor, foundation model, navigation
- https://arxiv.org/abs/2612.27440
- comment: 8 pages
> Indoor robots typically rely on predefined, region-based navigation, which limits their capability of interpreting natural language commands. This paper presents a two-stage, lightweight pipeline that integrates foundation models including GroundingDINO, Segment Anything Model (SAM), and Contrastive Language-Image Pre-Training (CLIP) with a structured scene graph and LLM-based reasoning with Retrieval-Augmented Generation (RAG) mechanism. The system interprets both object-driven, explicit commands and users' intent-driven, implicit commands. We systematically evaluate four factors: perception backbones, reasoning retrieval depth, command types, and objects' relation attributes. Our …

### 3. CROSS 2: Multi-Session Mapping with Change-Robust Relocalization
- **2612.23926** · 2026-12-15 · score 19.0 · topics: SLAM, Localization
- Jiaming Wang, Jizhuo Chen, Zhiwei Xue et al.
- match: relocalization, indoor, foundation model, slam, odometry, dataset
- https://arxiv.org/abs/2612.23926
> Relocalization that is robust to changes in illumination, season and scene layout enables map reuse across sessions and rapid recovery from tracking failures, such as those caused by sensor outages or textureless environments. We present CROSS 2, a multi-session mapping system that builds on CROSS, a topological memory that maintains multiple pose hypotheses in $\mathrm{SE}(3)$ and filters them over time. CROSS 2 estimates relative poses with VGGT-X, a geometric foundation model that we fine-tune for cross-session registration and covisibility prediction, recovers the metric scale of each forward pass from onboard measurements, and verifies each registration statistically before it enters …

### 4. IndoorUAV-v2: Benchmarking Indoor Vision-Language UAV Navigation at Larger Scale and Higher Fidelity
- **2612.20084** · 2026-12-12 · score 17.0 · topics: VLN & Embodied Nav
- Yu Liu, Bosijin Zhang, Hubert Lim et al.
- match: indoor, vision-language, navigation, planning, benchmark
- https://arxiv.org/abs/2612.20084
- comment: 24 pages, 17 figures, including supplementary material. Project page: https://valyentinee.github.io/IndoorUAV-v2/
> Enabling UAVs to follow natural-language instructions and navigate safely through complex indoor environments remains a challenge. Although IndoorUAV provides an initial benchmark for indoor aerial vision-language navigation (VLN), its limited scene diversity and data scale, together with the absence of collision and aerodynamic modeling, restrict realistic training and evaluation. This paper introduces IndoorUAV-v2, a large-scale benchmark that combines diverse realistic indoor environments with physics-based flight simulation. Specifically, 10,000 indoor scenes are reconstructed using 2D Gaussian Splatting and paired with metric-aligned collision geometry. These scenes are integrated into …

### 5. Training-Free Open-Vocabulary Dense Mapping with Exchanged Semantic-Geometric Proposal-Verification
- **2612.17922** · 2026-12-11 · score 16.0 · topics: SLAM, Semantic & Language Maps
- Siqi Tan, Jan Quenzel, Benjamin Aaron Snowdon et al.
- match: open-vocabulary map, semantic map, indoor, vision-language, slam, benchmark
- https://arxiv.org/abs/2612.17922
- comment: 8 pages, 11 figures
> Large-scale dense metric 3D semantic mapping requires accurate geometry and generalizable semantics, which are difficult to achieve simultaneously with a single model or objective. Existing approaches either tightly couple semantics and geometry, compromising geometric accuracy and long-sequence scalability, or keep them separate, limiting information exchange. In this work, we propose SAGE-Map, a training-free, decoupled system for open-vocabulary mapping with controlled Semantic And Geometric Exchanges. In our system, SLAM provides metric poses and multi-view depth recovers dense geometry, with vision-language features fused into a semantic voxel map. To exchange information between …

### 6. AeroWAM: Progress-Aware World Action Model for Long-Horizon Aerial Vision-Language Navigation
- **2612.12981** · 2026-12-08 · score 16.0 · topics: VLN & Embodied Nav
- Yucong Wang, Zichen Yan, Yichao Gao et al.
- match: indoor, jetson, vision-language, navigation, benchmark, real-world
- https://arxiv.org/abs/2612.12981
> Aerial vision-language navigation opens new opportunities for greater UAV autonomy. However, existing methods focus largely on short-horizon instructions in open spaces and perform poorly on long-horizon instructions, especially in confined and cluttered environments. We propose AeroWAM, a world action model for aerial navigation that incorporates progress awareness to achieve long-horizon instruction following. First, we develop a compact temporal visual memory and compress historical observations into visual tokens with temporal encodings. Together with the current instruction, these tokens condition a diffusion transformer through cross-attention to generate history-aware actions. …

### 7. Nav2Manip: Bridging Long-Horizon Navigation and Physical Manipulation with a Unified Model
- **2612.20732** · 2026-12-13 · score 16.0 · topics: VLN & Embodied Nav, Mobile Manipulation
- Jiahang Liu, Tianyu Xu, Wenbo Cui et al.
- match: nav2, mobile manipulat, vision-language, navigation, benchmark, real-world
- https://arxiv.org/abs/2612.20732
> General-purpose household robots are expected to follow language instructions across rooms, integrating long-horizon navigation with precise object interaction. However, the separation of navigation and manipulation introduces brittle execution handoffs, hindering reliable mobile manipulation and scalable learning from heterogeneous embodied data. We introduce Nav2Manip, to our knowledge the first unified model for Vision-Language Navigation and Manipulation (VLNM) that continuously follows route-level language instructions from long-horizon navigation across rooms through physical grasping, with zero-shot sim-to-real transfer. To reconcile the conflicting memory demands of navigation and …

### 8. NavMoments: Benchmarking Open-World Navigation Reasoning in Vision-Language Models
- **2612.25045** · 2026-12-15 · score 15.0 · topics: Navigation
- Zeyu Jiang, Xinhao Liu, Yubin Kuang et al.
- match: indoor, vision-language, navigation, planning, benchmark, real-world
- https://arxiv.org/abs/2612.25045
- comment: 48 pages, including appendix. Project page: https://navmoments.github.io
> Vision-language models (VLMs) are increasingly used for robot navigation, yet evaluating them in the open world remains difficult: indoor simulations lack real-world visual complexity, real-robot trials are costly to scale, and episode-level success rates hide individual decision errors. We introduce NavMoments, a benchmark that decomposes navigation into step-level decisions across three core questions: where the robot can go now, where it should go next, and whether it remains on track. NavMoments spans six tasks and over 10K questions drawn from both real-world recordings and indoor simulators. To evaluate open-ended path planning without relying on reference trajectories, we annotate …

### 9. SCALE: Correcting Scale Drift with Contamination-Agnostic Loop Closure in Geometric Foundation-Model SLAM
- **2612.14392** · 2026-12-09 · score 14.0 · topics: SLAM
- Chungjae Choe, Jungho Lee, Seokjun Lee et al.
- match: pose graph, indoor, foundation model, slam, benchmark
- https://arxiv.org/abs/2612.14392
- comment: AAAI2027
> We address scale drift, a principal trajectory error in simultaneous localization and mapping (SLAM) systems built on a geometric foundation model (GFM). Such systems reconstruct a video in a fixed number of frames (a chunk) and align consecutive chunks with a similarity (Sim(3)) transform. Loop closure could repair this drift, but existing systems reject any loop they cannot trust, which is most fragile in large repetitive environments where false loops proliferate. Yet we identify a scale-pose asymmetry: a false loop misplaces the pose by up to the environment size but affects scale only slightly, since look-alike places share a similar physical size. We propose SCALE (SLAM with …

### 10. STEMFly: Enhancing UAV Vision-Language Navigation via Sensor Grounding, Temporal Diversity and Episodic Memory
- **2612.11683** · 2026-12-07 · score 13.0 · topics: VLN & Embodied Nav
- Guangdao Zhu, Xu Chen, Shuhong Hou et al.
- match: indoor, vision-language, navigation, benchmark
- https://arxiv.org/abs/2612.11683 · code: https://github.com/iLearn-Lab/NeurIPS26-STEMFly
- comment: Accepted at NeurIPS 2026. 26 pages, 6 figures. Code: https://github.com/iLearn-Lab/NeurIPS26-STEMFly
> Despite rapid progress in indoor vision-and-language navigation (VLN), its aerial counterpart remains more challenging and underexplored. Unmanned aerial vehicles (UAVs) must interpret free-form instructions and traverse kilometer-scale outdoor environments. Existing UAV-VLN methods often fail to fully exploit contextual signals across modality, time, and prior experience. This limitation manifests in three aspects: predominant reliance on RGB-only inputs, discrete-frame inputs unable to capture temporal dynamics, and lack of episodic memory. To this end, we propose STEMFly, a unified framework grounded in Sensor signals, Temporal diversity, and Episodic Memory. Our framework remedies the …

### 11. From Words to Rows: Prompt-Conditioned Real-Time Semantic Mapping for Agricultural Robots
- **2612.11650** · 2026-12-07 · score 13.0 · topics: Semantic & Language Maps
- Travimadox Webb, Paul Amayo, Talifhani Nemaangani
- match: semantic map, indoor, odometry, navigation, benchmark
- https://arxiv.org/abs/2612.11650 · code: https://github.com/Travimadox/SANA-map
- comment: 8 pages, 6 figures, 1 table. Published in the proceedings of the Southern Africa Telecommunication Networks and Applications Conference (SATNAC 2026), 11-15 Oct
> Plant-level agricultural tasks require maps that preserve crop geometry while remaining adaptable to changes in crop type, growth stage, and deployment objective. Conventional semantic mapping systems typically inherit a fixed detector vocabulary, while many open-vocabulary perception models remain too computationally expensive for continuous onboard use. This paper presents Semantic Agricultural Navigation Agent map (SANA-map), a real-time open-vocabulary semantic mapping system that constructs a multichannel bird's-eye-view (BEV) map from RGB-D observations, robot pose, and user-specified semantic categories. Open-vocabulary instance masks are fused with depth, back-projected into a …

### 12. SemBridge: Shared Semantic Mapping for Navigation across Heterogeneous Robots
- **2612.22314** · 2026-12-14 · score 13.0 · topics: SLAM, Semantic & Language Maps
- Yaxuan Wang, Zhengyang Wang, Ziyan Mao et al.
- match: semantic map, vision-language, slam, navigation, planning
- https://arxiv.org/abs/2612.22314
> Heterogeneous multi-robot systems can benefit from shared exploration experience, but differences in viewpoints, locomotion, and control interfaces hinder its reuse across platforms. We present SemBridge, a shared semantic mapping framework that connects compact exploration memory with navigation adapted to the receiving robot. SemBridge compresses visual observations and motion records into semantic places, landmarks, and topological relations. The receiving robot matches its current observations to shared landmarks and uses a vision-language model to generate high-level navigation decisions based on shared experience and its own motion capabilities. Repeated observation and replanning …

### 13. Edge-based Pose Optimization for 3D Foundation Models Revisited
- **2612.18375** · 2026-12-11 · score 13.0 · topics: Localization
- Mattia D'Urso, Leonardo Monchieri, Francesco Di Sario et al.
- match: relocalization, foundation model, benchmark
- https://arxiv.org/abs/2612.18375 · code: https://github.com/mattiadurso/EPO
> Multi-view 3D foundation models (3DFMs) reconstruct scenes in seconds, but their camera poses are less accurate than those of classical Structure-from-Motion (SfM), which relies on feature matching and bundle adjustment. We show that edge alignment, with no keypoint matching or tracks, closes the gap once its ambiguity, discretization, and conditioning are addressed. Our method jointly optimizes the cameras and depth of a frozen 3DFM by aligning image edges with sub-pixel residuals on a coarse-to-fine schedule. It serves offline and online reconstruction and visual relocalization. On ETH3D, it lifts the AUC@1 of VGGT-$Ω$ from 23.1 to 86.4 (87.4 with the featuremetric stage) and matches or …

### 14. ZETA-NAV: Zero-Shot Traversability-Aware Navigation for Uncertain Off-Road Environments
- **2612.18174** · 2026-12-11 · score 12.0 · topics: Navigation
- Karthik Nambiar, Ayushman Saha, Deepanshu Raj et al.
- match: lidar, costmap, vision-language, navigation, real-world
- https://arxiv.org/abs/2612.18174
> Reliable traversability estimation is challenging in off-road environments due to varying terrain conditions and previously unseen obstacles appearing during navigation. This paper presents ZETA-NAV, a zero-shot traversability-aware navigation framework that combines a vision-language model (VLM) with open-vocabulary semantic segmentation to estimate terrain traversability without domain-specific training. The VLM identifies terrain categories and traversability priors, which are localized using open-vocabulary segmentation and combined with LiDAR observations to build navigation costmaps. An uncertainty-driven feedback mechanism monitors the planned path and re-queries the VLM when …

### 15. UruBots RoboCup@Home 2027 Team Description Paper
- **2612.17670** · 2026-12-10 · score 12.0 · topics: Semantic & Language Maps, Mobile Manipulation
- Pablo Moraes, Mónica Rodríguez, Sebastián Barcelona et al.
- match: semantic map, ros 2, mobile manipulat, vision-language
- https://arxiv.org/abs/2612.17670
- comment: 10 pages, 4 figures. Team Description Paper for the RoboCup@Home 2027 Open Platform League qualification
> This paper describes ROBBIE, the domestic service robot developed by team UruBots at the Technological University of Uruguay (UTEC) for the RoboCup@Home 2027 Open Platform League. ROBBIE is a mobile manipulator with a differential-drive base, a vertical torso lift, an AgileX Piper arm and a pan-tilt RGB-D head, running ROS 2 Jazzy on two onboard computers. This year the team focused on the Receptionist and Restaurant tasks, which ROBBIE performs end to end on the physical robot. The main developments are a distributed architecture in which every actuator moves only with fresh hardware feedback; guest descriptions and scene descriptions verified by a small local vision-language model; seat …

### 16. RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs
- **2612.14646** · 2026-12-09 · score 12.0 · topics: Mobile Manipulation
- Sungwoong Kim, Donghoon Kang, Jaemin Lee et al.
- match: ros 2, mobile manipulat, vlm, planner, benchmark
- https://arxiv.org/abs/2612.14646
> A dual-system robot can fail because its planner chose the wrong subgoal or because its policy could not execute the right one, and end-to-end success does not tell the two apart. We present RoboEscape, a benchmark of chained escape-room puzzles in Isaac Sim in which a mobile manipulator must discover clues and prerequisites and then physically act on them. RoboEscape diagnoses failures in two ways: it replaces the planner (System 2) or the executor (System 1) with a privileged reference at the subgoal handoff, and it reports success along six difficulty axes rated by humans rather than derived from model success. With execution supplied by the reference, the best of eight VLM planners …

### 17. SpokeSLAM: GNSS-Denied SLAM using the Raw Polar Spokes of a Marine X-Band Radar
- **2612.26667** · 2026-12-16 · score 12.0 · topics: SLAM, Localization
- Jan Steckel
- match: relocalization, slam, odometry, navigation, place recognition, dataset
- https://arxiv.org/abs/2612.26667 · code: https://github.com/Cosys-Lab/SpokeSLAM
- comment: 8 pages, 4 figures, 2 tables. Submitted to IEEE Robotics and Automation Letters. Supplementary material as ancillary file. Code: https://github.com/Cosys-Lab/Sp
> Marine X-band radar is installed on virtually every commercial vessel, and it keeps working in fog, rain and at night, which makes it an attractive sensor for navigation when satellite positioning is jammed, spoofed or simply unavailable. However, existing radar odometry and SLAM methods for ships work on Cartesian radar images at a fixed range setting, and they struggle with the low update rate and the coarse resolution of these radars. In this paper, we introduce SpokeSLAM, a GNSS-denied SLAM system that works directly on the raw polar spokes of a marine X-band radar. It combines a fixed-lag factor-graph smoother with per-spoke motion compensation, dense warping of the raw polar images, …

### 18. Coop3rSLAM: Infrastructure-less Cooperative SLAM with Feed-forward 3D Reconstruction Priors
- **2612.25705** · 2026-12-16 · score 12.0 · topics: SLAM, Localization
- Justin Yue, Anatulya Nandi, Neda Farahmandi et al.
- match: pose graph, foundation model, slam, benchmark, real-world
- https://arxiv.org/abs/2612.25705
> Cooperative simultaneous localization and mapping (C-SLAM) underpins emerging multi-agent applications such as collaborative AR/VR and multi-agent robotics. While decentralized C-SLAM removes the reliance on central infrastructure, existing systems typically exchange sparse visual features over peer-to-peer links and rely on coupled joint pose graph optimization (PGO), where noisy inter-agent constraints can compound errors and deform locally consistent maps. In this paper, we present Coop3rSLAM, a decentralized, infrastructure-less monocular cooperative SLAM framework powered by dense 3D reconstruction priors from vision foundation models. Rather than coupling peer trajectories all …

### 19. Cross-Terrain VLA: Vision-Language-Action Learning for Coordinated Quadrupedal Mobile Manipulation across Terrains
- **2612.21441** · 2026-12-14 · score 12.0 · topics: Mobile Manipulation
- Yunpeng Wang, Zhuorui Yao, Zhongze Wu et al.
- match: mobile manipulat, vision-language
- https://arxiv.org/abs/2612.21441
- comment: 12 pages, 8 figures, 6 tables
> Quadrupedal mobile manipulation on stairs and ramps requires coordinated body placement and arm motion. Traversable terrain can restrict the arm workspace, while arm motion changes support demands. Terrain must therefore inform joint task-action generation as well as locomotion command tracking. We present Cross-Terrain VLA for language-conditioned retrieval, transport, and object interaction, using terrain geometry as shared context for locomotion and manipulation. Adaptive terrain-clue extraction uses depth and proprioception to select height-map regions and aggregate their features. Locomotion and manipulation experts combine these clues with semantic context through joint attention and …

### 20. MobileRUA: An Agent Framework for Household Mobile Manipulation
- **2612.14377** · 2026-12-09 · score 11.0 · topics: SLAM, Mobile Manipulation
- Zetian Song, Yijin Wang, Qize Yu et al.
- match: mobile manipulat, llm, slam
- https://arxiv.org/abs/2612.14377 · code: https://github.com/kaname-madoka18/MobileRUA
- comment: 19 pages, 3 figures, 9 tables, including appendices. Project page: https://kaname-madoka18.github.io/mobilerua-page/ Code: https://github.com/kaname-madoka18/Mo
> Household mobile manipulation alternates between cross-room search and bimanual manipulation. Driving this loop with one multimodal large language model (M-LLM) faces three obstacles: constrained workspaces obscure reachability in egocentric views, slow inference precludes high-frequency control, and local views lose room context. We present MobileRUA, a generalist robot-use agent (RUA) framework coupling spatial prompts, offline language priors, and two-tier primitives. MobileRUA projects single-arm reachability masks onto the head view for stance and arm choice, builds a truncated signed distance field (TSDF) map online via simultaneous localization and mapping (SLAM), and pairs …

### 21. Tartan*: Scaling Multimodal Perception with 100h of Radar, Thermal, and Event Data
- **2612.14077** · 2026-12-08 · score 11.0 · topics: SLAM
- Jui-Te Huang, Parv Maheshwari, Tianshu Huang et al.
- match: lidar, indoor, foundation model, slam, dataset
- https://arxiv.org/abs/2612.14077
- comment: The project website can be found at https://tartanstar.github.io/
> Foundation models trained at scale on large datasets have revolutionized computer vision and perception. While this progress has centered on widely studied sensors such as cameras and lidar, underexplored modalities such as mmWave radar, thermal cameras, and event cameras stand to benefit just as much from data scaling. However, these sensors lack datasets of the size and diversity needed to train or develop such models. To address this gap, we present Tartan*: a 109-hour multimodal dataset which includes conventional lidar and stereo RGB cameras with raw time-domain mmWave radar, stereo thermal cameras, and stereo event cameras. Tartan* is collected using a compact and lightweight handheld …

### 22. FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments
- **2612.12106** · 2026-12-07 · score 11.0 · topics: VLN & Embodied Nav
- Shengding Liu, Bangguo Yu, Jie Ma et al.
- match: indoor, navigation, planning, benchmark
- https://arxiv.org/abs/2612.12106
> Multi-agent robotic systems offer a promising approach to search and rescue in indoor fires, yet their systematic design and evaluation remain challenging. Real-fire experiments are dangerous, expensive, and difficult to reproduce, while existing embodied navigation benchmarks primarily target single-agent tasks in static, hazard-free environments. To address this gap, we present FireNav, the first physics-grounded benchmark for cooperative multi-agent navigation in dynamic indoor fire environments. Its underlying infrastructure, FireWorld, automatically transforms static 3D scenes into configurable and reproducible fire environments through semantic scenario generation and lightweight …

### 23. GEAR-Nav: Geometric Energy-Guided Aggregation and Refinement for Vision-Language Navigation
- **2612.11564** · 2026-12-07 · score 11.0 · topics: VLN & Embodied Nav
- Yohan Abeysinghe, Gershom Seneviratne, Jianyu An et al.
- match: vision-language, navigation, planner, dataset, real-world
- https://arxiv.org/abs/2612.11564
> Vision-Language-Action (VLA) models for goal-conditioned navigation rely heavily on robot demonstrations, which are costly to collect and provide limited coverage of dense clutter. In-the-wild egocentric videos offer a scalable source of diverse navigation data, but lack action annotations and goal-conditioned trajectory labels. We introduce GEAR-Nav (GEAR), which adapts a pretrained VLA for navigation using these videos without robot demonstrations or planner-generated target paths. Offline 3D reconstruction and metric goal localization define an analytic training energy for collision avoidance, clearance, goal reaching, progress, and motion smoothness. For each candidate path, the …

### 24. Robo3DSG: Benchmarking Spatial Understanding in Vision-Language-Action Models
- **2612.09378** · 2026-12-06 · score 11.0 · topics: Semantic & Language Maps
- Huy Hoang Nguyen, Truong Thanh Nguyen, Doanh Le Thien et al.
- match: scene graph, vision-language, benchmark
- https://arxiv.org/abs/2612.09378
- comment: 23 pages (8 main + references + supplementary), 10 figures, 21 tables. Project page: https://robo3dsg.github.io/
> A vision-language-action model (VLA) that succeeds 99% of the time on LIBERO-Spatial can still fail to tell the correct object when visually identical objects are rearranged. Current benchmarks cannot expose this, because they score whether a task finished, and cannot distinguish between errors in selecting the intended object based on its spatial relation and errors in achieving the requested relation. We introduce Robo3DSG (Robot 3D Scene Graph), a dataset and benchmark that measures spatial understanding at the level of the relation. The dataset contains 38k demonstrations over 400 relation cells, of which 132 are held out, and spans a single arm and a bimanual humanoid. Four evaluation …

### 25. RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments
- **2612.28726** · 2026-12-17 · score 11.0 · topics: Navigation, VLN & Embodied Nav
- Mengyang Li, Shengmin Song, Youquan Liu et al.
- match: indoor, vision-language, navigation, planner, benchmark
- https://arxiv.org/abs/2612.28726
- comment: 40 pages. Project page: https://rac-nav.github.io/
> Navigating among people requires reaching goals, avoiding pedestrians, and obeying spatial rules, yet arrival rates capture only the first. We introduce RAC-Nav (Reach, Avoid, Comply), combining a closed-loop benchmark (RAC-NavBench) with a real-time safety harness (RAC-Harness). RAC-NavBench spans 32 indoor, outdoor, and transitional scenes (1,701,012 m$^2$), 269 routes (15.8 km), and 1,614 PointGoal and vision-and-language navigation (VLN) episodes across three nested crowd loads. Evaluating 25 specialized policies, two open-source vision-language models, four frontier large language models (LLMs), and human teleoperation yields three findings on the paired subset. (I) Crowds collapse …

### 26. Knowing Where to Go: Generalizing Mobile Manipulation to Unseen Environments from a Single Video
- **2612.24470** · 2026-12-15 · score 11.0 · topics: Mobile Manipulation
- Albert Wilcox, Carl Brander, Isar Meijer et al.
- match: mobile manipulat, vision-language, navigation, planner
- https://arxiv.org/abs/2612.24470
- comment: 37 pages including references and appendix. Project page: https://pairlab.github.io/know-where-to-go
> A key limitation of current vision-language-action models (VLAs) for mobile manipulation is that even policies that reliably perform a task in familiar environments often fail to generalize to unseen multi-room layouts. We find that providing these policies with oracle spatial guidance largely prevents this degradation. Motivated by this observation, we propose a hierarchical approach in which a high-level policy infers spatial guidance from a single video tour of an unfamiliar environment, enabling a frozen VLA to reuse its navigation and manipulation skills in new layouts. Specifically, we systematically study how to represent the video tour to enable a vision-language model to predict …

### 27. RPGNav: Reference-Route Progress Guidance for Online Topological Vision-Language Navigation
- **2612.18229** · 2026-12-11 · score 10.0 · topics: VLN & Embodied Nav
- Jiankun Peng, Yuechuan Ma, Minjing Dong et al.
- match: vision-language, navigation, planning, real-world
- https://arxiv.org/abs/2612.18229
> Online topological Vision-Language Navigation (VLN) enables long-horizon planning through structured spatial memory, yet its training largely relies on step-wise expert-action supervision. While effective for learning navigation decisions, such supervision underutilizes the rich sequential structure embedded in reference trajectories, which provides valuable cues about the relative stages of different locations along a route. To better exploit this information, we propose RPGNav, a reference-route progress-guided framework that enriches online topological planning with node-level route-stage supervision. Specifically, RP-DAgger transfers reference-route ordering into auxiliary labels for …

### 28. Active Scene Graphs in CORTEX: a probabilistic cognitive architecture designed around active inference
- **2612.17694** · 2026-12-10 · score 10.0 · topics: Semantic & Language Maps
- Pablo Bustos, Noé Zapata, Pedro Núñez
- match: lidar, scene graph, planning
- https://arxiv.org/abs/2612.17694
- comment: 41 pages, 8 figures, 9 tables. Submitted to Autonomous Robots. Supplementary material (Online Resource 1) is linked in the paper
> Scene graphs are a common representation of the environment for mobile robots, but the graph is usually a record that perception writes and planning reads: it rarely states how uncertain its nodes are, and it does not act to make them less so. We present the Active Scene Graph, in which the shared working memory of our CORTEX cognitive architecture is rebuilt under active inference. Each node is the belief of a concept agent, which estimates the geometry of its instances by minimising free energy and publishes the view that would most reduce their uncertainty as an offer priced by its expected information, so that one controller ranks the offers of all concepts on one scale. Long-term …

### 29. EnRoute3D: Active 3D Exploration in Occluded Spaces with Mobile Manipulators
- **2612.13083** · 2026-12-08 · score 10.0 · topics: Mobile Manipulation
- Jiamei Ren, Zihao Mao, Peng Qiu et al.
- match: indoor, mobile manipulat, real-world
- https://arxiv.org/abs/2612.13083
> Mobile manipulators equipped with articulated wrist cameras enable flexible observation of narrow recesses and occluded interiors beyond the view of chassis-mounted sensors. However, coordinating observations across multiple blind spots requires satisfying coupled visibility, reachability, and collision constraints. To address these challenges, we present EnRoute3D, a route-guided framework that extends active 3D exploration into blind spots. By jointly considering visibility and geometric reachability, we identify informative viewpoints and their candidate base supports to construct active perception tasks. These tasks are organized along a reference route to coordinate blind-spot sensing …

### 30. HSGC-Explore: Incremental Hierarchical Scene Graph Completion for Embodied Exploration
- **2612.12086** · 2026-12-07 · score 10.0 · topics: Semantic & Language Maps
- Rohit Menon, Saksham Gautam, Maren Bennewitz
- match: scene graph, llm, planner
- https://arxiv.org/abs/2612.12086
> To explore unseen homes effectively, a service robot must reason beyond its current field of view (FoV). Hierarchical scene graphs (HSGs) compactly represent mapped spaces, yet relying only on already observed structure offers no guidance toward undiscovered rooms. Existing methods struggle in closed-loop exploration: dense semantic completion incurs heavy compute, while graph completion via diffusion or LLM queries introduces high latency, making both unsuitable for incremental online embodied exploration. We present \mbox{HSGC} and \mbox{HSGC-Explore}, an incremental hierarchical scene graph completion model and belief-guided exploration planner. At each step, \mbox{HSGC} updates room and …

### 31. HumanWay: Human-Centric Social Reasoning and Trajectory-Guided Planning for Zero-Shot Vision-and-Language Navigation in Dynamic Multi-Human Environments
- **2612.09913** · 2026-12-06 · score 10.0 · topics: VLN & Embodied Nav
- Liang Zhou, Zhuozhu Jian, Caojun Guo et al.
- match: indoor, llm, navigation, planning
- https://arxiv.org/abs/2612.09913
> Vision-and-Language Navigation (VLN) typically assumes approximately static environments, whereas humans in real indoor scenes may act both as dynamic obstacles and task-relevant targets specified by language instructions. Dynamic VLN therefore requires not only safe collision avoidance, but also consistent association between human activity semantics, future motion, and executable navigation decisions. Existing zero-shot VLN methods often treat human understanding, motion prediction, and navigation execution as separate stages, making such semantic--motion coupling difficult.To address this issue, we propose \textbf{HumanWay}, a zero-shot human-aware VLN framework for dynamic multi-human …

### 32. TTRG-Planner: A Robust Multi-Story Global Path Planner
- **2612.22667** · 2026-12-14 · score 10.0 · topics: SLAM
- Liam Boyle, Davide Plozza, Luca Tognoni et al.
- match: lidar, multi-floor, slam, planner, real-world
- https://arxiv.org/abs/2612.22667
> Effective global planning using only onboard sensors is essential for autonomous robots operating in large-scale, multi-story environments, particularly in areas too hazardous for humans. However, existing multi-story planners remain limited in their ability to operate directly on raw onboard Simultaneous Localization and Mapping (SLAM) point clouds without manual cleanup, a requirement for autonomous operation in these settings. To address this, we propose the Tomographic Traversal-Risk Graph (TTRG)-planner, which combines point cloud tomography with a robust sampling-based framework. By automatically slicing point clouds into elevation layers and connecting them via a traversal risk …

### 33. TGS-Planner: Trajectory-Guided Surface Mapping and Planning for Ground Robot Navigation in Multi-Level Environments
- **2612.26670** · 2026-12-16 · score 10.0 · topics: Navigation
- Xin Li, Xinlian Deng, Xingxing Li et al.
- match: lidar, navigation, planner, dataset, real-world
- https://arxiv.org/abs/2612.26670 · code: https://github.com/DXL-robotlab/TGS-Planner
- comment: 8 pages, 8 figures, 3 tables. Code available at https://github.com/DXL-robotlab/TGS-Planner
> Ground robots often perform tasks in multi-level buildings and on rough terrain. Sparse scans of stairs or turning landings can fragment traversable paths in the map. Moreover, simple height thresholds struggle to distinguish mapped steps from low obstacles and to detect unexpected gaps in the ground. We present TGS-Planner, a lightweight, trajectory-guided surface mapping and navigation framework for multi-level environments. Given a pre-built 3D point cloud map and its collection trajectory, TGS-Planner tracks traversable surfaces along the trajectory to separate overlapping floors, link stairs and ramps, and complete surfaces across small gaps. A boundary-aware global planner then …

### 34. Navigating Experts, Merging Online: LoRA Retrieval and Fusion for Continual Adaptation in Semantic Segmentation
- **2612.24711** · 2026-12-15 · score 10.0 · topics: Semantic & Language Maps
- Michele Antonazzi, Alejandra C. Hernandez, Waqas Ali et al.
- match: scene graph, indoor, autonomous mobile robot, real-world
- https://arxiv.org/abs/2612.24711
> Open-Vocabulary Semantic Segmentation (OVSS) is a key perception capability for autonomous mobile robots, yet its accuracy degrades under domain shift, especially indoors, where a robot moves frequently between heterogeneous rooms and scenes. Standard continual test-time adaptation methods require costly online fine-tuning and risk overfitting to the current domain. In contrast, model merging methods adapt once before deployment or select experts independently per frame, neglecting the temporal correlation in the robot's data stream. To bridge the gap between them, we propose NEMO (Navigating Experts, Merging Online), a training-free framework for continual test-time adaptation of OVSS …

### 35. Bridging the Reachability-Completion Gap in Active UAV Vision-Language Navigation: A Benchmark and Framework
- **2612.22279** · 2026-12-14 · score 10.0 · topics: VLN & Embodied Nav
- Lin Zhao, Xiangxian Li, Yang Gu et al.
- match: vision-language, navigation, benchmark
- https://arxiv.org/abs/2612.22279
- comment: Accepted by AAAI 2027
> Vision-Language Navigation (VLN) is progressing toward instruction-driven UAV agents for autonomous inspection. Prevailing benchmarks focus on destination arrival, neglecting whether agents acquire task-valid visual evidence after arrival. We formalize this discrepancy as the reachability-completion gap, wherein navigation success does not entail embodied completion. To study this gap, we introduce AirInspect, a benchmark built on the Landmark-Target-Evidence (L-T-E) protocol that separately evaluates semantic navigation, viewpoint refinement, and evidence acquisition. We further present ActUAV, a hierarchical active-perception method that decouples long-range semantic navigation from …

### 36. Alpaca: An Interactive Platform for Social Robot Navigation
- **2612.17737** · 2026-12-10 · score 9.0 · topics: Navigation
- Pranav Goyal, Jiamu Liu, Andrew Stratton et al.
- match: lidar, ros 2, navigation, benchmark
- https://arxiv.org/abs/2612.17737
- comment: Accepted to the 2027 ACM/IEEE International Conference on Human-Robot Interaction (HRI '27). 11 pages, 7 figures, 6 tables. Project page: https://alpacarobot202
> Benchmarking in social robot navigation is hindered by the lack of suitable platforms: existing solutions either lack functional capabilities or social presence. Building one with both means integrating mobility, pedestrian perception, control, and interaction, an effort that can dominate the research it supports. We present Alpaca, an open, full-stack mobile platform built from off-the-shelf components to support benchmarking in the field. A dual-Ackermann base reaching 2.0 m/s in a compact 0.36 m^2 footprint allows for maneuvering in crowds, and an aluminum torso of humanlike height 1.5 m ensures visibility. A screen, microphone, and speaker enable social interaction, while a 3D LiDAR and …

### 37. Scenic: Real-Time Open-Set 3D Scene Graphs from Overhead UAVs
- **2612.16950** · 2026-12-10 · score 9.0 · topics: SLAM, Semantic & Language Maps
- Jason Hughes, Fernando Cladera, Shenbagaraj Kannapiran et al.
- match: scene graph, odometry, navigation, planning
- https://arxiv.org/abs/2612.16950
> Scene graphs provide an efficient and expressive representation for robot task planning and navigation in large-scale field deployments. By embedding both semantics and traversability information, effective scene graphs enable robots to perform a variety of downstream tasks. In practice, robots operating in large-scale unstructured environments often lack access to high-quality, up-to-date scene graphs, and constructing a new graph is time-consuming, whether done through online exploration or teleoperation. Overhead UAVs provide a fast and efficient way to create scene graphs, as they can rapidly explore large environments without facing obstacles and benefit from a high vantage point. …

### 38. SOPAN: Turning Scene Understanding into Aerial Object Navigation
- **2612.16723** · 2026-12-10 · score 9.0 · topics: Semantic & Language Maps, VLN & Embodied Nav
- Yanjin Wu, Jianqiang Xiao, Xiang Deng et al.
- match: semantic map, vision-language, navigation, planning
- https://arxiv.org/abs/2612.16723
- comment: 34 pages, including supplementary material
> Aerial object-goal navigation requires an unmanned aerial vehicle (UAV) to find and reach a language-described target in an unfamiliar environment. Existing approaches use semantic maps, spatial memory, or visual reasoning to guide search. However, promising scene cues alone do not specify what further visual evidence to seek or where to acquire it. We introduce Semantic Observation Planning for Aerial Navigation (SOPAN), a framework that connects scene understanding to navigation through purposeful investigations. Evidence-grounded search hypotheses turn contextual and local cues into investigations with explicit spatial support and observation purposes, enabling local inspection without a …

### 39. PRISM: Prompt-Queried Rotation-Equivariant Representations for Outdoor Point Cloud Registration under Large Rotations
- **2612.11085** · 2026-12-07 · score 9.0 · topics: SLAM
- Guohao Peng, Yichen Zhou, Heshan Li et al.
- match: long-term locali, lidar, benchmark
- https://arxiv.org/abs/2612.11085
- comment: Accepted at AAAI 2027. 19 pages, 10 figures. Project page: https://ea510chan.github.io/PRISM
> Large-rotation outdoor point cloud registration is a critical yet challenging problem for autonomous driving, long-term localization, loop closure, and large-scale mapping, where LiDAR scans may be captured from substantially different viewpoints without a reliable initial pose. In such scenarios, severe rotational discrepancies, sparse long-range geometry, partial overlap, and repetitive outdoor structures jointly make correspondence mining and pose estimation highly unstable. To address these challenges, we propose PRISM, a prompt-queried representation learning framework for robust outdoor point cloud registration under large rotations. PRISM introduces a Prompt-Queried Aggregation …

### 40. AeroPilot: Unifying Aerial Vision-Language Navigation through Skill Composition
- **2612.09613** · 2026-12-06 · score 9.0 · topics: VLN & Embodied Nav
- Shizhou Zhang, Zequan Wang, Yinghui Xing et al.
- match: vision-language, navigation, benchmark
- https://arxiv.org/abs/2612.09613
> Aerial Vision-Language Navigation (AVLN) requires unmanned aerial vehicles (UAVs) to understand natural-language instructions and interact with their environments to complete navigation tasks. Existing methods often rely on navigation models or execution workflows tailored to specific benchmarks, which can require additional training or redesign to support different AVLN tasks. To bridge this gap, we propose AeroPilot, a unified agent framework that supports diverse AVLN tasks through reusable skills and a shared execution mechanism. AeroPilot organizes knowledge, perception, physical operations, and progress control into a shared skill library. A multimodal large language model (MLLM) …

## Các bài còn lại (chỉ tiêu đề)
- [9.0] LIVIO: A High-Precision Lidar-Visual-Inertial Odometry via Filtering and Optimization — 2612.08793
- [9.0] Conformal Prediction for Reliable Visual Place Recognition — 2612.26890
- [9.0] MemFrontier: Unifying Memory and Exploration for Long-Term Robot Navigation — 2612.26544
- [9.0] Nav-RUA: A Robot-Use Agent for Generalized Navigation Tasks — 2612.20497
- [8.0] GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling — 2612.13192
- [8.0] Fully On-Board: Real-Time Multimodal VLA Navigation on Embedded Hardware — 2612.12066
- [8.0] ROLLER: Unlocking 3D SLAM for Underwater Robots with a Rotating Forward Looking Sonar — 2612.10819
- [8.0] Camera-Agnostic Robot Navigation via Cross-Embodiment Transfer — 2612.10789
- [8.0] Plann3r: Predicting Planning Costs Grounded in 3D — 2612.24826
- [8.0] FedHVLN: Bridging Heterogeneous Models for Federated Vision-Language Navigation — 2612.28974
- [8.0] PIVOT: Local Adaptation with Global Intent for Human-Aware Vision-Language Navigation — 2612.22486
- [8.0] RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents — 2612.25122
- [8.0] ORTHOBASE: Learning Base-Pose Sequences for Multi-Object Mobile Manipulation from Top-Down Orthographic Scene Projections — 2612.20144
- [7.0] SAFARI: Target-Adaptive Search over Functional Regions for Zero-Shot Object Navigation — 2612.18237
- [7.0] Quantised GBP: Information Theoretic Compression For Multi-Robot Communication — 2612.17096
- [7.0] LoopVLN: A Dual-Brain Harness Coupling Reasoning and VLA Execution Loops for Agentic Vision-and-Language Navigation — 2612.08956
- [7.0] Built for the Long Run: Sustained Mobile Manipulation under Incomplete Knowledge and Execution Uncertainty — 2612.21816
- [7.0] Teaching Artificial Intelligence through Physical Robot Path Planning without Prior ROS Knowledge — 2612.28887
- [7.0] Vec-DESPOT: Vectorized Belief-Tree Search on CPUs for Online POMDP Planning — 2612.19910
- [7.0] ATHENA: A Task-agnostic Harness for Embodied Navigation Agents — 2612.27944
- [7.0] Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments — 2612.26639
- [6.0] MANTA: A Rideable Mobile Manipulator Equipped with a Hyper-Redundant Tail Shared for Manipulation, Transport, and Mobility Assistance — 2612.18388
- [6.0] HeadFreeVLN: Bridging Actuation and Collision Gaps in Panoramic Vision-and-Language Navigation — 2612.18017
- [6.0] Adaptive Fast-Slow UAV Navigation with Scene Complexity Awareness — 2612.16456
- [6.0] Interactive Navigation for Open-Vocabulary Object Goals in Cluttered Environments — 2612.16268
- [6.0] Geometry-Aware 3D Scene Graphs for Occlusion Reasoning in Agricultural Robotics — 2612.15420
- [6.0] RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations — 2612.11255
- [6.0] CARIO: Coding Agents for Long-Horizon Mobile Manipulation — 2612.10357
- [6.0] MoM: Metric World Mapping on Maps — 2612.28885
- [6.0] SPECTRA: A Stereo Event Camera Driving Dataset for Multimodal Perception — 2612.26043
- [6.0] FROG: A Field Report on Odometer & Gyroscope Odometry for Automotive Applications — 2612.24759
- [6.0] Man in the Middle of the Robot: Action-in-Transit Attacks on Chunked Remote Vision-Language-Action Inference — 2612.17963
- [6.0] Knowledge Evolution and Multi-aspect Cognitive Integration for Autonomous Robots in Complex Environments — 2612.19774
- [6.0] Sampling-based Model Predictive Control over Latent World Models for Interaction-Aware Planning — 2612.26579
- [6.0] VLAlign: Bridging Navigation and Manipulation through a Learned Alignment Model — 2612.20474
- [5.0] TERN: Training-Free, Interaction-Efficient Reasoning and Execution for Agentic Navigation — 2612.18284
- [5.0] AERIS-SLAM: Active-Emitter Robust Infrared Structural SLAM for Extreme Low-Light Scenes — 2612.13533
- [5.0] PokeVIO: 1-bit Deep Patch-based Fully Differentiable Visual-Inertial Odometry — 2612.12970
- [5.0] Goal2View: Planning Reachable Views for Object-Goal Navigation — 2612.12694
- [5.0] From Hesitation to Decision: Guiding Robotic Actions through Introspective Attention Dynamics — 2612.11385
- [5.0] GUAVA: GUiding Adaptation to Virtually Any Modality — 2612.10961
- [5.0] TRACE-J: Task-State Revision with Action-Conditioned Experience for Vision-and-Language Navigation — 2612.08977
- [5.0] PhysVIO: Embedding Explicit Navigation Dynamics into Recurrent Visual-Inertial Odometry — 2612.20706
- [5.0] NLC$^2$: A Lexical and Semantic Predicate Refinement Pipeline for Visual Genome — 2612.26301
- [5.0] Multi-Robot Pushing with Differential Drive Dynamics in Cluttered Scenes — 2612.29101
- [4.5] OmniSG: Omni-modal Scene Graph Parser — 2612.16466
- [4.0] Journey Dataset: Connecting Scenes and Motion Along a 400km Walk — 2612.12714
- [4.0] ParticleNavigation: Sampling-based Active Inference for Range-based Mobile Robot Navigation on a Prior Map — 2612.12269
- [4.0] Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video — 2612.24835
- [4.0] StereoHOI: Metric 3D Hand-Object Interaction Recovery from Egocentric Stereo Videos — 2612.21135
- [4.0] MonoS6VO: Efficient Mamba-Based Monocular Visual Odometry for Forest Environments — 2612.20047
- [4.0] Phoenix: Cooperative CPU-GPU Scheduling with Automatic Deadline Discovery for Reliable Physical AI Pipelines — 2612.19468
- [4.0] Uncertainty-Guided Path Planning for Robust Underwater Localization — 2612.18633
- [4.0] CircuPlan: Circulation-First Language-to-Building Generation for Multi-Storey Public Architecture — 2612.27786
- [4.0] MOSS: Generative Super-Resolved Semantic Segmentation from Satellite Image Time Series — 2612.24898
- [4.0] GeoBanana: Unified Generative Learning for Remote Sensing Perception — 2612.20380
- [4.0] RAMP: Risk-Aware Memory-Guided Planning for Embodied Agents — 2612.25795
- [4.0] Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction — 2612.28983
- [3.0] Dash3R: Learning and Evaluating In-the-wild Dashcam Odometry — 2612.18840
- [3.0] What Does GPT-6-Astra Score When Nothing Is Tailored to a Benchmark? — 2612.17522
- [3.0] Learning Vacancy Flow Fields for Clearance-Aware Online 3D Navigation with Directional Continuity — 2612.16977
- [3.0] Modular Information Contracts for Robotic Construction Tasks — 2612.16512
- [3.0] SEAL: A Single-Event Architecture for In-Sensor Visual Localization — 2612.14425
- [3.0] When Data Scaling isn't Enough: Leveraging Video Scene Graphs to Improve Compositional Reasoning in Video-Language Models — 2612.14188
- [3.0] MOCNav: Direction-Aware Evidence Competition over Multi-view Object-Centric Memory for Object-Goal Navigation — 2612.12386
- [3.0] One-VIO: Intrinsics and Extrinsics Calibration-Free Learned Visual-Inertial Odometry for Any Lens — 2612.12068
- [3.0] SafeSG: Detect Late, Repair Early with Scene Graphs for Safer Next-Scale Autoregressive Image Generation — 2612.10820
- [3.0] PAGen: Policy-Aware Agentic 3D Scene Generation for Embodied Navigation — 2612.10313
- [3.0] EgoMax3D: Evidence-Guided Correction of High-Uncertainty Joints for Egocentric Full-Body 3D Reconstruction — 2612.09386
- [3.0] Timestep Sampling: A Framework for Adding Explicit Time Optimisation to MPPI in Robot Motion Planning — 2612.28852
- [3.0] Focused Diffusion: Improving Diffusion Vision-Language Models through Modality-Aware Masking — 2612.27166
- [3.0] SSGraph: Learning Visually Grounded Scene Graphs for Surgical Understanding — 2612.20754
- [3.0] DiscVLN: Discriminative Multi-Trajectory Joint Decision-Making for Continuous Vision-and-Language Navigation — 2612.22428
- [3.0] See2Push: Distilling Privileged Policies into Point-Cloud Policies for Non-Prehensile Loco-Manipulation — 2612.23528
- [2.7] AtlasFunGraph: Semantic Atlas-Guided Functional 3D Scene Graph Construction — 2612.14580
- [2.4] ALiBi-Bench: Activity-Linked Inter-location Benchmark for Compositional Geo-Temporal Grounding in Urban Scenes — 2612.13455
- [2.1] OVGGT++: Stable KV-Cache Retention for Constant-Cost Streaming Visual Geometry — 2612.08657
- [2.1] SafeServe: Securing LLM Agents via Introspective Serving — 2612.25579
- [2.0] Monocular-Inertial Multi-Gate State Estimation for Real-Time Autonomous Drone Racing — 2612.19001
- [2.0] How To Integrate Control Barrier Functions into Reinforcement Learning for Safe Robot Navigation: A Comparative Study — 2612.17736
- [2.0] Predictive Initialization of Finite-State Controllers for POMDPs — 2612.15300
- [2.0] Wait and Go: Emergent Social Navigation Learned from Unrendered Crowds — 2612.14572
- [2.0] PRUDENT-Nav: A Deliberative Harness for Reliable Lifelong Embodied Navigation — 2612.14496
- [2.0] Height-Aware World Modeling for Continuous Vision-and-Language Navigation — 2612.13264
- [2.0] The Lunar Underground eXplorer (LUX) Mission Concept — 2612.11968
- [2.0] ACUC-FM: Anchored Contextual UtilityCalibrated Flow Matching for Multi-Agent Interactive Trajectory Prediction — 2612.11458
- [2.0] FootAnchor: Gait-Grounded Metric Scale Refinement for Online 3D Mesh Recovery — 2612.11369
- [2.0] TSDF Surface Verification in Stereo SLAM — 2612.11133
- [2.0] EgoFusion: Joint Head-Wrist Visual-Inertial Odometry in the Wild — 2612.28282
- [2.0] MITE: Mutual Information Tracking with Event Cameras — 2612.25667
- [2.0] AnyGSLoc: Primitive-Decoupled Visual Localization from Prebuilt Gaussian Scenes — 2612.19983
- [2.0] Redescription of Spatial Representations for Reinforcement Learning — 2612.24115
- [1.8] SPECPLC: Hardware-Aware Safety Specification Generation and Validation for Programmable Logic Controllers — 2612.09115
- [1.8] Plan Before You Deploy: Simulating KV-Cache Management in LLM Serving — 2612.22271
- [1.8] TerraWorld: A Conditional Generative Foundation Model for Sparse-to-Continuous Earth Observation — 2612.20684
- [1.8] Lost in Translation: Bridging What and Where in Reasoning Segmentation — 2612.21425
- [1.5] WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling — 2612.11702
- [1.2] Unlocking Compositional Visual Generation via Reinforcement Learning — 2612.16496
- [1.2] CultureSim: Diverse Cultural Visual Generation via Perspective Simulation — 2612.16032
- [1.2] RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian — 2612.10383
- [1.2] MARL-CD: Cooperative Multi-Agent Reinforcement Learning for Causal Discovery — 2612.21466
- [1.0] C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots — 2612.13812
- [1.0] FM-RAG Fusion: Globally Consistent Open-Vocabulary Hierarchical Spatial Memory for Online Robots — 2612.11304
- [1.0] TokCap: All-in-Tokens Real-Time World-Grounded Video Motion Capture — 2612.19271
- [1.0] SCOUT: Task-Driven Robotic Ultrasound Scanning for Anatomical Target Localization — 2612.25719
- [0.9] PRIMA: Plausible Human-Object-Scene Reconstruction with Interaction-Guided Multi-modal Agents — 2612.17240
- [0.9] DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting — 2612.14840
- [0.9] UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views — 2612.10796
- [0.9] SemBrick: Brick-Level Semantic Grounding for Editable LEGO Assemblies — 2612.21955
- [0.9] GAMES: Hierarchical Graph-Guided Agentic Modeling for Editable Scenes from Multi-View RGB Images — 2612.23639
- [0.6] SphereShift-JEPA: Difficulty-Guided Spherical Mask Shifting for Panoramic Representation Learning — 2612.24306
- [0.6] Searching Places in Historical Photo Archives by Fusing Complementary Visual Features — 2612.23898
- [0.3] WarpVox: Observation-Guided Deformable Voxel Maps for Efficient TSDF Correction after Loop Closure — 2612.16897
- [0.3] Obfuscation as the Next Stage of Prompt Injections — 2612.11588
- [0.3] Level-Aware Consistent Multilevel Map Translation From Satellite Imagery — 2612.26200
- [0.3] KAAN: Kolmogorov-Arnold attention network for medical image segmentation — 2612.25130
- [0.3] RePair: Mining Multi-Directional Regional Preferences from Imperfect Pairs — 2612.24868
- [0.3] Two Views, One Truth: Dual Visual Representation for Video Deepfake Detection — 2612.19530
- [0.3] Agent Identity Fabric (AIF): A Distributed Trust Architecture for Agentic AI — 2612.25435
- [0.0] Unified, fast, and complete algebraic inverse kinematics for 6R manipulators — 2612.20644
- [0.0] Face-Switching Controller for Adaptive Quasi-Static Pushing — 2612.26270
- [0.0] A BiGaN CSI Drive with Modular Construction for a High-speed Motor — 2612.20595
- [0.0] DAMoE-DETR: Adaptive Mixture-of-Experts Feature Transformation for Density-Heterogeneous Tiny Object Detection — 2612.18621
- [0.0] MICA: Multi-resolution Inference via Curvature-adaptive Scheduling and Entropy-aware Attention — 2612.27995
- [0.0] A Second Opinion for Memory: Label-Free Error Stratification and Selective Repair for Long-Term Conversational Agents — 2612.21999
- [0.0] In-Place Weight-Space Surgery for Learned Cardinality Estimators Under Long-Tail Errors and Data Drift — 2612.19953
