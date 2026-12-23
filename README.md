# Windows Toolbox

Windows Toolbox lets you install [116 applications across 20 categories](PROGRAMS.md), change Windows settings, enable optional features, and open classic Control Panel tools. It runs on 64-bit Windows 10 and Windows 11.

**[Download Windows Toolbox 1.0.36 (x64 MSI)](https://github.com/dylan0760/Windows-Winget/releases/download/Windows-Toolbox-1.0.36/Windows-Toolbox-1.0.36-x64.msi)** · [Latest release](https://github.com/dylan0760/Windows-Winget/releases/latest) · [Application catalogue](PROGRAMS.md#application-catalogue)

**New in 1.0.36:** [OpenCode Desktop](#install-opencode-desktop) joins ChatGPT Desktop and Claude Desktop under [Programs → AI assistants](PROGRAMS.md#ai-assistants).

## Install and open

1. Run the downloaded MSI. Setup adds Windows Toolbox to the Start menu for all users. Clear **Create a desktop shortcut** if you only want the Start menu entry.
2. On the first installation, leave **Launch Windows Toolbox** checked and select **Finish** to open the app.
3. Approve the Windows administrator prompt. If you cancel it, you can still open Windows Toolbox from the Start menu later.

**Already installed?** Select **Check for updates** in the footer, then **Install update** when a newer version appears.

## Included applications

In **Programs**, search by name, category, or package ID. Check the apps you want, or choose **Basic install** or **Gaming setup** to replace your selection with a [preset](PROGRAMS.md#presets). Windows Toolbox installs the selected apps one at a time.

Downloads require internet access. For WinGet and Microsoft Store packages, install or update [App Installer](https://apps.microsoft.com/detail/9nblggh4nns1) to get `winget`. Chocolatey and GitHub release packages can be installed without WinGet.

### Install OpenCode Desktop

1. Open **Programs → AI assistants** or search for `opencode`.
2. Check **OpenCode Desktop**. To install it alone, make sure the count reads **1 selected**. Searching keeps earlier selections, even when they are hidden.
3. Click **Install selected**. Expand **OpenCode Desktop** under **Installation results** to see the installer output.

Windows Toolbox uses the [OpenCode Desktop package on Chocolatey](https://community.chocolatey.org/packages/opencode-desktop). If `choco` is missing, Windows Toolbox runs Chocolatey's official PowerShell installer and verifies the installation. It then runs this command automatically:

```powershell
choco install opencode-desktop --yes --no-progress --limit-output
```

## Tab guides

| Tab | What you can do |
| --- | --- |
| [Programs](PROGRAMS.md) | Browse the catalogue, select a preset, and review each app's installation results. |
| [Windows Tweaks](WINDOWS-TWEAKS.md) | Adjust appearance, Explorer, Game Mode, mouse acceleration, refresh rates, Jumbo Frames, and PowerShell execution policy. |
| [Config](CONFIG.md) | Enable WSL, Hyper-V, Windows Sandbox, and .NET Framework features, configure NFS, or run Microsoft Autologon. |
| [Legacy Panels](LEGACY-PANELS.md) | Open classic Control Panel tools and Windows management dialogs. |

## Updates and troubleshooting

Windows Toolbox checks the latest stable GitHub release at startup. The footer shows your version, a manual update check, and a **GitHub** link to this repository.

- **Updating:** Windows Toolbox reads the version from `Windows-Toolbox-X.Y.Z-x64.msi`. When you select **Install update**, the updater downloads the MSI, checks its size and header, closes Windows Toolbox, and starts Windows Installer.
- **If an update fails:** Look for `Windows-Toolbox-Update-*.msi.log` in `%TEMP%`. The updater keeps this log and removes the temporary MSI after Windows Installer finishes.
- **If the app fails to start:** Windows Toolbox uses DirectX 12 and can fall back to software rendering. If graphics initialisation fails, check `%LOCALAPPDATA%\Windows Toolbox\startup-error.log`.

## Add or change programs

The catalogue lives in [src/catalog.rs](src/catalog.rs). Entries specify a display name, package ID, and category. Keep each category's entries together so they appear under one heading.

```rust
package!("Spotify", "Spotify.Spotify", "Media"),
chocolatey_package!("OpenCode Desktop", "opencode-desktop", "AI assistants"),
```

For a WinGet entry such as Spotify, Windows Toolbox runs:

```powershell
winget install --id Spotify.Spotify --exact --silent --disable-interactivity --accept-package-agreements --accept-source-agreements
```

- **WinGet:** Use the exact package ID, such as `Joplin.Joplin` for Joplin.
- **Microsoft Store:** Set `source: Some("msstore")`, as in the ChatGPT Desktop and WhatsApp entries.
- **Chocolatey:** Pass the plain package ID to `chocolatey_package!`. It adds the `choco:` prefix shown in the catalogue. The **Gaming setup** preset uses `choco:nvidia-app` for NVIDIA App.
- **GitHub releases:** Specify the repository and MSI filename pattern. See [ArtCraft](PROGRAMS.md#artcraft), [Voxa Client and Server](PROGRAMS.md#communication), and [LRCGET](PROGRAMS.md#media) for examples.

For GitHub packages, Windows Toolbox checks the 20 most recent releases and selects the newest stable release with a matching x64 MSI. It checks the file size against GitHub's metadata, installs the package silently, and deletes the temporary MSI. GitHub API rate limits apply.

Run `cargo test --all-targets` after editing the catalogue to check for duplicate IDs, incorrect package sources, and invalid preset references.

## Build

To build Windows Toolbox on Windows, install a stable 64-bit Rust toolchain and WiX Toolset 3.x. From the project root, run:

```powershell
cargo test --all-targets
cargo build --release
.\scripts\build-msi.ps1 -SkipBuild
```

If WiX is in a custom location, pass its binary directory to the script, for example `-WixBin .\build-tools\wix314`. The build produces `target/release/windows-toolbox.exe` and `target/wix/Windows-Toolbox-1.0.36-x64.msi`. Both the executable and installer use `assets/app.ico`.

## License

Windows Toolbox uses a [source-available license](LICENSE). Official, unmodified binary releases are free to install and use for personal or internal business purposes. Copying, modifying, or redistributing the source code, creating forks, or incorporating the code into another project requires prior written permission.

Copies and versions previously distributed under the MIT License retain the permissions already granted to their recipients; the current license cannot retroactively withdraw those rights.
