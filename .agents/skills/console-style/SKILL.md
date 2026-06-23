---
name: console-style
description: Use whenever generating or reviewing F# code that does styled console I/O via the ConsoleStyle class - calls like Title, Section, SubTitle, MainTitle, Message, Write, WriteLine, Error, Warning, Success, Note, List, Options, SimpleOptions, GroupedOptions, Table, Tabs, Ask, or progress bars (ProgressStart, ProgressAdvance, ProgressFinish). Trigger also on inline markup tags (<c:red|bg:blue|bu>...</c>), CustomTag/Style.defaults configuration, Verbosity levels (Quiet/Normal/Verbose/VeryVerbose/Debug), redirecting or capturing output through IOutput implementations (ConsoleOutput, BufferOutput, StreamOutput, PrintOutput, NoMarkup, CombinedOutput), and capturing styled output in tests with BufferOutput.Fetch(). Applies to the Feather.ConsoleStyle NuGet package and `open Feather.ConsoleStyle`.
---

# Console-Style

Library: [FeatherTools/console-style](https://github.com/FeatherTools/console-style) NuGet: `Feather.ConsoleStyle`

## Purpose

`Feather.ConsoleStyle` is an F# library that removes the repetitive work of styling console command I/O. It provides a single `ConsoleStyle` entry point for titles, sections, status messages, lists, options, tables, tabs, progress bars and user prompts, plus an inline markup syntax for colors and text decoration. Output target and verbosity are pluggable, so the same calls can print to the console, a stream, or an in-memory buffer.

## When to Use

- Building or reviewing an F# console application/command that prints structured, colored output.
- You need titles, sections, tables, option lists, tabs, or progress bars without hand-rolling ANSI codes.
- You want to gate output by verbosity level, or capture styled output in tests.
- You need inline color/decoration via markup tags inside otherwise plain strings.

## When NOT to Use

- Non-console output (web responses, structured logging sinks, file formats like JSON/CSV).
- You need a full TUI framework with interactive widgets, layout, or input forms beyond a single `Ask` prompt.
- Plain `printfn` is sufficient and no styling, verbosity, or output redirection is required.

## Main Concepts

- `ConsoleStyle` — the main class; one instance exposes every output/input member. Construct with defaults, a `Verbosity.Level`, an `IOutput`, a `Style`, or both.
- `IOutput` — interface abstracting the write target; implementations are `ConsoleOutput`, `PrintOutput`, `BufferOutput`, `StreamOutput`, `NoMarkup`, and `CombinedOutput`.
- `Verbosity.Level` — `Quiet | Normal | Verbose | VeryVerbose | Debug`; higher levels add information, `Quiet` suppresses all but input prompts.
- `Style` — record controlling underlines, indentation, date/time display, block length, and custom tags; `Style.defaults` is the baseline to override.
- Markup — inline tag syntax `<c:fg|bg:bg|flags>text</c>` for foreground/background color and bold/dim/italic/underline/reverse/strikethrough.
- `CustomTag` — a named markup alias usable as its own tag (e.g. a `<service>` tag), registered through `Style.CustomTags`.
- `Tab` — a colored labelled cell with an optional value, rendered by `Tabs`.
- `ProgressBar` — handle returned by `ProgressStart`, advanced and finished through `ConsoleStyle` members; supports child bars.

## Related Libraries

- `Colorful.Console` / Figlet fonts — back the `MainTitle` figlet rendering.
- `shellprogressbar` (Mpdreamz/ShellProgressBar) — backs the default progress bar implementation.

## Keywords for Search

Feather.ConsoleStyle, ConsoleStyle, F# console output, console styling, SymfonyStyle, Title, MainTitle, SubTitle, Section, Message, Write, WriteLine, Error, Warning, Success, Note, List, Messages, Options, SimpleOptions, GroupedOptions, Table, Tabs, Ask, prompt, ProgressStart, ProgressAdvance, ProgressFinish, progress bar, markup, color tags, ANSI, CustomTag, TagName, MarkupString, Style, Style.defaults, Underline, Indentation, ShowDateTime, Verbosity, Quiet, Verbose, Debug, IOutput, ConsoleOutput, BufferOutput, StreamOutput, PrintOutput, NoMarkup, CombinedOutput, Fetch, capture output, Tab, Figlet

## Reference Files

- For core principles, recommended API usage, error handling, composition, integration, naming conventions, and testing guidance, read `references/preferred-patterns.md`.
- For known pitfalls, incorrect assumptions, and legacy/avoid guidance in mistake → why → fix form, read `references/anti-patterns.md`.
- For worked, self-contained code examples ordered by increasing complexity, read `references/examples.md`.
