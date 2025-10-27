# Denis Mutuma - Portfolio

This GitHub Page showcases my skills, experience, and projects as a software engineer.

## About Me

I am a freelance software engineer with over 8 years of experience in building applications across various domains including embedded systems, desktop development and mechatronics. I enjoy creating practical solutions and learning new technologies.

## Skills & Technologies

**Primary Languages:** C, C++, QML, Python and Go

**Technologies:**
- Desktop Development (Frontend & Backend)
- API Development & Integration
- Automation & Scripting
- AI and LLM Engineering
- Linux/Unix Systems

## Projects

Below are my public repositories showcasing projects I've worked on:

### [PatchPro Bot — CI Code-Repair Assistant](https://github.com/A3copilotprogram/patchpro-bot)


**Role:** Contributor

**Tech Stack:** Python, OpenAI API, Ruff, Semgrep, Pydantic, Streamlit, pytest

**Description:**
PatchPro is an intelligent CI assistant that automates code repair by analyzing static analysis reports and generating unified diff patches using LLM-powered suggestions. It integrates Python linters (Ruff) and security scanners (Semgrep), normalizes findings, and orchestrates patch generation through a modular pipeline.

Key contributions include:

- Implemented agentic feedback loops for patch validation and corrupt hunk repair

- Designed synthetic test fixtures and sample pipelines for reproducible validation

- Developed Streamlit-based trace viewer for observability and debugging

- Structured modular components for analysis ingestion, LLM prompt generation, and diff writing

---

### [PatchPro CI Test — AI-Powered Code Review Demo](https://github.com/A3copilotprogram/patchpro-demo-repo/tree/demo/patchpro-ci-test)

**Role:** Contributor 

**Tech Stack:** Python, GitHub Actions, Semgrep, Ruff, OpenAI API

This branch showcases a vertical slice of PatchPro’s CI integration, focusing on comment-only feedback loops. It seeds synthetic bugs and runs PatchPro Bot in a GitHub Actions workflow to generate AI-powered patch suggestions for security, style, and performance issues.

Key features include:

- Seeded vulnerabilities in example.py for realistic CI triggers

- GitHub Actions workflow with extended timeout and telemetry hooks

- LLM-powered patch generation using OpenAI API

- Comprehensive analysis reports and unified diff artifacts

- Modular config via .patchpro.toml, semgrep.yml, and pyproject.toml

- Detailed usage instructions in DEMO_GUIDE.md and JUDGES_DEMO_GUIDE.md for evaluation

---

### [Ventilator Prototype — Embedded State Machine Controller](https://github.com/denis-mutuma/ventilator-prototype)

**Role:** Lead Developer

**Tech Stack:** C, C++, STM32 NUCLEO-F446RE, Arm Mbed

Developed during the Covid-19 pandemic, this project demonstrates a state machine controller for a ventilator, showcasing how embedded systems can be used to simulate critical medical functionality. Though not the actual production firmware, it models key control logic for respiratory support.

Key features include:

- Configurable breaths-per-minute (BPM) control loop

- Real-time air pressure monitoring

- Modular design for easy adaptation to Arduino or other microcontrollers

- Tested on STM32 NUCLEO-F446RE using Arm Mbed tooling

---

### [SmartHome — Qt/QML Mobile App for Home Automation](https://github.com/denis-mutuma/SmartHome)

**Role:** Solo Developer

**Tech Stack:** Qt, QML, C++, CMake

SmartHome is a sleek mobile app prototype designed to manage smart-home environments. Built with Qt and QML, it features a modular UI for quick access to frequently used rooms and actions, showcasing responsive design and event-driven architecture.

Key features include:

- Custom QML components for interactive room and action buttons

- C++ backend integration for scalable device control logic

- CMake-based build system for cross-platform deployment

---

### [Proportional Robot Controller — ROS-Based Turtlesim Navigation](https://github.com/denis-mutuma/proportional-robot-controller)

**Role:** Creator 

**Tech Stack:** C++, ROS Noetic, Catkin, CMake

This project implements a proportional controller for the Turtlesim robot using ROS. It calculates both angular and Euclidean distance errors to guide the robot toward a user-defined destination. The controller publishes velocity commands at 10 Hz and subscribes to pose updates, enabling smooth, responsive navigation.

Key features include:

- Real-time error minimization using proportional control (Kₚ)

- Sequential orientation and translation logic for accurate movement

- ROS Noetic integration with Catkin workspace and custom launch flow

- Terminal-based input for dynamic destination targeting

---

### [Hash Table — Key-Value Store for Embedded Systems](https://github.com/denis-mutuma/hash-table)

**Role:** Creator 

**Tech Stack:** C, CMake, Unity Test Framework

This project delivers a memory-efficient hash table library tailored for embedded systems. It supports basic key-value operations: insert, retrieve, and delete using an array-backed structure with linked-list chaining for collision resolution.

Key features include:

- Collision handling via linked list chaining

- Unit-tested with Unity for robust validation

- Clean API for creation, access, and memory cleanup

- Customizable key/value types for flexible deployment (e.g., uint16_t, uint32_t)

---

### [Port Scanner — Network Utility in Go](https://github.com/denis-mutuma/port-scanner)

**Role:** Creator 

**Tech Stack:** Go (Golang)

This project implements a lightweight port scanner written in Go, designed to check the status of various computer ports. It demonstrates an efficient, low-level network tool using Go’s concurrency model and socket APIs.

Key features include:

- Scans specified IP addresses for open/closed ports

- Fast execution using Go’s goroutines for parallel scanning

- Simple CLI interface for testing and debugging network configurations

- Minimal dependencies for easy portability and deployment

---

### [Nairobi Expressway Payment System — Web3 Toll Collection](https://github.com/denis-mutuma/nairobi-expressway-payment-system)

**Role:** Creator 

**Tech Stack:** Rust, NEAR SDK, WebAssembly (WASM), Shell

This project implements a decentralized payment system for toll collection on the Nairobi Expressway, leveraging smart contracts built with the NEAR Rust SDK. It compiles Rust code to WASM for deployment on the NEAR blockchain, enabling secure, transparent, and programmable toll transactions.

Key features include:

- Smart contracts for toll rate management and payment validation

- Cargo-based test suite for contract verification

- Shell scripts for build automation and deployment

- Modular Rust architecture with reproducible builds via build.sh and test.sh

---

### [Ring Buffer — FIFO Data Structure for Embedded Systems](https://github.com/denis-mutuma/ring-buffer)

**Role:** Creator 

**Tech Stack:** C, CMake, Unity Test Framework

This project delivers a lightweight, memory-efficient ring buffer library tailored for microcontroller environments. It implements a fixed-size FIFO queue using a circular array, optimized for low-overhead data handling in embedded applications.

Key features include:

- Dynamic memory allocation with graceful handling of buffer overflows

- Unit-tested with Unity framework for robust validation

- Modular design supporting custom data types (e.g., uint16_t)

- Clean API for buffer creation, read/write operations, and memory cleanup

<!--
## 📫 Contact

Interested in working together or want to know more?

- **GitHub:** [denis-mutuma](https://github.com/denis-mutuma)
- **Email:** Available upon request

-->

---

*Last updated: October 27, 2025*
