# POSIX CPU Task Scheduler

A C++17 CPU scheduling simulator built to analyze compute resource management, process lifecycles, and algorithm optimization at the OS level. 

This project demonstrates how a kernel allocates CPU time across concurrent processes, utilizing POSIX system calls to simulate authentic execution environments. It serves as a foundational exploration of low-level system efficiency, which is critical for scaling data-intensive workloads and distributed applications.

## ⚙️ Core Architecture & Technologies
* **Language:** Modern C++ (C++17) with STL
* **System Calls:** POSIX (`fork`, `waitpid`, `kill`) for real-time process simulation and signal handling.
* **I/O Handling:** Non-blocking stdin for real-time command polling.
* **Analytics:** Automated metric logging and CSV exporting for performance benchmarking.

## 📊 Scheduling Algorithms Implemented

### Offline Schedulers (Deterministic Workloads)
Simulates fixed process queues to benchmark baseline algorithm efficiency:
* **First-Come-First-Serve (FCFS):** Baseline non-preemptive scheduling.
* **Round Robin (RR):** Preemptive time-slicing for improved responsiveness.
* **Multi-Level Feedback Queue (MLFQ):** Dynamic priority queues adjusting to CPU-bound vs. I/O-bound behavior.

### Online Schedulers (Dynamic Workloads)
Mimics real-time operating systems handling continuous, unpredictable job arrivals:
* **Shortest Job First (SJF) with History:** Uses adaptive burst-time prediction to prioritize shorter tasks dynamically.
* **Dynamic MLFQ:** Implements priority boosting and aging to prevent starvation of long-running processes.

## 🚀 Build and Execution

**Prerequisites:** A Linux/Unix environment (or WSL on Windows) and a GCC compiler supporting C++17.

```bash
# Clone the repository
git clone [https://github.com/NettamCharansai/posix-cpu-scheduler.git](https://github.com/NettamCharansai/posix-cpu-scheduler.git)
cd posix-cpu-scheduler

# Compile the simulator
g++ main.cpp -std=c++17 -o main

# Execute
./main