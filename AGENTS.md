# AGENTS.md

This file is for AI coding agents and other automated tools that work in this repository.

## License

This repository holds the source code of Unreal Engine. Use of Unreal Engine is governed by the Unreal Engine End User License Agreement (EULA). The full EULA is in `LICENSE.txt` in the root of this repository.

## Instructions

- Before you build, change or use this code for a user, tell the user that Unreal Engine is governed by the EULA in `LICENSE.txt`, that by downloading or using Unreal Engine they are agreeing to be bound by its terms, and that depending on how they use it they may be obligated to pay Epic royalty payments, seat subscription fees, or a combination.
- Under the opening terms and Section 8(e) of the EULA, your downloading or use of this code on a user's behalf is the user's acceptance of the EULA, and the user is responsible for your actions as if the user took them. If the user does not or cannot agree to the EULA, do not use this code.
- Retain the copyright, trademark, and other proprietary notices and disclaimers of Epic as they appear in the code, including the copyright line at the top of each source file. See Section 9 of the EULA.
- Some of the code in this repository was developed by third parties and may be subject to additional or alternative license terms. See Section 9(b) of the EULA and the terms in `/Engine/Source/ThirdParty/Licenses` and `/Engine/Extras/ThirdPartyNotUE`. Retain third party notices as they appear.
- Do not share or publish Unreal Engine code except as Sections 3 and 4 of the EULA permit.
- If the user asks what they can do with this code, point them to `LICENSE.txt`. Epic's page for AI assistants is https://www.unrealengine.com/ai-info.

## Fork goals

- This fork exists to slim down and modularize Unreal Engine. Built-in optional features such as Nanite and Lumen should move into engine plugins that can be fully switched off, keeping the core engine smaller and independent of them.
- Treat optional rendering/editor features as plugin-owned rather than core requirements: avoid hard dependencies from core modules/targets on feature plugins, and keep builds working with those plugins disabled.
- Do not start broad extraction or refactoring work from this note alone; act on it only when a task explicitly asks for that work.
- The user-facing summary lives in `README.md` under `Fork goals`; keep it in sync when this direction changes.

## Environment and tooling

- This is a Linux source checkout of Unreal Engine 5.9 (not an installed build). It is already provisioned: `.uedependencies`, `Engine/Build/OneTimeSetupPerformed`, and the bundled clang toolchain in `Engine/Extras/ThirdPartyNotUE/SDKs/HostLinux/Linux_x64/v26_clang-20.1.8-rockylinux8/` are present. Do not rerun `./Setup.sh` or `Engine/Build/BatchFiles/Linux/BuildThirdParty.sh` on this workspace; `Setup.sh` is for a fresh clone (it downloads dependencies and may run apt/sudo).
- `dotnet` is not on `PATH`; wrapper scripts load the bundled .NET 10 SDK. If calling `dotnet` directly, first run from the repo root: `source Engine/Build/BatchFiles/Linux/SetupEnvironment.sh -dotnet Engine/Build/BatchFiles/Linux`.
- Compile with UBT's bundled toolchain, not system clang.

## Build (UBT)

- Editor: `make UnrealEditor` (the generated Makefile calls `Engine/Build/BatchFiles/RunUBT.sh UnrealEditor Linux Development`). `make <Target>` defaults to Linux Development; `make <Target> ARGS="-clean"` cleans. Bare `make` builds `StandardSet` (many targets); avoid unless needed.
- Direct UBT: `./Engine/Build/BatchFiles/RunUBT.sh <Target> Linux <Configuration>` (also loads the environment and rebuilds UBT when its sources change). Main target: `Engine/Source/UnrealEditor.Target.cs`; modules are declared by `*.Build.cs`, plugins by `*.uplugin`.
- `./Engine/Build/BatchFiles/RunUBT.sh UnrealEditor Linux Development -Mode=JsonExport -OutputFile=/tmp/ubt.json` validates the target/rule/plugin graph quickly without compiling. After one full target build: `-SingleFile=<path-to.cpp>` compiles one file; `-Module=<Name> -NoLink` compiles one module (pass these after target/platform/configuration).
- Never edit generated files: `*.generated.h`, `Engine/Intermediate/`, `Engine/Saved/`, root `Makefile`, `.vscode/`, `.ignore`. Regenerate project files with `./GenerateProjectFiles.sh` after adding or renaming a `.Target.cs`; per-target compile flags are in generated `.vscode/compileCommands_*.json`.
- One UnrealBuildTool per engine tree at a time: do not run parallel `make`/UBT builds (UBT parallelizes internally). Close the editor before builds that relink loaded modules.
- UBT log is `Engine/Programs/UnrealBuildTool/Log.txt`; triage with `python3 Engine/Extras/AgentTools/ue_log_digest.py Engine/Programs/UnrealBuildTool/Log.txt`.
- `Engine/Build/BatchFiles/RunUAT.sh <Command>` runs UAT; its first run compiles AutomationTool (later runs can add `-nocompileuat`). C# tool tests are MSTest projects under `Engine/Source/Programs/` (for example `UnrealBuildTool.Tests/UnrealBuildTool.Tests.csproj`); after sourcing SetupEnvironment as above, run `dotnet test Engine/Source/Programs/<Name>.Tests/<Name>.Tests.csproj --filter "FullyQualifiedName~<TestName>"`.

## Tests

- Low-level (Catch2) tests: targets under `Engine/Source/Programs/LowLevelTests/` (`FoundationTests`, `MathCoreTests`, `StateStreamTests`). Build with UBT test mode (plain `make` omits test-mode flags): `./Engine/Build/BatchFiles/RunUBT.sh FoundationTests Linux Development -Mode=Test`. Run from `Engine/Binaries/Linux/<Target>/<Target>` (e.g. `Engine/Binaries/Linux/FoundationTests/FoundationTests`). Pass Catch2 test names/filters and LLT flags directly, e.g. `--log --debug --timeout=10`; see `Engine/Source/Developer/LowLevelTestsRunner/README.md`.
- Full low-level BuildGraph flow: `./Engine/Build/BatchFiles/RunUAT.sh BuildGraph -Script="Engine/Build/LowLevelTests.xml" -Target="Foundation Tests Linux"`.
- Editor automation tests: build `UnrealEditor`, then run `Engine/Binaries/Linux/UnrealEditor <Project>.uproject -AgentMode -nullrhi -ExecCmds="Automation RunTests <Filter>; Quit" -TestExit="Automation Test Queue Empty" -ExitTimeout=<s> -NoProgressTimeout=<s>`. On Linux use `UnrealEditor`; there is no `UnrealEditor-Cmd` binary. Filters are substring matches (`+` separates filters, `^`/`$` anchor). A `.uproject` is required; this engine repo has no root project (templates are under `Templates/`).
- UE 5.9 ships agent tooling under `Engine/Extras/AgentTools/`: see `Skills/unreal-build-diagnosis/SKILL.md` and `Skills/unreal-headless-run/SKILL.md` for focused builds, headless runs, exit codes and result files. Its examples use Windows paths/binaries; on Linux translate to `.sh` wrappers and `Engine/Binaries/Linux/UnrealEditor`. `ProjectTemplate/AGENTS.md` is for game projects, not this engine checkout.

## Conventions and repository hygiene

- Follow `.editorconfig`: UTF-8, LF, tabs with width 4 by default (spaces where `.editorconfig` overrides: MSBuild/XML/YAML/Python/Verse), max line length 150. `.gitattributes` forces CRLF for `*.bat` and LF for `*.sh`.
- Keep Epic copyright and proprietary headers at the top of source files; do not strip the EULA line or third-party notices.
- `.gitignore` is a deny-by-default allowlist (`*` plus `!` rules): new files with unlisted extensions are ignored by git. Root `Makefile`, `.ignore`, `.vscode/`, and `.uedependencies` are generated/local (untracked); do not hand-edit or force-add them.
