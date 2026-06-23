# AGENTS.md — Feather.ConsoleStyle

This repo ships Agent Skill for the `Feather.ConsoleStyle` library. Compatible agents discover it automatically; see `.agents/skills/console-style/SKILL.md`.

## Project Purpose

`Feather.ConsoleStyle` is an F# library that removes the repetitive work of styling console input and output. It exposes a `ConsoleStyle` class (in the `Feather.ConsoleStyle` namespace) for rendering titles, sections, tables, lists, option menus, tabs, status messages, and progress bars, plus an `Ask` prompt for reading user input. Output is driven through an `IOutput` abstraction (`Feather.ConsoleStyle.Output`) with several interchangeable implementations, and a markup system lets text carry inline color/style tags. It is inspired by Symfony's SymfonyStyle.

## Tech Stack

- **Language:** F# (`net10.0`)
- **Package manager:** Paket (restored via the local `paket` dotnet tool)
- **Build system:** FAKE (run through `build.sh` → `build/build.fsproj`)
- **Test framework:** Expecto (with `YoloDev.Expecto.TestSdk`)
- **NuGet package id:** `Feather.ConsoleStyle`
- **Repository URL:** https://github.com/FeatherTools/console-style

## Key Dependencies

- `FSharp.Core ~> 10.0` — F# core library.
- `ShellProgressBar ~> 5.2` — backing implementation for the progress bar API.
- `Colorful.Console ~> 1.2` — colored console output.

## Commands

```bash
# Restore tools (paket, fsharplint) and dependencies, then run the default build.
# build.sh restores the dotnet tools and paket packages before invoking FAKE.
./build.sh

# Run the test suite (Expecto)
./build.sh -t tests

# Lint all source projects (dotnet-fsharplint)
./build.sh -t Lint

# Pack and publish the NuGet package (expects NUGET_API_KEY in the environment)
./build.sh -t publish

# Build options (append after the target):
#   no-clean  - skip cleaning output dirs in the first step (used on CI)
#   no-lint   - run lint but do not fail the build on lint results
./build.sh -t tests no-lint
```

## Project Structure

```text
console-style.fsproj        # Library project; defines explicit source compile order
paket.dependencies          # Paket dependency manifest (main + Build groups)
paket.references            # Library's referenced packages
global.json                 # Pins .NET SDK (10.0.0, rollForward latestMinor)
build.sh                    # Build entry point; restores tools then runs FAKE
CHANGELOG.md                # Keep-a-changelog style release notes
README.md                   # Usage docs and API examples
.config/dotnet-tools.json   # Local dotnet tools: paket, dotnet-fsharplint
src/                        # Library source (compile order matters; see fsproj)
    Utils.fs                # Shared helpers
    Verbosity.fs            # Verbosity.Level DU and checks
    Types.fs               # Internal Message/RenderedMessage/Color/OutputType types
    Markup.fs               # Markup parsing
    Style.fs                # Style record, custom tags, underline/indentation
    Render.fs               # Message rendering
    Progress.fs             # IProgress + ShellProgressBar wrapper
    Output/                 # IOutput abstraction and implementations
        Output.fs           # IOutput interface
        Combined.fs         # CombinedOutput (fan-out to multiple outputs)
        Console.fs          # ConsoleOutput
        Stream.fs           # StreamOutput
        Print.fs            # PrintOutput
        Buffer.fs           # BufferOutput (capture for tests)
        NoMarkup.fs         # NoMarkup wrapper (strips markup)
    Options.fs              # Options/SimpleOptions/GroupedOptions rendering
    Table.fs                # Table rendering
    Tabs.fs                 # Tabs rendering
    ConsoleStyle.fs         # ConsoleStyle class (public entry point)
tests/                      # Expecto tests
    tests.fsproj
    OutputTests.fs
    BufferedOutput.fs
    MarkupTests.fs
    StyleTests.fs
    Tests.fs
    data/                   # Expected-output fixtures per verbosity level
build/                      # FAKE build project
    build.fsproj
    Build.fs                # FAKE entry point and project definition
    Targets.fs              # FAKE target definitions
    Utils.fs
    SafeBuildHelpers.fs
example/                    # Runnable example console app
.github/workflows/          # CI/CD workflows
```

## Architecture

`ConsoleStyle` is the public surface. It is constructed with an `IOutput` and a `Style` (with overloads defaulting either or both) and delegates all writing through the output, applying rendering and verbosity rules first. The source files are compiled in the explicit order declared in `console-style.fsproj`, so lower-level modules (utils, verbosity, types, markup, style, render) are available before the output implementations and the `ConsoleStyle` class.

Core components:

1. **`ConsoleStyle`** (`src/ConsoleStyle.fs`) — public class; holds mutable `Output` and `Style`, exposes verbosity checks, text/title/status output, collections, tables, tabs, `Ask`, and progress methods.
2. **`IOutput`** (`src/Output/Output.fs`) — interface defining verbosity and `Write`/`WriteLine`/`WriteError`/`WriteErrorLine`. Implementations: `ConsoleOutput`, `StreamOutput`, `PrintOutput`, `BufferOutput`, plus `CombinedOutput` and `NoMarkup` wrappers.
3. **`Verbosity.Level`** (`src/Verbosity.fs`) — DU (`Quiet`, `Normal`, `Verbose`, `VeryVerbose`, `Debug`) and predicate helpers used to gate output.
4. **`Style`** (`src/Style.fs`) — record describing appearance, custom tags (`CustomTag`/`TagName`), underline and indentation.
5. **Markup + Render** (`src/Markup.fs`, `src/Render.fs`, `src/Types.fs`) — parse inline markup tags and turn `Message` values into `RenderedMessage`.
6. **`Progress`** (`src/Progress.fs`) — `IProgress` abstraction with a `ShellProgressBar`-backed implementation.
7. **Collections & layout** (`src/Options.fs`, `src/Table.fs`, `src/Tabs.fs`) — rendering for option menus, tables, and tabs.

### Pattern: `IOutput` interface-based composition

Outputs compose rather than inherit. `CombinedOutput` takes an `IOutput list` and fans every call out to each member, while `NoMarkup` wraps a single `IOutput` and strips markup before forwarding. Because both are themselves `IOutput`, they can be nested freely (e.g. combine a console and a buffer, or wrap any output to drop markup) without the `ConsoleStyle` class knowing the difference.

## Conventions

- Source namespaces are `Feather.ConsoleStyle` and `Feather.ConsoleStyle.Output`.
- Internal domain types (e.g. `Message`, `RenderedMessage`, `CombinedOutput`) are marked `internal`; the public surface is the `ConsoleStyle` class and the user-facing `Output`/`Style`/markup types.
- Companion modules use `[<RequireQualifiedAccess>]` and mirror their type name (e.g. `module Style`, `module RenderedMessage`).
- Single-case discriminated unions wrap primitive values for type safety (`Underline of string`, `Indentation of string`, `TagName of string`, `Word of string`, etc.).
- Source files are listed in explicit compile order in `console-style.fsproj`; new files must be inserted at the correct position.
- The build generates an `AssemblyInfo.fs` that includes `InternalsVisibleTo "tests"`, so tests can reach `internal` members.
- Output methods check the current verbosity (via `Verbosity` helpers / the `Is*` methods) before writing.

## CI/CD

| Workflow | Trigger | What it does |
| --- | --- | --- |
| `checks.yaml` | push to `master`/`main`, pull requests, and a daily cron (`0 3 * * *`) | Runs `./build.sh` on a `windows`/`macos`/`ubuntu` matrix (`dotnet 10.0.100`), and a separate macOS job running `./build.sh -t tests no-lint`. |
| `publish.yaml` | push of a tag matching `[0-9]+\.[0-9]+\.[0-9]+` | Runs `./build.sh -t publish no-lint` on Ubuntu, publishing to NuGet.org using the `NUGET_API_KEY` secret. |
| `pr-check.yaml` | pull requests | Blocks merging of fixup commits via `13rac1/block-fixup-merge-action`. |

## Release Process

1. Move the relevant entries out of the `## Unreleased` section in `CHANGELOG.md` into a new `## X.Y.Z - YYYY-MM-DD` section (use `[**BC**]` to mark breaking changes).
2. Bump `<Version>` in `console-style.fsproj`.
3. Commit the changelog and version changes.
4. Create and push a git tag of the form `X.Y.Z` (matching `[0-9]+\.[0-9]+\.[0-9]+`), which triggers `publish.yaml` to pack and push the package to NuGet.org.

## Pitfalls

- **Compile order is explicit.** Adding a source file without inserting it in the correct `<Compile Include=...>` position in `console-style.fsproj` will break the build or change resolution.
- **`internal` visibility is load-bearing for tests.** Tests rely on the generated `InternalsVisibleTo "tests"`; renaming the test project or removing that assembly-info attribute will break test access to internal members.
- **Verbosity gating.** Output methods short-circuit based on the current `Verbosity.Level`; bypassing the `Is*`/`Verbosity` checks will emit text in modes (e.g. `Quiet`) where it should be suppressed. The progress bar is also disabled in `Quiet`/`Debug`.
- **Markup tag format.** Rendering depends on the markup syntax (`<c:...>text</c>` and short forms); changing tag parsing or emitting unbalanced tags will corrupt output and the expected-output fixtures under `tests/data/`.
- **Output composition contracts.** `CombinedOutput` and `NoMarkup` must keep forwarding every `IOutput` member; dropping a member or changing fan-out/strip behavior silently breaks composed outputs.
- **Tag format for publishing.** Only tags matching `[0-9]+\.[0-9]+\.[0-9]+` trigger `publish.yaml`; a differently-formatted tag will not publish.
