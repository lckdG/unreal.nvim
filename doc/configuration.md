# Config

All options are optional. Defaults:

```lua
require('unreal').setup({
    custom_treesitter = {
        url = 'https://github.com/taku25/tree-sitter-unreal-cpp',
        revision = '2d2d5c19a9a83e432e43c041252106995614b29a',
    },
    engine_source = {
        git_url = 'https://github.com/EpicGames/UnrealEngine',
        clone_dir = nil,
    },
    command_lead = "Unreal",
    uproject_limits = 5,
    cmd_abbreviations = {},
    clangd_build_args = { "-NoExecCodeGenActions" },
    projectfiles_build_args = {},
    extensions = {},
})
```

## custom_treesitter

Grammar registered as nvim-treesitter's `cpp` parser. Override `url` and `revision` to pin another build of the grammar.

## engine_source

Where [Engine Checkout](#engine) gets engine source code, and where `Engine Build` looks for checkouts to build. `git_url` is the repository whose tags are listed and cloned. `clone_dir` is an existing folder that receives one subfolder per cloned tag; it has no default, so `Engine Checkout` shows an error until you set it. `Engine Build` can still rebuild the project's engine or the `SetPath` folder without it.

## command_lead

Name of the user command. With `command_lead = "UE"` the commands become `:UE Project Open`, `:UE Build Clangd`, ...

## uproject_limits

Most `.uproject` files a command looks for below the project folder. Raise it if the picker misses projects. Native projects of an engine source tree are always all listed.

## cmd_abbreviations

Command-line abbreviations, expanded to `<command_lead> <value>`:

```lua
cmd_abbreviations = { uo = "Project Open", uc = "Build Clangd" }
```

## clangd_build_args

Extra arguments for the UnrealBuildTool `-mode=GenerateClangDatabase` call made by [Build Clangd](#build). Each entry is one argument.

## projectfiles_build_args

Extra arguments for the UnrealBuildTool `-projectfiles` call made by [Build ProjectFiles](#build). Each entry is one argument. Empty by default, so UnrealBuildTool picks the platform's project format. Common ones: `-VSCode`, `-CMakefile`, `-Makefile`, `-2022` (Visual Studio 2022), `-XCodeProjectFiles`, `-Rider`, and `-engine` to add the engine source (source builds).

```lua
projectfiles_build_args = { "-VSCode" }
```

## extensions

Optional integrations, keyed by name. A table enables the extension with those options, `true` enables it with none, `false` disables it. Unknown names show an error. See [Extensions](#extensions).

```lua
extensions = {
    telescope = { ignores = { "%.uasset" } },
}
```
