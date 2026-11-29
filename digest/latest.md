# Digest arXiv SLAM/Navigation — 2026-W48
_Tạo lúc 2026-11-29 21:10 UTC · 95 bài mới · 40 bài điểm cao nhất bên dưới (ngưỡng ≥ 3)_

## Số bài theo topic
| Topic | Tuần này | TB 4 tuần trước | Δ |
|---|---:|---:|---:|
| SLAM | 19 | 17.5 | +9% |
| Localization | 24 | 18.5 | +30% |
| Navigation | 14 | 16.5 | -15% |
| Semantic & Language Maps | 16 | 11.5 | +39% |
| VLN & Embodied Nav | 16 | 10.5 | +52% |
| Failure & Safety | 3 | 3.5 | -14% |
| Mobile Manipulation | 9 | 8.5 | +6% |


## Bài điểm cao (đọc kỹ)
### 1. DynaRC: Dynamics-Robust 4-D Radar Relocalization with Rate-Adaptive Sequence Matching
- **2611.34453** · 2026-11-25 · score 15.0 · topics: Localization
- Chuan Cao, Xingyi Li, Tianchen Deng et al.
- match: relocalization, indoor, slam, odometry
- https://arxiv.org/abs/2611.34453
> Four-dimensional millimeter-wave radar measures radial velocity within a single scan and remains resilient under adverse weather and visibility. Yet sparse directional returns, moving objects and occlusion make place matching ambiguous. We propose DynaRC, a dynamics-robust framework encompassing single-frame retrieval and sequence relocalization. Doppler evidence separates static returns and masks motion-affected cells in a polar descriptor; median ring keys retrieve candidates. Its sequence variant, Seq_DynaRC, couples endpoint-anchored rate alignment and candidate-index voting with ordered verification to associate the latest scan under unequal map/query advancement, without odometry or …

### 2. GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM
- **2611.32335** · 2026-11-24 · score 13.0 · topics: SLAM
- Weicong Zhang, Yuan Huang, Yu Zheng et al.
- match: lidar, jetson, slam, dataset
- https://arxiv.org/abs/2611.32335 · code: https://github.com/InSAI-Lab/GOLD-SLAM
- comment: The project repository is available at https://github.com/InSAI-Lab/GOLD-SLAM
> Panoramic cameras capture nearly the entire spherical field of view in a single frame. However, the mismatch between this panoramic coverage and the field of view of LiDAR poses a substantial challenge for panoramic Gaussian splatting SLAM that relies on LiDAR depth priors. We introduce GOLD-SLAM, a Gaussian-splatting Omnidirectional LiDAR-Depth SLAM system that combines high-quality rendering with accurate geometric reconstruction. It performs tracking and mapping in the spherical domain and uses tracked visual features in regions without LiDAR coverage to improve pose estimation. To address insufficient coverage of newly observed surfaces and floating artifacts during incremental mapping, …

### 3. Confidently Lost: Silent Failure and Edge Deployment of Dense Visual SLAM under Photon Starvation
- **2611.30173** · 2026-11-23 · score 13.0 · topics: SLAM, Localization
- Shrikrishna Bhagirath Rajule, Srinath Neelamagam, Aniket Bera
- match: relocalization, edge deploy, slam
- https://arxiv.org/abs/2611.30173
- comment: 8 pages, 7 figures. Submitted to IEEE ICRA 2027
> Dense visual SLAM built on learned two-view geometry is evaluated in good light; in low light it fails silently. Two frames of 9-level quantized noise, no scene at all, give MASt3R-SLAM's network a cross-view geometric self-consistency of 0.936; a real dark frame pair gives 0.935. Starved of structure, the network invents the same geometry for both views and the system trusts the agreement: on a dark sequence it consumes 1,605 frames, emits 7 keyframes, rejects no factor-graph edges and reports full frame rate, while over 95% of the correspondences it accepts violate the ground-truth epipolar geometry. One inflated statistic is read by two subsystems against thresholds in opposite …

### 4. Nav4Manip: From Navigation to Dexterous Mobile Manipulation through Co-Evolution
- **2611.34655** · 2026-11-25 · score 13.0 · topics: VLN & Embodied Nav, Mobile Manipulation
- Yusen Feng, Zixi Kang, Zhijun Yin et al.
- match: mobile manipulat, vision-language, navigation, benchmark, real-world
- https://arxiv.org/abs/2611.34655
> Dexterous mobile manipulation is essential for robots to perform useful tasks in complex, unstructured environments. However, existing systems face two challenges. First, navigation remains too coarse for downstream manipulation, which often requires a precise base position and approach orientation rather than merely reaching a meter-scale goal region. Second, navigation and manipulation are commonly trained in isolation, lacking a feedback loop that enables the two capabilities to co-evolve. These limitations prevent current systems from reliably executing long-horizon dexterous mobile-manipulation tasks in real-world environments. To address them, we introduce Nav4Manip, a bidirectionally …

### 5. Seeing to Drive on a Single Board: Attention-Free Depth for Onboard Robot Navigation
- **2611.32718** · 2026-11-24 · score 12.0 · topics: SLAM, Navigation
- Itai Mizlish, Boaz Ben-Moshe
- match: raspberry, foundation model, slam, odometry, navigation, planning
- https://arxiv.org/abs/2611.32718 · code: https://github.com/itaim18/DANIEL
- comment: 13 pages, 14 figures, 5 tables. Code, models and data: https://github.com/itaim18/DANIEL
> A small ground robot can carry one camera and a few watts of compute, but the depth foundation models that could turn that camera into a range sensor are vision transformers sized for GPUs. We bring one to a Raspberry Pi 5 with the Hailo-8L, an accelerator that runs every layer in integer arithmetic, attention included. Quantised for it, Depth Anything V2 loses large parts of the scene, and we measure why: at 449 tokens, 91% of softmax weights fall below one int8 step while carrying 17-33% of the attention mass. Our answer is to distil, not quantise. An attention-free ResNet-34 U-Net student of Depth Anything V2-Large (24.5M parameters) runs at 27.1 FPS on the chip, its int8 output matches …

### 6. How Well Do Vision-Language Scene Graphs Serve as Memory for Embodied Question Answering?
- **2611.34745** · 2026-11-25 · score 12.0 · topics: Semantic & Language Maps
- Divyansh Pandey, Shubh Garg, Vedant Khandelwal et al.
- match: scene graph, vision-language
- https://arxiv.org/abs/2611.34745
- comment: Accepted at the HOUR workshop, WACV 2027 (non-archival). 16 pages (4-page main paper, references, supplementary material), 9 figures, 22 tables. Divyansh Pandey
> Embodied QA needs memory, but answer accuracy mixes retained evidence, reading errors and question priors. For a simulated multi-room scene-graph pipeline we define answerability: the fraction of questions a fixed rule-based reader answers correctly from the graph alone. The baseline recovers 24.1% of visible object types and its room labels flicker. Four targeted repairs double recall, raise answerability from 27.2% to 37.4%, and improve retrained QA from 71.4% to 75.9%, yet better object F1 can lower answerability. A question-type prior beats this reader on every predicted graph. In one real-video test, graph memory lowers accuracy. These exploratory findings favour scoring retained …

### 7. SpatialArena: Where Do Geometric Foundation Models Stand?
- **2611.32816** · 2026-11-24 · score 11.0 · topics: SLAM
- Yu Chen, Haosen Yang, Su Ee Tan et al.
- match: indoor, foundation model, slam, dataset
- https://arxiv.org/abs/2611.32816
- comment: Technique Report, MVP Lab; 61 pages
> 3D perception is shifting from task-specific pipelines to geometric foundation models: monocular depth networks, feed-forward 3D/4D reconstruction models, and vision--language models that predict geometry. However, their progress cannot be measured reliably. Published numbers are not comparable, because every paper samples frames, sets resolutions, and selects test splits differently. They are not robust because the alignment required for every up-to-scale prediction can outweigh the gap between models: fitting depth in the wrong space nearly triples its error, and standard trajectory alignment understates the error of failing methods by up to $2.6\times$. And they rarely cover long …

### 8. SuperNav-1.5: Structured Spatial Memory For Agentic Navigation Systems
- **2611.29912** · 2026-11-23 · score 11.0 · topics: Localization, Semantic & Language Maps
- Jiarui Guo, Jinkai Zhang, Yuanhong Yu et al.
- match: relocalization, scene graph, navigation, benchmark
- https://arxiv.org/abs/2611.29912
- comment: 18 pages, 8 figures. Project page: https://zju3dv.github.io/SuperNav-1.5/
> This paper addresses the challenge of scene-level memory design for efficient navigation across sessions and successive object goals. Recent methods commonly represent a scene using scene graphs or image--text records. However, dense scene-graph representations impose substantial reasoning and context overhead on multimodal large language models, while image--text records cannot be directly converted into executable geometric routes. To address these limitations, we propose SuperNav-1.5, an agentic navigation system equipped with a structured spatial memory constructed by the agent. The memory consists of an area-segmented occupancy map annotated with agent-maintained, map-grounded memory …

### 9. xFORM: Accelerating Fixed-Lag LiDAR Odometry with Exact Factor Compression
- **2611.34053** · 2026-11-25 · score 10.0 · topics: SLAM
- Ruogu Li, Easton R. Potokar, Michael Kaess
- match: lidar, odometry, planning, dataset
- https://arxiv.org/abs/2611.34053
> Light Detection and Ranging (LiDAR) sensors are increasingly popular for state estimation because of their precision, long range, and high measurement rate. Unfortunately, LiDAR Odometry (LO) systems incur substantial computational cost when processing large point clouds, particularly those that jointly refine a window of scan poses. While our prior LO work FORM is real-time, the costs of feature extraction, correspondence search, and the evaluation and linearization of residuals during pose optimization can introduce significant latency. This latency makes downstream tasks such as control and path planning difficult. To overcome this, we present xFORM, which accelerates the three stages of …

### 10. Instant-LIVO: Efficient LiDAR-Inertial-Visual Odometry with Compact Geometry and a Bounded Single-Reference-Frame Map
- **2611.27633** · 2026-11-20 · score 10.0 · topics: SLAM
- Xinrui Wang, Ziwei Lan, Wenbin He et al.
- match: lidar, odometry, benchmark
- https://arxiv.org/abs/2611.27633 · code: https://github.com/Faker-0714/Instant-LIVO.git
> LiDAR-Inertial-Visual Odometry (LIVO) is a fundamental technology for autonomous systems; however, deployment on resource-constrained platforms remains challenging due to physical limitations. This paper presents Instant-LIVO, a tightly coupled, high-speed, real-time LIVO system. The system introduces a compact geometric map based on spatial-hashed OctVox and accelerates local-neighborhood retrieval and plane fitting through cache-assisted heuristic staged K-nearest-neighbor searches. It also employs a bounded single-reference-frame visual map that adaptively updates the reference frame according to the tracking status, while using Schmidt-type uncertainty-aware photometric fusion to …

### 11. Mem-X: A Memory-Dependent Cross-Episode Benchmark for Vision-and-Language Navigation
- **2611.27166** · 2026-11-20 · score 10.0 · topics: Localization, VLN & Embodied Nav
- Zhikang Shi, Yuk Tung Samuel Fang, Hongyu Ding et al.
- match: relocalization, navigation, benchmark
- https://arxiv.org/abs/2611.27166 · code: https://github.com/NJU-R-L-Group-Embodied-Lab/Mem-X
- comment: 9 pages, 3 figures. Submitted to IEEE International Conference on Robotics and Automation (ICRA 2027)
> Long-term memory enables embodied agents to reuse past observations across tasks. However, existing cross-episode vision-and-language navigation (VLN) benchmarks often leave it unclear whether successful navigation relies on historical memory or current exploration. We introduce Mem-X, a benchmark designed to evaluate memory-dependent cross-episode VLN. Mem-X organizes episodes into sessions in which subsequent instructions refer to objects or routes encountered in earlier episodes. Its three levels evaluate historical-object recall, in-memory localization and episodic indexing, and off-memory relocalization and historical-route reproduction. For the latter two levels, agents receive …

### 12. MoMa-NMP: Scene-Scale Neural Motion Planning for Mobile Manipulators
- **2611.29913** · 2026-11-23 · score 10.0 · topics: Mobile Manipulation
- Adam Kan, Jason Jingzhou Liu, Jiahui Yang et al.
- match: mobile manipulat, planning, benchmark, real-world
- https://arxiv.org/abs/2611.29913
- comment: Website: https://adamhkan.com/moma-nmp/
> Mobile manipulators operating in homes and other complex environments must coordinate their base and arm over long horizons, navigating around obstacles, through narrow passages, and between constrained workspaces. Neural motion planners can provide fast closed-loop planning from partial observations, but scaling them to room-sized environments is difficult because generating high-quality training trajectories is itself a challenging motion-planning problem. To address this, we introduce MoMa-DemoSmith, a demonstration-generation pipeline that separates the problem into global path discovery for large complex scenes and local motion refinement for collision avoidance. This key separation …

### 13. Does Research-Paper Context Improve LLM-Generated Quadruped Navigation? An Exploratory Simulation Study
- **2611.32381** · 2026-11-24 · score 9.0 · topics: Navigation
- Barnabas Juhasz, Rolf Pfister
- match: llm, navigation, planning
- https://arxiv.org/abs/2611.32381
- comment: 10 pages, 4 figures, 6 tables
> Large language models can write competent robot navigation code, but not only does the research on the topic advance, a model may also, due to the volume of findings, fail to recall relevant findings and apply them to the task at hand. In this work, we test whether providing particular research papers as context improves the LLM-written navigation code for the Go2 quadruped, with the LLM (Claude Opus 5) and locomotion policy frozen. Specifically, we compare the navigation controllers the LLM writes when provided with and without particular papers across three settings: behavior trees, navigators edited from a shared base, and controllers written from scratch. When a maze's shortest route is …

### 14. Navigent: A Geometry-Grounded Agentic Framework for Vision Language Navigation
- **2611.34249** · 2026-11-25 · score 9.0 · topics: VLN & Embodied Nav
- Xinyu Zhou, Weiren Cai, Yitong Chen et al.
- match: vision language, navigation
- https://arxiv.org/abs/2611.34249 · code: https://github.com/MarsLab-Navigent/Navigent
> Vision-and-Language Navigation (VLN) with general-purpose multimodal large language models (MLLMs) offers a flexible alternative to task-specific navigation policies, while reliable long-horizon execution remains challenging. Agents must track navigation progress, detect discrepancies between commanded and actual motion, and recognize when movement has passed relevant landmarks or entrances. We present Navigent, an agentic VLN framework built around a frozen MLLM and a Geometry-Grounded Execution Critic (GEC). GEC performs two complementary checks: action-to-motion consistency, which evaluates measured displacement against commanded movement, and motion-to-landmark consistency, which tracks …

### 15. Beyond Future Views: Exploring Future-State World Models for Vision-Language Navigation
- **2611.27418** · 2026-11-20 · score 9.0 · topics: VLN & Embodied Nav
- Kangyi Wu, Pengna Li, Yucheng Wang et al.
- match: vision-language, navigation, benchmark
- https://arxiv.org/abs/2611.27418
> Vision-Language Navigation(VLN) requires an embodied agent to follow language instructions through unseen 3D environments, where the target spaces often lie beyond the current observation. Navigation world models address this challenge by predicting future views either as pixels or latent representations, providing valuable look-ahead information for action decision. Both paradigms define the future primarily through what the agent may observe, raising a fundamental question: is predicting future views the ultimate form to represent the future for VLN? Cognitive studies show that the human hippocampus prospectively represents both future goals and intervening locations along planned routes. …

### 16. PROVE: Predict-to-Specify and Observe-to-Verify for Human-Aligned Evaluation of Mobile Manipulation
- **2611.33733** · 2026-11-25 · score 9.0 · topics: Mobile Manipulation
- Bowen Lyu, Yunan Liu, Liaoyuan Fan et al.
- match: mobile manipulat, vlm
- https://arxiv.org/abs/2611.33733
> Judging open-world robot manipulation is hard because layouts, articulated fixtures, and valid goal configurations vary widely. On RoboCasa365, simulator predicates agree with human judgments on only 69.09\% of rollouts, and a frontier VLM judge on 86.12\%. We present \textbf{PROVE} (Predict-to-Specify, Observe-to-Verify), which first specifies what success should look like and then checks the outcome. PROVE refines success conditions from the instruction, the initial scene, a target-object reference image, and a generated goal image. The goal image only sharpens the conditions and never serves as evidence. On 6,500 human-annotated rollouts over 65 atomic actions, PROVE reaches …

### 17. Towards Closing the Performance Gap in Cross-Modal Place Recognition
- **2611.34877** · 2026-11-25 · score 8.0 · topics: Localization
- Ofer Idan, Dan Badur, Yoli Shavit
- match: vision-language, navigation, place recognition, benchmark
- https://arxiv.org/abs/2611.34877 · code: https://github.com/oferidan1/CrossPlace
> Cross-modal place recognition (CMPR) matches natural language descriptions against databases of geo-tagged reference images, enabling localization without visual queries. Despite its potential for language-guided navigation, existing vision-language models lag far behind visual place recognition (VPR) baselines, even after task adaptation. Unlike general-purpose text-to-image retrieval, place recognition relies on subtle local cues to distinguish visually similar locations. We therefore hypothesize that a primary bottleneck in CMPR is capturing fine-grained correspondences between image regions and text details, which requires higher visual token granularity, strong text representation …

### 18. Compact Vision-Language Navigation in Continuous Environmentsvia On-Policy Training and Route-Bearing Output
- **2611.34561** · 2026-11-25 · score 8.0 · topics: VLN & Embodied Nav
- Reshad Ul Karim, Syeda Maliha Tabassum, Md. Khalilur Rhaman et al.
- match: vision-language, navigation
- https://arxiv.org/abs/2611.34561
> Instruction-following robots need navigation policies that reach high accuracy and remain inexpensive to train and to run on a single graphics processing unit (GPU). The most accurate vision-language navigation policies for continuous environments rely on language models with 4 to 8 billion parameters, long observation histories, and large auxiliary corpora. Two properties of the standard training setup limit smaller policies. Imitation labels cover the states that an expert visits, whereas the running policy reaches states that its own errors produce. In addition, an image-plane waypoint exists only while the route lies inside the camera view. We present \textbf{\paper}, a monocular …

### 19. SkySearcher: High-Altitude Onboard VLM Reasoning for Aerial Semantic Search
- **2611.34485** · 2026-11-25 · score 8.0 · topics: VLN & Embodied Nav
- Giacomo Vianello, David Morilla-Cabello, Juan Dendarieta Serrano et al.
- match: vlm, navigation, benchmark
- https://arxiv.org/abs/2611.34485
> Recent advances in Vision-Language Models (VLMs) have improved semantic and visual reasoning, enabling UAVs to search for open-vocabulary queries in unstructured environments at high altitude. However, existing systems mainly follow low-altitude strategies, focusing on close-range iterative exploration, requiring storage-intensive dense 3D metric-semantic reconstructions or relying on large cloud-serviced VLMs assuming constant internet access. We propose SkySearcher, an aerial semantic search navigation method designed for large outdoor scenes. SkySearcher integrates onboard VLM reasoning with a lightweight probabilistic representation that guides an information-driven exploration. The VLM …

### 20. PoseVLN: Learning Geometric State Evolution for Vision-Language Navigation
- **2611.32218** · 2026-11-24 · score 8.0 · topics: VLN & Embodied Nav
- Pengyu Hou, Mingfei Han, Haihong Hao et al.
- match: vision-language, navigation
- https://arxiv.org/abs/2611.32218
- comment: 26 pages, 6 figures, including appendix. Project page: https://houpengyu123.github.io/PoseVLN/
> Vision-Language Navigation (VLN) requires an embodied agent to relate past experience, current spatial state, and future motion while following natural-language instructions. Recent approaches improve these capabilities through long-horizon memory, state-aware reasoning, and future prediction, yet these components are often modeled separately, leaving navigation state evolution insufficiently connected across time. We argue that camera pose provides a natural geometric representation for bridging past, present, and future states. Based on this insight, we propose PoseVLN, a pose-aware VLN framework that jointly learns navigation decisions and geometric state evolution. PoseVLN organizes …

### 21. Physicl Scenes: An Artist-created 3D Dataset for Learning Perception and Action
- **2611.33137** · 2026-11-24 · score 8.0 · topics: Mobile Manipulation
- Yueh-Cheng Liu, Snehal Jauhri, Matthias Nießner et al.
- match: mobile manipulat, vision-language, dataset
- https://arxiv.org/abs/2611.33137
- comment: Project: https://liu115.github.io/physicl video: https://youtu.be/UgyQFQSU-oc
> We present Physicl Scenes, a high-quality artist-created and curated dataset of 6,499 3D scenes spanning household rooms, public interiors, and outdoor spaces. The dataset combines detailed geometry, physically based materials, and carefully composed environments with object- and part-level semantic annotations, providing rich, joint supervision for visual and embodied learning. We demonstrate its value as training data across inverse rendering, 3D reconstruction, scene understanding, and mobile manipulation. Across these tasks, training state-of-the-art methods with our scenes improves performance over alternative synthetic datasets. In addition, we introduce a mobile manipulation …

### 22. DeCoNav-Act: Benchmarking Collective Physical Capability in Multi-Robot Mobile Manipulation
- **2611.32683** · 2026-11-24 · score 8.0 · topics: Mobile Manipulation
- Yunzi Wu, Sunyao Zhou, Xiaotao Zhang et al.
- match: mobile manipulat, benchmark
- https://arxiv.org/abs/2611.32683
- comment: 33 pages, 6 figures, 14 tables, including appendices
> Robot teams can split workloads or combine complementary bodies, but only if each robot leaves the shared world in a state its teammate can use. Existing multi-robot benchmarks emphasize task allocation and skill sequencing, rarely testing whether the resulting physical states are usable. To evaluate collective physical capability, we introduce DeCoNav-Act, a benchmark for language-guided multi-robot mobile manipulation in a shared physics simulation. Its 350 homogeneous and 150 heterogeneous tasks, each verified by joint reference execution, span two coordination mechanisms: parallel workloads in shared space and physical dependencies in which one robot establishes a condition for a …

### 23. ROAM-Bench: Evaluating Embodied Active Spatial Intelligence through Evidence Verification
- **2611.33143** · 2026-11-24 · score 7.0 · topics: Localization
- Xingjian Ran, Xiaoye Mo, Sihao Liu et al.
- match: indoor, vision-language, benchmark
- https://arxiv.org/abs/2611.33143
- comment: Project page: https://rxjfighting.github.io/ROAM-Bench/
> Embodied spatial intelligence requires agents to gather information through exploration and interaction, then use it to reason and act. Existing benchmarks insufficiently distinguish correct outcomes from completion of these task requirements. We introduce ROAM-Bench to evaluate these abilities under robot motion and collision constraints. Independent checks use simulation state and episode records to assess outcomes and task requirements, with stronger checks of geometry, coverage, or placement. It comprises 250 manually validated tasks across 11 types in five groups and 27 indoor environments, covering object and room search, counting, geometric judgments, direction reasoning, and …

### 24. Autonomous Vineyard Exploration using LiDAR Sensing: A Field Evaluation on Legged-Wheeled Quadruped Robot
- **2611.34246** · 2026-11-25 · score 7.0 · topics: Navigation
- Spencer Sweeney, Hongbo Li, Michael Ziegltrum et al.
- match: lidar, navigation
- https://arxiv.org/abs/2611.34246
- comment: 5 pages, 5 figures, Agri-robotics Workshop @ICRA 2026
> Autonomous navigation in vineyards presents significant challenges due to uneven terrain, sparse vegetation, and the repetitive geometric nature of vineyard rows. This paper evaluates a LiDAR-based autonomous exploration system deployed on a Unitree Go2 Wheeled quadruped robot. Our approach utilizes an iterative RANSAC-based line detection pipeline to identify vineyard rows and a finite-state navigation strategy to govern row selection and traversal. Field evaluations conducted at Denbies Vineyard (UK) demonstrate the system's ability to perform sustained autonomous row following, completing a 370m up-and-down traversal without intervention. We analyze the failure modes encountered, …

### 25. A Hybrid Multi-Goal Path Planning Framework for Powered Wheelchairs in Dynamic Environments: From Simulation to Real-World Validation
- **2611.28394** · 2026-11-20 · score 7.0 · topics: Navigation
- Damla Leblebicioğlu, Ege Özgül, Taşkın Padır
- match: lidar, planning, real-world
- https://arxiv.org/abs/2611.28394
- comment: This work is under review at the International Journal of Social Robotics. The manuscript extends arXiv:2610.42049 by introducing an elliptical wheelchair model
> Autonomous powered wheelchairs (PWs) operating in human-centered environments must combine efficient multi-destination path planning with continuous collision avoidance strategies in the presence of static and dynamic obstacles. This study presents a hybrid framework integrating Traveling Salesman Problem (TSP)-based global task ordering, Potential-Field (PF) guidance, and local Rapidly-exploring Random Tree (RRT) and A-star (A*) planners. PF guidance transfers global path information to local planners, helping the robot stay aligned with the global path during obstacle avoidance. Local planning is enhanced with direction-aware, extended-neighborhood A* or RRT using environment-aware …

### 26. AceVLN: Asynchronous Cloud Edge Deployment of VLNs via Latent Scheduling and Compensation
- **2611.27255** · 2026-11-20 · score 7.0 · topics: VLN & Embodied Nav
- Zihao Zheng, Hangyu Cao, Yulong Han et al.
- match: edge deploy, navigation
- https://arxiv.org/abs/2611.27255
> Cloud--edge deployment enables asynchronous dual-system VLN on resource-constrained robots, but inference and communication delays cause latent mismatch and navigation errors. Existing adaptation methods reuse historical guidance but cannot provide updated navigation information when it becomes inadequate. We propose AceVLN, a training-free framework for active latent refresh and edge-side compensation. Our analysis reveals that action-relevant mismatch is concentrated in a compact Critical Subspace and can be tracked through fast-system feature drift. Critical Feature Drift Entropy reflects navigation sensitivity and guides adaptive refresh, while Critical Drift Continuity indicates when …

### 27. End-to-End Image-Goal Navigation for Agile Quadrotors via Recurrent State Distillation
- **2611.34046** · 2026-11-25 · score 6.0 · topics: SLAM
- Simone Nascivera, Ismail Geles, Davide Scaramuzza
- match: indoor, slam, navigation
- https://arxiv.org/abs/2611.34046
> Image-goal navigation asks a robot to reach the viewpoint of a target photograph without a map or goal pose. In three dimensions, this requires not only recognizing the goal but also estimating 3D displacement and generating continuous control actions to approach and settle at the target view. This is difficult because the same visual difference between current and goal image can require very different actions depending on the robot's velocity, yet monocular images alone reveal neither metric scale nor body motion. As a result, existing image-goal policies are limited to planar action spaces and rely on a state estimator for flight control. Policies that map directly from images to …

### 28. GeLiFiSH: Recursive LiDAR Keypoint Estimation with Ground and Moving Object Segmentation
- **2611.30402** · 2026-11-23 · score 6.0 · topics: SLAM
- Nikolaos Stathoulopoulos, George Nikolakopoulos
- match: lidar
- https://arxiv.org/abs/2611.30402
- comment: 8 pages, 3 figures, 3 tables, submitted
> LiDAR registration and loop closure often rely on sparse keypoints, which must remain repeatable across sessions, viewpoints, and sensors. To handle differing scan patterns, detectors typically operate on accumulated submaps, which introduces latency and processes each submap independently, so repeated observations are never fused. Height-based detectors also reference structure to an estimated ground, so its inconsistency across sessions propagates into the keypoints. Moreover, dynamic objects leave ghost trails that can be mistaken for static structure. We present GeLiFiSH (Geometric LiDAR Filtering with Sequential Hypothesis testing), a learning-free filter that recursively estimates …

### 29. Escapingthe instruction blackhole of vision-language-action policies via optimal-transport wormholes
- **2611.34280** · 2026-11-25 · score 6.0 · topics: Localization
- Xuetao Li, Chen Liu, Jing Wu et al.
- match: vision-language
- https://arxiv.org/abs/2611.34280
> Vision-language-action (VLA) policies are trained to follow a fixed instruction, yet people change their minds while the robot acts. We identify the instruction black hole: once a VLA policy commits to a task, new instructions are absorbed and the robot completes the old task or freezes. We quantify it with a transmission ratio and an event horizon and prove it is a blind spot of static imitation, which cannot distinguish a policy that listens from a deaf one once the execution state reveals the task. We propose Wormhole, a training-free plug-in that relocates the robot instead of re-instructing it: optimal transport selects an approach-phase state of the new task, a rate-limited traversal …

### 30. CableMoE: Harm-Regularized Mean-Residual Expert Fusion for Transmission-Corridor Segmentation
- **2611.30859** · 2026-11-23 · score 6.0 · topics: Semantic & Language Maps
- Shima Salehi
- match: lidar, semantic map
- https://arxiv.org/abs/2611.30859
- comment: Submitted to IEEE TPEC 2027
> Semantic mapping of transmission corridors benefits from heterogeneous LiDAR and image-guided predictors, but replacing a strong ensemble with a learned router can damage rare electrical assets. We introduce CableMoE, a post-hoc mixture of four frozen segmentation experts. Its deployable prediction is a calibrated residual around availability-aware probability averaging, while a harm penalty discourages extra loss on points that the mean already classifies correctly. A matched component study shows why each design choice is needed: an unconstrained learned mixture loses 1.032 mIoU points relative to probability mean, harm regularization restores 0.359 points at fixed capacity, and removing …

### 31. RoboThink: Let the Agent Think, Let the Policy Act
- **2611.30111** · 2026-11-23 · score 6.0 · topics: Mobile Manipulation
- Yunbei Zhang, Zijian Jin, Janet Wang et al.
- match: mobile manipulat, vision-language
- https://arxiv.org/abs/2611.30111
- comment: This version was posted before the coauthors completed their review of the paper
> Robot policies act in real time but fail without knowing why, whereas a reasoning agent that watches the robot can often tell what went wrong. Existing systems either hand the agent control, which takes minutes per episode, or let it send instructions. Yet a policy follows a new instruction only from a fresh start, since a half-finished task leaves it in states outside its training data. Nor can an instruction fix how the robot moves. If a drift keeps pulling the hand to the left, "push right, slightly" is not a task the policy has learned. We propose RoboThink, in which the agent thinks and the policy learns to act on the agent's guidance. An instruction channel tells the policy what to …

### 32. CADENCE: Sensor-GroundedWorld-Consistent Gaussian SLAM for Collaborative Mobile Reconstruction
- **2611.34549** · 2026-11-25 · score 5.0 · topics: SLAM
- Reshad Ul Karim, Abrar Samin, Md Rashad Al Hasan Rony
- match: indoor, slam
- https://arxiv.org/abs/2611.34549
> Collaborative reconstruction with consumer phones promises faster and more complete indoor maps. However, heterogeneous devices introduce degraded observations and unreliable cross-device associations, so a single poor contributor or incorrect match can corrupt the shared Gaussian map. To address this, we propose \textbf{CADENCE}, a collaborative Gaussian simultaneous localization and mapping (SLAM) system that separates finding cross-device matches from deciding whether and how peer observations update the map. To find matches, a sensor-grounded regional memory summarizes committed observations and ranks candidate peer regions using appearance, relative pose, gravity, barometric altitude, …

### 33. ROVO: Robust Rotation-Only Visual Odometry for UAVs at Low and Moderate Altitudes
- **2611.32475** · 2026-11-24 · score 5.0 · topics: SLAM
- Xiaokai Song, Li Zhang, Xichao Teng et al.
- match: slam, odometry, navigation
- https://arxiv.org/abs/2611.32475 · code: https://github.com/sssxxxkkkk/ROVO
> Image noise can confound rotation and translation estimates in monocular visual navigation for unmanned aerial vehicles (UAVs) at low and moderate altitudes, where even small perturbations may cause large errors in translation direction. Inspired by angular cues in long-range visual perception, we propose rotation-only visual odometry (ROVO) for monocular aerial imagery. ROVO estimates pairwise rotations from matched images, robustly averages them over overlapping windows, and aligns consecutive windows through shared frames. By retaining only orientation in the trajectory state, it prevents uncertain landmark depth from propagating to later estimates. In trajectory simulation, …

### 34. BRINA: Bottom-Referenced Inertial Navigation with AKAZE, a Sonar SLAM for Autonomous Marine Vehicles
- **2611.27817** · 2026-11-20 · score 5.0 · topics: SLAM
- Adolfo Damiano Cafaro, Patrizio Mariani, Roberto Galeazzi
- match: slam, odometry, navigation
- https://arxiv.org/abs/2611.27817
> Forward-looking sonar (FLS) provides reliable underwater perception where optical sensing is limited, but its use for navigation is hindered by the unobserved elevation of each return. As a result, motion estimated directly from sonar images suffers from an unknown metric scale that is commonly resolved using a Doppler velocity log (DVL). We present BRINA (Bottom-Referenced Inertial Navigation with AKAZE), a sonar-inertial SLAM system for marine vehicles that uses the FLS as its only exteroceptive sensor. BRINA estimates the sonar altitude from the first seabed return in each beam and uses it to project matched features onto the seabed, providing metric odometry without a DVL. We further …

### 35. BO-COMM: Bidirectional Optical System for Simultaneous Localization and Communication in Swarm Robotics
- **2611.29044** · 2026-11-21 · score 5.0 · topics: Localization
- Cheng Hu, Haotian Wu, Qi Lin et al.
- match: fiducial
- https://arxiv.org/abs/2611.29044
> Swarm robotics experiments need to track where robots are, know what state each robot is in, and feed environmental information back to them. Reporting states over a shared radio channel can suffer from contention as the number of robots grows, while static fiducial markers provide pose but cannot report changing states. We present BO-COMM, a bidirectional optical system that observes pose and state through one camera and returns environmental cues through light. Each Colias IV robot, fitted with a CEU-PLUS extension unit, carries a ring of 12 LEDs: a five-bit marker encodes heading, and the remaining seven bits display one of 52 state codes. An overhead camera locates robot centers by …

### 36. Autonomous UAV Navigation in an Unknown Environment via Multi-Trajectory Model Predictive Control
- **2611.30463** · 2026-11-23 · score 5.0 · topics: Navigation
- Danilo Saccani, Lorenzo Fagiano
- match: lidar, navigation
- https://arxiv.org/abs/2611.30463
> A novel model predictive control (MPC) formulation, named multi-trajectory MPC (mt-MPC), is presented and applied to the problem of autonomous navigation of an unmanned aerial vehicle (UAV) in an unknown environment. The UAV is equipped with a LiDAR sensor, providing only a partial description of the surroundings and resulting in time-varying constraints as the vehicle navigates among the obstacles. The control system layout is hierarchical: the low-level loops stabilize the vehicle's trajectories and track the set-points commanded by the high-level, mt-MPC controller. The latter is required to plan the UAV trajectory trading off safety, i.e. to avoid collisions with the uncertain …

### 37. Seeing Together, Acting Apart: Shared Environmental Understanding for Multi-Robot Navigation
- **2611.30310** · 2026-11-23 · score 5.0 · topics: Navigation, VLN & Embodied Nav
- Haihong Hao, Lei Chen, Mingfei Han et al.
- match: vision-language, navigation
- https://arxiv.org/abs/2611.30310
- comment: NeurIPS 2026
> Multi-robot embodied systems are typically designed to collaborate by coordinating actions, sharing trajectories, or learning joint policies. We ask a complementary question: can collaboration emerge before decision-making, by first building a shared understanding of the environment? We introduce Shared Environmental Understanding, a policy-agnostic representation that aggregates partial egocentric observations from multiple robots into a shared latent world model. This shifts collaboration from the policy space to the representation space, enabling decentralized decision-making with shared environmental context. To this end, we propose Shared Environment Encoding and Retrieval (SEER), a …

### 38. MobileNeTTT: a Lightweight DNN-based Time-To-Transit Estimator for Visual Navigation
- **2611.29454** · 2026-11-22 · score 5.0 · topics: Navigation
- Chiara Boretti, Philippe Bich, Manuel Morteo et al.
- match: foundation model, navigation
- https://arxiv.org/abs/2611.29454
- comment: 9 pages, 8 figures. Under review at IEEE Robotics and Automation Letters (RA-L)
> Time-to-Transit (TTT) is a perceptual cue, proxy for depth, that can be computed in the visual cortex, allowing animals to estimate the time remaining to move past features in the environment. We show how TTT can be estimated and used for bio-inspired navigation of a mobile robot equipped with a monocular camera. The paper describes a lightweight neural network estimation method, named MobileNeTTT, that (1) uses the full field of view and provides a rich array of visual feature TTT estimates; (2) is relatively insensitive to camera rotation; and (3) automatically adjusts to the geometry of the path and the presence of obstacles. Because TTT is a coarse visual cue, it is far simpler to use …

### 39. A Simple Yet Effective Agent for Open-World Aerial Object Search
- **2611.34115** · 2026-11-25 · score 5.0 · topics: VLN & Embodied Nav
- Jitai Hao, Liangxing Yang, Zhenyang Li et al.
- match: vision-language, navigation, benchmark
- https://arxiv.org/abs/2611.34115
- comment: 20 pages, 10 figures
> Open-world aerial object search methods often rely on persistent spatial maps, learned world models, or task-specific policy training. To examine how far a minimal, training-free design can go, we introduce SimpleUAV, an agent built around a frozen, off-the-shelf vision-language model (VLM). SimpleUAV separates current-view target assessment from history-conditioned action selection, combining fresh candidate evidence with lightweight search context. Local geometry converts visual selections into bounded straight-line movements, depth-based checks halt blocked segments, and measured execution feedback guides subsequent decisions. This closed loop sustains search without persistent spatial …

### 40. Verify then Steer: Progress Hallucination-Aware Recovery for Continuous Vision-and-Language Navigation
- **2611.32400** · 2026-11-24 · score 5.0 · topics: VLN & Embodied Nav
- Jiewen Hou, Guanxiang Qi, Meina Kan et al.
- match: vision-language, navigation
- https://arxiv.org/abs/2611.32400
> Vision-and-Language Navigation (VLN) requires an agent to follow language instructions to reach a target in an unseen 3D environment. However, existing methods still struggle to recover from route deviations at test time. We investigate this limitation through the lens of instruction progress, and trace it to a phenomenon we term progress hallucination: agents misinterpret off-route observations as evidence of task progress, causing their internal instruction progress to advance beyond the actual task stage and hindering recovery based on earlier sub-instructions. To address this failure mode, we propose PHAR (Progress Hallucination-Aware Recovery), a test-time recovery framework following …

## Các bài còn lại (chỉ tiêu đề)
- [5.0] GlanceNav: Efficient Vision-and-Language Navigation with Streaming Memory and Counterfactual Rewind — 2611.30900
- [5.0] NavDecision: Parallel Multi-Step Action Prediction with Persistent Self-Referential Learning for Vision-and-Language Navigation — 2611.28796
- [5.0] NavRSI: Recursive Harness Self-Improvement for Vision-and-Language Navigation — 2611.27499
- [5.0] Self-supervised quality evaluation of grid maps without ground truth — 2611.32550
- [5.0] ACAP: Asynchronous Coding Agents for Efficient Robot Control — 2611.31205
- [5.0] $γ$-Scape: An Agent-Centric World for Mobile Embodied Intelligence — 2611.27306
- [4.0] AirLeg: A Robust and Accurate Self-Supervised Visual-Inertial-Leg SLAM System — 2611.32523
- [4.0] MERLoc: Robust Robot Localization in Dynamic Environments with Pose-Based Retrieval over 3D Gaussian Splatting References — 2611.34932
- [4.0] TANDEM: Temporal Anchor Densification With Reliability-Aware Memory for Lightweight Sparse Depth Completion in Endoscopic Robotic Navigation — 2611.31922
- [3.3] 3D CoCa v3: Contrastive Learners with Scene Graphs for Urban Scene Understanding — 2611.33835
- [3.0] EgoSurgHands: An Egocentric 3D Hand Pose Dataset & Benchmark for Open Surgery Training — 2611.27101
- [3.0] RoboCap-10k: A Metrically Accurate Egocentric Dataset for Robot Learning — 2611.26916
- [3.0] ObsBridge: Observation-Grounded Conditioning for Ego Trajectory Prediction — 2611.32447
- [3.0] Beyond Before-and-After Images: Evaluating Temporal Grounding in a Lightweight VLM for Disaster Assessment — 2611.32022
- [3.0] ViewAgent3D: A Training-Free Multi-View Pipeline for 3D Scene Understanding — 2611.28673
- [3.0] DGC-Net: A Depth-Geometric Conditioning Network for Projection-Supervised OCTA Segmentation — 2611.27854
- [3.0] Fix Where It Fails: Root-Cause-Guided Agentic Harness Optimization for Scene Graph Generation — 2611.27529
- [3.0] WorldWeave: Rethinking Embodied Navigation through Cross-Task World Modeling — 2611.28553
- [3.0] NavTTT: Adaptive Parametric Memory via Hierarchical Test-Time Training for Vision-and-Language Navigation — 2611.27219
- [3.0] MRCT: An Object-Centric Two-Layer Control Architecture for Heavy-Payload Multi-Robot Transportation — 2611.32502
- [2.7] Xtream: An Explicit Metric State for Large-Scale Streaming Reconstruction — 2611.31757
- [2.4] DisSparse: Pipelined Top-$p$ Sparse Attention for Long-Context LLM Serving — 2611.28522
- [2.4] Graph2Scene: Relation-Aware Text-to-Image Generation with Graph-Guided Diffusion Model — 2611.30964
- [2.1] Visual-State Graph Memory for Streaming Video Understanding — 2611.32369
- [2.0] ProManO: Beyond Sim(3) for Metric Upgrade of Feed-Forward Geometry with Visual-Inertial Anchors — 2611.34480
- [2.0] GravHMR: Coupling SLAM and Human Mesh Recovery in a Shared Gravity Frame — 2611.29614
- [2.0] Reference-Model-Guided Distributed MPC for UAV Swarm Formation Flying Under Switching Directed Graphs — 2611.34540
- [2.0] Anytime-Valid Sequential Verification for Sensing-Efficient Robot Navigation under Perception Uncertainty — 2611.34764
- [2.0] Inject, Encode, Navigate: Feature-Wise Time Injection for Rectified Flow with Bidirectional Feature Encoding — 2611.27179
- [1.8] RoomTokens: Masked Diffusion over Structured Tokens for Indoor Scene Synthesis — 2611.30219
- [1.2] Off the Driven Path: Transferable Road Understanding in Driving VLAs — 2611.33878
- [1.2] Collaborative Language Models for Semantic IoT Data Processing: Validation through Zero-Shot Human Activity Recognition — 2611.33411
- [1.2] CineAct: Interaction-State Agents for Playable, Branching Film Generation — 2611.30613
- [1.2] Gaze Graphs: A Scene-Level Representation of Visual Attention in the Operating Room — 2611.28901
- [1.0] View Management with Gaussian Placement and Opacity Regularization for Online 3DGS — 2611.32025
- [1.0] Geometric Acceleration Obstacles: Physical Boundary Structure and Affine Safety Certificates — 2611.34586
- [1.0] Learning When a Robot Should Ask For Help: Adaptive Intervention Requests in Human-Robot Teaming — 2611.31925
- [0.9] Beyond Logits: Coherent Hallucination Mitigation via Attention Contrastive Decoding — 2611.34207
- [0.9] From Safety-Driven Redundancy to Value-Driven Architecture: An ODD-Based Rationalization Framework for Level 4 Autonomous Vehicles — 2611.32960
- [0.9] Star Panoptic Quality: Selectively Evaluating Split and Merged Instances — 2611.27913
- [0.6] $μ$-Bench: Benchmarking Multi-User Task Completion in Shared Interaction Voice Agents — 2611.34920
- [0.6] WaXup: Weight Averaging of Experts as Data Augmentation for Robust Introspection — 2611.27353
- [0.3] WorldExpand: Building Coherent 3D Worlds via Sparse Joint Panoramic Expansion — 2611.34810
- [0.3] Marginal-Cost Clustering for Courier Dispatch: A Parallel Decomposition for Pickup and Delivery with Time Windows and Fleet Sizing — 2611.31085
- [0.3] KGLP-Net: Kalman-Reliable Global--Local Learning With Group Fisher Pruning for Hyperspectral Image Classification — 2611.29944
- [0.3] Are Web Agents Still Detectable? Stress-Testing Bot Defenses with Coordinated Evasion — 2611.31962
- [0.0] Tissot indicatrix for location encoders: Characterizing local distortion in learned geographic embeddings — 2611.29249
- [0.0] Semantic State Reading for Joint Image-Semantic Diffusion Transformers — 2611.34279
- [0.0] What Is Redundant at High Resolution? Efficient Attention and Feed-Forward Design for All-in-One Image Restoration — 2611.33636
- [0.0] Geo-SMILE: Statistical Model-Agnostic Interpretability with Local Explanations for Geospatial Machine Learning — 2611.31731
- [0.0] Design of a Compact Cable-driven 4-DoF Salamander Robotic Limb with Large Range of Motion and High Load Capacity — 2611.30026
- [0.0] Ref2Light: From One Image to Interactive Glasses-Free 3D Characters — 2611.29678
- [0.0] SuperFine3D: Efficient Global-Local Recursive Refinement for Extremely Detailed 3D Geometry Generation — 2611.29630
- [0.0] Fuzzy e-Means: Fuzzy c-Means on Large Data with Moving-Average Mini-Batch Updates — 2611.29241
- [0.0] AlignHand: Multi-View Hand Reconstruction from a Frozen Monocular Prior — 2611.28979
