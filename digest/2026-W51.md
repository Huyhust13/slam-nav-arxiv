# Digest arXiv SLAM/Navigation — 2026-W51
_Tạo lúc 2026-12-14 04:12 UTC · 84 bài mới · 40 bài điểm cao nhất bên dưới (ngưỡng ≥ 3)_

## Số bài theo topic
| Topic | Tuần này | TB 4 tuần trước | Δ |
|---|---:|---:|---:|
| SLAM | 26 | 19.0 | +37% |
| Localization | 0 | 19.5 | -100% |
| Navigation | 10 | 16.8 | -40% |
| Semantic & Language Maps | 22 | 13.8 | +60% |
| VLN & Embodied Nav | 23 | 15.5 | +48% |
| Failure & Safety | 2 | 2.8 | -27% |
| Mobile Manipulation | 8 | 10.2 | -22% |


## Bài điểm cao (đọc kỹ)
### 1. Training-Free Open-Vocabulary Dense Mapping with Exchanged Semantic-Geometric Proposal-Verification
- **2612.17922** · 2026-12-11 · score 16.0 · topics: SLAM, Semantic & Language Maps
- Siqi Tan, Jan Quenzel, Benjamin Aaron Snowdon et al.
- match: open-vocabulary map, semantic map, indoor, vision-language, slam, benchmark
- https://arxiv.org/abs/2612.17922
- comment: 8 pages, 11 figures
> Large-scale dense metric 3D semantic mapping requires accurate geometry and generalizable semantics, which are difficult to achieve simultaneously with a single model or objective. Existing approaches either tightly couple semantics and geometry, compromising geometric accuracy and long-sequence scalability, or keep them separate, limiting information exchange. In this work, we propose SAGE-Map, a training-free, decoupled system for open-vocabulary mapping with controlled Semantic And Geometric Exchanges. In our system, SLAM provides metric poses and multi-view depth recovers dense geometry, with vision-language features fused into a semantic voxel map. To exchange information between …

### 2. AeroWAM: Progress-Aware World Action Model for Long-Horizon Aerial Vision-Language Navigation
- **2612.12981** · 2026-12-08 · score 16.0 · topics: VLN & Embodied Nav
- Yucong Wang, Zichen Yan, Yichao Gao et al.
- match: indoor, jetson, vision-language, navigation, benchmark, real-world
- https://arxiv.org/abs/2612.12981
> Aerial vision-language navigation opens new opportunities for greater UAV autonomy. However, existing methods focus largely on short-horizon instructions in open spaces and perform poorly on long-horizon instructions, especially in confined and cluttered environments. We propose AeroWAM, a world action model for aerial navigation that incorporates progress awareness to achieve long-horizon instruction following. First, we develop a compact temporal visual memory and compress historical observations into visual tokens with temporal encodings. Together with the current instruction, these tokens condition a diffusion transformer through cross-attention to generate history-aware actions. …

### 3. SCALE: Correcting Scale Drift with Contamination-Agnostic Loop Closure in Geometric Foundation-Model SLAM
- **2612.14392** · 2026-12-09 · score 14.0 · topics: SLAM
- Chungjae Choe, Jungho Lee, Seokjun Lee et al.
- match: pose graph, indoor, foundation model, slam, benchmark
- https://arxiv.org/abs/2612.14392
- comment: AAAI2027
> We address scale drift, a principal trajectory error in simultaneous localization and mapping (SLAM) systems built on a geometric foundation model (GFM). Such systems reconstruct a video in a fixed number of frames (a chunk) and align consecutive chunks with a similarity (Sim(3)) transform. Loop closure could repair this drift, but existing systems reject any loop they cannot trust, which is most fragile in large repetitive environments where false loops proliferate. Yet we identify a scale-pose asymmetry: a false loop misplaces the pose by up to the environment size but affects scale only slightly, since look-alike places share a similar physical size. We propose SCALE (SLAM with …

### 4. From Words to Rows: Prompt-Conditioned Real-Time Semantic Mapping for Agricultural Robots
- **2612.11650** · 2026-12-07 · score 13.0 · topics: Semantic & Language Maps
- Travimadox Webb, Paul Amayo, Talifhani Nemaangani
- match: semantic map, indoor, odometry, navigation, benchmark
- https://arxiv.org/abs/2612.11650 · code: https://github.com/Travimadox/SANA-map
- comment: 8 pages, 6 figures, 1 table. Published in the proceedings of the Southern Africa Telecommunication Networks and Applications Conference (SATNAC 2026), 11-15 Oct
> Plant-level agricultural tasks require maps that preserve crop geometry while remaining adaptable to changes in crop type, growth stage, and deployment objective. Conventional semantic mapping systems typically inherit a fixed detector vocabulary, while many open-vocabulary perception models remain too computationally expensive for continuous onboard use. This paper presents Semantic Agricultural Navigation Agent map (SANA-map), a real-time open-vocabulary semantic mapping system that constructs a multichannel bird's-eye-view (BEV) map from RGB-D observations, robot pose, and user-specified semantic categories. Open-vocabulary instance masks are fused with depth, back-projected into a …

### 5. STEMFly: Enhancing UAV Vision-Language Navigation via Sensor Grounding, Temporal Diversity and Episodic Memory
- **2612.11683** · 2026-12-07 · score 13.0 · topics: VLN & Embodied Nav
- Guangdao Zhu, Xu Chen, Shuhong Hou et al.
- match: indoor, vision-language, navigation, benchmark
- https://arxiv.org/abs/2612.11683 · code: https://github.com/iLearn-Lab/NeurIPS26-STEMFly
- comment: Accepted at NeurIPS 2026. 26 pages, 6 figures. Code: https://github.com/iLearn-Lab/NeurIPS26-STEMFly
> Despite rapid progress in indoor vision-and-language navigation (VLN), its aerial counterpart remains more challenging and underexplored. Unmanned aerial vehicles (UAVs) must interpret free-form instructions and traverse kilometer-scale outdoor environments. Existing UAV-VLN methods often fail to fully exploit contextual signals across modality, time, and prior experience. This limitation manifests in three aspects: predominant reliance on RGB-only inputs, discrete-frame inputs unable to capture temporal dynamics, and lack of episodic memory. To this end, we propose STEMFly, a unified framework grounded in Sensor signals, Temporal diversity, and Episodic Memory. Our framework remedies the …

### 6. ZETA-NAV: Zero-Shot Traversability-Aware Navigation for Uncertain Off-Road Environments
- **2612.18174** · 2026-12-11 · score 12.0 · topics: Navigation
- Karthik Nambiar, Ayushman Saha, Deepanshu Raj et al.
- match: lidar, costmap, vision-language, navigation, real-world
- https://arxiv.org/abs/2612.18174
> Reliable traversability estimation is challenging in off-road environments due to varying terrain conditions and previously unseen obstacles appearing during navigation. This paper presents ZETA-NAV, a zero-shot traversability-aware navigation framework that combines a vision-language model (VLM) with open-vocabulary semantic segmentation to estimate terrain traversability without domain-specific training. The VLM identifies terrain categories and traversability priors, which are localized using open-vocabulary segmentation and combined with LiDAR observations to build navigation costmaps. An uncertainty-driven feedback mechanism monitors the planned path and re-queries the VLM when …

### 7. UruBots RoboCup@Home 2027 Team Description Paper
- **2612.17670** · 2026-12-10 · score 12.0 · topics: Semantic & Language Maps, Mobile Manipulation
- Pablo Moraes, Mónica Rodríguez, Sebastián Barcelona et al.
- match: semantic map, ros 2, mobile manipulat, vision-language
- https://arxiv.org/abs/2612.17670
- comment: 10 pages, 4 figures. Team Description Paper for the RoboCup@Home 2027 Open Platform League qualification
> This paper describes ROBBIE, the domestic service robot developed by team UruBots at the Technological University of Uruguay (UTEC) for the RoboCup@Home 2027 Open Platform League. ROBBIE is a mobile manipulator with a differential-drive base, a vertical torso lift, an AgileX Piper arm and a pan-tilt RGB-D head, running ROS 2 Jazzy on two onboard computers. This year the team focused on the Receptionist and Restaurant tasks, which ROBBIE performs end to end on the physical robot. The main developments are a distributed architecture in which every actuator moves only with fresh hardware feedback; guest descriptions and scene descriptions verified by a small local vision-language model; seat …

### 8. RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs
- **2612.14646** · 2026-12-09 · score 12.0 · topics: Mobile Manipulation
- Sungwoong Kim, Donghoon Kang, Jaemin Lee et al.
- match: ros 2, mobile manipulat, vlm, planner, benchmark
- https://arxiv.org/abs/2612.14646
> A dual-system robot can fail because its planner chose the wrong subgoal or because its policy could not execute the right one, and end-to-end success does not tell the two apart. We present RoboEscape, a benchmark of chained escape-room puzzles in Isaac Sim in which a mobile manipulator must discover clues and prerequisites and then physically act on them. RoboEscape diagnoses failures in two ways: it replaces the planner (System 2) or the executor (System 1) with a privileged reference at the subgoal handoff, and it reports success along six difficulty axes rated by humans rather than derived from model success. With execution supplied by the reference, the best of eight VLM planners …

### 9. MobileRUA: An Agent Framework for Household Mobile Manipulation
- **2612.14377** · 2026-12-09 · score 11.0 · topics: SLAM, Mobile Manipulation
- Zetian Song, Yijin Wang, Qize Yu et al.
- match: mobile manipulat, llm, slam
- https://arxiv.org/abs/2612.14377 · code: https://github.com/kaname-madoka18/MobileRUA
- comment: 19 pages, 3 figures, 9 tables, including appendices. Project page: https://kaname-madoka18.github.io/mobilerua-page/ Code: https://github.com/kaname-madoka18/Mo
> Household mobile manipulation alternates between cross-room search and bimanual manipulation. Driving this loop with one multimodal large language model (M-LLM) faces three obstacles: constrained workspaces obscure reachability in egocentric views, slow inference precludes high-frequency control, and local views lose room context. We present MobileRUA, a generalist robot-use agent (RUA) framework coupling spatial prompts, offline language priors, and two-tier primitives. MobileRUA projects single-arm reachability masks onto the head view for stance and arm choice, builds a truncated signed distance field (TSDF) map online via simultaneous localization and mapping (SLAM), and pairs …

### 10. Tartan*: Scaling Multimodal Perception with 100h of Radar, Thermal, and Event Data
- **2612.14077** · 2026-12-08 · score 11.0 · topics: SLAM
- Jui-Te Huang, Parv Maheshwari, Tianshu Huang et al.
- match: lidar, indoor, foundation model, slam, dataset
- https://arxiv.org/abs/2612.14077
- comment: The project website can be found at https://tartanstar.github.io/
> Foundation models trained at scale on large datasets have revolutionized computer vision and perception. While this progress has centered on widely studied sensors such as cameras and lidar, underexplored modalities such as mmWave radar, thermal cameras, and event cameras stand to benefit just as much from data scaling. However, these sensors lack datasets of the size and diversity needed to train or develop such models. To address this gap, we present Tartan*: a 109-hour multimodal dataset which includes conventional lidar and stereo RGB cameras with raw time-domain mmWave radar, stereo thermal cameras, and stereo event cameras. Tartan* is collected using a compact and lightweight handheld …

### 11. Robo3DSG: Benchmarking Spatial Understanding in Vision-Language-Action Models
- **2612.09378** · 2026-12-06 · score 11.0 · topics: Semantic & Language Maps
- Huy Hoang Nguyen, Truong Thanh Nguyen, Doanh Le Thien et al.
- match: scene graph, vision-language, benchmark
- https://arxiv.org/abs/2612.09378
- comment: 23 pages (8 main + references + supplementary), 10 figures, 21 tables. Project page: https://robo3dsg.github.io/
> A vision-language-action model (VLA) that succeeds 99% of the time on LIBERO-Spatial can still fail to tell the correct object when visually identical objects are rearranged. Current benchmarks cannot expose this, because they score whether a task finished, and cannot distinguish between errors in selecting the intended object based on its spatial relation and errors in achieving the requested relation. We introduce Robo3DSG (Robot 3D Scene Graph), a dataset and benchmark that measures spatial understanding at the level of the relation. The dataset contains 38k demonstrations over 400 relation cells, of which 132 are held out, and spans a single arm and a bimanual humanoid. Four evaluation …

### 12. FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments
- **2612.12106** · 2026-12-07 · score 11.0 · topics: VLN & Embodied Nav
- Shengding Liu, Bangguo Yu, Jie Ma et al.
- match: indoor, navigation, planning, benchmark
- https://arxiv.org/abs/2612.12106
> Multi-agent robotic systems offer a promising approach to search and rescue in indoor fires, yet their systematic design and evaluation remain challenging. Real-fire experiments are dangerous, expensive, and difficult to reproduce, while existing embodied navigation benchmarks primarily target single-agent tasks in static, hazard-free environments. To address this gap, we present FireNav, the first physics-grounded benchmark for cooperative multi-agent navigation in dynamic indoor fire environments. Its underlying infrastructure, FireWorld, automatically transforms static 3D scenes into configurable and reproducible fire environments through semantic scenario generation and lightweight …

### 13. GEAR-Nav: Geometric Energy-Guided Aggregation and Refinement for Vision-Language Navigation
- **2612.11564** · 2026-12-07 · score 11.0 · topics: VLN & Embodied Nav
- Yohan Abeysinghe, Gershom Seneviratne, Jianyu An et al.
- match: vision-language, navigation, planner, dataset, real-world
- https://arxiv.org/abs/2612.11564
> Vision-Language-Action (VLA) models for goal-conditioned navigation rely heavily on robot demonstrations, which are costly to collect and provide limited coverage of dense clutter. In-the-wild egocentric videos offer a scalable source of diverse navigation data, but lack action annotations and goal-conditioned trajectory labels. We introduce GEAR-Nav (GEAR), which adapts a pretrained VLA for navigation using these videos without robot demonstrations or planner-generated target paths. Offline 3D reconstruction and metric goal localization define an analytic training energy for collision avoidance, clearance, goal reaching, progress, and motion smoothness. For each candidate path, the …

### 14. Active Scene Graphs in CORTEX: a probabilistic cognitive architecture designed around active inference
- **2612.17694** · 2026-12-10 · score 10.0 · topics: Semantic & Language Maps
- Pablo Bustos, Noé Zapata, Pedro Núñez
- match: lidar, scene graph, planning
- https://arxiv.org/abs/2612.17694
- comment: 41 pages, 8 figures, 9 tables. Submitted to Autonomous Robots. Supplementary material (Online Resource 1) is linked in the paper
> Scene graphs are a common representation of the environment for mobile robots, but the graph is usually a record that perception writes and planning reads: it rarely states how uncertain its nodes are, and it does not act to make them less so. We present the Active Scene Graph, in which the shared working memory of our CORTEX cognitive architecture is rebuilt under active inference. Each node is the belief of a concept agent, which estimates the geometry of its instances by minimising free energy and publishes the view that would most reduce their uncertainty as an offer priced by its expected information, so that one controller ranks the offers of all concepts on one scale. Long-term …

### 15. HSGC-Explore: Incremental Hierarchical Scene Graph Completion for Embodied Exploration
- **2612.12086** · 2026-12-07 · score 10.0 · topics: Semantic & Language Maps
- Rohit Menon, Saksham Gautam, Maren Bennewitz
- match: scene graph, llm, planner
- https://arxiv.org/abs/2612.12086
> To explore unseen homes effectively, a service robot must reason beyond its current field of view (FoV). Hierarchical scene graphs (HSGs) compactly represent mapped spaces, yet relying only on already observed structure offers no guidance toward undiscovered rooms. Existing methods struggle in closed-loop exploration: dense semantic completion incurs heavy compute, while graph completion via diffusion or LLM queries introduces high latency, making both unsuitable for incremental online embodied exploration. We present \mbox{HSGC} and \mbox{HSGC-Explore}, an incremental hierarchical scene graph completion model and belief-guided exploration planner. At each step, \mbox{HSGC} updates room and …

### 16. RPGNav: Reference-Route Progress Guidance for Online Topological Vision-Language Navigation
- **2612.18229** · 2026-12-11 · score 10.0 · topics: VLN & Embodied Nav
- Jiankun Peng, Yuechuan Ma, Minjing Dong et al.
- match: vision-language, navigation, planning, real-world
- https://arxiv.org/abs/2612.18229
> Online topological Vision-Language Navigation (VLN) enables long-horizon planning through structured spatial memory, yet its training largely relies on step-wise expert-action supervision. While effective for learning navigation decisions, such supervision underutilizes the rich sequential structure embedded in reference trajectories, which provides valuable cues about the relative stages of different locations along a route. To better exploit this information, we propose RPGNav, a reference-route progress-guided framework that enriches online topological planning with node-level route-stage supervision. Specifically, RP-DAgger transfers reference-route ordering into auxiliary labels for …

### 17. HumanWay: Human-Centric Social Reasoning and Trajectory-Guided Planning for Zero-Shot Vision-and-Language Navigation in Dynamic Multi-Human Environments
- **2612.09913** · 2026-12-06 · score 10.0 · topics: VLN & Embodied Nav
- Liang Zhou, Zhuozhu Jian, Caojun Guo et al.
- match: indoor, llm, navigation, planning
- https://arxiv.org/abs/2612.09913
> Vision-and-Language Navigation (VLN) typically assumes approximately static environments, whereas humans in real indoor scenes may act both as dynamic obstacles and task-relevant targets specified by language instructions. Dynamic VLN therefore requires not only safe collision avoidance, but also consistent association between human activity semantics, future motion, and executable navigation decisions. Existing zero-shot VLN methods often treat human understanding, motion prediction, and navigation execution as separate stages, making such semantic--motion coupling difficult.To address this issue, we propose \textbf{HumanWay}, a zero-shot human-aware VLN framework for dynamic multi-human …

### 18. EnRoute3D: Active 3D Exploration in Occluded Spaces with Mobile Manipulators
- **2612.13083** · 2026-12-08 · score 10.0 · topics: Mobile Manipulation
- Jiamei Ren, Zihao Mao, Peng Qiu et al.
- match: indoor, mobile manipulat, real-world
- https://arxiv.org/abs/2612.13083
> Mobile manipulators equipped with articulated wrist cameras enable flexible observation of narrow recesses and occluded interiors beyond the view of chassis-mounted sensors. However, coordinating observations across multiple blind spots requires satisfying coupled visibility, reachability, and collision constraints. To address these challenges, we present EnRoute3D, a route-guided framework that extends active 3D exploration into blind spots. By jointly considering visibility and geometric reachability, we identify informative viewpoints and their candidate base supports to construct active perception tasks. These tasks are organized along a reference route to coordinate blind-spot sensing …

### 19. Scenic: Real-Time Open-Set 3D Scene Graphs from Overhead UAVs
- **2612.16950** · 2026-12-10 · score 9.0 · topics: SLAM, Semantic & Language Maps
- Jason Hughes, Fernando Cladera, Shenbagaraj Kannapiran et al.
- match: scene graph, odometry, navigation, planning
- https://arxiv.org/abs/2612.16950
> Scene graphs provide an efficient and expressive representation for robot task planning and navigation in large-scale field deployments. By embedding both semantics and traversability information, effective scene graphs enable robots to perform a variety of downstream tasks. In practice, robots operating in large-scale unstructured environments often lack access to high-quality, up-to-date scene graphs, and constructing a new graph is time-consuming, whether done through online exploration or teleoperation. Overhead UAVs provide a fast and efficient way to create scene graphs, as they can rapidly explore large environments without facing obstacles and benefit from a high vantage point. …

### 20. PRISM: Prompt-Queried Rotation-Equivariant Representations for Outdoor Point Cloud Registration under Large Rotations
- **2612.11085** · 2026-12-07 · score 9.0 · topics: SLAM
- Guohao Peng, Yichen Zhou, Heshan Li et al.
- match: long-term locali, lidar, benchmark
- https://arxiv.org/abs/2612.11085
- comment: Accepted at AAAI 2027. 19 pages, 10 figures. Project page: https://ea510chan.github.io/PRISM
> Large-rotation outdoor point cloud registration is a critical yet challenging problem for autonomous driving, long-term localization, loop closure, and large-scale mapping, where LiDAR scans may be captured from substantially different viewpoints without a reliable initial pose. In such scenarios, severe rotational discrepancies, sparse long-range geometry, partial overlap, and repetitive outdoor structures jointly make correspondence mining and pose estimation highly unstable. To address these challenges, we propose PRISM, a prompt-queried representation learning framework for robust outdoor point cloud registration under large rotations. PRISM introduces a Prompt-Queried Aggregation …

### 21. LIVIO: A High-Precision Lidar-Visual-Inertial Odometry via Filtering and Optimization
- **2612.08793** · 2026-12-05 · score 9.0 · topics: SLAM
- Bo Dong, Xu Chang
- match: lidar, odometry, dataset
- https://arxiv.org/abs/2612.08793
- comment: Published in IEEE Sensors Journal
> We propose a synergistic lidar-visual-inertial state estimation system, LIVIO, which achieves high-accuracy and robust localization results. LIVIO is composed of two sub-systems: a lidar-inertial system (LIS) based on Iterated Error-State Kalman Filter and a visual-inertial system (VIS) based on nonlinear optimization. In the prediction stage of LIS, a midpoint integration approach is used to obtain the discrete states and covariance propagation, significantly enhancing pose estimation accuracy. For the update stage, LIS employs normal distribution transform registration coupled with sub-maps for efficient map matching, resulting in lower time consumption. On the other hand, to improve the …

### 22. Alpaca: An Interactive Platform for Social Robot Navigation
- **2612.17737** · 2026-12-10 · score 9.0 · topics: Navigation
- Pranav Goyal, Jiamu Liu, Andrew Stratton et al.
- match: lidar, ros 2, navigation, benchmark
- https://arxiv.org/abs/2612.17737
- comment: Accepted to the 2027 ACM/IEEE International Conference on Human-Robot Interaction (HRI '27). 11 pages, 7 figures, 6 tables. Project page: https://alpacarobot202
> Benchmarking in social robot navigation is hindered by the lack of suitable platforms: existing solutions either lack functional capabilities or social presence. Building one with both means integrating mobility, pedestrian perception, control, and interaction, an effort that can dominate the research it supports. We present Alpaca, an open, full-stack mobile platform built from off-the-shelf components to support benchmarking in the field. A dual-Ackermann base reaching 2.0 m/s in a compact 0.36 m^2 footprint allows for maneuvering in crowds, and an aluminum torso of humanlike height 1.5 m ensures visibility. A screen, microphone, and speaker enable social interaction, while a 3D LiDAR and …

### 23. SOPAN: Turning Scene Understanding into Aerial Object Navigation
- **2612.16723** · 2026-12-10 · score 9.0 · topics: Semantic & Language Maps, VLN & Embodied Nav
- Yanjin Wu, Jianqiang Xiao, Xiang Deng et al.
- match: semantic map, vision-language, navigation, planning
- https://arxiv.org/abs/2612.16723
- comment: 34 pages, including supplementary material
> Aerial object-goal navigation requires an unmanned aerial vehicle (UAV) to find and reach a language-described target in an unfamiliar environment. Existing approaches use semantic maps, spatial memory, or visual reasoning to guide search. However, promising scene cues alone do not specify what further visual evidence to seek or where to acquire it. We introduce Semantic Observation Planning for Aerial Navigation (SOPAN), a framework that connects scene understanding to navigation through purposeful investigations. Evidence-grounded search hypotheses turn contextual and local cues into investigations with explicit spatial support and observation purposes, enabling local inspection without a …

### 24. AeroPilot: Unifying Aerial Vision-Language Navigation through Skill Composition
- **2612.09613** · 2026-12-06 · score 9.0 · topics: VLN & Embodied Nav
- Shizhou Zhang, Zequan Wang, Yinghui Xing et al.
- match: vision-language, navigation, benchmark
- https://arxiv.org/abs/2612.09613
> Aerial Vision-Language Navigation (AVLN) requires unmanned aerial vehicles (UAVs) to understand natural-language instructions and interact with their environments to complete navigation tasks. Existing methods often rely on navigation models or execution workflows tailored to specific benchmarks, which can require additional training or redesign to support different AVLN tasks. To bridge this gap, we propose AeroPilot, a unified agent framework that supports diverse AVLN tasks through reusable skills and a shared execution mechanism. AeroPilot organizes knowledge, perception, physical operations, and progress control into a shared skill library. A multimodal large language model (MLLM) …

### 25. ROLLER: Unlocking 3D SLAM for Underwater Robots with a Rotating Forward Looking Sonar
- **2612.10819** · 2026-12-07 · score 8.0 · topics: SLAM
- Simon Archieri, Ahmet F. Cinar, Shu Pan et al.
- match: pose graph, slam, navigation
- https://arxiv.org/abs/2612.10819
> This paper presents ROLLER, an accurate and efficient method for 3D Simultaneous Localisation and Mapping (SLAM) using a Forward-looking Sonar (FLS). We introduce an active roll-based reconstruction strategy, akin to tomography, to recover the scatterer elevation angle from 2D FLS images. ROLLER uses controlled roll motion to generate complementary elevation-arc constraints, compensates the residual vehicle motion during each sweep, filters weakly constrained voxels using projection-angle diversity, and extracts pseudo-front-view sub-maps that can be registered for drift correction. The resulting sub-maps are incorporated into a pose graph and a TSDF map representation for online SLAM. We …

### 26. Fully On-Board: Real-Time Multimodal VLA Navigation on Embedded Hardware
- **2612.12066** · 2026-12-07 · score 8.0 · topics: Navigation
- Peter Böhm, Saimunur Rahman, Abdelwahed Khamis et al.
- match: jetson, vision-language, navigation
- https://arxiv.org/abs/2612.12066
> Vision-language-action (VLA) models bring foundation-model perception to robot navigation, but they are commonly evaluated with the model off-board, while a robot in the field must run its policy on an embedded computer. We propose a deployment method that brings GemNav, a Gemma-4-based navigation VLA, fully on-board NVIDIA Jetson Thor and Orin: a single-forward discrete readout that removes the autoregressive action-decoding loop, a strongly-typed TensorRT export with precision assigned per component by graph surgery, and behavioral validation gates. The deployed engines run one control tick in 261 ms on Thor and 398 ms on Orin, track the PyTorch reference to within centimeters per goal …

### 27. Camera-Agnostic Robot Navigation via Cross-Embodiment Transfer
- **2612.10789** · 2026-12-07 · score 8.0 · topics: Navigation, VLN & Embodied Nav
- Chanuk Yang, Joochan Kim, Tackgeun You et al.
- match: foundation model, navigation, planner, dataset, real-world
- https://arxiv.org/abs/2612.10789
- comment: 8 pages, 5 figures, conferences
> We propose a camera-agnostic robot navigation planner that leverages cross-embodiment transfer from vehicle navigation data. The dependence on camera rig and embodiment-specific navigation rules blocks data scaling by combining multiple navigation data collections into a single large-scale training dataset. We unify multi-view camera rigs into a single foundational camera model and devise embodiment-aware planner to tackle bottleneck on the data scaling. To unify camera rig, we augment off-the-shelf 3D foundation model with camera-ray embeddings within the navigation planner and train the resulting model using both pinhole and fisheye camera data. Furthermore, to training and evaluate …

### 28. GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling
- **2612.13192** · 2026-12-08 · score 8.0 · topics: Semantic & Language Maps
- Xin Long, Yue Cao, Ziyue Zhang et al.
- match: scene graph, vision-language, planning, benchmark
- https://arxiv.org/abs/2612.13192
- comment: 6 pages, 1 figure, 2 tables
> Many manipulation tasks depend on things the robot can no longer see, such as how many blocks are already inside an opaque bin, which cube was highlighted a moment ago, or whether an object was moved by the robot or by a person. Vision-language-action policies act on what is currently in view and fail once the view no longer tells the whole story, and existing memories kept as text, keyframes, or predicted images make it hard to tell whether the next step has actually been completed. We present GraphGit, a manipulation system that remembers the scene as a versioned scene graph, in which every change is recorded as a typed commit together with the agent that caused it. A world model reads …

### 29. Quantised GBP: Information Theoretic Compression For Multi-Robot Communication
- **2612.17096** · 2026-12-10 · score 7.0 · topics: SLAM
- Tom Yates, Yuzhou Cheng, Pedro A. M. Mediano et al.
- match: pose-graph, slam, dataset
- https://arxiv.org/abs/2612.17096
- comment: 18 pages, 7 figures
> Gaussian Belief Propagation (GBP) is an increasingly popular distributed factor graph optimiser for robot SLAM systems that proceeds via message-passing, but high correlation between successive messages results in significant communication redundancy. We propose an online quantisation scheme for GBP exploiting predictive distributions, parameter whitening and bit allocation techniques while using only locally available information. Each transmitted bit progressively refines a prediction of the message, enabling fine-grained control over quantisation error. We evaluate our approach on synthetic multi-robot localisation problems and public 2-dimensional pose-graph optimisation datasets, …

### 30. SAFARI: Target-Adaptive Search over Functional Regions for Zero-Shot Object Navigation
- **2612.18237** · 2026-12-11 · score 7.0 · topics: VLN & Embodied Nav
- Kaibo Jin, Yun Pei, Minghang Zhu et al.
- match: vlm, navigation, benchmark
- https://arxiv.org/abs/2612.18237 · code: https://github.com/Kaibooo/SAFARI
- comment: Accepted to AAAI 2027. 9 pages, 4 figures. Code: https://github.com/Kaibooo/SAFARI
> Object-goal navigation (ObjectNav) requires an agent to find a target object in an unknown environment. Existing zero-shot methods primarily guide exploration toward unexplored areas, while viewpoint optimization is typically applied only after a target candidate has been detected. Consequently, a target requiring fine-grained observation can be missed even though its surrounding area has been traversed, and existing methods do not bring the search back to recover it. To address this limitation, we propose SAFARI, a zero-shot ObjectNav framework for target-adaptive search over functional regions. SAFARI incrementally groups nearby objects that support a shared function into functional …

### 31. LoopVLN: A Dual-Brain Harness Coupling Reasoning and VLA Execution Loops for Agentic Vision-and-Language Navigation
- **2612.08956** · 2026-12-05 · score 7.0 · topics: VLN & Embodied Nav
- Ning Yang, Ziheng He, Jianhua Yang et al.
- match: foundation model, navigation, planning, real-world
- https://arxiv.org/abs/2612.08956
- comment: 26 pages, including supplementary material
> Recent agentic vision-and-language navigation (VLN) methods improve the flexibility of conventional VLN by invoking general-purpose foundation models to interpret observations, select actions, and revise routes. However, relying on the same high-level reasoner for primitive-action control requires frequent, expensive model invocations even for routine local movements. Even when a local subgoal such as passing through a doorway remains fixed, physical execution requires continuous visual adjustments, creating a severe bottleneck in inference latency and computational cost. To bridge this gap, we introduce LoopVLN, a dual-brain agentic VLN harness that couples an outer high-level reasoning …

### 32. RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations
- **2612.11255** · 2026-12-07 · score 6.0 · topics: SLAM
- Pengchong Hu, Zhizhong Han
- match: indoor, slam, benchmark
- https://arxiv.org/abs/2612.11255
- comment: Accepted to AAAI 2027
> RGB SLAM aims to jointly estimate scene geometry and camera poses from an RGB image sequence. The problem becomes even more challenging with a growing demand for novel view synthesis in VR and AR. Recent methods map scenes and estimate camera poses with 3D Gaussian functions by minimizing rendering errors through 3D Gaussian Splatting (3DGS). However, the performance in image rendering and camera pose estimation is still limited due to issues including the lack of depth information, inadequate Gaussians under limited memory, and poor robustness in indoor or outdoor environments. To resolve these issues, we propose an RGB SLAM method. Our key idea is to employ a pretrained flow prior to …

### 33. Geometry-Aware 3D Scene Graphs for Occlusion Reasoning in Agricultural Robotics
- **2612.15420** · 2026-12-09 · score 6.0 · topics: Semantic & Language Maps
- Aurora Rossi, Rohit Menon, Petra Mutzel et al.
- match: scene graph
- https://arxiv.org/abs/2612.15420
> Robots that harvest or monitor fruits must consider the visibility of the fruits and occlusions caused by leaves. Although this problem has inherent geometric symmetries, existing learned models do not explicitly exploit them. We analyze how respecting these symmetries affects not only prediction consistency but also the architectural complexity. We show that, with an appropriate geometric representation, a simple per-organ linear projection followed by leaf self-attention matches the leaf-ranking performance of state-of-the-art graph neural network (GNN) architectures. Combined with a Vector Neuron (VN) encoder, the model guarantees invariant occlusion predictions and equivariant viewpoint …

### 34. HeadFreeVLN: Bridging Actuation and Collision Gaps in Panoramic Vision-and-Language Navigation
- **2612.18017** · 2026-12-11 · score 6.0 · topics: VLN & Embodied Nav
- Mingyang Bi, Weiye Zhu, Runnan Lu et al.
- match: vision-language, navigation, real-world
- https://arxiv.org/abs/2612.18017
- comment: 8 pages, 3 figures
> Panoramic vision-language models achieve strong simulation accuracy in vision-and-language navigation (VLN), yet unexpected mid-path obstacles make real-world deployment unreliable. Standard training data rarely covers detours around blocked routes, and rotating the chassis in place under actuation noise causes turning drift and wall collisions even on a planned detour. We present HeadFreeVLN, a panoramic VLN framework for reliable physical obstacle avoidance without architectural changes or retraining from scratch. We place procedural obstacles along reference routes, synthesize history-consistent detours on existing navigation meshes, and lightly post-train the policy. At deployment, a …

### 35. Adaptive Fast-Slow UAV Navigation with Scene Complexity Awareness
- **2612.16456** · 2026-12-10 · score 6.0 · topics: VLN & Embodied Nav
- Feinan Cheng, Dongliang Xu, Tang Xuehan et al.
- match: vision-language, navigation, planning
- https://arxiv.org/abs/2612.16456
> Recent Unmanned Aerial Vehicle (UAV) Vision-Language Navigation (VLN) methods increasingly rely on complex Vision-Language Model (VLM) reasoning pipelines to improve navigation reliability. However, not every navigation decision requires such extensive reasoning. Applying these pipelines uniformly across all decision steps introduces unnecessary latency and computational overhead. Balancing UAV flight speed and VLM reasoning quality therefore remains a critical yet underexplored challenge in UAV-VLN. To address this, we propose a fast-slow navigation framework that separates high-level waypoint decision-making from low-level flight execution. Specifically, at each navigation decision step, …

### 36. Interactive Navigation for Open-Vocabulary Object Goals in Cluttered Environments
- **2612.16268** · 2026-12-10 · score 6.0 · topics: VLN & Embodied Nav, Mobile Manipulation
- Siyuan Li, Qinqin Xiao, Jia Yu et al.
- match: mobile manipulat, navigation, real-world
- https://arxiv.org/abs/2612.16268
> Object-goal navigation (ObjectNav) is a fundamental problem in embodied intelligence, requiring an agent to localize and reach a target object in an unknown environment. While existing ObjectNav methods show great promise in well-defined simulators, real-world environments with open-set objects and cluttered layouts, pose significant challenges in exploration for open-vocabulary goals and path reachability. To address these challenges, we propose a novel Interactive Navigation approach for Open-Vocabulary object Goals (INOVG) in cluttered environments. By mapping open-vocabulary goals to functional landmarks, INOVG presents an effective global exploration policy that alleviates the lack of …

### 37. MANTA: A Rideable Mobile Manipulator Equipped with a Hyper-Redundant Tail Shared for Manipulation, Transport, and Mobility Assistance
- **2612.18388** · 2026-12-11 · score 6.0 · topics: Mobile Manipulation
- Ryota Ishikawa, Keitaro Murakami, Masanori Konishi et al.
- match: mobile manipulat
- https://arxiv.org/abs/2612.18388
- comment: 8 pages, 13 figures. Accepted by IEEE Robotics and Automation Letters
> This letter proposes MANTA, a rideable mobile manipulator equipped with a hyper-redundant tail---a single-arm manipulator that can be shared across object manipulation, object transport, and mobility assistance. Conventionally, these three capabilities have been addressed separately. However, integrating them into a single robot enables a wider range of activities and provides a number of practical advantages. MANTA realizes three operational modes by utilizing the hyper-redundant tail not only as an actuated mechanism but also as a structural element, while sharing the same tail across all three functions. In the manipulation mode, the robot can grasp objects of various sizes using either …

### 38. CARIO: Coding Agents for Long-Horizon Mobile Manipulation
- **2612.10357** · 2026-12-07 · score 6.0 · topics: Mobile Manipulation
- Honglei Jin, Haoyang Yu, Wenshuo Chen et al.
- match: mobile manipulat
- https://arxiv.org/abs/2612.10357
> Coding agents built on multimodal large models pursue a goal over many turns by inspecting state, calling tools, and writing programs. Robot systems that use such agents usually add extra structure around them, such as staged workflows, skill libraries, or separate agents that build tools, and it remains unclear how far a general coding agent can go on its own. We study a design we call simple agent, strong tools and present CARIO (Coding Agents with Robotic Interfaces for Operations), in which a general-purpose coding agent serves as the high-level closed-loop policy for long-horizon mobile manipulation. Support for the robot is placed in the tools, which provide visual observation, …

### 39. AERIS-SLAM: Active-Emitter Robust Infrared Structural SLAM for Extreme Low-Light Scenes
- **2612.13533** · 2026-12-08 · score 5.0 · topics: SLAM
- Nathan Shankar, Hujun Yin, Pawel Ladosz
- match: indoor, slam
- https://arxiv.org/abs/2612.13533
- comment: 8 pages, 5 figures, 5 tables
> Active infrared (IR) stereo cameras provide intensity and depth even when lights are absent, making them an alternative for robots in low-light and unlit environments. Their projector, however, also projects a dense dot pattern onto every IR frame. Because a dot's image position follows the depth of the surface it lands on rather than camera motion, a feature tracker that locks onto the pattern can report almost no movement while the camera travels several metres. We present AERIS-SLAM, a sparse IR-depth SLAM system that removes projector responses with morphological opening and tracks scene boundaries instead. On six Vicon referenced indoor recordings, unmodified ORB-SLAM3 stays …

### 40. PokeVIO: 1-bit Deep Patch-based Fully Differentiable Visual-Inertial Odometry
- **2612.12970** · 2026-12-08 · score 5.0 · topics: SLAM
- Kaijie Yin, Yuantai Zhang, Xingxing Zuo
- match: jetson, odometry
- https://arxiv.org/abs/2612.12970
> Learning-based visual-inertial odometry (VIO) achieves high accuracy, but its neural visual front-end is costly for resource-constrained platforms. Binary neural networks can reduce this cost with 1-bit weights, activations, and bitwise operations. However, naive binarization loses visual information and leaves the match confidences poorly adjusted to the inertial constraints, causing scale drift. We first build a fully differentiable patch-based VIO that couples learned visual and inertial front-ends through a visual-inertial bundle adjustment (BA). On top of it, we propose PokeVIO, the first monocular VIO framework with a 1-bit visual front-end. A hierarchical binary residual block …

## Các bài còn lại (chỉ tiêu đề)
- [5.0] TERN: Training-Free, Interaction-Efficient Reasoning and Execution for Agentic Navigation — 2612.18284
- [5.0] Goal2View: Planning Reachable Views for Object-Goal Navigation — 2612.12694
- [5.0] GUAVA: GUiding Adaptation to Virtually Any Modality — 2612.10961
- [5.0] TRACE-J: Task-State Revision with Action-Conditioned Experience for Vision-and-Language Navigation — 2612.08977
- [5.0] From Hesitation to Decision: Guiding Robotic Actions through Introspective Attention Dynamics — 2612.11385
- [4.5] OmniSG: Omni-modal Scene Graph Parser — 2612.16466
- [4.0] Journey Dataset: Connecting Scenes and Motion Along a 400km Walk — 2612.12714
- [4.0] ParticleNavigation: Sampling-based Active Inference for Range-based Mobile Robot Navigation on a Prior Map — 2612.12269
- [3.0] Dash3R: Learning and Evaluating In-the-wild Dashcam Odometry — 2612.18840
- [3.0] SEAL: A Single-Event Architecture for In-Sensor Visual Localization — 2612.14425
- [3.0] One-VIO: Intrinsics and Extrinsics Calibration-Free Learned Visual-Inertial Odometry for Any Lens — 2612.12068
- [3.0] EgoMax3D: Evidence-Guided Correction of High-Uncertainty Joints for Egocentric Full-Body 3D Reconstruction — 2612.09386
- [3.0] Learning Vacancy Flow Fields for Clearance-Aware Online 3D Navigation with Directional Continuity — 2612.16977
- [3.0] When Data Scaling isn't Enough: Leveraging Video Scene Graphs to Improve Compositional Reasoning in Video-Language Models — 2612.14188
- [3.0] SafeSG: Detect Late, Repair Early with Scene Graphs for Safer Next-Scale Autoregressive Image Generation — 2612.10820
- [3.0] What Does GPT-6-Astra Score When Nothing Is Tailored to a Benchmark? — 2612.17522
- [3.0] MOCNav: Direction-Aware Evidence Competition over Multi-view Object-Centric Memory for Object-Goal Navigation — 2612.12386
- [3.0] PAGen: Policy-Aware Agentic 3D Scene Generation for Embodied Navigation — 2612.10313
- [3.0] Modular Information Contracts for Robotic Construction Tasks — 2612.16512
- [2.7] AtlasFunGraph: Semantic Atlas-Guided Functional 3D Scene Graph Construction — 2612.14580
- [2.4] ALiBi-Bench: Activity-Linked Inter-location Benchmark for Compositional Geo-Temporal Grounding in Urban Scenes — 2612.13455
- [2.1] OVGGT++: Stable KV-Cache Retention for Constant-Cost Streaming Visual Geometry — 2612.08657
- [2.0] Monocular-Inertial Multi-Gate State Estimation for Real-Time Autonomous Drone Racing — 2612.19001
- [2.0] The Lunar Underground eXplorer (LUX) Mission Concept — 2612.11968
- [2.0] FootAnchor: Gait-Grounded Metric Scale Refinement for Online 3D Mesh Recovery — 2612.11369
- [2.0] TSDF Surface Verification in Stereo SLAM — 2612.11133
- [2.0] How To Integrate Control Barrier Functions into Reinforcement Learning for Safe Robot Navigation: A Comparative Study — 2612.17736
- [2.0] Predictive Initialization of Finite-State Controllers for POMDPs — 2612.15300
- [2.0] Wait and Go: Emergent Social Navigation Learned from Unrendered Crowds — 2612.14572
- [2.0] ACUC-FM: Anchored Contextual UtilityCalibrated Flow Matching for Multi-Agent Interactive Trajectory Prediction — 2612.11458
- [2.0] PRUDENT-Nav: A Deliberative Harness for Reliable Lifelong Embodied Navigation — 2612.14496
- [2.0] Height-Aware World Modeling for Continuous Vision-and-Language Navigation — 2612.13264
- [1.8] SPECPLC: Hardware-Aware Safety Specification Generation and Validation for Programmable Logic Controllers — 2612.09115
- [1.5] WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling — 2612.11702
- [1.2] Unlocking Compositional Visual Generation via Reinforcement Learning — 2612.16496
- [1.2] CultureSim: Diverse Cultural Visual Generation via Perspective Simulation — 2612.16032
- [1.2] RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian — 2612.10383
- [1.0] C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots — 2612.13812
- [1.0] FM-RAG Fusion: Globally Consistent Open-Vocabulary Hierarchical Spatial Memory for Online Robots — 2612.11304
- [0.9] PRIMA: Plausible Human-Object-Scene Reconstruction with Interaction-Guided Multi-modal Agents — 2612.17240
- [0.9] DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting — 2612.14840
- [0.9] UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views — 2612.10796
- [0.3] WarpVox: Observation-Guided Deformable Voxel Maps for Efficient TSDF Correction after Loop Closure — 2612.16897
- [0.3] Obfuscation as the Next Stage of Prompt Injections — 2612.11588
