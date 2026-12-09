tldr

Overview

tldr is a Proof-of-Concept framework developed for advanced security researchers, red teams, and system administrators. It is designed to demonstrate the theoretical impact of privilege escalation, raw disk access, and endpoint detection evasion on Windows environments specifically Windows 8.1.

This tool was created to assist blue teams in understanding how low-level Windows APIs can be abused by Advanced Persistent Threats and to help build stronger detection rules.

Features

Privilege Escalation Simulation Demonstrates token manipulation and privilege adjustment SeDebugPrivilege and SeShutdownPrivilege via ntdll.dll APIs.

Security Control Bypass Simulates registry-based and service-level bypasses of Windows Defender to test endpoint resilience.

Raw Disk I/O Testing Simulates bootloader destruction by writing raw zeroes to physical drives PhysicalDrive0.

GDI Stress Testing Tests graphics device interface GDI handling by flooding the display buffer with random colored shapes.

 Requirements

OS Windows 8.1 Build 9600 or later x64 x86.

Compiler MSVC Visual Studio or MinGW-w64.

Privileges Administrator Required for disk operations and service manipulation.

### Build Instructions

Using MSVC Developer Command Prompt cl.exe src/main.c /link /OUT:tldr.exe /SUBSYSTEM:CONSOLE

Using MinGW gcc src/main.c -o tldr.exe -ladvapi32 -luser32 -lgdi32

Usage

Execute this tool ONLY in an isolated Virtual Machine VM with snapshots enabled. Do NOT run on physical hardware.

Open an elevated Command Prompt Run as Administrator.

Execute the compiled binary tldr.exe

Observe the system response AV status screen behavior and disk integrity.

Mitigation and Detection

To defend against such techniques administrators should enable Tamper Protection in Windows Defender to prevent registry-based disabling.

Deploy EDR solutions that monitor raw disk access PhysicalDrive0 and unauthorized service stops.

Enforce the Principle of Least Privilege PoLP to prevent standard users from executing these APIs.

 Legal and Ethical Notice

The author of this repository does not condone the use of this code for malicious purposes. This project is provided as-is for educational and defensive security research only. The author is not responsible for any damage data loss or legal consequences resulting from the misuse of this software. By cloning or using this repository you agree to use it solely within controlled authorized environments.

To defeat the darkness you must understand how it operates.