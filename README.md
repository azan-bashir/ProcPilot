# ProcPilot

**A Bash-Based Linux Command-Line Process Management Tool**

ProcPilot is a Linux command-line process management tool developed using Bash scripting. It allows users to launch and manage background processes, monitor their execution status, view process information, and inspect activity logs through a simple CLI and terminal dashboard.

---

## 1. Project Overview

Managing multiple processes through a Linux terminal can become difficult when users need to track their execution, monitor resource consumption, and handle failed or completed processes.

ProcPilot provides a centralized command-line interface to simplify process management and monitoring.

## 2. Problem Statement

Linux users often need to execute multiple commands simultaneously while keeping track of their process IDs, execution status, resource usage, and failures.

Manually managing these processes can be inconvenient and time-consuming.

ProcPilot aims to simplify this task through an organized process management system.

## 3. Project Objectives

- Execute commands as background processes.
- Manage multiple processes through a centralized CLI.
- Track process IDs and execution statuses.
- Stop managed processes.
- Monitor CPU and memory usage.
- Display process information through a live dashboard.
- Maintain logs of system activities.
- Handle completed and failed processes.

## 4. Key Features

- **Background Execution:** Launch commands without blocking the terminal.
- **Process Listing:** View all ProcPilot-managed processes.
- **Process Control:** Stop running managed processes.
- **Live Dashboard:** Monitor process information through a terminal interface.
- **Resource Monitoring:** Track CPU and memory consumption.
- **Logging System:** Record important application activities.
- **Status Tracking:** Identify running, stopped, completed, and failed processes.
- **Error Handling:** Handle invalid commands and execution failures.

## 5. Operating System Concepts

ProcPilot demonstrates several important Operating System concepts:

- Process Management
- Process Creation and Termination
- Background Process Execution
- Concurrent Process Execution
- Process Identification using PID
- CPU and Memory Monitoring
- Process States
- Resource Management
- Linux Signals

## 6. Technologies and Tools

| Technology | Purpose |
|---|---|
| Bash | Core scripting language |
| Linux / Ubuntu | Execution environment |
| WSL2 | Linux environment on Windows |
| Git | Version control |
| GitHub | Source code hosting |
| Visual Studio Code | Development environment |

## 7. Project Structure

```text
ProcPilot/
│
├── procpilot.sh
├── process_runner.sh
├── src/
│   ├── cli.sh
│   ├── config.sh
│   ├── dashboard.sh
│   ├── executor.sh
│   ├── logger.sh
│   ├── manager.sh
│   ├── monitor.sh
│   └── resource_manager.sh
│
├── tests/
├── README.md
└── .gitignore
```

## 8. Installation and Setup

### Prerequisites

- Linux or Ubuntu environment
- Bash shell
- Git
- WSL2 (for Windows users)

### Clone the Repository

```bash
git clone https://github.com/azan-bashir/ProcPilot.git
```

### Navigate to the Project

```bash
cd ProcPilot
```

### Make the Script Executable

```bash
chmod +x procpilot.sh
```

### Run ProcPilot

```bash
./procpilot.sh
```

## 9. Usage and Commands

| Command | Description |
|---|---|
| `prcp` | Display help and available commands |
| `prcp run COMMAND` | Start a managed background process |
| `prcp list` | List managed processes |
| `prcp stop PID` | Stop a managed process |
| `prcp dashboard` | Open the live dashboard |
| `prcp logs` | Display recent log entries |
| `prcp logs 50` | Display the latest 50 log entries |
| `prcp help` | Display help information |

## 10. Command Examples

### Run a Process

```bash
prcp run sleep 60
```

### List Managed Processes

```bash
prcp list
```

### Stop a Process

```bash
prcp stop PID
```

Replace `PID` with the actual process ID.

### Open Dashboard

```bash
prcp dashboard
```

### View Logs

```bash
prcp logs 20
```

## 11. Short Command Alias (Optional)

Users can configure a short command named `prcp` instead of typing the complete script path.

Run these commands in Ubuntu:

```bash
echo "alias prcp='bash ~/ProcPilot/procpilot.sh'" >> ~/.bashrc
source ~/.bashrc
```

Verify the alias:

```bash
type prcp
```

After configuration, users can run ProcPilot using:

```bash
prcp
```

## 12. Testing

ProcPilot can be tested using different process execution scenarios:

- Successful process execution.
- Multiple background processes.
- Process listing and status tracking.
- Process termination.
- Completed process detection.
- Invalid command handling.
- Dashboard functionality.
- Log generation and retrieval.

## 13. Future Enhancements

## 13. Future Enhancements

- **Process Restart:** Restart stopped or failed processes.
- **Pause and Resume:** Temporarily pause and resume running processes.
- **Advanced Resource Monitoring:** Improve CPU and memory usage monitoring.
- **Process Synchronization:** Safely manage access to shared resources.
- **Automatic Resource Alerts:** Generate warnings when CPU or memory usage exceeds defined limits.
- **Configuration Management:** Allow users to customize application settings.
- **Installation Package:** Provide an easy installation package for Linux.
- **Enhanced Dashboard:** Display more detailed process statistics and visualizations.

## 14. Project Team

**Department:** Computer Science (UBIT)  
**University:** University of Karachi

**Project Team Members:**

- Muhammad Azan Ibne Bashir
- Muhammad Shahid Raza
- Muhammad Shaheer Asif
- Abdul Rehman

**Project Instructor:** Miss Nazish Imran

## 15. Conclusion

ProcPilot provides a practical implementation of Linux process management concepts through Bash scripting. It demonstrates how background execution, process monitoring, process control, resource management, and logging can be integrated into a centralized command-line tool.

The project provides hands-on experience with Operating System concepts and Linux system programming.

---

**Developed as an Operating Systems Academic Project.**
