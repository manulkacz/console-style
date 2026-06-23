# Preferred Patterns

Conventions assume `open Feather.ConsoleStyle`. Code is not duplicated here; named examples in `examples.md` are referenced where a concrete snippet helps.

## Core Principles

- Create one `ConsoleStyle` instance and pass it where output is needed, rather than constructing it ad hoc per call. The instance carries the output target, style, and verbosity.
- Choose the output target by scenario at construction time: console for normal runs, `BufferOutput` for tests, `StreamOutput` for redirection, `CombinedOutput` to mirror to several targets.
- Treat verbosity as the primary switch for how much is printed. Let the library skip output below `Normal`; do not pre-filter with your own conditionals unless you genuinely need to avoid expensive work — in that case guard with the `Is*()` checks.
- Use the semantic members (`Title`, `Section`, `Success`, `Error`, `Warning`, `Note`, `Options`, `Table`) instead of assembling styled strings by hand, so styling stays consistent and centralized in `Style`.

## Recommended API Usage

- Prefer the typed format overloads (up to 5 arguments) over building strings manually; they stay type-safe and compiler-checked. For more than 5 arguments, format with `sprintf` and pass the single result. See `examples.md` → "Type-safe formatting overloads".
- Pick the title member by level of prominence: `MainTitle` (figlet banner) → `Title` → `SubTitle` → `Section`. Use `Message`/`WriteLine` for body text.
- Use `Message` when date/time prefixing should follow `Style.ShowDateTime`; use `Write`/`WriteLine` when the line must never be prefixed.
- For option-style help output, choose `Options` (dash prefix), `SimpleOptions` (no prefix), or `GroupedOptions` (group by a separator). See `examples.md` → "Lists and options".
- Build `Tabs` cells with `Tab.parseColor` and override `Value` via record update. See `examples.md` → "Tabs".

## Error Handling

- `CustomTag.createAndParseMarkup` returns `Result<CustomTag, string>` because parsing can fail on empty or invalid input. Unwrap with `orFail` only when an invalid tag should abort setup; otherwise pattern-match the `Result` and handle the error path. See `examples.md` → "Custom style and tags".
- `Error` writes to `stderr`; rely on it for failure reporting instead of routing red text through `Message`.

## Composition

- Combine outputs with `CombinedOutput.combine` or the `<+>` operator to fan a single set of calls out to multiple targets (e.g. console plus an in-memory buffer). All combined outputs must share the same `Verbosity`; nested combinations are flattened automatically. See `examples.md` → "Combining outputs".
- Compose `Style` from `Style.defaults` using record-update syntax, changing only the fields you need (indentation, underlines, date/time, custom tags).

## Integration with Other Libraries

- `MainTitle` renders through Colorful/Figlet; the plain overload is enough for most cases, and figlet-font overloads exist when a specific font is required.
- The default progress bar is backed by ShellProgressBar. Drive it only through the `ConsoleStyle` progress members (`ProgressStart`, `ProgressAdvance`, `ProgressFinish`, and the child variants) so it integrates with the configured output. See `examples.md` → "Progress bar".

## Naming Conventions

- Wrap raw values in their single-case types when configuring style: `TagName`, `Indentation`, `Underline`, `MarkupString`.
- Keep markup color names normalized-friendly; the library accepts case and `-`/`_` variants, plus `#RRGGBB[AA]` hex.

## Testing Recommendations

- Use `BufferOutput` to capture styled output, then assert on `Fetch()` (and `FetchError()` for stderr). Bind it with `use` so it is disposed. See `examples.md` → "Capturing output in tests".
- To assert on text without markup noise, wrap an output in `NoMarkup`, or strip markup from a captured string via `console.RemoveMarkup`.
- Set an explicit `Verbosity.Level` in tests so assertions are stable regardless of the default.
