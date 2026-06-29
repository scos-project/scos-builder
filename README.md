# SCOS Builder

**SCOS Builder** is the official tool used to create Windows-based SCOS installation ISOs.

SCOS Builder takes a Windows ISO, downloads the official SCOS Build Package from GitHub, injects the SCOS setup files, replaces the temporary bootstrap password placeholder, and rebuilds the final SCOS installation ISO.

## Current version

* SCOS Builder: `v0.1.2`
* Supported SCOS edition: `Standard`
* Build package source: official SCOS Build Package repository
* Build package version tested: `v0.3.6.4`

## What SCOS Builder does

SCOS Builder:

* Uses a Windows ISO as the base installation image.
* Downloads the official SCOS Build Package automatically.
* Validates the SCOS build package manifest.
* Injects SCOS setup files into the Windows ISO structure.
* Copies `Autounattend.xml` to the ISO root.
* Replaces the `__SCOS_BOOTSTRAP_PASSWORD__` placeholder with a temporary generated setup password.
* Writes SCOS edition markers.
* Rebuilds the final bootable SCOS ISO.

## Requirements

SCOS Builder requires:

* Windows 10 or Windows 11.
* .NET Desktop Runtime matching the version used to build SCOS Builder.
* Windows ADK Deployment Tools.
* `oscdimg.exe`, included with the Windows ADK Deployment Tools.
* An official Windows ISO.
* Internet access, required to download the SCOS Build Package from GitHub.

## Windows ADK installation

SCOS Builder requires **Windows ADK Deployment Tools** because it uses `oscdimg.exe` to rebuild the final bootable ISO.

During Windows ADK installation, select only:

```txt
[x] Deployment Tools
```

The other ADK components are not required for SCOS Builder `v0.1.2`.

After installation, SCOS Builder will try to find `oscdimg.exe` automatically from the Windows ADK installation folder.

Typical location:

```txt
C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\amd64\Oscdimg\oscdimg.exe
```

Alternatively, `oscdimg.exe` can be placed manually next to SCOS Builder here:

```txt
tools\oscdimg.exe
```

If `oscdimg.exe` is missing, SCOS Builder cannot create the final ISO.

## .NET Desktop Runtime requirement

SCOS Builder is a Windows desktop application.

If SCOS Builder does not open, install the matching **.NET Desktop Runtime** for the version used to build the application.

## Release files

The SCOS Builder release package may include:

```txt
SCOSBuilder.exe
SCOSBuilder.dll
SCOSBuilder.deps.json
SCOSBuilder.runtimeconfig.json
```

Depending on the build configuration, additional `.dll` files may also be included.

Keep all release files together in the same folder.

## Recommended release folder structure

```txt
SCOS-Builder/
├─ README.md
└─ release/
   └─ v0.1.2/
      ├─ SCOSBuilder.exe
      ├─ SCOSBuilder.dll
      ├─ SCOSBuilder.deps.json
      ├─ SCOSBuilder.runtimeconfig.json
      └─ other required DLL files
```

## How to use

1. Open `SCOSBuilder.exe`.
2. Select a Windows ISO.
3. Select an output folder.
4. Click **Build SCOS ISO**.
5. Wait for the build process to finish.
6. Use the generated SCOS ISO in a virtual machine or on supported hardware.

## Creating a bootable USB

When creating a bootable USB from a SCOS ISO, do not enable Windows installation customization options.

If your USB creation tool shows options such as removing Windows requirements, creating a local account automatically, disabling data collection, changing regional settings, or modifying setup behavior, leave all of those options unchecked.

SCOS already includes its own unattended setup configuration and installation flow.

Enabling extra Windows customization options may overwrite or conflict with SCOS setup files and can cause the SCOS installation to fail or behave incorrectly.

For SCOS ISOs, create the bootable USB using the ISO as-is.

## Output

SCOS Builder creates a temporary build folder in the selected output folder.

The final ISO is created as:

```txt
SCOS_Standard_yyyyMMdd_HHmmss.iso
```

## Important notes

SCOS Builder does not include Windows.

SCOS does not provide, sell, or activate Windows. Windows activation remains separate from SCOS and is the user's responsibility.

SCOS Builder downloads the SCOS Build Package from GitHub during the build process.

The public version of SCOS Builder currently builds **SCOS Standard** only.

Developer builds are internal and are not part of the public SCOS Builder release.

## Third-party software

Windows, Steam, EA App, Unified Remote, Microsoft .NET, Windows ADK, and other third-party software remain owned by their respective companies.
