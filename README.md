# Laptop Check

**Inspect a used laptop before you buy it.** Laptop Check brings hardware information, stress tests, hands-on checks, and PDF reports into one Windows or Linux desktop app.

## Download version 1.1.0

Open **Releases** on this repository and download one asset from the `v1.1.0` release. The asset names below match the files there. The Windows setup uses internal version 1.4.3 for upgrades and Windows support logs.

| System | File | When to choose it |
| --- | --- | --- |
| Windows x64 | `LaptopCheck-1.1.0-Windows-x64.exe` | Recommended. Small setup EXE. It downloads missing Microsoft runtimes when needed. |
| Windows x64 | `LaptopCheck-1.1.0-Windows-x64-Online.zip` | Same small setup in a ZIP with startup instructions. |
| Windows x64 | `LaptopCheck-1.1.0-Windows-x64-Offline.zip` | Includes setup, WebView2, and .NET Framework 4.8. Useful when the laptop has no internet access. |
| Debian or Ubuntu | `laptop-check_1.1.0_amd64.deb` | Installs the app and adds a desktop menu entry. |
| Arch Linux | `laptop-check-1.1.0-1-x86_64.pkg.tar.zst` | Pacman package with a desktop menu entry. The final `-1` is the package revision. |

The Windows downloads target Intel and AMD PCs on 64-bit Windows 10 version 1809 or later and Windows 11. Linux requires a graphical desktop with GTK 3 and WebKitGTK 4.1. GPU stress tests also need a compatible graphics driver. Linux package managers can fetch missing system dependencies from their configured repositories.

## Install and launch

### Windows

1. Close any running copy of Laptop Check.
2. Run the setup EXE. For either ZIP, extract **all** the files first, then run the EXE from the extracted folder.
3. Approve the Windows administrator prompt. If you have the offline ZIP, keep `NetFx48.exe` and `WebView2-x64.exe` next to setup so it can find them.
4. Choose **Launch** when setup completes. Later, open **Laptop Check** from Start.

Setup installs compatible Microsoft runtimes only when needed. With the small download, those packages are retrieved from Microsoft. With the offline ZIP, setup reads the bundled copies. WebView2 displays the interface inside the desktop app. [Microsoft WebView2 deployment documentation](https://learn.microsoft.com/microsoft-edge/webview2/concepts/distribution)

If a preview build numbered 6.x is registered on your machine, close it before installing. If Windows lists both setup entries afterward, uninstall the older preview from **Settings → Apps**, then reopen the 1.1.0 setup if Windows requests a repair.

### Debian or Ubuntu

From the folder containing the package, run:

```bash
sudo apt install ./laptop-check_1.1.0_amd64.deb
```

Open **Laptop Check** from the app menu or run `laptop-check` from your desktop session. A Debian or Ubuntu release needs to provide `gir1.2-webkit2-4.1` and the other package dependencies.

### Arch Linux

From the folder containing the package, run:

```bash
sudo pacman -U ./laptop-check-1.1.0-1-x86_64.pkg.tar.zst
```

Open **Laptop Check** from the app menu or run `laptop-check`. The package uses the [Arch WebKitGTK 4.1 package](https://archlinux.org/packages/extra/x86_64/webkit2gtk-4.1/).

The Linux packages target Intel and AMD x86-64 desktops and use system CPython 3.11 or later. They install native backend modules and a minified interface. The original source files are kept outside the release downloads. Optional tools such as `dmidecode`, `smartmontools`, and `pciutils` can improve hardware readings when the system allows access. Use your regular desktop account to launch the app.

## Run an inspection

1. **Hardware** shows the CPU, RAM, storage, battery, and graphics adapters reported by the laptop. Select a GPU on the stress test page if the machine has more than one.
2. **Stress tests** offers 5-minute and 10-minute individual CPU or GPU tests and a 15-minute combined test. Plug in the laptop, clear the vents, and stay nearby. Factory protections stay enabled. Use **Stop** to end a run. Quick RAM checks available memory and reports how much it covered. Automatic checks below it show recent crashes, available RAM upgrade information, and Windows management status.
3. **Hands-on** lets you inspect 20 display patterns, check keys on a graphical keyboard, listen to left and right speaker tones, measure microphone signal, check live webcam frames, trace touchpad input, and cover a touchscreen grid.
4. **Results** summarizes passes, issues, findings to review, unfinished tests, and tests you have yet to run. **Test history** shows individual attempts. Choose **Export PDF** to save an A4 report.
5. **Buying guide** compares the reported hardware with suggested configurations. Select a usage to see its requirements. **Compare** reads Laptop Check PDF reports and ranks reports with compatible scores.
6. Use the language and theme icons next to the page title to switch between English and Persian and between light and dark views.

## Read the results

| Reading | What it means |
| --- | --- |
| Battery health | The latest full-charge capacity divided by design capacity, multiplied by 100. Charge level measures how full the battery is right now. |
| SSD or HDD health | The OS or drive reports SMART status and counters such as wear or errors where supported. Some USB bridges and storage drivers hide these values. |
| GPU identity | On Windows, Laptop Check compares PCI IDs against driver records. Matching records are evidence of consistency. Factory origin still requires separate verification. |
| Heat or power limiting | A hardware limit flag was observed during one or more samples. Power limiting can occur during normal sustained operation. Review temperatures, test completion, and detected errors together. |
| Unknown or unavailable | The app could not read that sensor or counter. Permissions, the device driver, and the laptop model can affect coverage. |
| Device detected | The OS or desktop engine sees the device. Use its hands-on test to check how it works. |
| Test completed | The workload finished without the reported errors. A used laptop can still have problems outside the tested workload or session. |

### How the stress tests work

On Windows, the CPU tests verify floating-point, integer, and cache or memory results. Direct3D GPU tests check compute outputs, rendered frames, and memory patterns. The combined run stresses both components simultaneously. It checks temperatures and power-limit flags when the system exposes them.

On Linux, separate worker processes check CPU calculations, and the GPU test verifies rendered samples using EGL and OpenGL ES. Sensor access varies between Linux drivers and platforms. Some data can be available in one OS and absent in the other on the same laptop.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Setup says a desktop runtime is required | Run the 1.1.0 setup EXE again. Try the offline ZIP if downloads are blocked or unreliable. Keep both prerequisite files with setup. If Windows asks for a restart, restart before launching. |
| Windows displays an unknown publisher prompt | This build is unsigned. Confirm you downloaded the expected file from this release and compare its SHA-256 checksum. |
| Linux says GTK, WebKitGTK, or `gi` is missing | Install the package using your distro’s package manager so it resolves dependencies. Start the app from a graphical desktop. |
| A combined run stops for missing CPU temperature | Make sure a supported sensor is available. Windows may require administrator access and a compatible PawnIO installation. Driver availability depends on the laptop. |
| The GPU test cannot open a suitable adapter | Install the GPU vendor’s driver and select the intended adapter. Software rendering does not provide a valid GPU stress test. |
| Camera or microphone access fails | Allow device access in OS settings and close other apps using the device. Check the selected input or default output. |
| A report will not save | Choose a writable folder and a filename ending in `.pdf`. |

For a setup failure, note the Windows version, the asset filename, and any error code. Windows setup writes logs in the temporary files folder. Remove device identifiers and personal paths before posting logs or reports publicly.

## Privacy and offline use

The interface runs in its own desktop window and communicates with the local app over a loopback connection. Hardware readings and inspection results stay on the device. Camera and microphone checks use live signals and do not save recordings. Choose **Export PDF** before closing if you want to keep the report. Exported reports can contain device information, so review them before sharing.

Tests and PDF export can run offline after dependencies are installed. The small Windows setup may use the internet to fetch missing runtimes. Linux package managers may use it to fetch system libraries.

## Uninstall

- **Windows** — Find **Laptop Check** under **Settings → Apps** and choose **Uninstall**. Shared Microsoft runtimes can remain installed for other apps.
- **Debian or Ubuntu** — Run `sudo apt remove laptop-check`.
- **Arch Linux** — Run `sudo pacman -R laptop-check`.

## Releases and checksums

`SHA256SUMS.txt` lists the SHA-256 checksum for every download. From the download directory, compare the matching line with:

```powershell
Get-FileHash .\LaptopCheck-1.1.0-Windows-x64.exe -Algorithm SHA256
```

```bash
sha256sum laptop-check_1.1.0_amd64.deb
```

When reporting an issue, include the app version, operating system, laptop or GPU model, the steps you took, and the error message. Avoid posting serial numbers or unredacted inspection reports.

## Implementation

- **Windows** — C#, Windows Forms, and an embedded WebView2 window. Native CPU routines and Direct3D handle stress workloads.
- **Linux** — Python, GTK 3, and an embedded WebKitGTK window. Worker processes and OpenGL ES handle stress workloads.
- **Shared interface** — HTML, CSS, and JavaScript for the inspection workflow, results, translation, and report layout.

Native Linux hardware and installer testing is still pending. Windows sensor and device coverage varies by laptop.

