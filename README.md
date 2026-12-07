<h1>
  <picture>
    <source media="(max-width: 600px)" srcset="assets/shumit-roy-mobile.png">
    <img src="assets/shumit-roy.png" alt="Shumit Roy, robotics, computer vision and applied AI in Ingolstadt. The chart shows capture timing from a simulated drone flight.">
  </picture>
</h1>

[Research](#research) · [Selected projects](#selected-projects) · [Publication](#publication) · [Experience](#experience) · [LinkedIn](https://www.linkedin.com/in/shumitroy/)

I’m an M.Eng. student in **AI Engineering of Autonomous Systems** at Technische Hochschule Ingolstadt, Germany. I build simulation tools for visual navigation and write perception algorithms in Python and C++. My current work follows a drone camera frame from the simulator’s capture request to the pose a researcher will use to evaluate a navigation estimate.

## Research

### Synchronized camera data for drone navigation without GNSS

My master’s thesis uses **Unreal Engine 5.7 and Colosseum** to build a dataset for visual navigation when satellite positioning is unavailable. For each capture, I record an RGB image, a depth map, a segmentation mask and the simulated drone pose. The pose provides a reference trajectory. Depth and segmentation let me inspect what the camera saw at each point along it.

![Frame 40 of a simulated flight. Three panels show the same scene in RGB, relative depth and segmentation. Grey depth pixels are invalid, and the mask contains label IDs 111 and 172.](assets/drone-frame-40.png)

*Frame 40 from the moving test. Each source image is 1024 × 1024 pixels. The depth view uses a logarithmic display scale. The mask colours distinguish the two stored label IDs.*

In **one four-second moving test**, the recorder produced **80 complete frame groups at 19.93 Hz**. The median spread between the three CPU capture submissions was **0.170 ms**, with a maximum of **0.243 ms**. I checked the frame sequence, capture times and file writes, then checked that image content changed as the vehicle moved. The chart above shows all 80 timing measurements from that run.

My earlier work at AImotion Bavaria used AirSim and Unreal Engine to set up repeatable flights and camera capture. [Public AirSim prototype](https://github.com/Shumitroy/AImotion_AirSim_Project)

## Selected projects

### Faster LeNet inference in C++17

I implemented the tensor operations and layers needed to run LeNet on MNIST and Fashion-MNIST. I kept a direct convolution as the baseline, then used **im2col** to lay out image patches for matrix multiplication. I timed both implementations on each dataset.

| Dataset | Mean runtime, direct → im2col | Speedup | Accuracy |
| --- | ---: | ---: | ---: |
| MNIST | 6.89 s → 2.61 s | **2.64×** | 98.39% |
| Fashion-MNIST | 6.88 s → 2.57 s | **2.68×** | 84.50% |

[Framework and benchmark](https://github.com/Shumitroy/mini-cnn-framework) · [Optimized implementation](https://github.com/Shumitroy/mini-cnn-framework/tree/performance)

### Mobile robotics and state estimation

**From LiDAR scans to a map.** I wrote a ROS 2 controller that steers a simulated TurtleBot3 around obstacles using its laser scans. I mapped the Gazebo environment with Cartographer and inspected how live scan returns aligned with the saved occupancy grid in RViz. [Robot project](https://github.com/Shumitroy/ros2-autonomous-mobile-robot) · [Map in RViz](https://github.com/Shumitroy/ros2-autonomous-mobile-robot/blob/main/images/rviz.png)

**From IMU readings to orientation.** I compared accelerometer tilt, integrated gyroscope readings and a complementary filter using a 30-second IMU recording. Plotting the three estimates together made gyro drift and accelerometer noise visible. The repository also includes motion models and linear, extended and unscented Kalman filters. [Sensor fusion experiments](https://github.com/Shumitroy/Sensor-Data-Fusion)

### A Vision Transformer from scratch

I implemented patch embeddings, positional embeddings, multi-head self-attention and transformer encoder blocks in PyTorch for CIFAR-10. After **20 epochs**, the experiment reached **70.67% best validation accuracy** and **67.90% test accuracy**. The training curves show where the training and validation results diverged, and the confusion matrix breaks down errors by class. [Model and training code](https://github.com/Shumitroy/vit-cifar10-from-scratch) · [Confusion matrix](https://github.com/Shumitroy/vit-cifar10-from-scratch/blob/main/images/confusion_matrix.png)

### Reinforcement learning and applied AI

| Project | What I implemented |
| --- | --- |
| [Reinforcement learning environments](https://github.com/Shumitroy/RL_Projects) | A grid-world for tabular Q-learning and a continuous maze for a deep Q-network. I tracked rewards and Q-values to inspect how the policies learned. |
| [Healthcare FAQ assistant](https://github.com/Shumitroy/healthcare-ai-agent-langchain-projects) | A retrieval-based Streamlit app with local embeddings, FAISS and follow-up memory. When the closest FAQ passage falls below the similarity threshold, the app tells the user it lacks a supported answer. |
| [Documentation assistant](https://github.com/Shumitroy/documentation-assistant) | A LangChain and Groq app that turns code, transcripts and notes into documentation. A second model pass reviews clarity, completeness and factual accuracy. |

**Current audio project.** I’m training a CNN to classify environmental sounds on ESC-50. I use configuration files to define experiments, save model checkpoints, and compare training and validation curves across runs.

## Publication

**Ingestible Antenna at Inner-Wall of Capsule for Capsule Endoscopy**  
R. R. Hasan, R. Saraff, P. Dutta, **S. Roy**, A. Mosabbir and S. Nath. *10th International Conference on Electrical and Computer Engineering (ICECE)*, 2018, pp. 201–204.

For my bachelor’s research, I modelled a patch antenna fitted to the inside wall of an endoscopy capsule. In CST Microwave Studio, the capsule-wall model resonated at **405 MHz** with a simulated reflection coefficient (S₁₁) of approximately **−35.9 dB**. [Read the IEEE conference paper](https://doi.org/10.1109/ICECE.2018.8636757)

## Experience

**Student Assistant · Technische Hochschule Ingolstadt, Germany**  
*April 2025 – January 2026*  
I built Python workflows for preparing measurement data, validating results and generating reports. I documented integration issues and fixes so colleagues could reproduce the work.

**Service Engineer · DataPro Solutions Ltd., Dhaka, Bangladesh**  
*March 2018 – September 2022*  
I commissioned equipment at customer sites, diagnosed hardware and firmware faults, and carried out preventive maintenance. I kept service records linking each fault to the tests I ran and the corrective action taken.

## Education

| Degree | Institution | Period |
| --- | --- | --- |
| M.Eng. in AI Engineering of Autonomous Systems | Technische Hochschule Ingolstadt, Germany | March 2024 – present |
| B.Sc. in Electrical and Electronic Engineering | American International University-Bangladesh, Dhaka | 2014–2018 |

**Selected THI coursework** includes Machine Perception and Cognition, Sensor Networks Technologies and Sensor Data Fusion, Systems Engineering and Architecting for Edge Computing, Principles of Autonomy and Decision Making, and Automotive Communication Systems.

**Tools I use** include Python, C++17 and MATLAB for engineering work, PyTorch and OpenCV for perception, and ROS 2, Gazebo, RViz, Unreal Engine and Colosseum for simulation.

**Languages** · Bengali (native) · English (C1) · German (A2 certified)
