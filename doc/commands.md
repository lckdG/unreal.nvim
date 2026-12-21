# Commands

<!-- panvimdoc-include-comment
```vimdoc
                                                                     *:Unreal*
```
-->

All commands are `:Unreal <Group> <Action>` (see [command_lead](#command_lead)), with `<Tab>` completion for both words. See [Engine path](#engine-path) for how the `.uproject` and engine are chosen.

## Engine

### Engine SetPath

<!-- panvimdoc-include-comment
```vimdoc
                                                      *:Unreal-Engine-SetPath*
```
-->

Use an engine folder you type instead of the one the `.uproject` asks for. Lasts until `Engine ClearPath`, `:cd` to another project, or Neovim closes.

### Engine ClearPath

<!-- panvimdoc-include-comment
```vimdoc
                                                    *:Unreal-Engine-ClearPath*
```
-->

Forget the `Engine SetPath` folder.

### Engine Checkout

<!-- panvimdoc-include-comment
```vimdoc
                                                     *:Unreal-Engine-Checkout*
```
-->

Pick an engine release tag (newest first) from [engine_source](#engine_source) `git_url` and clone it into `<clone_dir>/<tag>` in a terminal split. Only the tag's latest commit is downloaded (`git clone --depth 1`). Needs `git`, and access to the repository: Epic's repository is private until you link your GitHub account to your Epic Games account. Shows an error if `clone_dir` is not set or does not exist.

### Engine Build

<!-- panvimdoc-include-comment
```vimdoc
                                                        *:Unreal-Engine-Build*
```
-->

Build the Unreal editor from engine source code. The picker lists, in this order:

1. the engine of the chosen `.uproject`, found in the same order as other commands use (see [engine path](#engine-path): the `SetPath` folder, its `EngineAssociation`, or the native engine), with its version.
2. the `Engine SetPath` folder, with its version.
3. every checkout under `<clone_dir>` made by `Engine Checkout`, by folder name.

The first two are only listed when that engine was built from source: a launcher engine has no build scripts. The same folder can show up more than once, for example while `SetPath` is set (it is then both entries) or points at a checkout; every entry builds the same folder.

Only folders that have the `Setup`, `GenerateProjectFiles` and `Build` scripts are listed. Pick one, confirm, and the build runs in a terminal split from that folder. A build can take hours and tens of GB of disk. The steps run one after another and stop at the first one that fails:

1. `Setup.sh` / `Setup.bat`: downloads the engine's binary dependencies and installs prerequisites. It may ask for system packages or admin rights.
2. `GenerateProjectFiles.sh` / `.bat`: writes the project files the build tools need.
3. Build the `UnrealEditor` target in the `Development` configuration (optimized, with editor tools; the usual choice).

The build step per platform:

```sh
# Linux
Engine/Build/BatchFiles/Linux/Build.sh UnrealEditor Linux Development
# Mac
Engine/Build/BatchFiles/Mac/Build.sh UnrealEditor Mac Development
# Windows
Engine\Build\BatchFiles\Build.bat UnrealEditor Win64 Development -WaitMutex
```

Shows an error with the exit code if a step fails, an error if `clone_dir` does not exist, and a warning if there is nothing to build. `clone_dir` is optional here: without it, only the project's engine and the `SetPath` folder are offered.

## Project

### Project Open

<!-- panvimdoc-include-comment
```vimdoc
                                                        *:Unreal-Project-Open*
```
-->

Open the project in the Unreal editor. The editor keeps running if Neovim closes.

### Project Edit

<!-- panvimdoc-include-comment
```vimdoc
                                                        *:Unreal-Project-Edit*
```
-->

Open the `.uproject` in a buffer. `.uproject` and `.uplugin` files open as `json` with 4-wide tabs.

### Project Select

<!-- panvimdoc-include-comment
```vimdoc
                                                      *:Unreal-Project-Select*
```
-->

Choose which `.uproject` the other commands use, e.g. when the project folder has several.

### Project Log

<!-- panvimdoc-include-comment
```vimdoc
                                                         *:Unreal-Project-Log*
```
-->

Pick a log from `Saved/Logs` next to the chosen `.uproject`, newest first, and open it in a new tab at the last line. A log that is already open is reloaded first, so new lines show.

Logs under `Saved/Logs` and `Saved/Crashes` get the `unreallog` filetype: timestamps, categories, and `Error`, `Warning`, `Fatal`, `Display` and `Verbose` lines are highlighted, and `Foo.cpp(42)` paths can be opened with `gF`. The groups (`unrealLogError`, `unrealLogWarning`, ...) link to standard highlights, so a colorscheme or `:hi` can change them.

### Project CrashLog

<!-- panvimdoc-include-comment
```vimdoc
                                                    *:Unreal-Project-CrashLog*
```
-->

Pick a crash from `Saved/Crashes` next to the chosen `.uproject`, newest first, and open the log of that run in a new tab at the last line, highlighted like `Project Log`. Each crash is listed by its folder name (`UECC-...`, `ensureinfo-...`).

### Project CrashTrace

<!-- panvimdoc-include-comment
```vimdoc
                                                  *:Unreal-Project-CrashTrace*
```
-->

Pick a crash from `Saved/Crashes` next to the chosen `.uproject`, newest first, and put its call stack (from `CrashContext.runtime-xml`) in the quickfix list, in a new tab. Frames with a source file and line can be jumped to; frames without one (system libraries) are shown as text. Goes to the first frame; if it has no source, the cursor stays in the quickfix list. A crash file without a call stack shows an error.

`Project Log`, `Project CrashLog` and `Project CrashTrace` find a `.uproject` first if none is chosen yet (see [project folder](#project-folder)), so a native project's logs are read from its own folder, not the engine's.

## Build

### Build Clangd

<!-- panvimdoc-include-comment
```vimdoc
                                                        *:Unreal-Build-Clangd*
```
-->

Regenerate `compile_commands.json` with UnrealBuildTool and copy it next to the `.uproject`. Does not need the editor. Output shows in a terminal split; press any key to close it when done. If it fails, shows an error with the exit code, puts the compiler errors (file, line, message) in the quickfix list and opens it. Warnings are left out. No compiler errors found: the quickfix list is left as it was; read the terminal output.

### Build Config

<!-- panvimdoc-include-comment
```vimdoc
                                                        *:Unreal-Build-Config*
```
-->

Pick a `BuildConfiguration.xml` (UnrealBuildTool settings) and open it:

| Entry | File |
| --- | --- |
| Project Config | `<project>/Saved/UnrealBuildTool/BuildConfiguration.xml` |
| User Config | `~/.config/Unreal Engine/UnrealBuildTool/BuildConfiguration.xml` (Linux, Mac) |
| User AppData / Document Config | `%APPDATA%\Unreal Engine\UnrealBuildTool\…` and `Documents\Unreal Engine\UnrealBuildTool\…` (Windows) |
| Engine Config | `<engine>/Engine/Saved/UnrealBuildTool/BuildConfiguration.xml` |

Project and Engine entries need a chosen `.uproject`. A missing file is created from a template after you confirm, and written when you save.

### Build Editor

<!-- panvimdoc-include-comment
```vimdoc
                                                        *:Unreal-Build-Editor*
```
-->

Compile the project's C++ code so the Unreal editor can open it, without the editor or an IDE. Builds the `<Project>Editor` target (the project plus its editor code) in the `Development` configuration with UnrealBuildTool:

```sh
RunUBT.sh <Project>Editor <Platform> Development -project=<uproject> -WaitMutex
```

`RunUBT.sh` is `RunUBT.bat` on Windows. An engine without it uses its `Build` script with the same arguments.

Output shows in a terminal split that follows the end of the output. `-WaitMutex` makes the build wait instead of failing when another UnrealBuildTool build (for example from the editor) is already running.

If the build fails, shows an error with the exit code, puts the compiler errors (file, line, message) in the quickfix list and opens it. Warnings are left out. No compiler errors found (e.g. the failure was not in C++ code): the quickfix list is left as it was; read the terminal output.

### Build CleanEditor

<!-- panvimdoc-include-comment
```vimdoc
                                                   *:Unreal-Build-CleanEditor*
```
-->

Like `Build Editor`, but deletes the project's previous build output first and then compiles everything again. Use it when an incremental build behaves oddly, for example after moving files, changing `.Build.cs` modules or switching engine versions. Slower than `Build Editor`, because nothing is reused. Asks for confirmation first (defaults to No). UnrealBuildTool does both steps in one run:

```sh
RunUBT.sh <Project>Editor <Platform> Development -project=<uproject> -Rebuild -WaitMutex
```

Output, `-WaitMutex` and errors work as in `Build Editor`: if the clean or the build fails, shows an error with the exit code, puts the compiler errors in the quickfix list and opens it.

### Build ProjectFiles

<!-- panvimdoc-include-comment
```vimdoc
                                                  *:Unreal-Build-ProjectFiles*
```
-->

Generate IDE project files for the `.uproject`, like the engine's `GenerateProjectFiles` script, without needing that script (launcher engines do not have it). Runs UnrealBuildTool the same way as `Build Clangd`:

```sh
RunUBT.sh -projectfiles <projectfiles_build_args> -project=<uproject> -game
```

The format is UnrealBuildTool's default for the platform (Visual Studio on Windows, Xcode on Mac, Makefile on Linux). Pick another or include the engine source with [projectfiles_build_args](#projectfiles_build_args), e.g. `{ "-VSCode" }` or `{ "-CMakefile", "-engine" }`. Output shows in a terminal split. If it fails, shows an error with the exit code; errors in the output go to the quickfix list as in `Build Editor`.

## Code

### Code Impl

<!-- panvimdoc-include-comment
```vimdoc
                                                           *:Unreal-Code-Impl*
```
-->

With the cursor on a function declaration in a header, append an implementation stub to the matching `.cpp`, or jump to it if it exists.

- `BlueprintNativeEvent` and RPC functions: `_Implementation` stub
- `WithValidation`: also a `_Validate` stub
- `BlueprintImplementableEvent`: no stub
- Pure virtual, deleted and inline functions: no stub

### Code Macro

<!-- panvimdoc-include-comment
```vimdoc
                                                          *:Unreal-Code-Macro*
```
-->

Complete a `UCLASS`/`USTRUCT`/`UFUNCTION`/`UPROPERTY` specifier under the cursor. Requires clangd.

### Code SwitchSourceHeader

<!-- panvimdoc-include-comment
```vimdoc
                                             *:Unreal-Code-SwitchSourceHeader*
```
-->

Switch between a header and its source file. Looks in the module's `Public`/`Private` folders first; if nothing matches, asks clangd.

## Search

### Search Files

<!-- panvimdoc-include-comment
```vimdoc
                                                        *:Unreal-Search-Files*
```
-->

Find files with `rg`. Asks for the file type first (scopes are listed below), then:

- built-in UI: asks for part of the file name, runs the search once and fills the quickfix list
- with an [extension](#extensions) such as Telescope: opens its live file search

### Search Grep

<!-- panvimdoc-include-comment
```vimdoc
                                                         *:Unreal-Search-Grep*
```
-->

Grep files with `rg`. Asks for the file type first (scopes are listed below), then:

- built-in UI: asks for the pattern, runs the search once and fills the quickfix list
- with an [extension](#extensions) such as Telescope: opens its live grep

### Search scopes

| Scope | Files |
| --- | --- |
| All | `*.h`, `*.cpp` |
| Headers | `*.h` |
| Cpp | `*.cpp` |
| Ini | `*.ini`, including gitignored ones such as `Saved/Config/`; skips `Intermediate/`, `Binaries/` and `CrashReportClient/` |
| Build Files | `*.Build.cs`, `*.Target.cs` |

With the built-in UI, the typed name only matches the part before the extension. For Build Files that is the module or target name: `Editor` finds `GameEditor.Target.cs`, `Target` finds nothing.

## Asset

### Asset Hex

<!-- panvimdoc-include-comment
```vimdoc
                                                           *:Unreal-Asset-Hex*
```
-->

Edit the raw bytes of the `.uasset` or `.umap` in the current buffer. Opening the file does nothing on its own; run this command to switch the buffer to an `xxd -g 1` hex dump (`xxd` filetype). Edit the hex bytes, then `:w`: the dump is turned back into bytes with `xxd -r`, written to the file, and the buffer shows the raw file again. Run the command again for another edit.

- Refuses a buffer with unsaved changes: save or discard them first.
- If `xxd -r` fails, shows an error and writes nothing; the buffer stays in hex mode.
- `:e` before saving drops the hex view and its changes; `:w` after that writes the raw buffer as usual.
- Needs `xxd`. On Linux and Mac it comes with Vim (or the `xxd` package). On Windows, use the one from Git for Windows (`C:\Program Files\Git\usr\bin`) or from a Vim install, and put its folder on `PATH`.

Warnings:

- The hex dump is read through `'shell'` (`:%!xxd`). With PowerShell as `'shell'`, the output redirect can re-encode the text and the dump comes in wrong. Use `cmd` or Git Bash as `'shell'`. Writing runs `xxd` directly, not through `'shell'`.
- Change bytes in place. Adding or removing bytes (for example making a name longer) shifts every offset after it, and the Unreal editor can no longer load the asset.
