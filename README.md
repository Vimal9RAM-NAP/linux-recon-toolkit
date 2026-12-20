# Linux Recon Toolkit

<p align="center">
  <i>A Python-based Linux reconnaissance and system inspection toolkit built for learning Linux, networking, and cybersecurity fundamentals</i>
</p>

<p align="center">   
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Platform-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">   
  <img src="https://img.shields.io/badge/Testing-unittest-28A745?style=for-the-badge" alt="Testing">   
  <img src="https://img.shields.io/badge/Project-Educational-8A2BE2?style=for-the-badge" alt="Educational Project"> 
</p>

---

## About

*Linux Recon Toolkit is a modular command-line application developed using Python.*

*It provides a collection of basic system inspection and network reconnaissance features through a simple interactive interface.
The project is designed as a practical learning experience, combining Python programming with Linux system administration, networking concepts, and introductory cybersecurity techniques.*

## Features

### System Information

- Operating system identification.
- Kernel release information.
- System architecture.
- Hostname detection.
- Python version information.
- Disk usage statistics.

### Network Information

- Network interface information.
- Routing table inspection.
- Default gateway detection.
- DNS configuration inspection.

### File Information

- File and directory identification.
- File size information.
- Linux permission inspection.
- Owner and group identification.
- File timestamps.
- Symbolic link detection.

### TCP Port Scanner

- Hostname and IP address resolution.
- Scanning of selected common TCP ports.
- Identification of open ports.
- Basic service identification.

### Additional Features

- Modular Python architecture.
- Reusable helper functions.
- Input validation and error handling.
- Automated testing using Python's built-in `unittest` framework.

## Technologies Used

| Technology | Purpose                          |
| ---------- | -------------------------------- |
| Python     | Core programming language        |
| Linux      | Primary operating environment    |
| Socket     | TCP networking and port scanning |
| Subprocess | Executing Linux system commands  |
| Pathlib    | File and directory handling      |
| Unittest   | Automated testing                |
| Git        | Version control                  |

## Project Structure

```text
linux-recon-toolkit/
│
├── recon.py
│
├── modules/
│   ├── __init__.py
│   ├── system_info.py
│   ├── network_info.py
│   ├── file_info.py
│   └── port_scanner.py
│
├── utils/
│   ├── __init__.py
│   └── helpers.py
│
├── docs/
│   ├── linux-basics.md
│   ├── networking-basics.md
│   └── security-notes.md
│
├── screenshots/
│   └── .gitkeep
│
├── tests/
│   ├── __init__.py
│   ├── test_system_info.py
│   ├── test_file_info.py
│   ├── test_network_info.py
│   └── test_port_scanner.py
│
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/linux-recon-toolkit.git
```

### 2. Navigate into the project

```bash
cd linux-recon-toolkit
```

### 3. Check Python installation

```bash
python3 --version
```

Python 3.10 or newer is recommended.

### 4. Run the application

```bash
python3 recon.py
```

## Usage

After launching the application, an interactive menu will appear.

```text
=============================================
          LINUX RECON TOOLKIT
=============================================
  A beginner-friendly Linux learning tool

[1] System Information
[2] Network Information
[3] File Information
[4] Port Scanner
[5] Exit

Select an option:
```

Choose an option to access the corresponding functionality.

## Running Tests

The project uses Python's built-in `unittest` framework.

To execute the complete test suite:

```bash
python3 -m unittest discover -s tests -v
```

The tests cover system information, file inspection, network information, and port scanner input handling.

## Learning Objectives

This project provides practical experience with:

- Python modules and packages.
- Functions and reusable code.
- File handling and filesystem permissions.
- Linux commands and subprocess execution.
- TCP socket programming.
- Network interfaces and routing.
- Exception handling.
- Unit testing.
- Git and GitHub workflows.

## Ethical Use

This toolkit is developed for educational purposes and authorized security testing.

- Only inspect files and systems you are permitted to access.
- Only scan devices and networks when you have explicit authorization.
- Do not use the toolkit to disrupt or probe unauthorized systems.
- Follow applicable laws and organizational security policies.

The author does not encourage or accept responsibility for unauthorized use.

## License

This project is open source and available under the `MIT License`
