# Railway Reservation System

A console-based mini project built in **C** that simulates core railway ticket reservation operations. The system allows users to book tickets, check seat availability, cancel reservations, and generate a reservation chart.

![Language](https://img.shields.io/badge/Language-C-blue.svg)
![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)

## Features

The application is organized into four main modules:

1. **Booking** – Reserve train tickets by entering passenger details.
2. **Availability** – Check the current number of available seats before booking.
3. **Cancellation** – Cancel an existing reservation and free up the seat.
4. **Prepare Chart** – Display the complete reservation chart showing booked passengers.

## Project Structure

```text
Railway-Reservation-System/
├── .github/workflows/       # GitHub Actions workflow (static.yml)
├── main.c                   # Core C source code
├── rly.exe                  # Pre-compiled Windows executable
├── c_cpp_properties.json    # VS Code C/C++ configuration
├── launch.json              # VS Code debugging configuration
├── settings.json            # VS Code workspace settings
├── tasks.json               # VS Code build tasks
├── LICENSE                  # Apache-2.0 License
└── README.md                # Project documentation
```

## Getting Started

### Prerequisites

- A C compiler such as **GCC** (MinGW on Windows, GCC/Clang on Linux/macOS)
- Optionally, **Visual Studio Code** with the C/C++ extension (configuration files are included)

### Clone the Repository

```bash
git clone [https://github.com/Logeshsk-Ind/Railway-Reservation-System.git](https://github.com/Logeshsk-Ind/Railway-Reservation-System.git)
cd Railway-Reservation-System
```

### Compile and Run

#### Option 1: Using GCC

```bash
gcc main.c -o rly
```

- **Windows:**
  ```cmd
  rly.exe
  ```
- **Linux / macOS:**
  ```bash
  ./rly
  ```

#### Option 2: Run the Pre-compiled Executable (Windows)

You can directly run the included `rly.exe` file from your terminal or command prompt:

```cmd
.\rly.exe
```

## License

This project is licensed under the **Apache License 2.0** — see the [LICENSE](LICENSE) file for details.

## Author

- **Logesh** ([@Logeshsk-Ind](https://github.com/Logeshsk-Ind))
