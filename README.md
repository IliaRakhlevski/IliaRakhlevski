![Ilia Rakhlevski — C/C++ Software Engineer](images/header.jpg)

# Hi, I'm Ilia 👋

With 20+ years of experience as a C/C++ software engineer, I focus on large-scale production desktop applications: complex data processing, multithreading, performance optimization and debugging in long-lived codebases. I also have a hardware/software background in embedded firmware for security sensors and industrial control systems. B.Sc. in Software Engineering and M.Sc. in Intelligent Systems (AI).

This profile collects my recent projects in C and modern C++ (C++11/17): software design, Linux systems programming and STM32/FreeRTOS firmware, along with machine learning in Python (signal processing and computer vision).

## Projects by Area

⭐ — [featured below with details](#user-content-featured-projects).

**Desktop Applications & Simulation**
- [PEMIC Interactive Computer Simulator](https://github.com/IliaRakhlevski/PEMIC-Simulator-CPP) ⭐ — **C++17** · Qt 6 simulator of PEMIC, a teaching von Neumann computer from Dr. Arie Pikaz's textbook: steps forward and back, answers why a register holds its value; portable core without dependencies in its own thread
- [PEMIC Computer Simulator](https://github.com/IliaRakhlevski/PEMIC-Simulator) — **C#** · B.Sc. final project (2009, revised 2026): WinForms simulator of PEMIC, a teaching von Neumann computer from Dr. Arie Pikaz's textbook: own assembler, bit-level ALU, interrupts; worker-thread execution, every micro-operation shown live
- [Tactical AI Simulation](https://github.com/IliaRakhlevski/TacticalAISimulation) ⭐ — **C++17** · tanks that learn tactics by playing thousands of fights: my own neural network written from scratch, Q-learning and classical algorithms in a Win32/GDI simulation
- [Tank Battle](https://github.com/IliaRakhlevski/TankBattle) — **C++17** · my DirectDraw game (2002–2003, rewritten 2026): Direct2D drawing of the original sprites, XAudio2 with generated sounds, fixed-step game loop; ten levels, enemy tanks on patrol routes, cannons; game rules covered by tests
- [Autonomous Road Merging Simulation](https://github.com/IliaRakhlevski/Simulation-of-Autonomous-Road-Merging) — **Python** · Pygame, FSM vehicle control, crashes cut from 45% to 6%

**C/C++ Design & Data Structures**
- [Sea Battle](https://github.com/IliaRakhlevski/Sea-Battle) ⭐ — **C++17** · game-rules library, Strategy and Observer design patterns, targeting strategies compared over 20,000 simulated games
- [Vending Machine](https://github.com/IliaRakhlevski/Vending-Machine) — **C++17** · coffee vending machine as a finite-state machine (State design pattern), every state transition covered by tests
- [Math Expression Evaluator](https://github.com/IliaRakhlevski/Math-Expression-Evaluator) — **C++17** · arithmetic expressions: conversion to Reverse Polish Notation (Shunting Yard), evaluation on a stack, an error code for every failure
- [Custom Memory Manager in C](https://github.com/IliaRakhlevski/Custom-Memory-Manager-in-C) — **C11** · fixed-pool allocator without malloc, detects double free, invalid pointers and corrupted block headers
- [LRU Cache in C](https://github.com/IliaRakhlevski/LRU-Cache-in-C) — **C11** · hash table + doubly linked list with O(1) get/put, consistent on allocation failure, 50,000 random operations checked against a reference model

**Embedded, Real-Time & Linux**
- [STM32 Road Impact Detector](https://github.com/IliaRakhlevski/STM32-Road-Impact-Detector) ⭐ — **C** · FreeRTOS on STM32, IMU + GNSS: road impacts with coordinates and GNSS time (PPS sync)
- [STM32 Peripheral Tester](https://github.com/IliaRakhlevski/STM32-Peripheral-Tester) ⭐ — **C** · FreeRTOS firmware testing UART, SPI, I²C, timer and ADC (via DAC loopback) with a Linux UDP host
- [Step and Servo Motors Control](https://github.com/IliaRakhlevski/Step-Servo-Motors-Control) — **C** · bare-metal ARM9: PWM, GPIO, interrupts and ADC programmed directly through registers; no vendor library, no OS
- [Parking System](https://github.com/IliaRakhlevski/Parking-System) ⭐ — **C, C++11** · distributed system: STM32, BeagleBone (Embedded Linux) and a multi-process Linux server, linked by I²C and TCP
- [City Emergency Dispatch](https://github.com/IliaRakhlevski/City-Emergency-Dispatch) ⭐ — **C** · FreeRTOS simulation of a city emergency dispatch system on Linux: UDP, priority queues, fault recovery

**Computer Vision & Deep Learning**
- [Detection of Violence Against Children in Videos](https://github.com/IliaRakhlevski/Detection-of-violence-against-children-in-videos) ⭐ — **Python** · M.Sc. final project, CNN + LSTM, staged dataset recorded with dolls
- [License Plates Recognition](https://github.com/IliaRakhlevski/License-Plates-Recognition) — **Python** · Faster R-CNN in PyTorch, self-annotated dataset
- [Traffic Signs Detection](https://github.com/IliaRakhlevski/Traffic-Signs-Detection) — **Python** · Mask R-CNN in Keras/TensorFlow, self-annotated polygon masks
- [One Piece Characters Classification](https://github.com/IliaRakhlevski/Classification-of-One-Piece-characters-using-ResNet18) — **Python** · fine-tuned ResNet18 in PyTorch, 18 classes, no data leakage between train and test, results confirmed with three random seeds
- [Digits Recognition](https://github.com/IliaRakhlevski/Digits-Recognition) — **C++** · HOG features and a fully connected neural network (288 → 288 → 10, backpropagation), both written from scratch

**Machine Learning & Audio**
- [Tool Sound Classification](https://github.com/IliaRakhlevski/Classification-of-tools-sounds-using-machine-learning-methods) ⭐ — **Python** · audio signal processing (resampling, normalization, peak envelopes) and a 2D CNN that classifies hammer, jackhammer and drill sounds
- [Speed Dating Experiment](https://github.com/IliaRakhlevski/Speed-Dating-Experiment) — **Python** · exploratory data analysis (EDA), five scikit-learn classifiers, leave-one-wave-out cross-validation

## Technical Focus

| Area | Technologies |
|---|---|
| **Languages** | Modern C++ (C++17), C, Python, C# (.NET, Windows Forms) |
| **Software&nbsp;Design** | OOD; design patterns: State, Strategy, Observer, Composite, Factory Method, Command, Memento; dependency injection |
| **Concurrency&nbsp;&amp;&nbsp;IPC** | `std::thread` and `std::mutex`, POSIX threads, processes, mutexes, semaphores, condition variables, shared memory, pipes, signals; .NET worker threads with UI-thread marshalling (Invoke) |
| **Windows&nbsp;Desktop** | Win32 API, GDI (double buffering, per-monitor DPI), Direct2D, DirectWrite, XAudio2, Windows Forms, Qt 6 Widgets |
| **Linux&nbsp;Systems** | POSIX APIs, multi-process applications, systemd |
| **Networking&nbsp;&amp;&nbsp;Storage** | TCP/IP, UDP, BSD sockets, SQLite |
| **Embedded&nbsp;&amp;&nbsp;Real‑Time** | ARM Cortex-M (STM32), FreeRTOS, Embedded Linux, bare-metal, HAL/CMSIS, LwIP; interrupts and DMA; UART, SPI, I²C, ADC, DAC, GPIO, PWM |
| **Testing&nbsp;&amp;&nbsp;CI** | Unit tests, reference-implementation checks, end-to-end smoke tests; GitHub Actions on GCC/Clang/MSVC, sanitizers, warnings as errors; cross-compilation for ARM |
| **Machine&nbsp;Learning** | CNNs, transfer learning (ResNet), object detection (Faster R-CNN), video classification (CNN + LSTM); dataset creation and annotation, augmentation, leakage-aware splits, error analysis |
| **Signal&nbsp;&amp;&nbsp;Image&nbsp;Processing** | Audio: resampling, normalization, peak envelopes, sliding windows; images and video: OpenCV preprocessing, frame extraction, sliding-window analysis |
| **Python&nbsp;Libraries** | NumPy, SciPy, Pandas, scikit-learn, PyTorch, TensorFlow/Keras, OpenCV, Pygame |
| **Tools** | Git, SVN, CMake, GNU Make, Visual Studio, VS Code |
| **AI‑Assisted&nbsp;Development** | AI coding tools for implementation, design exploration, debugging and code review, with engineering validation of the results |

## Featured Projects

### Modern C++ & Desktop Applications

#### 🖥️ [PEMIC Interactive Computer Simulator](https://github.com/IliaRakhlevski/PEMIC-Simulator-CPP)

<a href="https://github.com/IliaRakhlevski/PEMIC-Simulator-CPP"><img src="images/featured/pemic-simulator.png" alt="" width="110" align="left" hspace="10"></a>

A desktop simulator in C++17 and Qt 6 of PEMIC (Pedagogical Model of Instruction Computer), a teaching model of a von Neumann computer described in Dr. Arie Pikaz's textbook *Computer Organization and Programming* (The Open University of Israel). It shows every value moving between the CPU, the ALU, the buses and the memory. My unfinished C++ core of 2015–2016, modernized and completed in 2026 with an AI coding assistant.

<br clear="left">

<a href="https://github.com/IliaRakhlevski/PEMIC-Simulator-CPP"><img src="images/featured/pemic-simulator-overview.png" alt="PEMIC Interactive Computer Simulator overview: the GUI, the channel and the core in two threads" width="800"></a>

▶ **[Watch the video on the project page](https://github.com/IliaRakhlevski/PEMIC-Simulator-CPP#readme)** (under 2 minutes)

Key features:

- Goes forward and back by a command, a clock tick or a single movement (Memento)
- Explains why a register, a flag, a bus or a memory cell holds its value: where it came from and when
- Portable core in standard C++17 without third-party libraries, separate from the Qt window; own assembler for the 20-instruction set
- The simulator runs in its own thread and talks to the window through two thread-safe queues
- Every instruction covered by tests; CI on GCC, Clang and MSVC, with address, undefined-behaviour and thread sanitizers
- Built-in Help with pictures and ready example programs; one `.exe` without DLLs in GitHub Releases

The first version is [PEMIC Computer Simulator](https://github.com/IliaRakhlevski/PEMIC-Simulator) (C#, Windows Forms), my B.Sc. final project of 2009.

#### 🎯 [Tactical AI Simulation](https://github.com/IliaRakhlevski/TacticalAISimulation)

<a href="https://github.com/IliaRakhlevski/TacticalAISimulation"><img src="images/featured/tactical-ai-simulation.png" alt="" width="110" align="left" hspace="10"></a>

A Windows desktop simulation in C++17 in which tanks learn tactics: blue tanks attack a target, red tanks defend it, one against one or three against three. Neural networks decide when to shoot, when to dodge and where to go; exact algorithms find the way and aim. Developed in collaboration with an AI coding assistant.

<br clear="left">

<a href="https://github.com/IliaRakhlevski/TacticalAISimulation"><img src="images/featured/tactical-ai-simulation-overview.png" alt="Tactical AI Simulation overview: the window, the training, who decides, the exact algorithms and the world" width="800"></a>

▶ **[Watch the video on the project page](https://github.com/IliaRakhlevski/TacticalAISimulation#readme)** (77 seconds)

Key features:

- Fully connected neural network and Q-learning written from scratch in C++, without machine learning libraries
- A network stays only where it wins more fights than the algorithm: the attacking tank wins 84.4% of 10,000 new fights, the hand-written rule 64.0%
- Two levels of decisions: a team commander says where each tank goes, the tank itself decides to shoot or to dodge
- Each tank draws its own map with a lidar and finds enemies and shells with a radar; A\* finds the way on that map
- Training in worker threads, as fast as the processor can, while the window shows the fights
- Simulation independent of the window: the tests play whole fights and check the trained networks without any UI
- Ready-to-run build with the trained networks in GitHub Releases

#### 🚢 [Sea Battle](https://github.com/IliaRakhlevski/Sea-Battle)

<a href="https://github.com/IliaRakhlevski/Sea-Battle"><img src="images/featured/sea-battle.png" alt="" width="110" align="left" hspace="10"></a>

Battleship in C++17 with the classic 10-ship rules (ships may not touch, a hit earns another shot), designed as a reusable game-rules library with a separate console front end.

<br clear="left">

<a href="https://github.com/IliaRakhlevski/Sea-Battle"><img src="https://raw.githubusercontent.com/IliaRakhlevski/Sea-Battle/master/docs/images/overview.png" alt="Sea Battle overview" width="800"></a>

Key features:

- Rules library with no I/O: board, fleet placement, shooting and game session are independent of the UI
- Pluggable placement and targeting strategies (Strategy), game events for any front end (Observer), dependency injection via `std::unique_ptr`
- Modern C++17: `std::optional`, `std::variant`, RAII, value types, `[[nodiscard]]`
- Computer targeting strategies compared over 20,000 simulated games, with the measurement program in the repository
- Six test programs; CI on GCC, Clang, GCC with sanitizers and MSVC, warnings as errors

### Linux Systems & Concurrency

#### 🚗 [Parking System](https://github.com/IliaRakhlevski/Parking-System)

<a href="https://github.com/IliaRakhlevski/Parking-System"><img src="images/featured/parking-system.png" alt="" width="110" align="left" hspace="10"></a>

Distributed parking management system in C and C++11 integrating STM32 firmware, a BeagleBone Green client on Embedded Linux, and multi-process server applications on Linux.

<br clear="left">

<a href="https://github.com/IliaRakhlevski/Parking-System"><img src="https://raw.githubusercontent.com/IliaRakhlevski/Parking-System/main/Docs/Images/parking-system-overview.png" alt="Parking System overview" width="800"></a>

Key features:

- Multi-process Linux architecture with POSIX threads and synchronization
- TCP/IP communication between embedded clients and an event-driven server
- System V shared memory, shared queues, unnamed pipes, and POSIX signals
- SQLite-based parking-session and tariff management
- STM32-to-BeagleBone integration over I²C, with the client started automatically by systemd
- CI for all three platforms: Linux build and library smoke tests (also under ASan and UBSan), BeagleBone ARM cross-build, STM32 firmware build

#### 🚨 [City Emergency Dispatch](https://github.com/IliaRakhlevski/City-Emergency-Dispatch)

<a href="https://github.com/IliaRakhlevski/City-Emergency-Dispatch"><img src="images/featured/city-emergency-dispatch.png" alt="" width="110" align="left" hspace="10"></a>

Emergency dispatch simulation in C on FreeRTOS (POSIX port on Linux): a server generates city events and a client dispatches them through priority-based event queues to vehicle tasks.

<br clear="left">

<a href="https://github.com/IliaRakhlevski/City-Emergency-Dispatch"><img src="https://raw.githubusercontent.com/IliaRakhlevski/City-Emergency-Dispatch/main/Docs/images/overview.png" alt="City Emergency Dispatch overview" width="800"></a>

Key features:

- Independent FreeRTOS tasks per vehicle, with department-specific priority queues
- Synchronization with queues, mutexes and event groups
- Fault Manager with automatic retry of interrupted events, and Shift Manager for dynamic vehicle availability
- UDP client-server communication with acknowledgements and completion reports
- SQLite event persistence and runtime statistics under stress testing
- CI: build and an end-to-end smoke test that runs the client and the server together over UDP and checks the event statistics

### Embedded Real-Time Firmware (STM32 + FreeRTOS)

#### 🔧 [STM32 Peripheral Tester](https://github.com/IliaRakhlevski/STM32-Peripheral-Tester)

<a href="https://github.com/IliaRakhlevski/STM32-Peripheral-Tester"><img src="images/featured/stm32-peripheral-tester.png" alt="" width="110" align="left" hspace="10"></a>

Automated hardware validation system written in C for STM32F756ZG peripherals, using FreeRTOS and a Linux UDP test host.

<br clear="left">

<a href="https://github.com/IliaRakhlevski/STM32-Peripheral-Tester"><img src="https://raw.githubusercontent.com/IliaRakhlevski/STM32-Peripheral-Tester/main/docs/images/overview.png" alt="STM32 Peripheral Tester overview" width="800"></a>

Key features:

- Concurrent validation of UART, SPI, I²C, ADC (via DAC loopback), and timer peripherals
- Interrupt- and DMA-based test modes
- Automated PASS/FAIL evaluation with random payload generation and CRC verification
- UDP communication between the STM32 firmware and the Linux server
- Runtime statistics and persistent test results stored in SQLite
- CI: firmware build (FreeRTOS + LwIP) with arm-none-eabi-gcc and Linux server build

#### 🛣️ [STM32 Road Impact Detector](https://github.com/IliaRakhlevski/STM32-Road-Impact-Detector)

<a href="https://github.com/IliaRakhlevski/STM32-Road-Impact-Detector"><img src="images/featured/stm32-road-impact-detector.png" alt="" width="110" align="left" hspace="10"></a>

Real-time road impact candidate detection and GNSS localization system written in C, built on STM32F756ZG and FreeRTOS.

<br clear="left">

<a href="https://github.com/IliaRakhlevski/STM32-Road-Impact-Detector"><img src="https://raw.githubusercontent.com/IliaRakhlevski/STM32-Road-Impact-Detector/main/Docs/Images/overview.png" alt="STM32 Road Impact Detector overview" width="800"></a>

▶ **[Watch the outdoor field-test video](https://github.com/IliaRakhlevski/STM32-Road-Impact-Detector/blob/main/Docs/Images/road-impact-detector-field-test.mp4)**

Key features:

- Interrupt-driven ICM-20948 IMU acquisition at approximately 102 samples per second
- Quectel LC86G-LA GNSS positioning with PPS-based hardware timestamp capture
- Common TIM2 timebase for synchronizing IMU measurements with GNSS time
- Moving-baseline algorithm associating impact candidates with UTC timestamps and coordinates
- Real-hardware validation with documented field-test output, photographs, and video
- CI: firmware build with arm-none-eabi-gcc

### Machine Learning & Computer Vision

#### 🔊 [Tool Sound Classification](https://github.com/IliaRakhlevski/Classification-of-tools-sounds-using-machine-learning-methods)

<a href="https://github.com/IliaRakhlevski/Classification-of-tools-sounds-using-machine-learning-methods"><img src="images/featured/tool-sound-classification.png" alt="" width="110" align="left" hspace="10"></a>

Classification of tool sounds (hammer, jackhammer, drill) in Python, designed for real-time classification on a standard PC (CPU only): time-domain signal processing with a 2D CNN in Keras/TensorFlow.

<br clear="left">

<a href="https://github.com/IliaRakhlevski/Classification-of-tools-sounds-using-machine-learning-methods"><img src="https://raw.githubusercontent.com/IliaRakhlevski/Classification-of-tools-sounds-using-machine-learning-methods/main/images/overview.png" alt="Tool Sound Classification overview" width="800"></a>

Key features:

- Signal preprocessing with NumPy/SciPy: resampling to 8 kHz, normalization to [-1, 1], fixed 4000-sample frames with zero padding
- Two-level peak envelope extraction in the time domain as a simple, interpretable signal representation
- Sliding-window classification with 50% overlap, a weak-signal threshold and per-file majority voting
- Drill and jackhammer recognized reliably; error analysis of hammer/jackhammer confusion and dataset limitations documented in the README

#### 📹 [Detection of Violence Against Children in Videos](https://github.com/IliaRakhlevski/Detection-of-violence-against-children-in-videos)

<a href="https://github.com/IliaRakhlevski/Detection-of-violence-against-children-in-videos"><img src="images/featured/violence-detection.png" alt="" width="110" align="left" hspace="10"></a>

M.Sc. final project: detection of physical violence by adults against children in surveillance videos with a CNN + LSTM model in Python and Keras/TensorFlow, trained on a self-recorded staged dataset.

<br clear="left">

<a href="https://github.com/IliaRakhlevski/Detection-of-violence-against-children-in-videos"><img src="https://raw.githubusercontent.com/IliaRakhlevski/Detection-of-violence-against-children-in-videos/main/images/overview.png" alt="Detection of Violence Against Children in Videos overview" width="800"></a>

Key features:

- Self-recorded dataset of about 8,000 20-frame clips filmed with reborn dolls instead of children; both classes are recorded in the same scene, so the model learns from the movement only
- ResNet152V2 (ImageNet-pretrained, frozen) extracts the features of each frame; a bidirectional LSTM classifies the movement over 20 frames
- Sliding-window processing of long surveillance videos, with merging of the detected violent fragments
- Tested on 120 videos (45,850 frames) of four types: staged, real with violence, real without violence, empty rooms
- 86% of violent frames detected and 91% of non-violent frames classified correctly; real test videos are kept out of the repository for privacy

## Contact

- Email: [rakhlevski@gmail.com](mailto:rakhlevski@gmail.com)
- LinkedIn: [linkedin.com/in/ilia-rakhlevski](https://www.linkedin.com/in/ilia-rakhlevski/)

