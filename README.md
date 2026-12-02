<div align="center">

# ❖ IntuneWinAppUtil — Microsoft Win32 Content Prep Tool ❖

**Command-Line Packaging Utility for Converting Classic Windows Installers (`EXE`, `MSI`, Scripts) into Encrypted `.intunewin` Packages for Microsoft Intune.**

*Streamline enterprise Win32 application deployment, automated metadata extraction, and CI/CD packaging pipelines for Microsoft Endpoint Manager.*



</div>

---

## 🔍 Overview & Purpose

**IntuneWinAppUtil (`Microsoft Win32 Content Prep Tool`)** is the essential pre-processing utility for deploying classic Windows desktop applications through **Microsoft Intune**. Built for endpoint administrators, SCCM/MECM engineers, and DevOps packaging teams, it bundles installation directories (`.exe`, `.msi`, PowerShell wrappers, and **PSAppDeployToolkit** packages) into a single compressed, encrypted **`.intunewin`** container.

Beyond simple archiving, the tool automatically inspects setup files to extract detection rules (such as MSI Product Codes and version metadata) required by Intune to verify installation states on managed Windows devices.

---

## ✨ Key Capabilities & Features

* **📦 Universal Win32 App Packaging:** Wraps single-file or multi-folder installers (`.exe`, `.msi`, `.cmd`, `.ps1`) up to **30 GB** into portable `.intunewin` deployment packages.
* **🔐 Built-In Encryption & Integrity Verification:** Compresses source payloads and encrypts contents using AES encryption with embedded SHA-256 hash metadata to prevent tampering during Delivery Optimization transfers.
* **🔎 Automatic MSI Metadata Detection:** Parses Windows Installer (`.msi`) databases to auto-populate Product Codes, versions, and silent install/uninstall parameters in the Intune Admin Center.
* **⚡ Silent & Headless CI/CD Automation:** Supports unattended execution (`-q` and `-qq` flags) for automated packaging pipelines in Azure DevOps, GitHub Actions, and PowerShell scripts.
* **🛡️ Windows 10/11 S Mode Catalog Support:** Bundles signed security catalog files (`-a <catalog_folder>`) alongside application installers for locked-down S Mode environments.
* **🎒 100% Standalone & Portable:** Single lightweight `.exe` binary requiring zero installation (only `.NET Framework 4.7.2` or newer).

---

## 💻 Command-Line Parameters & Usage Examples

Run `IntuneWinAppUtil.exe` without arguments for a step-by-step interactive wizard, or pass CLI flags for scripted automation:

| Parameter | Description |
| :--- | :--- |
| `-c <setup_folder>` | Source directory containing all setup files and subfolders to compress. |
| `-s <setup_file>` | Primary installer entry point inside the source folder (e.g., `setup.exe` or `app.msi`). |
| `-o <output_folder>` | Destination directory where the generated `.intunewin` file will be saved. |
| `-a <catalog_folder>` | Optional folder containing `.cat` security catalog files for Windows S Mode. |
| `-q` | **Quiet mode:** Skips prompts, auto-creates output folders, and overwrites existing files. |
| `-qq` | **Super-quiet mode:** Suppresses all console output in addition to `-q` behavior. |
| `-v` / `-h` | Displays the current tool version (`1.8.2+`) or command-line help reference. |

### ⚙️ Practical Packaging Commands

```cmd
:: 1. Standard Win32 EXE packaging
IntuneWinAppUtil.exe -c "C:\Packaging\Source\7Zip" -s "7z2409-x64.exe" -o "C:\Packaging\Output"

:: 2. Silent overwrite mode for CI/CD pipelines & PowerShell scripts
IntuneWinAppUtil.exe -c "C:\Build\AppSetup" -s "Deploy-Application.exe" -o "C:\Build\Intune" -q

:: 3. Completely headless execution with zero console output
IntuneWinAppUtil.exe -c "C:\Build\MSIApp" -s "EnterpriseClient.msi" -o "C:\Build\Out" -qq
```

> **Best Practice Tip:** Never place `IntuneWinAppUtil.exe` inside your `-c` source folder—the tool archives every file in that directory into the final `.intunewin` package.

---

## 🏷️ Keywords & Use Cases

`IntuneWinAppUtil` • `Microsoft Win32 Content Prep Tool` • `Intune Packaging` • `intunewin Creator` • `Microsoft Intune Win32 App` • `Endpoint Manager Deployment` • `MSI to IntuneWin` • `EXE to IntuneWin` • `PSAppDeployToolkit Packaging` • `Windows MDM Software Deployment` • `CLI App Packager`
