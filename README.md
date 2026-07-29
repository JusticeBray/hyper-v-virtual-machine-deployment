# Hyper-V Virtual Machine Deployment

## Overview

This project demonstrates creating and configuring a virtual machine using Microsoft Hyper-V. The virtual machine was built from scratch using the Hyper-V Manager wizard, configured with Generation 2 firmware, dynamic memory, virtual storage, and prepared for Windows installation using an ISO image.

---

## Technologies Used

- Hyper-V
- Windows 10
- Windows 11 Host
- Virtual Hard Disks (VHDX)
- ISO Installation Media

---

## Skills Demonstrated

- Hyper-V administration
- Virtual machine deployment
- Virtual hardware configuration
- Virtual storage management
- Virtual memory allocation
- Operating system installation
- ISO mounting
- System virtualization

---

# Project Walkthrough

## Creating the Virtual Machine

A new Generation 2 virtual machine was created using the Hyper-V Manager wizard.

![Creating VM](screenshots/create-vm.png)

---

## Naming and Configuration

The virtual machine was given a descriptive name and configured using the default storage location.

![VM Name](screenshots/vm-name.png)

---

## Generation Selection

Generation 2 firmware was selected to support modern UEFI-based operating systems.

![Generation 2](screenshots/generation2.png)

---

## Memory Configuration

Startup memory was configured and Dynamic Memory was enabled for efficient resource allocation.

![Memory](screenshots/memory.png)

---

## Virtual Hard Disk

A dynamically expanding VHDX virtual disk was created for the virtual machine.

![VHDX](screenshots/vhdx.png)

---

## ISO Installation

The Windows installation ISO was attached through the DVD drive in Hyper-V Settings.

![ISO](screenshots/iso.png)

---

## Windows Installation

The virtual machine successfully booted from the installation media and Windows Setup launched.

![Windows Setup](screenshots/windows-install.png)

---

## Skills Learned

This project provided hands-on experience with:

- Hyper-V Manager
- Virtual machine creation
- UEFI virtual machines
- Dynamic memory
- VHDX disks
- ISO mounting
- Windows installation
- Hyper-V configuration

---

## Project Outcome

The virtual machine was successfully deployed, configured, booted from installation media, and prepared for operating system installation.
