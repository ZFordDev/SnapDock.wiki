# Installing and Updating SnapDock

SnapDock is available for Windows and Linux, with several installation options depending on your operating system and preferences.

You can install SnapDock through a supported software store or download it directly. Both options provide the same core editing experience, although the way updates are delivered may differ.

The latest public downloads are available on the [SnapDock website](https://snapdock.app/downloads). You can also visit [GitHub Releases](https://github.com/ZFordDev/SnapDock/releases) for release notes and previous versions.

## Choose Your Installation Method

| Platform | Installation method | Updates |
|---|---|---|
| Windows 10 or later | Microsoft Store | Managed by Microsoft Store |
| Windows 10 or later | Direct installer (x64) | SnapDock built-in updater |
| Windows 10 or later | Portable executable | Manual updates may be required |
| Debian / Ubuntu Linux | `.deb` package | Install newer packages manually |
| Linux (x86-64) | AppImage | SnapDock built-in updater on supported builds |
| Supported Linux distributions | Snap Store | Managed by Snap Store |

SnapDock does not currently provide official macOS, Flatpak or RPM releases. Windows Subsystem for Linux (WSL) is not an officially supported desktop environment.

## Installing on Windows

### Microsoft Store

For most Windows users, the Microsoft Store is the simplest installation option.

1. Open the [SnapDock Microsoft Store listing](https://apps.microsoft.com/detail/9P54JC7GWK1N).
2. Select **Get** or **Install**.
3. Once installation finishes, launch SnapDock from the Start menu.

The Microsoft Store handles application updates automatically according to your Store settings. SnapDock's built-in updater is disabled for Store installations.

### Direct Installer

If you prefer installing SnapDock without the Microsoft Store, you can download the Windows installer directly.

1. Visit the [SnapDock downloads page](https://snapdock.app/downloads).
2. Download the latest Windows x64 installer.
3. Run the installer and follow the on-screen instructions.
4. Launch SnapDock once installation is complete.

Direct installations support SnapDock's built-in updater, allowing you to check for and install supported updates from within the application.

### Portable Version

SnapDock is also available as a portable Windows executable.

The portable version can be run without completing a traditional installation. Download the executable, place it in your preferred folder and launch it.

Portable builds may require manual updates depending on the release. Check the downloads page or release notes for the update behaviour of your selected build.

## Installing on Linux

SnapDock provides several Linux packages. Choose the format that best suits your distribution and how you prefer to manage applications.

### Snap Store

For distributions that support Snap packages, you can install SnapDock directly from the [Snap Store](https://snapcraft.io/markdown-workspace).

Alternatively, open a terminal and run:

```bash
sudo snap install markdown-workspace
```

Once installed, SnapDock will be available through your application launcher.

The Snap Store manages application updates, so SnapDock's built-in updater is disabled for this installation method.

### Debian and Ubuntu (.deb)

For Debian, Ubuntu and compatible distributions, SnapDock provides a `.deb` package.

Download the package from the SnapDock website or GitHub Releases, then open a terminal in the folder containing the downloaded file.

Install it using:

```bash
sudo apt install ./SnapDock-<version>-latest-linux-amd64.deb
```

Replace `<version>` with the version shown in the downloaded filename.

Your package manager will install SnapDock and handle any required dependencies.

To update a `.deb` installation, download the newer package and install it using the same method.

### AppImage

AppImage provides another way to run SnapDock on compatible Linux distributions without installing a traditional system package.

Download the AppImage, open a terminal in its location and make it executable:

```bash
chmod +x SnapDock-<version>-latest-linux-x86_64.AppImage
```

Then launch it:

```bash
./SnapDock-<version>-latest-linux-x86_64.AppImage
```

Replace `<version>` with the version in your downloaded filename.

**AppImage compatibility**

Some Linux distributions require FUSE compatibility libraries to run AppImages.

On supported Ubuntu or Debian versions, this can commonly be installed using:

```bash
sudo apt install libfuse2
```

The exact package name may differ between distributions and releases. This requirement applies to AppImage compatibility and is not needed for Snap or `.deb` installations for the same reason.

Supported direct AppImage builds can use SnapDock's built-in updater.

## Updating SnapDock

How SnapDock receives updates depends on the installation method you selected.

### Store Installations

If you installed SnapDock through the Microsoft Store or Snap Store, updates are managed by that store.

You do not need to use SnapDock's built-in updater. Your software store will handle downloading and installing new versions according to its update settings.

### Direct Installations

Supported direct installations include a built-in updater.

SnapDock checks for available updates when the application starts. You can also check manually by selecting **Tools → Update**.

When an update is available, SnapDock allows you to begin the download.

1. Select **Update** to begin downloading the available version.
2. Follow the download progress through the Tools menu or status bar.
3. Once the download finishes, SnapDock marks the update as ready to install.

Updates are not downloaded automatically without your action.

### Installing a Downloaded Update

After an update has finished downloading, you can apply it in several ways:

- Select **Restart to Update** from the Tools menu.
- Select the update-ready indicator in the bottom-right corner of the status bar.
- Close SnapDock normally, allowing the pending update to be applied as the application exits.

You can also apply a pending update when closing the current project through **Save → Close Project**.

A downloaded update remains pending until it has been successfully applied. You do not need to download it again simply because you closed and reopened SnapDock.

If an update is interrupted, SnapDock can detect the incomplete process on the next launch and provide a recovery message.

**Pre-release builds:** Automatic update behaviour may differ for testing releases. Check the relevant GitHub release notes for instructions on updating a pre-release installation.

## Your Documents and Application Updates

SnapDock works with Markdown files stored on your computer.

Installing a newer version of SnapDock does not normally move, replace or delete documents saved in your own folders.

Your documents remain separate from the application itself, regardless of whether you installed SnapDock through a store, installer or portable package.

As with any important files, keeping a separate backup of your documents is recommended.

## Uninstalling SnapDock

You can remove SnapDock using the normal application-management tools provided by your operating system.

Uninstalling SnapDock does not remove Markdown documents stored in your own folders.

Some application preferences and local data, such as recent file locations, appearance settings and workspace information, may remain in your user profile after uninstalling.

These files are separate from your Markdown documents.