# Troubleshooting SnapDock

If SnapDock isn't behaving as expected, this guide covers a few things worth checking before reporting a problem.

For installation instructions and information about supported packages, see **Installing and Updating SnapDock**.

## SnapDock Won't Open

If SnapDock doesn't launch, start by checking that you've installed a version compatible with your operating system.

SnapDock supports Windows 10 or later and modern Linux distributions.

If you're using Linux, make sure you've downloaded a package for your computer's architecture.

**AppImage users:** You may need to give the downloaded file permission to run:

```bash
chmod +x filename.AppImage
```

Some Linux distributions also require a FUSE compatibility package. If the AppImage still won't open, you can try the `.deb` or Snap Store version where supported.

You can obtain a fresh copy from the [SnapDock downloads page](https://snapdock.app/downloads).

## My Files Aren't Showing

If your workspace appears empty, check that you've opened the correct folder.

Select **Open → Open Folder** and choose the folder containing your documents.

Opening an individual file doesn't automatically open its parent folder as a workspace.

If files have been moved or changed outside SnapDock, reopening the folder may help refresh the displayed contents.

## My Changes Haven't Been Saved

SnapDock doesn't automatically save your documents.

You can check the coloured indicator on each document tab to see whether changes are pending.

| Indicator | Meaning |
|---|---|
| Red | The document has never been saved. |
| Yellow | The document contains unsaved changes. |
| Green | The document is saved and unchanged. |

Press `Ctrl+S` to save the current document, or select **Save → Save All** to save changes across your open documents.

New documents will ask you to choose a filename and location when saving them for the first time.

## Images or Links Aren't Working

Earlier versions of SnapDock experienced issues with image rendering. These were addressed in subsequent releases.

If an image isn't appearing in the current version, first check that its file path is correct.

Relative paths are resolved from the location of the saved Markdown document, not the workspace root.

For example, if your document and an `images` folder are in the same directory, you can reference an image using:

```markdown
![Diagram](images/diagram.png)
```

Check that the filename and extension match the actual file. On Linux, filenames are case-sensitive.

The same principle applies to links between local Markdown documents.

If the file path is correct but the image still doesn't display, check that you're using the latest stable version before reporting the issue.

## My Document Looks Different Than Expected

SnapDock uses **Markdown-it** to render Markdown documents.

Although Markdown-it supports many familiar Markdown features, it is not identical to GitHub Flavored Markdown (GFM). Documents written for GitHub or another Markdown application may display differently in SnapDock.

This is particularly relevant when using extended Markdown syntax or formatting features that depend on a specific renderer.

If your document looks different than expected:

1. Check that your Markdown syntax is correctly formatted.
2. Look for unclosed code blocks, incorrectly formatted tables or unsupported syntax.
3. Use **Split View** to compare your source Markdown with the rendered document.
4. If the document was written for GitHub, consider whether it uses GitHub-specific formatting.

SnapDock also supports additional Markdown rendering features, so some formatting may work in SnapDock but not in other editors.

These differences do not necessarily indicate a problem with your document. Markdown applications can use different rendering engines and extensions.

## SnapDock Isn't Updating

The update process depends on how you installed SnapDock.

If you installed it through the **Microsoft Store** or **Snap Store**, updates are handled by that store rather than SnapDock's built-in updater.

For supported direct installations, open **Tools → Update** to check for available updates.

If an update fails, you can download the latest compatible installer or package from the [SnapDock downloads page](https://snapdock.app/downloads).

Your Markdown documents are stored separately from the application and are not normally affected by installing a newer version.

## Reporting a Problem

If you're still experiencing an issue, you can report it through the [SnapDock GitHub issue tracker](https://github.com/ZFordDev/SnapDock/issues).

When reporting a problem, it helps to include:

- Your SnapDock version, shown in the status bar.
- Your operating system and installation method.
- What you were doing when the problem occurred.
- What you expected to happen and what happened instead.
- Any relevant error messages.

For Linux-specific problems, including your distribution, desktop environment and package format can also help with investigating the issue.

Please avoid including private document contents or personal information in public bug reports.

### Security Issues

If you've discovered a potential security vulnerability, please do not report it through a public GitHub issue.

Follow the private reporting instructions in the project's [Security Policy](https://github.com/ZFordDev/SnapDock/blob/main/SECURITY.md).