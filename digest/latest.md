# Digest arXiv SLAM/Navigation — 2026-W49
_Tạo lúc 2026-12-06 21:07 UTC · 109 bài mới · 40 bài điểm cao nhất bên dưới (ngưỡng ≥ 3)_

## Số bài theo topic
| Topic | Tuần này | TB 4 tuần trước | Δ |
|---|---:|---:|---:|
| SLAM | 22 | 18.0 | +22% |
| Localization | 17 | 20.3 | -16% |
| Navigation | 20 | 15.7 | +28% |
| Semantic & Language Maps | 16 | 13.0 | +23% |
| VLN & Embodied Nav | 25 | 12.3 | +103% |
| Failure & Safety | 1 | 3.3 | -70% |
| Mobile Manipulation | 15 | 8.7 | +73% |


## Bài điểm cao (đọc kỹ)
### 1. Trustworthy and Efficient Map-Free LiDAR Localization via Scan-Pose Alignment and Flow-Matching
- **2612.05240** · 2026-12-03 · score 23.0 · topics: Localization
- Haoze Chang, Dunqiang Liu, Minghang Zhu et al.
- match: localization failure, failure detection, relocalization, lidar, dataset
- https://arxiv.org/abs/2612.05240 · code: https://github.com/HaozeChang/VeLoc-SPAR
> Reliable map-free LiDAR relocalization requires not only accurate and efficient pose estimation but also trustworthy confidence estimation for detecting localization failures. However, estimating reliability to ensure trustworthy LiDAR relocalization remains largely unexplored. Also, existing LiDAR pose regression methods suffer from accuracy and efficiency trade-off. To address these limitations, we propose \textbf{SPAR } for confidence estimation and \textbf{VeLoc} for efficient pose regression. \textbf{SPAR} is a localization-method agnostic confidence estimator that reformulates localization reliability as scan-pose alignment. Given a query scan and a predicted pose, SPAR measures their …

### 2. LP-LIL: Tightly-Coupled LiDAR-Inertial Localization on Prior Maps with Landmark-Pair Global Relocalization
- **2611.41363** · 2026-11-30 · score 18.0 · topics: Localization, Navigation
- Xiaoji Niu, Yanlei Zhang, Hailiang Tang et al.
- match: relocalization, lidar, odometry, navigation
- https://arxiv.org/abs/2611.41363
> Prior-map localization is widely used for mobile robot navigation. However, fast and reliable global localization remains challenging at startup without an initial pose estimate. After off-map travel, accumulated drift can prevent local registration from restoring map constraints. This letter proposes LP-LIL, a tightly-coupled LiDAR-inertial localization system for routes with incomplete map coverage. We tightly fuse IMU measurements and scan-to-map measurements using an iterated error-state Kalman filter. When prior-map constraints become insufficient, we switch to local LiDAR-inertial odometry for state estimation and restore map-based localization through landmark-pair relocalization …

### 3. MIKASA-Robo-MMM: Evaluating Memory in Mobile Manipulation
- **2611.41642** · 2026-11-30 · score 16.0 · topics: Mobile Manipulation
- Georgii Volovikov, Dair Nurtayev, Egor Cherepanov et al.
- match: planners and used them to fine-tun, mobile manipulat, vision-language, planner, benchmark
- https://arxiv.org/abs/2611.41642
- comment: 22 pages, 10 figures, 13 tables
> A household robot moving between work areas often needs to remember what it saw in one place to decide what to do in another. Many vision-language-action (VLA) policies use only the current observation, and evaluations of memory-augmented VLAs have focused largely on tabletop manipulation. We introduce MIKASA-Robo-MMM (Memory in Mobile Manipulation), a benchmark that tests whether a robot can use an earlier observation to guide a later action as it moves through a simulated kitchen. In one task, for example, the robot must remember which of four drawers it closed so it can reopen the same one after putting an apple on a plate at the far end of the counter. We generated 6{,}000 …

### 4. ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation
- **2612.02981** · 2026-12-02 · score 15.0 · topics: VLN & Embodied Nav, Mobile Manipulation
- Aathman Tharmasanthiran, Robin M. A. Eshraghi, Jayanth Srinivasa et al.
- match: mobile manipulat, vision-language, navigation, planner
- https://arxiv.org/abs/2612.02981
- comment: 9 pages, 4 figures, 5 tables
> End-to-end vision-language-action (VLA) policies entangle high-level semantic reasoning with embodiment-specific motor control, leading to severe performance drops under scene layout or robot morphology shifts. Modular tool-calling agents decouple low-level control, yet still rely on foundation models to track task state in text transcripts, judge visual groundings, and dispatch irreversible physical motions. We contend that dependable zero-shot robot autonomy depends on moving these executive responsibilities into a dedicated runtime harness. We present ANCHOR, a verify-before-commit executive harness in which stateless, interchangeable vision-language model (VLM) planners act exclusively …

### 5. Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes
- **2612.06255** · 2026-12-03 · score 13.0 · topics: SLAM
- Gaia Borghi, João Carlos Virgolino Soares, Claudio Semini
- match: degenera, slam, dataset
- https://arxiv.org/abs/2612.06255
> Despite its ability to generate photorealistic scene reconstructions, 3D Gaussian Splatting (3DGS) SLAM still faces challenges in reliable camera tracking in scenes with limited texture or poor geometric structure. Recent approaches address degeneracies through Hessian analysis and additional constraints. However, the Hessian reflects how strongly measurements constrain the solution, not necessarily how reliable those constraints are, and may become overconfident when residuals share common errors. We propose CR-GS SLAM, a joint tracker that estimates the camera pose through a Gauss-Newton optimization over robust G-ICP residuals, a map-to-frame photometric term, and a constant-velocity …

### 6. Subterra: An Open-Source Validated Benchmark for GNSS-Denied Tunnel Navigation
- **2611.38817** · 2026-11-28 · score 13.0 · topics: Navigation
- Abhishek Seetharamu, Badrikanath Praharaj, Sreeram M.
- match: degenera, lidar, odometry, navigation, benchmark
- https://arxiv.org/abs/2611.38817
- comment: 3 pages, 4 figures. Oral presentation at the Workshop on Planning and Control with Imperfect Sensors and Perception, Robotics: Science and Systems (RSS) 2026
> Underground and subway tunnels are among the hardest settings for autonomous navigation: they are Global Navigation Satellite System (GNSS) denied because no satellite signal penetrates the surrounding rock, and geometrically degenerate - long, featureless, near-uniform cross-sections offer almost no landmarks, so onboard state estimation drifts along the tunnel axis. We present Subterra, an open-source benchmark for GNSS-denied tunnel navigation whose difficulty is inherited rather than designed: its geometry is reconstructed directly from real LiDAR in the GEODE dataset and released as a MuJoCo environment with a Gymnasium-compatible POMDP interface. The reconstructed bore is a 351 m …

### 7. From Demonstrations to Symbolic Planning: Robotic Scene Graph Generation via Symbolic-Consistent Temporal Abstraction
- **2612.01741** · 2026-12-01 · score 13.0 · topics: Semantic & Language Maps
- Haoyi Zheng, Daniel Sliwowski, Dongheui Lee
- match: scene graph, vlm, planning, dataset, real-world
- https://arxiv.org/abs/2612.01741
- comment: Accepted at the 2026 IEEE-RAS International Conference on Humanoid Robots (Humanoids 2026). 8 pages, 6 figures
> Robotic demonstrations provide a rich source of task knowledge, which could be leveraged for robotic task planning. Explicit symbolic representations offer a structured interface between robotic observations and symbolic planning, enabling task knowledge to be reused across different tasks. However, constructing planning-ready symbolic representations from robotic demonstrations remains challenging, particularly in achieving temporally consistent abstraction and accurately grounded symbolic states. We propose a framework that converts robotic demonstrations into planning-ready symbolic representations by first segmenting demonstrations into symbolically consistent segments and then …

### 8. AeroVLA+: A Minimalist End-to-End Vision-Language-Action Framework for UAV Navigation with Onboard Deployment
- **2612.03001** · 2026-12-02 · score 13.0 · topics: VLN & Embodied Nav
- Peng Xu, Chengcheng Wang, Linbo Wang et al.
- match: jetson, vision-language, navigation, real-world
- https://arxiv.org/abs/2612.03001 · code: https://github.com/XuPeng23/AeroVLA
- comment: Extended journal version of our ECCV 2026 paper (AeroVLA). 12 pages, 8 figures, 8 tables. Code and models available at https://github.com/XuPeng23/AeroVLA
> Vision-language navigation for unmanned aerial vehicles requires visual interpretation and continuous control in three-dimensional environments. Existing hierarchical approaches often rely on dense oracle guidance or auxiliary object detectors, limiting navigation autonomy and potentially creating semantic gaps between multimodal perception and action. To address these limitations, we propose AeroVLA, a minimalist end-to-end vision-language-action framework. First, we introduce a dual-view perception strategy that reduces visual redundancy while preserving cues for forward navigation and precise grounding. Second, to improve navigation autonomy, we replace step-by-step oracle guidance with …

### 9. RACE: Real-Time Adaptive Camera Calibration via Control Theory
- **2612.02807** · 2026-12-01 · score 12.0 · topics: SLAM
- Hemant Kumar, Kaustubh Joshi, Nikhil Chopra
- match: long-term autonom, factory, slam, odometry, benchmark, real-world
- https://arxiv.org/abs/2612.02807
- comment: 18 pages
> Accurate camera intrinsics are fundamental to embodied perception systems, including autonomous robots, AR platforms, localization, 3D reconstruction, visual odometry, and manipulation. However, most systems rely on static offline calibration that assumes fixed camera parameters. In practice, intrinsics can deviate due to thermal effects, mechanical disturbances, zoom or focus changes, or imperfect factory calibration, degrading perception performance over time. This paper presents RACE, a framework for continuous online calibration of camera intrinsics from streaming visual observations. RACE updates intrinsic parameters through a Lyapunov-stable adaptive law that guarantees global …

### 10. UC-SLAM: A Multimodal SLAM Framework Integrating 4-D Millimeter-Wave Radar and LiDAR for Adverse Weather and Complex Road Conditions
- **2612.05393** · 2026-12-03 · score 11.0 · topics: SLAM
- Weisheng Gong, Chen He, Z. Jane Wang
- match: lidar, vision-language, slam
- https://arxiv.org/abs/2612.05393
> Compound adverse weather, low illumination, and road impacts jointly degrade geometric, visual, and inertial measurements. This paper presents UC-SLAM, an environment-adaptive multisensor SLAM system built around three coordinated radar--LiDAR reliability mechanisms. The unified snow-rejection policy (USP) gives range-consistent static radar support first-priority veto authority over Doppler-motion and free-space/isolation rejection, then applies frame-level guards to regulate the resulting point set. Residual-Only Radar Plane Refinement (RAPR) blends radar-supported and LiDAR plane normals for pose-residual evaluation while retaining LiDAR-derived plane parameters in the persistent map. …

### 11. Anchorless Robot SLAM with UWB Radar: Per-Reflection AoA and Metric Loop Closure
- **2612.01307** · 2026-12-01 · score 11.0 · topics: SLAM
- Thomas Vreys, Anton Lambrecht, Adelina Giurea et al.
- match: pose graph, lidar, slam, odometry
- https://arxiv.org/abs/2612.01307
- comment: 8 pages, 6 figures. Submitted to IEEE Robotics and Automation Letters (RA-L)
> Robotic Simultaneous Localization and Mapping (SLAM) in visually degraded environments requires sensing that remains reliable when cameras and LiDAR may fail. Ultra Wideband (UWB) radar is a promising alternative, yet anchorless UWB radar SLAM struggles to estimate reflection bearings without custom antenna arrays or platform motion and lacks metric loop closure to bound accumulated odometry drift. We present an anchorless UWB radar SLAM system using five off-the-shelf Qorvo IEEE802.15.4z transceivers on a mobile robot. Each receiver measures both the range and the Angle of Arrival (AoA) of individual reflections, which the front-end fuses into probabilistic occupancy submaps. The back-end …

### 12. KeyLoc: Keypoints, Not Gaussians, as Landmarks for Visual Relocalization
- **2612.05821** · 2026-12-03 · score 11.0 · topics: Localization
- Wenlei Yang, Alessio Mazzucchelli, Elisa Ricci et al.
- match: relocalization, dataset
- https://arxiv.org/abs/2612.05821
- comment: 24 pages, 15 figures. Project page: https://wenlyver.github.io/keyloc-reloc/
> Visual relocalization methods based on 3D Gaussian Splatting have recently gained attention, achieving promising results. State-of-the-art methods typically adopt a coarse-to-fine pipeline, where the coarse stage initializes the camera pose by matching query keypoints to Gaussian landmarks. Since refinement can hardly recover from poor initialization, this stage is critical. However, our in-depth investigation identifies three limitations of Gaussian landmarks. First, placement: Gaussian centers may not coincide with the 3D points observed by image keypoints, introducing spatial offsets. Second, descriptors: aggregating features across multiple views with inconsistent appearances can reduce …

### 13. Learning Geometry-Aware Spatio-Temporal Representations for Depth-Enhanced Visual Relocalization
- **2611.38215** · 2026-11-27 · score 11.0 · topics: Localization
- Deben Lu, Wendi Yang, Yunxiao Shan
- match: relocalization, benchmark
- https://arxiv.org/abs/2611.38215
- comment: Deben Lu and Wendi Yang contributed equally
> Visual relocalization aims to estimate 6-DoF camera pose from images. It plays an important role in mobile robotics and Augmented/Mixed Reality. Absolute Pose Regression (APR) provides an efficient method by directly regressing images to poses without explicit scene databases. However, most existing APR methods primarily depend on appearance-based features and lack explicit geometric information, limiting reliability in texture-sparse or dynamically changing environments. Depthloc is proposed, a depth-inferred visual relocalization framework. DepthLoc leverages a pretrained monocular depth estimator to extract dense geometric information from images. Introduced Geometry-Guided Attention …

### 14. NavBrain-VLN: A Self-Evolving and Collaborative System for Vision-Language Navigation
- **2612.05398** · 2026-12-03 · score 11.0 · topics: VLN & Embodied Nav
- Yunjie Wang, Jiahui Yang, Jinglong Wang et al.
- match: indoor, vision-language, navigation
- https://arxiv.org/abs/2612.05398
> NavBrain-VLN is a vision-language navigation system for continuous indoor environments. It combines Self-Evolving Learning during training with optional Collaborative Inference at decision time. The training process starts from difficulty-guided supervised learning, uses policy execution to identify and correct errors, and applies route-aware online reinforcement learning to emphasize unresolved physical choices. The system is trained on a multi-source corpus containing 970,209 instruction-conditioned decision samples from HM3D, MP3D, R2R, RxR, and ScaleVLN. At inference, the Navigation Policy acts by default and can request a frozen General-Purpose VLM to verify its cached proposal or …

### 15. SpatioSight: From Motion Intent to Spatially Informed Flight Actions for Aerial Vision-Language Navigation
- **2612.04110** · 2026-12-02 · score 11.0 · topics: VLN & Embodied Nav
- Zhen Li, Zhongrui You, Junli Liu et al.
- match: indoor, vision-language, navigation
- https://arxiv.org/abs/2612.04110
> Aerial vision-language navigation requires a UAV to translate high-level task intent into 3D actions as motion continuously changes its pose and observation. Direct-prediction vision-language-action models learn spatial regularities implicitly through action supervision, but do not explicitly model the relation between intended motion and subsequent scene geometry. This spatial understanding is particularly important for continuous flight in open 3D space without predefined route-network constraints. We introduce SpatioSight to provide spatial context aligned with intended motion, connecting task understanding and continuous flight through motion-intent-conditioned geometric prediction. The …

### 16. HarnessNav-0: A Generalizable Agentic Framework for Interactive Vision-Language Navigation
- **2612.01281** · 2026-12-01 · score 11.0 · topics: VLN & Embodied Nav
- Yiei Wang, Delun Li, Rui Chen et al.
- match: vision-language, navigation, planning, benchmark, real-world
- https://arxiv.org/abs/2612.01281
> Interactive navigation requires agents to jointly perform perception, navigation, and interaction in partially observable and state-changing environments. However, existing navigation approaches generally assume static environments or support only limited forms of interaction, restricting their applicability to complex long-horizon tasks. This paper presents HarnessNav-0, a generalizable interactive navigation agent based on a hierarchical Agent-Skill-Robot architecture. The agent layer interprets instructions and observations, maintains a semantic topological graph, and performs progress-aware task decomposition and online replanning. The skill layer dynamically composes reusable skills, …

### 17. GUIDER 2.0: Switch-Aware Human Intent Inference for Mobile Manipulation
- **2611.39597** · 2026-11-29 · score 11.0 · topics: Mobile Manipulation
- Cesar Alan Contreras, Manolis Chiou, Alireza Rastegarpanah et al.
- match: mobile manipulat, llm, navigation, dataset
- https://arxiv.org/abs/2611.39597
> Shared autonomy for mobile manipulation requires the robot to infer the operator goal during motion. A common challenge arises when the operator switches from one map region, target object, or grasp approach to another mid-trajectory. This paper advances Global User Intent Dual-phase Estimation for Robots (GUIDER) by making it switch-aware. GUIDER 2.0 uses a neural detector to estimate when the operator intent changes and incorporates that evidence into its probabilistic belief update The same network architecture detects changes in navigation intent (which region the operator is moving toward) and manipulation intent (which object the operator is reaching for). A temporal convolutional …

### 18. Epistemically Gated Chrono-Topological Visual Memory for Physical-World Multimodal Reasoning
- **2612.01396** · 2026-12-01 · score 10.0 · topics: Localization
- Zhenyu Li, Shuhan Dong, Ruotong Xu et al.
- match: localization failure, llm, place recognition, benchmark
- https://arxiv.org/abs/2612.01396
> Multimodal Large Language Models (MLLMs) excel at interpreting visible content within isolated images but face an irreducible observational horizon in physical environments when reasoning about occluded objects, out-of-field-of-view (out-of-FoV) surroundings, or multi-year urban evolution. While Visual Place Recognition (VPR) offers a natural retrieval-augmented remedy, our systematic audit across 17 VPR backbones exposes three violated premises in naive top-1 appearance lookup: i) the Similarity-Complementarity Paradox, where appearance-maximizing retrieval returns visually redundant same-heading views; ii) Perceptual-Aliasing Poisoning, where false positives corrupt MLLM cross-attention …

### 19. ReACE: Revisiting Local Descriptors for Accelerated Coordinate Encoding
- **2611.39514** · 2026-11-29 · score 10.0 · topics: Localization
- Yahav Vinokur, Yoli Shavit
- match: relocalization, indoor, benchmark
- https://arxiv.org/abs/2611.39514 · code: https://github.com/yahav6893/ReACE
> Scene coordinate regression offers an efficient alternative to hierarchical feature-matching pipelines for visual relocalization by predicting 3D scene coordinates directly from image pixels. Accelerated Coordinate Encoding (ACE) made this practical for on-site mapping by training a compact per-scene regressor over shuffled patch features extracted from a pretrained vision encoder. In this work, we present ReACE, which revisits the use of local descriptors within the ACE paradigm. We investigate how local descriptors can help address the spatial coarseness of foundation backbones by providing both a salient keypoint sampling guide and an informative point-level representation. ReACE samples …

### 20. O-STaR: Open-Vocabulary Object Search through Spatio-Temporal Reasoning on Furniture-Anchored Scene Graphs
- **2611.39028** · 2026-11-28 · score 10.0 · topics: Localization, Semantic & Language Maps
- Rohit Menon, Gokul Krishna Chenchani, Yasmin Schmiede et al.
- match: scene graph, llm, real-world
- https://arxiv.org/abs/2611.39028
> Locating everyday objects in dynamic home environments is challenging for service robots because observations are sparse and objects may be relocated between searches, without the robot's knowledge. In this paper, we study on-demand episodic object search in semi-structured homes. To solve this task, we propose Open-vocabulary Object Search through Spatio-Temporal Reasoning (O-STaR), which combines semantic placement priors, geometric pruning of compartments, and persistent object-location beliefs using sparse furniture-anchored scene graphs. A large language model (LLM) annotates the scene graph with inspection affordances, ranks furniture-level object locations, and provides an …

### 21. ActiveMoMa: Distilling Verified Active Recovery for Efficient Agentic Mobile Manipulation
- **2612.03729** · 2026-12-02 · score 10.0 · topics: Mobile Manipulation
- Lin Qian, Yuehao Huang, Xinhai Li et al.
- match: mobile manipulat, vision-language, planning
- https://arxiv.org/abs/2612.03729
- comment: Project page at https://activemoma.github.io/
> Vision-language agents for mobile manipulation are increasingly distilled from frontier models into compact students for local deployment, yet prevailing training treats the teacher's reply to a failed skill as ground truth rather than as an untested answer. Executing candidate retries from saved simulator states reveals two obstacles: most failures of a distilled student admit no successful retry, and its teacher, which answers without execution, distinguishes them only weakly, so imitation makes the student more persistent. Methods that retain only verified corrections provide no label for failures the agent should abandon. We introduce ActiveMoMa, a framework that decouples recovery …

### 22. Rethinking Active Perception with Passive VLMs
- **2612.03306** · 2026-12-02 · score 10.0 · topics: Mobile Manipulation
- Sangoh Lee, Sangwoo Mo, Wook-Shin Han
- match: mobile manipulat, vlm, benchmark
- https://arxiv.org/abs/2612.03306
- comment: Project page: https://leesangoh.github.io/rethinking-active-perception/
> Vision-language models (VLMs) excel at interpreting what they see, but the evidence a question needs is often out of view, e.g., inside a closed container or behind an occluding object. Active perception acquires such missing evidence, yet choosing an informative action requires anticipating a view not yet seen. This choice often comes from an exploration strategy developed separately from the model that interprets observations. We show that pretrained VLMs already know how to explore, and identify the conditions under which this capability approaches oracle-view accuracy. One frozen VLM selects camera and interaction commands and decides when to answer, without additional active perception …

### 23. FAST-LIVO-RS:Rolling-Shutter Aware LiDAR-Inertial-Visual Odometry
- **2611.40722** · 2026-11-30 · score 9.0 · topics: SLAM
- Haoda Zhu, Xiangyu Hong, Chunran Zheng et al.
- match: lidar, odometry, dataset
- https://arxiv.org/abs/2611.40722
> This paper presents FAST-LIVO-RS, a rolling-shutter~(RS) aware direct LiDAR-inertial-visual odometry system that addresses the row-dependent geometric inconsistency arising when RS images are processed under global-shutter~(GS) assumptions. In direct LIVO pipelines, this inconsistency degrades photometric optimization, point-cloud colorization, and robustness under fast motion. To capture intra-frame motion over the RS readout time, FAST-LIVO-RS introduces adaptive state augmentation within a sequential error-state iterated Kalman filter (ESIKF), dynamically inserting clone states during IMU propagation based on estimated angular and linear acceleration to provide a motion-adaptive …

### 24. SDF-BA: Geometric Bundle Adjustment in Signed Distance Fields for LiDAR SLAM
- **2611.38137** · 2026-11-27 · score 9.0 · topics: SLAM
- Yingyu Wang, Tiancheng Li, Lan Wu et al.
- match: lidar, slam, dataset
- https://arxiv.org/abs/2611.38137
> Signed distance fields (SDFs) provide continuous representations for dense geometric mapping, but in conventional tracking and fusion pipelines, pose errors can become embedded in the reconstructed geometry when observations are integrated using imperfect pose estimates. We present SDF-BA, a geometric bundle adjustment formulation that jointly optimizes robot poses and truncated signed distance field (TSDF) values from LiDAR range observations. A central formulation challenge is to establish geometric observation--map constraints from range observations, since signed distances inferred from locally observed surfaces do not, in general, coincide with the corresponding values of the global …

### 25. Do Vision-Language-Action Foundation Models Generalize to Mobile Robot Navigation?
- **2611.38808** · 2026-11-28 · score 9.0 · topics: Navigation
- Sahar Salimpour, Murtaza Hazara
- match: vision-language, navigation, benchmark
- https://arxiv.org/abs/2611.38808
> Vision-language-action (VLA) models are emerging as robot foundation policies, yet their generalization beyond manipulation remains insufficiently understood. Mobile robot navigation provides a complementary test because policies must map visual observations, proprioceptive state, and language instructions to closed-loop linear and angular velocity commands under changes in geometry, scene, target semantics, command order, and sensing modality. We introduce a unified benchmark for VLA-based mobile navigation with five task categories: primitive motion control, trajectory extension, compositional navigation, semantic goal grounding, and safety-constrained navigation with modality dropout. …

### 26. SURE: Dual-Source Uncertainty-Aware Historical Memory for Aerial Vision-Language Navigation
- **2612.03878** · 2026-12-02 · score 9.0 · topics: VLN & Embodied Nav
- Heyu Sun, Hao Zhu, Wenbin Liao et al.
- match: vision-language, navigation, benchmark
- https://arxiv.org/abs/2612.03878
- comment: 8 pages, 4 figures, 4 tables
> Aerial vision-and-language navigation (AVLN) relies on historical observations to maintain scene context over long trajectories. However, relevance to an instruction does not guarantee the reliability of an observation. Ambiguous visual correspondences and uncertain geometric evidence can accumulate in historical memory and repeatedly interfere with subsequent target predictions. This paper presents SURE, a dual-source uncertainty-aware historical memory model that addresses explicit semantic uncertainty and implicit geometric uncertainty. Specifically, we propose Semantic Alignment Uncertainty Estimation (SAUE), which quantifies semantic mismatch and correspondence ambiguity through …

### 27. ReGeoVLN: Reliability-Guided Geometric State Learning for Vision-Language Navigation
- **2612.01147** · 2026-12-01 · score 9.0 · topics: VLN & Embodied Nav
- Ruiqi Zeng, Han Zhou, Lucy Jiao et al.
- match: vision-language, navigation, benchmark
- https://arxiv.org/abs/2612.01147
> Existing Vision-Language Navigation (VLN) methods often lack explicit modeling of action-induced geometric state changes. However, learning such transitions from RGB observations is challenging, as estimated geometric states can be unreliable due to occlusions, dynamic objects, and reconstruction errors. To this end, we propose ReGeoVLN, a reliability-guided geometric state learning framework for VLN. ReGeoVLN uses Adaptive Feature Fusion to combine multi-view geometric features from VGGT with semantic features from Qwen2.5-VL, producing geometry-aware representations for navigation. Action-Conditioned Geometric State Learning then predicts subsequent geometric states conditioned on …

### 28. PAWN: Progress-Aware World Action Models for UAV Vision-and-Language Navigation
- **2611.38696** · 2026-11-28 · score 9.0 · topics: VLN & Embodied Nav
- Hengxing Cai, Jinhan Dong, Changhao Nai et al.
- match: indoor, vision-language, navigation, real-world
- https://arxiv.org/abs/2611.38696
> Unmanned Aerial Vehicle (UAV) Vision-and-Language Navigation (VLN) requires agents to autonomously complete navigation tasks in environments following natural language instructions. Existing methods generate action sequences directly from current observations and instructions, lacking modeling of action execution consequences --- before execution, the model can neither anticipate changes in visual state nor evaluate the impact of different candidate sequences on navigation progress, thereby limiting further improvements in navigation performance. To address this, we propose PAWN, a Progress-Aware World Action Model (WAM) for UAV Vision-and-Language Navigation. PAWN introduces a policy head …

### 29. GAMMA: Gaussian Mixture Model Autoencoder for LiDAR Reconstruction
- **2611.40139** · 2026-11-29 · score 8.0 · topics: Navigation
- Davide Possenti, Stefano Arrigoni, Jia Hu et al.
- match: lidar, navigation, dataset
- https://arxiv.org/abs/2611.40139
> Accurate 3D geometric understanding is essential for autonomous navigation, yet raw LiDAR scans are sparse, irregularly sampled, and sensor-dependent. Furthermore, standard voxel-based encoders discard sub-voxel geometry and degrade under changes in beam density. We present GAMMA (Gaussian Mixture Model Autoencoder for LiDAR Reconstruction), a lightweight (1.4 M parameters) framework that encodes each scan into a latent volume and decodes continuous sub-voxel geometry in a single feed-forward pass at 20 FPS. A multi-scale GMM decoder predicts explicit mixture parameters, while occupancy-aware initialization and an exponential geometric-loss curriculum stabilize end-to-end training. …

### 30. CoReMem: Coverage-Aware Multi-Resolution Spatial Memory for Vision-Language Navigation
- **2612.01187** · 2026-12-01 · score 8.0 · topics: VLN & Embodied Nav
- Han Zhou, Ruiqi Zeng, Lucy Jiao et al.
- match: vision-language, navigation
- https://arxiv.org/abs/2612.01187
> Vision-language navigation (VLN) requires agents to integrate spatial information across time under partial observability. However, accumulated environmental information poses a challenge to the bounded context of vision-language models (VLMs), making it difficult to balance global spatial coverage and fine-grained local geometry. We propose CoReMem, a coverage-aware multi-resolution spatial memory framework that enables effective utilization of long-term spatial information under a fixed representation budget through structured bird's-eye-view (BEV) representations and adaptive spatial organization. CoReMem incrementally fuses cross-view RGB-depth (RGB-D) observations in a unified world …

### 31. Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering
- **2611.41729** · 2026-11-30 · score 8.0 · topics: VLN & Embodied Nav
- Hongjin Chen, Liangwei Qin, Weicheng Feng et al.
- match: indoor, navigation, planning, real-world
- https://arxiv.org/abs/2611.41729
- comment: Project page: https://chenhongjin811.github.io/NavCWM/
> Embodied navigation requires grounded spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning. Yet current video world models often couple spatial state with visual appearance in pixel or latent rollouts, where mode collapse and limited cross-domain generalization remain persistent challenges. We introduce Navigation Code World Model (NavCWM), a training-free framework that decouples semantic path planning from visual rendering through executable 3D scene code. Given causal egocentric observations and a language instruction, its front end synthesizes, visually refines, and verifies a metric scene program against observed views before …

### 32. RecurNav: A Vision-Language Navigation Harness with Recursively Evolving Spatio-temporal Memory
- **2611.39306** · 2026-11-29 · score 8.0 · topics: VLN & Embodied Nav
- Zhikai Wang, Yuhang Peng, Jingzhi Huang et al.
- match: vision-language, navigation
- https://arxiv.org/abs/2611.39306
- comment: 18 pages, 15 figures
> Reliable vision-language navigation requires tracking instruction progress during execution and using past failures to improve subsequent decisions. We present RecurNav, a training-free navigation harness that combines spatio-temporal route memory with recursively evolving experience memory for a frozen vision-language model (VLM). Within an attempt, route memory organizes task progress, visual history, and local geometry around the active subgoal. Together with measured motion, this memory enables the navigator to assess progress and correct its course during waypoint execution. Across attempts, recursive self-improvement (RSI) distills failed trajectories into conditional lessons and …

### 33. What to Reinforce: Long-Horizon Value-Guided Preference Optimization for Test-Time Adaptation in Vision-Language Navigation
- **2611.37434** · 2026-11-27 · score 8.0 · topics: VLN & Embodied Nav
- Zihao Zhang, Zhoujie Shi, Aming Wu et al.
- match: vision-language, navigation
- https://arxiv.org/abs/2611.37434
> Test-time adaptation (TTA) enables Vision-and-Language Navigation (VLN) agents to adapt to unseen environments using navigation experience. However, when supervision only indicates whether a navigation attempt succeeds or fails, it is difficult to determine which intermediate decisions should be reinforced or corrected. Successful trajectories may contain inefficient detours, while failed trajectories may include useful decisions. Existing methods primarily rely on local decision signals or episode-level outcomes, making it difficult to capture the long-horizon consequences of actions. To address this challenge, we propose Multi-Horizon Outcome-Consistent Value Adaptation (MOVA), which …

### 34. HoloNav-0: Specialist Foundation Models as Tools for Generalist Navigation
- **2611.36834** · 2026-11-27 · score 8.0 · topics: VLN & Embodied Nav
- Pengna Li, Kangyi Wu, Yucheng Wang et al.
- match: foundation model, navigation
- https://arxiv.org/abs/2611.36834
- comment: Under Review For ICLR 2027
> Generalist navigation requires diverse perceptual and reasoning capabilities to support tasks such as instruction following and object search. Recent generalist navigation models typically learn these capabilities within an end-to-end policy, so adding or improving individual capabilities can require further training of the navigation model. We argue that a navigation decision model need not master every capability itself; it can instead use independently pretrained specialist models as external tools to expand navigation capabilities without retraining the decision model. We present HoloNav-0, a unified navigation architecture that combines generalist learning with modular extensibility. …

### 35. How Should Robots Act? Evaluating Preference-Aligned Mobile Manipulation
- **2612.02116** · 2026-12-01 · score 8.0 · topics: Mobile Manipulation
- Xinshuai Song, Erqi Fang, Qianran Sun et al.
- match: mobile manipulat, navigation, benchmark
- https://arxiv.org/abs/2612.02116
- comment: 31 pages, 13 figures, 10 tables, including supplementary material. Project page: https://hcplab-sysu.github.io/PAMM
> Existing mobile manipulation benchmarks primarily evaluate terminal-state success, largely overlooking how robots execute tasks to meet user preferences. In household settings, user preferences govern intermediate decisions such as object selection, action ordering, efficiency, and safety. We introduce Preference-Aligned Mobile Manipulation (PAMM), a task formulation that integrates explicit human preferences into complex tasks with causally connected navigation and manipulation. Under a shared terminal objective, PAMM formalizes process-level preferences across four behavioral semantics: functional, categorical, greedy, and safety, providing structured intermediate state definitions and …

### 36. AIRoA MoMa: A Fleet-Scale Platform for Mobile-Manipulation Data Collection, Conversion, and VLA Pre-Training
- **2611.40310** · 2026-11-30 · score 8.0 · topics: Mobile Manipulation
- Ryosuke Takanami, Petr Khrapchenkov, Jumpei Arima et al.
- match: mobile manipulat, vision-language, dataset, real-world
- https://arxiv.org/abs/2611.40310
- comment: 13 pages, 7 figures, 4 tables. This work has been submitted to the IEEE for possible publication. Project page: https://research.airoa.io/publications/moma/
> Robot policies are often pre-trained on diverse real-world demonstrations and then fine-tuned for individual tasks. For mobile manipulation tasks such as shelf restocking, demonstrations must capture both base motion and object handling. Collecting such data across sites requires consistent procedures, yet a finished dataset reveals little about how demonstrations were recorded, checked, and selected for training. We present the AIRoA MoMa (Mobile Manipulation) platform, which we used to collect over 80,000 hours of teleoperation data with 56 Toyota Human Support Robots across eight sites. We record the order and outcome of each step so users can select individual steps while retaining …

### 37. AgroMap3D: Reliability-Aware Dense Mapping from Agricultural UAV Video
- **2612.01640** · 2026-12-01 · score 7.0 · topics: SLAM
- Javed Ahmad, Shafiq Ahmad, Dario Amiri et al.
- match: pose-graph, slam, dataset
- https://arxiv.org/abs/2612.01640
- comment: Accepted for publication at WACV 2027. Supplementary PDF available under Ancillary files. DeepPlants project page: https://deepplants.github.io/agromap3d/
> Dense 3D mapping from agricultural UAV video is difficult due to repetitive crop structure, weak texture, thin vegetation, and wind-driven motion, which can make visual constraints ambiguous or temporally inconsistent. We present AgroMap3D, a reliability-aware framework that uses feed-forward 3D geometry as a local provider and reconciles relative constraints through pose-graph optimization. A dual-rate reliability mechanism evaluates stability on keyframe pairs and a denser temporal stream, down-weighting unreliable pose constraints while retaining vegetation geometry. When available, an uncertain global pose cue provides metric and field-scale context, and the refined poses assemble the …

### 38. WorldAug: Augmenting Robot Demonstrations through Physical-World Randomization and Controlled Perturbations
- **2611.40282** · 2026-11-30 · score 7.0 · topics: Localization, Mobile Manipulation
- Imran Kabir, Yaoyu He, Md Alimoor Reza et al.
- match: mobile manipulat, vision-language, dataset
- https://arxiv.org/abs/2611.40282
> Learning from demonstration requires data that cover the visual and physical conditions a robot will encounter. Collecting this variation manually is labor-intensive, while augmentation must preserve consistency between observations and executable actions. We present WorldAug, a system that turns a verified seed demonstration into a repeatable physical data-generation process. For each task variant, the system reuses the authored task structure: a Doer robot executes the task with controlled perturbations and resets the target, while a Randomizer robot adds and relocates physical objects between episodes. Each additional episode records observations and actions from the same physical …

### 39. In4Graph: Incremental Global-Temporal 4D Scene Graph Generation for Dynamic Human Environments
- **2612.04994** · 2026-12-03 · score 7.0 · topics: Semantic & Language Maps
- Jaewon Bae, Ue-Hwan Kim
- match: scene graph, benchmark
- https://arxiv.org/abs/2612.04994
- comment: Accepted to AAAI 2027
> Scene graphs provide embodied agents with a structured representation for maintaining knowledge of their surroundings. Dynamic human environments, however, require both a persistent estimate of the current scene state and human-object events with their temporal extent. Existing 3D scene graph methods typically emphasize persistent scene structure, while many 4D approaches focus on time-varying interactions; jointly modeling both remains underexplored. We formulate incremental global-temporal 4D scene graph generation, in which a system incrementally updates a persistent scene graph while recognizing sparse human-object events and estimating their temporal support from streaming 3D …

### 40. ArbiterVLN: Bounded Test-Time Arbitration for Vision-and-Language Navigation
- **2612.01567** · 2026-12-01 · score 7.0 · topics: VLN & Embodied Nav
- Haoyu Wang, Haitao He, Qinggang Meng
- match: vision-language, navigation, dataset
- https://arxiv.org/abs/2612.01567 · code: https://github.com/HYW1083/ArbiterVLN
- comment: 21 pages, 11 figures, 9 tables
> Vision-and-Language Navigation (VLN) policies built on large vision-language models can still fail by taking a wrong turn or stopping in the wrong place. Correcting such errors typically requires retraining the policy. We introduce ArbiterVLN, which improves a frozen VLN policy at test time through bounded arbitration. At each decision step, the action chunk generated by the policy itself competes against a small library of alternative action chunks, and two trained critics evaluate these candidates. The Move Critic is a small language model that receives the same instruction and observations as the policy, along with the policy's hidden states. It estimates how many actions would remain to …

## Các bài còn lại (chỉ tiêu đề)
- [7.0] Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots — 2611.37799
- [7.0] Cog-WM LHMM: Long-Horizon Mobile Manipulation with Explicit Memory and Predictive Supervision — 2612.04008
- [6.0] Skip the Calibration Dance: Targetless Multi-Eye Hand-Eye Calibration from Routine Robot Motion — 2612.06050
- [6.0] WildFlow: Monocular Dynamic SLAM via Online Flow Residual Learning — 2612.03881
- [6.0] KV-SLAM: Real-Time SLAM via Flexible KV Caching — 2612.00050
- [6.0] Localization Is Sufficient for GPS-Denied Aerial Navigation — 2611.37888
- [6.0] A Hybrid Vision Framework for Autonomous Driving in the FIRA Urban Challenge — 2612.06035
- [6.0] From Sim to Real and Back: A Physics Simulator for FIRST Tech Challenge — 2612.00691
- [6.0] RoboFailAtlas: Structured Reward Learning from Diverse Robot Failures — 2611.41560
- [6.0] RETAIN: Online Visual Query Localisation with Bounded Object-Level Memory — 2612.00920
- [6.0] Explaining Knowledge Utilization in Heterogeneous GNNs for 3D Semantic Scene Graphs — 2612.01472
- [6.0] PumpKin: Shared-Dynamics Imagination Approach to Long-tailed Video Scene Graph Generation — 2612.00182
- [6.0] EmbodiedBrain: 3D Visual Harness for Embodied Agents — 2611.39655
- [6.0] CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation — 2611.40563
- [5.0] WorldClave: Extending Enclave Boundaries to Devices for Trusted Robotic Workloads — 2612.00754
- [5.0] 5th Workshop on Maritime Computer Vision (MaCVi): Challenge Overview — 2611.38779
- [5.0] NavOCR: A Dataset Generator for Navigation-Relevant Text Detection in Mobile Robots — 2612.03322
- [5.0] Attribute-Aware Crowd Generation — 2611.37014
- [5.0] From Symbols to Scenes: Navigation Policy Transfer Across Extreme Visual Gaps — 2612.04066
- [5.0] ReCoNav: On-Demand Compensation for Quantized Vision-and-Language Navigation — 2611.39103
- [5.0] MaRSNav: Context-Aware Spatial Memory Retrieval and Revisable Task State for Continuous Vision-and-Language Navigation — 2611.38940
- [5.0] Reciprocal World-Action Pretraining for Action-Only Control Across Embodiments — 2612.00657
- [4.0] SLAM3R-V2: Globally Consistent Dense SLAM from Monocular RGB Videos — 2612.05911
- [4.0] Trace-Aligned Diagnostics for Agentic AI Pipelines — 2612.05659
- [4.0] Actor-Critic Neural Control Barrier Functions for Metric Temporal Logic Tasks — 2612.04327
- [4.0] AnyAmber: A Generalist for Versatile Anonymous Bearing and Range Based Position Tracking — 2611.41250
- [4.0] TEOD-Planner: Tracking-Error-Aware Whole-Body Planning for USVs in Narrow Waterways — 2611.37054
- [4.0] Interpreting Driving World Models with Spatial Block-Sparse Features — 2611.41523
- [4.0] VimRobo: Empowering Spatio-Temporal Reasoning over Long-Horizon Embodied Experience via In-Context Scene Relation Reconstruction — 2611.37268
- [4.0] UAV-ON 2.0: Towards Realistic Aerial Object-Goal Navigation — 2612.01021
- [4.0] GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots — 2612.02290
- [4.0] Mixture of Policies: Routing Generalist, Specialist, and Self-Improving Policies for BEHAVIOR-1K 2026 — 2612.00939
- [3.6] Offline to Online: Real time Speed and Traversability adaptation for Global Costmaps — 2612.04979
- [3.0] Invariant EKF Based Active SLAM for 3D Exploration with Frontier-Guided Uncertainty-Aware Action Selection — 2612.01506
- [3.0] Knowing When You Do Not Know: Sequential Map-Anchored Visual Localization for GNSS-Denied UAV Flight — 2612.00042
- [3.0] Autonomous navigation of interconnected tethered drones in a partially known environment with obstacles — 2612.06188
- [3.0] Safe Multi-Robot Planning under Motion Uncertainty with a Team-wide Risk Budget — 2612.04167
- [3.0] RANGER: Learning Socially Aware Visual Navigation Skills via Guided Exploration and Refinement — 2611.41562
- [3.0] SuperDyn: Preserving Thin Structures in Superquadric Decompositions of Deforming Objects — 2611.39972
- [3.0] Lateral Reciprocal Collision Avoidance: A Probabilistic Social-Norm-Inspired Strategy for Deadlock-Free Multi-Robot Navigation — 2611.39744
- [3.0] USGLoc: Uncertainty-Aware Visual Localization via 3D Evidential Semantic Gaussian Splatting — 2612.01170
- [3.0] Reusing Scene-Graph Readouts Across Asynchronous Robot Updates — 2611.37380
- [3.0] Beyond Joint Generation: Learning Visual--Action Consistency in World Action Models for Cross-Embodiment Navigation — 2612.05977
- [3.0] Nav3R: Streaming Scene Reconstruction for Embodied Understanding and Navigation — 2611.39285
- [3.0] Memory-Augmented Scene Understanding and Exploration for Open-World Aerial Object-Goal Navigation — 2611.38564
- [3.0] FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization — 2612.00757
- [3.0] A Reach-to-Push Curriculum for Learning Non-Prehensile Loco-Manipulation Across Object Families — 2611.39775
- [2.7] Evaluating LLM Translation for Prompt-Enhanced ACT-R and Soar Models — 2611.40487
- [2.4] DOMINO: A Cause-and-Effect-Aware Graph-based Agent and Real-World Benchmark for Physically Plausible Multi-Turn Image Editing — 2611.39488
- [2.1] Scene-Graph Steering for Video Diffusion Models — 2611.37241
- [2.0] CoKIO: Command-Conditioned Kinematic-Inertial Odometry with Visual Fusion for Quadruped Robots — 2612.04854
- [2.0] GyroViBA: Gyroscope-Guided Correspondence and Differentiable Bundle Adjustment for Visual Odometry — 2612.03749
- [2.0] Metrically Biased, Visually Consistent: The Error Structure of Depth-Lifted Dynamic Points in Monocular-Inertial SLAM — 2612.01853
- [2.0] PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes — 2612.01495
- [2.0] Geometry-Aware Keyframe Selection for Efficient Gaussian Splatting SLAM — 2611.37444
- [2.0] LoRATv3: Foveated Search and Low-Cost Relocation in Frame-Wise Causal Trackers — 2612.00520
- [2.0] RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos — 2612.06297
- [2.0] PalmEV: Edge AI for Confined-Space Navigation on a Palm-Sized Drone Using Monocular Embedded Event-Based Vision — 2612.05193
- [2.0] Multimodal Spatio-Temporal Summarization of Localized Image Sequences — 2611.37277
- [2.0] World as Interface: Unlocking Frontier Agents for Embodied Navigation through Interactive 3D Worlds — 2612.05553
- [2.0] BioAVNav: Emulating Biological Multisensory Integration in a Hierarchical Framework for Audio-Visual Navigation — 2612.01439
- [1.8] LoP3R: Long Sequence Panoramic 3D Reconstruction — 2612.04356
- [1.8] EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding — 2612.03828
- [1.8] Beyond Accuracy: Evaluating Evidence Preservation under Visual Token Pruning in MLLMs — 2612.01178
- [1.8] Introspective Features for Failure Prediction in Vision-Language-Action Models — 2612.06308
- [1.2] ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation — 2612.06315
- [0.6] Space between Views — 2612.04761
- [0.0] GLANCE: Global-Local Alignment of Neural and Contextual Embeddings for Brain-Language Sentence Retrieval — 2612.06225
- [0.0] Amortized Mesh Adaptation on Surfaces using Graph Neural Diffusion — 2612.05316
