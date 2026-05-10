Testing your custom kernel or OS requires an emulator. OS-Studio tightly integrates with **QEMU**, abstracting away complex command-line arguments into a user-friendly UI.

## Configuring your VM

Within OS-Studio, open the **QEMU Configuration** panel. Here you can set:

* **Architecture**: Dropdown to select your target (e.g., `x86_64`, `i386`, `arm`, `aarch64`). This automatically determines which QEMU executable OS-Studio will invoke (e.g., `qemu-system-x86_64`).
* **Memory (RAM)**: Define how much memory your OS is allowed to use (e.g., `512M`, `1G`).
* **Hardware Acceleration**: Enable KVM for near-native emulation speeds (Linux hosts only).

## Selecting a Boot Image

You must point QEMU to your compiled binary or ISO. In the configuration panel:
* Under **Boot File**, select the path to your `.iso`, `.bin`, or `.img` file.
* This file is usually generated after you run your `make` build command.

## Running QEMU

You can launch your OS in one of two ways:
1. Clicking the **Run / Play** button in the QEMU UI.
2. Opening the Command Palette (`Ctrl+Shift+P`) and typing/selecting **Run**.

OS-Studio will spawn the QEMU process as a child process. Console output (if redirected to serial) or errors from QEMU will appear in the Studio's internal logs, while the graphical QEMU window will open on your host machine.

## Workspace Configuration

Your selections are preserved. OS-Studio writes the configuration to `.osstudio.conf` in your workspace root:

```json
{
  "qemu": {
    "arch": "x86_64",
    "memory": "512M",
    "kvm": true,
    "bootFile": "./build/my_os.iso"
  }
}
```
This ensures that anyone opening the project in OS-Studio has the exact same QEMU run configuration ready to go.
