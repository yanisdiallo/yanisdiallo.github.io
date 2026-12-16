---
layout: page
title: "Projects"
permalink: /projects/
---

<div class="projects-content">
    <div class="projects-intro">
        <p>Experiments in humanoid balance and robot manipulation, followed by selected projects from Cranfield University and ECAM Lyon.</p>
        <nav class="project-jump-links" aria-label="On this page">
            <a href="#g1-balance">G1 humanoid</a>
            <a href="#hit-zip">HIT ZIP · UR10e</a>
            <a href="#locobot">LoCoBot · Isaac Lab</a>
            <a href="#nav-yolo">NAV-YOLO</a>
            <a href="#robot-arm-control">Robot arm control</a>
            <a href="#smart-hangar">Smart Hangar</a>
            <a href="#opencv-metrology">OpenCV measurement</a>
            <a href="#robot-localisation-planning">Localisation &amp; planning</a>
            <a href="#robot-failure-classification">Failure classification</a>
            <a href="#abb-engine-assembly">ABB assembly</a>
            <a href="#abb-deburring">ABB deburring</a>
            <a href="#cooken">Cooken</a>
            <a href="#robotic-musician">Robotic musician</a>
            <a href="#poppy-stereo-vision">Stereo vision</a>
            <a href="#turtlebot">TurtleBot</a>
            <a href="#wind-turbine">Wind turbine</a>
            <a href="#weather-station">Weather station</a>
            <a href="#bottle-rocket">Bottle rocket</a>
        </nav>
        <p class="project-gallery-hint">Select an image to view it at full size.</p>
    </div>

    <article class="portfolio-project" id="g1-balance" aria-labelledby="g1-title">
        <p class="project-kicker">Personal project · In progress · 2026</p>
        <h2 id="g1-title">Training the Unitree G1 to shift its weight before a kick</h2>
        <div class="project-tools"><span>MuJoCo Playground</span><span>JAX</span><span>Brax</span><span>PPO</span></div>
        <p>My goal is to teach a simulated G1 to kick a football. The first challenge is to transfer its weight onto the supporting leg. At the start of each episode, a random command tells the same policy which foot to lift.</p>
        <p>I designed a reward that encourages foot clearance up to 15 cm and penalises loss of support, torso tilt and horizontal drift. I train the policy in 256 parallel environments.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <video controls muted playsinline preload="metadata" width="640" height="480" style="display:block;width:100%;height:auto;border-radius:var(--radius-md)" aria-label="Simulated G1 shifting its weight and lifting one foot" poster="{{ '/assets/images/projects/g1-balance.jpg' | relative_url }}" src="{{ '/assets/images/projects/g1-balance.mp4' | relative_url }}"></video>
                <figcaption>MuJoCo rollout. The G1 lifts one foot and sways as it adjusts its balance.</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/g1-return.svg' | relative_url }}" target="_blank" rel="noopener noreferrer">
                    <img src="{{ '/assets/images/projects/g1-return.svg' | relative_url }}" alt="Mean return rose from −2.10 to 4.43 in 10.49 million additional environment steps." decoding="async">
                </a>
                <figcaption>One continued training run. Return measures the combined reward, including posture and foot contact.</figcaption>
            </figure>
        </div>
        <p>Mean return rose from −2.10 to 4.43 over 10.49 million additional steps. The next test is to measure how often the G1 holds the requested foot off the ground for three seconds without losing support, separately for each side.</p>
    </article>

    <article class="portfolio-project" id="hit-zip" aria-labelledby="hit-title">
        <p class="project-kicker">HIT ZIP · In progress · 2026</p>
        <h2 id="hit-title">Reconstructing a UR10e workstation for motion planning</h2>
        <div class="project-tools"><span>ROS 2</span><span>Gazebo</span><span>MoveIt 2</span><span>RViz</span><span>Blender</span><span>RTDE</span></div>
        <p>I combined physical measurements and a 3D scan captured with KIRI to model the HIT workstation in Blender. Overlaying the model on a photograph helped me check how the simulated workspace lined up with the real bench.</p>
        <div class="project-gallery project-gallery-station">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/scan_kiri.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer">
                    <img src="{{ '/assets/images/projects/scan_kiri.jpg' | relative_url }}" alt="Front, side and overhead views of the scanned UR10e workstation" loading="lazy" decoding="async">
                </a>
                <figcaption>Three views of the workstation from the KIRI scan.</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/superposition_photo.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer">
                    <img src="{{ '/assets/images/projects/superposition_photo.jpg' | relative_url }}" alt="Station geometry overlaid on a photograph of the physical workstation" decoding="async">
                </a>
                <figcaption>Checking the model against the physical station.</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/moveit_station.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer">
                    <img src="{{ '/assets/images/projects/moveit_station.jpg' | relative_url }}" alt="UR10e trajectory visualised in RViz with the workstation model" decoding="async">
                </a>
                <figcaption>A MoveIt motion plan for the UR10e with an OnRobot RG6 gripper.</figcaption>
            </figure>
        </div>
        <p>I use Gazebo to test motions in simulation. A separate read-only RTDE connection lets RViz mirror the physical arm’s joint positions. The gripper state is simulated, and task automation is still in development.</p>
    </article>

    <article class="portfolio-project" id="locobot" aria-labelledby="locobot-title">
        <p class="project-kicker">Mobile manipulation · 2025</p>
        <h2 id="locobot-title">Building parallel environments for book pickup with LoCoBot</h2>
        <div class="project-tools"><span>Isaac Sim</span><span>Isaac Lab</span><span>PPO</span><span>skrl</span><span>OpenVLA</span></div>
        <p>I built an Isaac Lab task in which a LoCoBot WX250s had to pick up a book from the floor and place it on a shelf. I designed rewards for reaching, grasping, lifting and placing the book.</p>
        <p>When I first ran several scenes together, robots spawned on top of one another. I fixed the overlap by positioning each robot, book and shelf relative to its own environment’s origin.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/locobot-isaac.webp' | relative_url }}" target="_blank" rel="noopener noreferrer">
                    <img src="{{ '/assets/images/projects/locobot-isaac.webp' | relative_url }}" alt="LoCoBot facing a low shelf with a book on the floor between them" width="1195" height="663" loading="lazy" decoding="async">
                </a>
                <figcaption>Isaac Sim screenshot from September 2025. A single book pickup scene.</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/locobot-parallel.webp' | relative_url }}" target="_blank" rel="noopener noreferrer">
                    <img src="{{ '/assets/images/projects/locobot-parallel.webp' | relative_url }}" alt="One central LoCoBot scene surrounded by six others in a ring" width="1600" height="1040" loading="lazy" decoding="async">
                </a>
                <figcaption>Blender reconstruction using the project’s 3D models. Six scenes surround a seventh at a radius of two metres.</figcaption>
            </figure>
        </div>
        <p>I ran PPO across 256 parallel environments on the university cluster and tracked grasping, lifting and placement separately. The main unresolved issue was early episode termination.</p>
        <details class="project-details">
            <summary>What the PPO and OpenVLA trials revealed</summary>
            <p>In the final PPO run, episodes lasted one step on average and the robot recorded no successful grasps. The training losses became non-finite at step 1,400.</p>
            <p>I also tested OpenVLA-7B on the same task. The camera pipeline fell back to a synthetic image, and fine-tuning stopped at the fourth episode because the model predictions and target labels had different lengths.</p>
        </details>
    </article>

    <article class="portfolio-project" id="nav-yolo" aria-labelledby="nav-yolo-title">
        <p class="project-kicker">MSc thesis · Cranfield University · 2023</p>
        <h2 id="nav-yolo-title">NAV-YOLO: Hybrid Navigation for Obstacle Avoidance</h2>
        <div class="project-tools" aria-label="Project technologies and areas">
            <span>ROS</span><span>Gazebo</span><span>TurtleBot3</span><span>YOLOv7</span><span>RRT</span><span>DWA</span>
        </div>
        <p>Combined YOLOv7 object detection, RRT global planning and DWA local planning to investigate obstacle avoidance for a TurtleBot3 in static and dynamic environments.</p>
        <p>Integrated visual detections into the ROS navigation pipeline by converting bounding-box information into laser-scan data.</p>
        <p>Built Gazebo scenarios and compared navigation approaches using completion time, travelled distance and collisions.</p>
        <p>Demonstrated initial operation on a physical TurtleBot3; the comparative evaluation focused on simulation after hardware issues interrupted further testing.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/nav-yolo-navigation.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Object detection integrated with navigation in simulation at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/nav-yolo-navigation.jpg' | relative_url }}" alt="YOLOv7 detections and the RRT navigation path displayed in RViz" width="1298" height="743" loading="lazy" decoding="async">
                </a>
                <figcaption>Object detection integrated with navigation in simulation</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/nav-yolo-real-robot.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Initial integration on a physical TurtleBot3 in the laboratory at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/nav-yolo-real-robot.jpg' | relative_url }}" alt="YOLO detections in a real laboratory alongside the TurtleBot navigation map in RViz" width="1371" height="658" loading="lazy" decoding="async">
                </a>
                <figcaption>Initial integration on a physical TurtleBot3 in the laboratory</figcaption>
            </figure>
        </div>
    </article>

    <article class="portfolio-project" id="robot-arm-control" aria-labelledby="robot-arm-control-title">
        <p class="project-kicker">Robotics Control · Cranfield University · August 2023 · Individual project</p>
        <h2 id="robot-arm-control-title">Robot Arm Kinematics &amp; PID Control</h2>
        <div class="project-tools" aria-label="Project technologies and areas">
            <span>MATLAB</span><span>Simulink</span><span>Simscape</span><span>PID control</span><span>Kinematics</span><span>Jacobian analysis</span>
        </div>
        <p>Modelled a three-degree-of-freedom robot arm and developed a simulation-based control system in MATLAB and Simulink. The study connected manipulator kinematics with trajectory generation and joint feedback control.</p>
        <p>Derived Denavit–Hartenberg parameters, forward and inverse kinematics, Jacobians and joint velocities, and examined manipulator singularities. Extended the kinematic analysis to a six-degree-of-freedom manipulator.</p>
        <p>Built the three-joint arm using Simscape and Robotics System Toolbox. The controller links a trapezoidal velocity trajectory, pose transformations, inverse kinematics, joint-level PID feedback and forward kinematics.</p>
        <p>Evaluated the simulated second-joint response to a reference command. The response approached the target over roughly nine seconds, highlighting the need for further tuning for faster tracking.</p>
        <div class="project-gallery">
            <figure class="project-figure" style="grid-column: 1 / -1;">
                <a class="project-image-link project-image-link-wide" href="{{ '/assets/images/projects/robot-arm-simscape.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View the Simscape robot arm model at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/robot-arm-simscape.png' | relative_url }}" alt="Three-joint robot arm model displayed in the MATLAB Simulink Simscape viewer" width="889" height="472" loading="lazy" decoding="async">
                </a>
                <figcaption>Figure 6 — Three-joint robot arm model in Simscape</figcaption>
            </figure>
            <figure class="project-figure" style="grid-column: 1 / -1;">
                <a class="project-image-link project-image-link-wide" href="{{ '/assets/images/projects/robot-arm-controller.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Figure 7 — Simulink controller block diagram at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/robot-arm-controller.png' | relative_url }}" alt="Simulink controller block diagram connecting trajectory generation, inverse kinematics, PID feedback and the robot model" width="1798" height="399" loading="lazy" decoding="async">
                </a>
                <figcaption>Figure 7 — Simulink controller block diagram</figcaption>
            </figure>
            <figure class="project-figure" style="grid-column: 1 / -1;">
                <a class="project-image-link project-image-link-wide" href="{{ '/assets/images/projects/robot-arm-joint-response-original.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Figure 8 — Second-joint response under feedback control at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/robot-arm-joint-response-original.png' | relative_url }}" alt="Simulated second-joint response approaching its reference command over time" width="1919" height="936" loading="lazy" decoding="async">
                </a>
                <figcaption>Figure 8 — Second-joint response under feedback control</figcaption>
            </figure>
        </div>
    </article>

    <article class="portfolio-project" id="smart-hangar" aria-labelledby="smart-hangar-title">
        <p class="project-kicker">Group research project · Cranfield University · 2023</p>
        <h2 id="smart-hangar-title">Smart Hangar: Mobile Robot Localisation</h2>
        <div class="project-tools" aria-label="Project technologies and areas">
            <span>ROS</span><span>Sensor fusion</span><span>EKF</span><span>UWB</span><span>LiDAR</span><span>C++</span>
        </div>
        <p>Contributed to a multi-sensor localisation system for a TurtleBot3 operating in the feature-sparse DARTeC aircraft hangar. The team investigated fusion of wheel odometry, IMU, LiDAR and UWB measurements.</p>
        <p>Configured the TurtleBot3 and contributed to local and global EKF integration using the ROS robot_localization package.</p>
        <p>Measured hangar waypoints, added a ground-truth plugin to the robot URDF and contributed to simulation and physical testing.</p>
        <p>Developed a C++ LiDAR-based obstacle-avoidance simulation and contributed to the project report and presentation.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/smart-hangar-simulation.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View DARTeC hangar model used for simulation at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/smart-hangar-simulation.jpg' | relative_url }}" alt="Gazebo model of the DARTeC hangar and aircraft" width="661" height="365" loading="lazy" decoding="async">
                </a>
                <figcaption>DARTeC hangar model used for simulation</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/smart-hangar-turtlebot.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Physical testing highlighted the challenges of the hangar floor at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/smart-hangar-turtlebot.jpg' | relative_url }}" alt="TurtleBot3 negotiating an uneven section of the hangar floor" width="817" height="547" loading="lazy" decoding="async">
                </a>
                <figcaption>Physical testing highlighted the challenges of the hangar floor</figcaption>
            </figure>
        </div>
    </article>

    <article class="portfolio-project" id="opencv-metrology" aria-labelledby="opencv-metrology-title">
        <p class="project-kicker">Machine Vision for Robotics · Cranfield University · 2023</p>
        <h2 id="opencv-metrology-title">Real-Time Object Measurement with OpenCV</h2>
        <div class="project-tools" aria-label="Project technologies and areas">
            <span>C++</span><span>OpenCV</span><span>Computer vision</span><span>Metrology</span>
        </div>
        <p>Built a C++ camera-based measurement system that estimates object dimensions using a reference object to establish the pixel-to-distance scale.</p>
        <p>Combined Gaussian smoothing, Canny edge detection, dilation and contour extraction to identify objects and their shapes.</p>
        <p>Used a known-size reference object for measurement calibration.</p>
        <p>Evaluated measurements at several camera heights and analysed errors and detection limitations.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/opencv-object-measurement.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Reference-based measurement of coin radii at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/opencv-object-measurement.jpg' | relative_url }}" alt="OpenCV contours and radius measurements overlaid on two coins" width="698" height="477" loading="lazy" decoding="async">
                </a>
                <figcaption>Reference-based measurement of coin radii</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/opencv-multiple-objects-original.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Simultaneous shape detection and measurement of multiple objects at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/opencv-multiple-objects-original.png' | relative_url }}" alt="OpenCV detection and dimension overlays on a rectangular card and two coins" width="799" height="594" loading="lazy" decoding="async">
                </a>
                <figcaption>Simultaneous shape detection and measurement of multiple objects</figcaption>
            </figure>
        </div>
    </article>

    <article class="portfolio-project" id="robot-localisation-planning" aria-labelledby="robot-localisation-planning-title">
        <p class="project-kicker">Autonomy in Robotic Systems · Cranfield University · 2023</p>
        <h2 id="robot-localisation-planning-title">Robot Localisation and Path Planning</h2>
        <div class="project-tools" aria-label="Project technologies and areas">
            <span>Extended Kalman Filter (EKF)</span><span>Localisation</span><span>LiDAR</span><span>Dubins paths</span><span>RRT</span>
        </div>
        <p>Implemented and studied estimation and planning methods for autonomous robots, from landmark-based localisation to geometric and sampling-based paths.</p>
        <p>Implemented an Extended Kalman Filter using robot motion and LiDAR range/bearing measurements to six known landmarks.</p>
        <p>Constructed Dubins paths between specified poses.</p>
        <p>Completed an RRT exercise to generate routes around obstacles and visualised the resulting paths.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/rrt-path-planning.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Sampling-based path planning with RRT at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/rrt-path-planning.jpg' | relative_url }}" alt="RRT exploration tree with the resulting path highlighted" width="700" height="525" loading="lazy" decoding="async">
                </a>
                <figcaption>Sampling-based path planning with RRT</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/ekf-corrected-trajectories.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Extended Kalman Filter (EKF): comparison of six landmark-based trajectory corrections at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/ekf-corrected-trajectories.jpg' | relative_url }}" alt="Six robot trajectories corrected by the Extended Kalman Filter using individual reference landmarks" width="700" height="525" loading="lazy" decoding="async">
                </a>
                <figcaption>Extended Kalman Filter (EKF): comparison of six landmark-based trajectory corrections</figcaption>
            </figure>
        </div>
    </article>

    <article class="portfolio-project" id="robot-failure-classification" aria-labelledby="robot-failure-classification-title">
        <p class="project-kicker">AI and Machine Learning for Robotics · Cranfield University · 2022</p>
        <h2 id="robot-failure-classification-title">Robot Failure Classification from Force and Torque</h2>
        <div class="project-tools" aria-label="Project technologies and areas">
            <span>Machine learning</span><span>Classification</span><span>Data analysis</span><span>Robot manipulation</span>
        </div>
        <p>Compared supervised learning approaches on five datasets describing robot manipulation outcomes through force and torque measurements.</p>
        <p>Prepared and explored labelled data for grasping, transfer, release and motion tasks.</p>
        <p>Compared classifiers including decision trees, random forests, support vector machines and k-nearest neighbours.</p>
        <p>Examined confusion matrices and classification reports, then explored model tuning and dimensionality reduction.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/robot-failure-learning-curves.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Training and validation curves used to assess model behaviour at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/robot-failure-learning-curves.jpg' | relative_url }}" alt="Training and validation score curves from the robot failure classification study" width="637" height="434" loading="lazy" decoding="async">
                </a>
                <figcaption>Training and validation curves used to assess model behaviour</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/robot-failure-tx-distribution.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Torque Tx distribution: Normal vs Failure at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/robot-failure-tx-distribution.png' | relative_url }}" alt="Density distributions of torque Tx for normal operation and robot failures" width="576" height="432" loading="lazy" decoding="async">
                </a>
                <figcaption>Torque Tx distribution: Normal vs Failure</figcaption>
            </figure>
        </div>
    </article>

    <article class="portfolio-project" id="abb-engine-assembly" aria-labelledby="abb-engine-assembly-title">
        <p class="project-kicker">Fundamentals of Robotics · Cranfield University · 2022 · Group project</p>
        <h2 id="abb-engine-assembly-title">Aircraft Engine Casing Assembly with ABB RobotStudio</h2>
        <div class="project-tools" aria-label="Project technologies and areas">
            <span>ABB RobotStudio</span><span>IRB 4600</span><span>Gripper design</span><span>CAD</span><span>Robotic assembly</span>
        </div>
        <p>Worked on a group concept for assembling the upper and lower sections of an aircraft engine casing using an ABB industrial robot. The study covered component geometry, handling requirements, gripper selection and the assembly-cell sequence.</p>
        <p>The proposed solution used an internally expanding pneumatic gripper with soft contact surfaces. CAD-based mass estimates informed the selection of an ABB IRB 4600 for handling the casing sections and tooling.</p>
        <p>The cell concept transfers the lower casing to a rotating platform, places the upper section above it and uses a proposed vision-assisted alignment step to prepare the holes for fastening. The RobotStudio station below shows an early assembly setup.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/abb-engine-assembly.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Early RobotStudio assembly-cell setup at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/abb-engine-assembly.jpg' | relative_url }}" alt="RobotStudio station preview showing an ABB robot beside an engine casing and tooling" width="400" height="300" loading="lazy" decoding="async">
                </a>
                <figcaption>Early RobotStudio assembly-cell setup</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/abb-engine-casing-reference.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Target engine casing assembly supplied in the Cranfield coursework brief at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/abb-engine-casing-reference.jpg' | relative_url }}" alt="Reference CAD model showing the upper and lower aircraft engine casing joined at a bolted flange" width="926" height="794" loading="lazy" decoding="async">
                </a>
                <figcaption>Target engine casing assembly supplied in the Cranfield coursework brief</figcaption>
            </figure>
        </div>
    </article>

    <article class="portfolio-project" id="abb-deburring" aria-labelledby="abb-deburring-title">
        <p class="project-kicker">Robotics &amp; Automation · ECAM Lyon · May 2022 · Team of two</p>
        <h2 id="abb-deburring-title">Robotic Deburring Cell Design</h2>
        <div class="project-tools" aria-label="Project technologies and areas">
            <span>ABB RobotStudio</span><span>RAPID</span><span>Cell design</span><span>Feasibility study</span>
        </div>
        <p>Co-designed a robotic cell for deburring boat-engine propellers with Karl El Murr. Used ABB RobotStudio to explore the layout, robot selection and feasibility of automating the process.</p>
        <p>Selected an ABB IRB 4600 configuration against a combined tool-and-part load of 14 kg and a required reach of 2 m. Designed a cell occupying approximately 14 m², with conveyors, perimeter fencing and operator access.</p>
        <p>Prepared an equipment cost estimate and investigated robot paths in RAPID. Singularities prevented the complete simulation from running successfully, so cycle time, throughput and return on investment were not validated.</p>
        <div class="project-gallery">
            <figure class="project-figure" style="grid-column: 1 / -1;">
                <a class="project-image-link project-image-link-wide" href="{{ '/assets/images/projects/abb-deburring-cell.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Proposed propeller-deburring cell in RobotStudio at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/abb-deburring-cell.png' | relative_url }}" alt="RobotStudio model of an ABB robot between conveyors inside a fenced deburring cell" width="734" height="464" loading="lazy" decoding="async">
                </a>
                <figcaption>Proposed propeller-deburring cell in RobotStudio</figcaption>
            </figure>
        </div>
    </article>

    <article class="portfolio-project" id="cooken" aria-labelledby="cooken-title">
        <p class="project-kicker"><time datetime="2021-09">September 2021</time> – <time datetime="2022-05">May 2022</time> · Innovation project · Team of seven</p>
        <h2 id="cooken-title">Cooken: Cordless Heated Lunchbox</h2>
        <div class="project-tools" aria-label="Project areas">
            <span>Product design</span><span>CAD</span><span>PID control</span><span>ATmega328P</span><span>Multisim</span>
        </div>
        <p>Worked in a multidisciplinary team of seven at ECAM Lyon on Cooken, a battery-powered lunchbox concept designed to heat meals without a power socket. The team brought together robotics, energy, mechanical engineering and supply chain backgrounds.</p>
        <p>The project combined user-needs analysis, competitor research and product design with a business model and go-to-market strategy. Following technical feedback, the concept was refocused on portable heating. The proposal included CAD renders of the assembled product and its internal components.</p>
        <p><strong>My contribution:</strong> co-developed the heating-control electronics with Gautier Reynes: an ATmega328P-based PID controller concept, thermocouple feedback and a MOSFET switching stage for a 12 V heating pad. Investigated the power circuit in Multisim and assembled a physical prototype using an external supply during development.</p>
        <p>The technical note documents circuit simulation and hardware troubleshooting. The physical heating-control circuit was not yet functional at that stage, so stable closed-loop temperature regulation and battery-powered operation were not demonstrated.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/cooken-lunchbox.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View the Cooken lunchbox CAD render at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/cooken-lunchbox.jpg' | relative_url }}" alt="CAD render of the assembled Cooken lunchbox with its lid closed" width="1564" height="757" loading="lazy" decoding="async">
                </a>
                <figcaption>Assembled lunchbox concept</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/cooken-exploded-view.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View the Cooken lunchbox exploded view at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/cooken-exploded-view.jpg' | relative_url }}" alt="Exploded CAD view showing the Cooken lunchbox lid, food container, heating and electronics layers, battery pack and outer casing" width="626" height="693" loading="lazy" decoding="async">
                </a>
                <figcaption>Exploded view of the product components</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/cooken-heater-simulation-original.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Heating power-stage simulation at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/cooken-heater-simulation-original.png' | relative_url }}" alt="Multisim heating power-stage simulation with the switching waveform and circuit measurements" width="1394" height="676" loading="lazy" decoding="async">
                </a>
                <figcaption>Heating power-stage simulation and switching waveform</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/cooken-electronics-prototype-original.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Electronics prototype during troubleshooting at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/cooken-electronics-prototype-original.jpg' | relative_url }}" alt="Assembled Cooken electronic circuit connected to an external power supply" width="805" height="604" loading="lazy" decoding="async">
                </a>
                <figcaption>Electronics prototype during troubleshooting</figcaption>
            </figure>
        </div>
    </article>

    <article class="portfolio-project" id="robotic-musician" aria-labelledby="robotic-musician-title">
        <p class="project-kicker">IT &amp; Robotics Labs · ECAM Lyon · Spring 2022 · Team of seven</p>
        <h2 id="robotic-musician-title">Robotic Musician: Poppy Ergo Jr</h2>
        <div class="project-tools" aria-label="Project technologies and areas">
            <span>C++</span><span>Dynamixel SDK</span><span>Poppy Ergo Jr</span><span>MIDI</span><span>ESP32</span><span>Velostat</span>
        </div>
        <p>Contributed to a robotic musician prototype combining a Poppy Ergo Jr arm, a custom 12-key pressure-sensitive keyboard and a MIDI sound-generation pipeline.</p>
        <p><strong>My contribution:</strong> worked with Karl El Murr and Thomas Olive on robot programming in C++ using the Dynamixel SDK. Recorded and replayed joint positions, decomposed downward motion into smaller steps to adjust speed, and used joint-torque feedback with a position condition to trigger retraction after contact.</p>
        <p>The team assembled and wired the Velostat keyboard and tested an initial MIDI interface. Robot positioning and contact motions were demonstrated; reliable key detection and full integration of melody playback remained under development in the available report.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/poppy-musician-prototype.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Robot and custom keyboard prototype at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/poppy-musician-prototype.jpg' | relative_url }}" alt="Poppy Ergo Jr and the wired pressure-sensitive keyboard on a laboratory desk" width="1600" height="734" loading="lazy" decoding="async">
                </a>
                <figcaption>Robot and custom keyboard prototype</figcaption>
            </figure>
            <figure class="project-figure" style="grid-column: 1 / -1;">
                <a class="project-image-link project-image-link-wide" href="{{ '/assets/images/projects/poppy-musician-system.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View MIDI, robot motion and sound-generation architecture at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/poppy-musician-system.png' | relative_url }}" alt="System diagram linking a MIDI melody to robot movements, pressure sensors, ESP32 and audio synthesis" width="1355" height="481" loading="lazy" decoding="async">
                </a>
                <figcaption>MIDI, robot motion and sound-generation architecture</figcaption>
            </figure>
        </div>
    </article>

    <article class="portfolio-project" id="poppy-stereo-vision" aria-labelledby="poppy-stereo-vision-title">
        <p class="project-kicker">Advanced Robotics · ECAM Lyon · Semester 1, 2021–2022 · Team of four</p>
        <h2 id="poppy-stereo-vision-title">Stereo Vision for Robotic Manipulation</h2>
        <div class="project-tools" aria-label="Project technologies and areas">
            <span>OpenCV</span><span>C++</span><span>ROS</span><span>Stereo calibration</span><span>CAD</span>
        </div>
        <p>Worked with Timothé Petitjean, Thomas Olive and Ulysse Henriot on stereo perception for a Poppy Ergo Jr, with the longer-term aim of locating and manipulating tic-tac-toe pieces.</p>
        <p>The team calibrated two webcams using approximately 20 paired chessboard images, saved the calibration parameters and applied image rectification with OpenCV. Obtained a live disparity map from the two camera streams.</p>
        <p>Combined perception work with ROS and Dynamixel exploration and designed an adjustable camera support in CAD. The demonstrated outcome was the stereo-calibration and disparity pipeline; robot-frame integration and autonomous game play were not completed.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/poppy-stereo-calibration.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Stereo-camera calibration using a chessboard at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/poppy-stereo-calibration.png' | relative_url }}" alt="Chessboard corners detected in paired webcam images during stereo calibration" width="1074" height="343" loading="lazy" decoding="async">
                </a>
                <figcaption>Stereo-camera calibration using a chessboard</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/poppy-stereo-disparity.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Live stereo disparity result at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/poppy-stereo-disparity.png' | relative_url }}" alt="Left and right webcam views of a hand beside the computed disparity map" width="866" height="495" loading="lazy" decoding="async">
                </a>
                <figcaption>Live stereo disparity result</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/poppy-camera-support.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View Adjustable camera-support design at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/poppy-camera-support.png' | relative_url }}" alt="CAD model of an adjustable support holding two cameras above the robot workspace" width="657" height="635" loading="lazy" decoding="async">
                </a>
                <figcaption>Adjustable camera-support design</figcaption>
            </figure>
        </div>
    </article>

    <article class="portfolio-project" id="turtlebot" aria-labelledby="turtlebot-title">
        <p class="project-kicker"><time datetime="2021">2021</time> · Robotics · Individual project</p>
        <h2 id="turtlebot-title">TurtleBot Mapping &amp; Obstacle Avoidance</h2>
        <div class="project-tools" aria-label="Tools used">
            <span>ROS</span><span>TurtleBot</span><span>catkin</span>
        </div>
        <p><strong>My contribution:</strong> set up the ROS environment and TurtleBot, and created a package in a catkin workspace. Programmed the robot to map its surroundings while avoiding obstacles, turning by a random angle when an object was detected in its path.</p>
        <p><strong>Result:</strong> the project produced a map of the explored environment, shown alongside the original test environment below.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/turtlebot-environment-original.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View the TurtleBot test environment at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/turtlebot-environment-original.png' | relative_url }}" alt="Simulated indoor environment used for the TurtleBot mapping project" width="850" height="699" loading="lazy" decoding="async">
                </a>
                <figcaption>Environment to be mapped</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/turtlebot-map-original.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View the resulting TurtleBot map at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/turtlebot-map-original.png' | relative_url }}" alt="Occupancy map produced during the TurtleBot exploration" width="1850" height="1055" loading="lazy" decoding="async">
                </a>
                <figcaption>Mapping result</figcaption>
            </figure>
        </div>
    </article>

    <article class="portfolio-project" id="wind-turbine" aria-labelledby="wind-turbine-title">
        <p class="project-kicker"><time datetime="2021">2021</time> · Mechanical design · Team of three</p>
        <h2 id="wind-turbine-title">Wind Turbine Design &amp; Blade Optimisation</h2>
        <div class="project-tools" aria-label="Tools used">
            <span>PTC Creo</span><span>GNU Octave</span><span>CAD</span>
        </div>
        <p>Created and assembled a wind turbine model in PTC Creo. Developed Octave code to calculate turbine parameters, including torque, power, blade chord and angle of attack, with and without wake rotation.</p>
        <p>Used the numerical results to redesign the blades and update their geometry.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/wind-turbine-initial-original.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View the initial wind turbine CAD model at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/wind-turbine-initial-original.png' | relative_url }}" alt="Initial three-bladed wind turbine assembly modelled in PTC Creo" width="764" height="651" loading="lazy" decoding="async">
                </a>
                <figcaption>Initial turbine design</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/wind-turbine-redesigned-original.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View the redesigned wind turbine blades at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/wind-turbine-redesigned-original.png' | relative_url }}" alt="Revised wind turbine blades with a narrower, tapered geometry" width="854" height="699" loading="lazy" decoding="async">
                </a>
                <figcaption>Blade redesign informed by the calculations</figcaption>
            </figure>
        </div>
        <details class="project-details">
            <summary>View the calculation plots</summary>
            <figure class="project-figure">
                <a class="project-image-link project-image-link-wide" href="{{ '/assets/images/projects/wind-turbine-calculations-original.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View the Octave calculation plots at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/wind-turbine-calculations-original.png' | relative_url }}" alt="Octave workspace and plots from the wind turbine parameter calculations" width="1922" height="988" loading="lazy" decoding="async">
                </a>
                <figcaption>Numerical results used in the blade design process</figcaption>
            </figure>
        </details>
    </article>

    <article class="portfolio-project" id="weather-station" aria-labelledby="weather-station-title">
        <p class="project-kicker"><time datetime="2020">2020</time> · Embedded systems · Team of three</p>
        <h2 id="weather-station-title">Weather Station: Wind Speed &amp; Direction</h2>
        <div class="project-tools" aria-label="Tools used">
            <span>Arduino</span><span>PTC Creo</span><span>CAD</span>
        </div>
        <p>Worked in a team of three on the weather station components and assembly in PTC Creo, including the wind-direction connector, and on Arduino code to measure wind speed and direction.</p>
        <p><strong>Result:</strong> the measurement code was tested on a physical weather station, connecting the mechanical design work with embedded sensing.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/weather-station-assembly-original.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View the weather station assembly at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/weather-station-assembly-original.png' | relative_url }}" alt="Weather station CAD assembly with a wind vane and a cup anemometer" width="923" height="564" loading="lazy" decoding="async">
                </a>
                <figcaption>Complete weather station assembly</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/weather-station-drawing-original.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View the wind-direction connector drawing at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/weather-station-drawing-original.png' | relative_url }}" alt="Technical drawing showing the wind-direction connector in several views" width="937" height="685" loading="lazy" decoding="async">
                </a>
                <figcaption>Wind-direction connector drawing</figcaption>
            </figure>
        </div>
    </article>

    <article class="portfolio-project" id="bottle-rocket" aria-labelledby="bottle-rocket-title">
        <p class="project-kicker"><time datetime="2020">2020</time> · Modelling &amp; simulation · Team of three</p>
        <h2 id="bottle-rocket-title">Bottle Rocket: Design &amp; Aerodynamic Simulation</h2>
        <div class="project-tools" aria-label="Tools used">
            <span>PTC Creo</span><span>Arduino</span><span>ANSYS</span>
        </div>
        <p>Modelled a bottle rocket in PTC Creo and calculated launch parameters for a target range of 15 metres. Wrote Arduino code using two switches to record the rocket's passage times and estimate its speed.</p>
        <p>Simulated airflow around the rocket in ANSYS to study its aerodynamic behaviour. The planned launch tests could not take place because of the COVID-19 pandemic.</p>
        <div class="project-gallery">
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/bottle-rocket-cad-original.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View the bottle rocket CAD model at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/bottle-rocket-cad-original.png' | relative_url }}" alt="Bottle rocket CAD model with a nose cone and fins" width="783" height="355" loading="lazy" decoding="async">
                </a>
                <figcaption>Bottle rocket model in PTC Creo</figcaption>
            </figure>
            <figure class="project-figure">
                <a class="project-image-link" href="{{ '/assets/images/projects/bottle-rocket-airflow-original.png' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View the rocket airflow simulation at full size (opens in a new tab)">
                    <img src="{{ '/assets/images/projects/bottle-rocket-airflow-original.png' | relative_url }}" alt="ANSYS airflow pathlines around the rocket, coloured by velocity magnitude" width="1063" height="423" loading="lazy" decoding="async">
                </a>
                <figcaption>Airflow simulation in ANSYS</figcaption>
            </figure>
        </div>
    </article>
</div>
