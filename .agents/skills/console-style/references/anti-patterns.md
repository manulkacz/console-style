# Anti-Patterns

Each entry is **mistake → why → fix**. Conventions assume `open Feather.ConsoleStyle`. Concrete code lives in `examples.md`; this file only references it.

## Common Mistakes

- **Passing more than 5 format arguments to a member call.**
  Why: the typed overloads only go up to 5 arguments, so a 6th argument will not compile.
  Fix: format with `sprintf` and pass the single resulting string. See `examples.md` → "Type-safe formatting overloads".

- **Combining outputs that have different `Verbosity` levels.**
  Why: `CombinedOutput` requires all combined outputs to share the same verbosity and throws otherwise.
  Fix: construct every output with the same `Verbosity.Level` before combining. See `examples.md` → "Combining outputs".

- **Expecting normal output under `Quiet`.**
  Why: at `Quiet` only input prompts (`Ask`) produce output; other writes are suppressed and some components are not even initialized.
  Fix: use `Normal` or higher when output must appear, and reserve `Quiet` for input-only flows.

- **Assuming `Write`/`WriteLine` add a date/time prefix.**
  Why: only `Message` (and similar semantic members) honor `Style.ShowDateTime`; `Write`/`WriteLine` never prefix.
  Fix: use `Message` when you want the configured date/time prefix; use `Write`/`WriteLine` only for raw lines.

- **Not disposing `BufferOutput` / `StreamOutput`.**
  Why: both implement `IDisposable`; leaving them undisposed can leak the underlying buffer/stream.
  Fix: bind them with `use`. See `examples.md` → "Capturing output in tests" and "Writing to a stream".

- **Calling `Fetch()` and expecting it to be non-destructive.**
  Why: `Fetch()` returns and clears the buffer; a second call returns only output written since the first.
  Fix: capture the result of a single `Fetch()` call and assert against that value.

- **Putting literal `<` / `>` in styled text and expecting them verbatim.**
  Why: angle brackets are parsed as markup tags, so unintended sequences may be consumed or mis-rendered.
  Fix: avoid stray `<c:...>`-shaped sequences in dynamic text, or route through `NoMarkup` / `RemoveMarkup` when markup must be ignored.

- **Reporting errors through `Message` with red markup.**
  Why: that writes to `stdout`, so failures are not separable from normal output.
  Fix: use `Error`, which writes to `stderr`.

## Do Not Use / Avoid

- **Avoid building styled strings with manual ANSI escape codes.**
  Why: it bypasses `Style`, breaks verbosity gating, and is not portable across the output targets.
  Fix: use markup tags and the semantic members so styling stays centralized. See `examples.md` → "Inline markup".

- **Avoid driving the progress bar through anything other than the `ConsoleStyle` progress members.**
  Why: bypassing them detaches the bar from the configured output and verbosity.
  Fix: use `ProgressStart` / `ProgressAdvance` / `ProgressFinish` (and the child variants). See `examples.md` → "Progress bar".

- **Avoid `orFail` on `createAndParseMarkup` when an invalid tag should not abort.**
  Why: `orFail` throws on a parse error, turning a recoverable condition into a crash.
  Fix: keep the `Result` and pattern-match it, using `orFail` only for setup that must fail fast. See `examples.md` → "Custom style and tags".

## Wrong Abstractions

- **Creating a new `ConsoleStyle` per call site.**
  Why: each instance carries its own output/style/verbosity, so scattered instances drift in configuration.
  Fix: construct one instance and pass it around.

- **Reaching for this library as a general TUI/layout toolkit.**
  Why: it targets styled sequential output and a single `Ask` prompt, not interactive widgets or screen layout.
  Fix: use a dedicated TUI library when you need interactive components.
