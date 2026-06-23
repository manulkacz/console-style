# Examples

All runnable code for the skill lives here. Each example is self-contained and assumes `open Feather.ConsoleStyle` at the top of the file. Examples are ordered by increasing complexity.

## Basic

Single instance, common single-line outputs. `Write`/`WriteLine` never add date/time; `Message` may, depending on `Style.ShowDateTime`.

```fsharp
open Feather.ConsoleStyle

let console = ConsoleStyle()

console.Title "Hello World!"
console.Section "Setup"
console.Message "A simple message"
console.Success "Done"
console.Error "Something went wrong!"   // goes to stderr
console.NewLine()
```

## Type-safe formatting overloads

Each text member has overloads for up to 5 typed format arguments; beyond that, format with `sprintf` and pass the result.

```fsharp
console.Message("Format %s parameter", "one")
console.Message("Format %s, %s parameter", "one", "two")
console.Message("Format %s, %d and %d parameter", "one", 2, 3)
console.Message(sprintf "Format %s, %s, %s and %s parameter" "one" "two" "three" "more ...")
```

## Lists and options

```fsharp
console.List [ "line 1"; "line 2" ]

console.Messages "-prefix-" [ "line 1"; "line 2" ]

console.Options "WebApi options" [
    [ "first";  "desc 1" ]
    [ "second"; "desc 2" ]
]

console.SimpleOptions "WebApi options" [
    [ "first";  "desc 1" ]
    [ "second"; "desc 2" ]
]

console.GroupedOptions ":" "Grouped options" [
    [ "first";         "desc 1" ]
    [ "group:first";   "desc"; "group 1" ]
    [ "group:second";  "desc"; "group 2" ]
    [ "second";        "desc 2" ]
]
```

## Inline markup

Markup tag shape is `<c:fg|bg:bg|flags>text</c>`. Flags: `b` bold, `d` dim, `i` italic, `u` underline, `r` reverse, `s` strikethrough. Colors are normalized (case and `-`/`_` are interchangeable) and may be names or `#RRGGBB[AA]`.

```fsharp
console.Message "Hello <c:green>world</c>!"
console.Message "<c:red>Hello</c> <c:green>world</c>!"
console.Message "<c:black|bg:red>black on red</c>"
console.Message "<c:|bu>bold and underlined</c>"
console.Message "<c:#D20000|bg:blue|bdiurs>over formatted</c>"
```

## User input

```fsharp
let name = console.Ask "What's your name?"
let field = console.Ask("What's your %s?", "name")
```

## Table

```fsharp
console.Table [ "Key"; "Value" ] [
    [ "alpha"; "1" ]
    [ "beta";  "2" ]
]
```

## Tabs

```fsharp
[ "red"; "green"; "yellow"; "blue" ]
|> List.map (fun color -> { Tab.parseColor color "Sample" with Value = Some color })
|> console.Tabs

// Fixed tab width
[ "#ed1017"; "#67c355"; "#f3d22b"; "#1996f0" ]
|> List.map (fun color -> { Tab.parseColor color "Sample" with Value = Some color })
|> fun tabs -> console.Tabs(tabs, 10)
```

## Progress bar

```fsharp
let total = 10
let progressBar = console.ProgressStart "Starting..." total

for _ in 1 .. total do
    console.ProgressAdvance progressBar

console.ProgressFinish progressBar
```

## Verbosity

```fsharp
let console = ConsoleStyle(Verbosity.Verbose)

// change it on the fly
console.Verbosity <- Verbosity.Debug

if console.IsVerbose() then
    console.Message "Extra detail shown only from Verbose upward"
```

## Custom style and tags

Override `Style.defaults` and register reusable named tags. `createAndParseMarkup` returns a `Result`; `orFail` unwraps it (throws on error).

```fsharp
let style =
    { Style.defaults with
        Indentation = Indentation "  "
        CustomTags = [
            CustomTag.createWithMarkup (TagName "highlight") {
                Markup.empty with
                    Bold = true
                    Foreground = Some "black"
                    Background = Some "red"
            }
            CustomTag.createAndParseMarkup (TagName "service") ":#0b6695|bg:#f79333|u" |> orFail
            { Tag = TagName "name"; Markup = MarkupString.create "#23ae91" }
        ] }

let console = ConsoleStyle(style)

console.Section "Custom tags"
console.Message "Now the <highlight>custom tags</highlight> example"
console.Table [ "Tag"; "Value" ] [
    [ "service"; "<service>demo-context</service>" ]
    [ "name";    "<name>ServiceA</name>" ]
]
```

## Capturing output in tests

`BufferOutput` accumulates writes in memory; `Fetch()` returns and clears the main buffer (`FetchError()` for stderr). It is `IDisposable`, so bind it with `use`.

```fsharp
use bufferedOutput = Output.BufferOutput(Verbosity.Normal)
let console = ConsoleStyle(bufferedOutput)

console.Message "Hello"

let content: string = bufferedOutput.Fetch()
// assert against `content`
```

## Writing to a stream

```fsharp
use stream = new System.IO.MemoryStream()
use streamOutput = Output.StreamOutput(Verbosity.Normal, stream)
let console = ConsoleStyle(streamOutput)

console.Message "Written to the stream"
```

## Combining outputs

`CombinedOutput.combine` (operator `<+>`) fans writes out to several targets. All combined outputs must share the same `Verbosity`.

```fsharp
open Feather.ConsoleStyle.Output.CombinedOutput.Operators

use buffer = Output.BufferOutput(Verbosity.Normal)
let consoleOut = Output.ConsoleOutput(Verbosity.Normal)

let combined = consoleOut <+> buffer
let console = ConsoleStyle(combined)

console.Message "Goes to console and buffer"
let captured = buffer.Fetch()
```

## Full workflow

```fsharp
open Feather.ConsoleStyle

let run () =
    let console = ConsoleStyle(Verbosity.Verbose)

    console.MainTitle "DemoSystem"
    console.Title "Startup"

    console.SimpleOptions "Options:" [
        [ "option1"; "The <c:magenta>first</c> option"; "<c:yellow>[default: \"foo\"]</c>" ]
        [ "option2"; "The <c:magenta>second</c> option" ]
    ]

    let total = 3
    let bar = console.ProgressStart "Processing..." total
    for _ in 1 .. total do
        console.ProgressAdvance bar
    console.ProgressFinish bar

    console.Table [ "Component"; "Status" ] [
        [ "WebApi"; "<c:green>ready</c>" ]
        [ "Worker"; "<c:green>ready</c>" ]
    ]

    console.Success "All set"
```
