---
Title: Guinevere
Description: Build GPU-accelerated C# interfaces with immediate-mode layout, composable shapes, Excalibur controls, charts, graphs and a dockable profiler across platforms.
Params:
  The: The UI
  Logo: '/guinevere-badge.svg'
  SocialImage: '/images/social-guinevere.avif'
---

{{< project-hero >}}

## C# interfaces, from drawing commands to application panels

Guinevere is the UI framework behind MASS4's Turian Studio and Gaya application shells. It brings layout, drawing, input and styling together in C#, with Excalibur supplying the controls those applications need: menus, text fields, tables, tabs, dialogs and dockable panels. On top of that sit charts, an editable node-graph canvas, a virtualized text editor and a profiler that docks into your own application.

The workflow is immediate mode. Your code describes the interface for the current frame. You can place a shape at explicit coordinates, ask the layout engine for a rectangle, or assemble a screen from ready-made controls. All three approaches share the same frame, the same layout pass and the same styling cascade, so a custom-drawn widget can sit inside a docked panel of stock controls without bridging any abstraction gap.

Every distance in the framework, from a gap between buttons to the bounds of a popup, is a single `Size` type. Pixels, percentages, ratios, expansion and content size compose as additive contributions and interpolate continuously, which makes layout states animatable without a discrete mode switch.

Packages target .NET 10 and .NET 11, and rendering integrations cover OpenGL or Vulkan through Silk.NET, OpenTK and Raylib-cs on Windows, Linux and macOS.

> The APIs are still evolving. Compatibility is not guaranteed between package versions.

## Your first program

Two packages are enough to open a window:

```powershell
dotnet add package MASS4.Guinevere
dotnet add package MASS4.Guinevere.OpenGL.SilkNET
```

A frame callback receives the `Gui` and draws into it:

```cs
using Guinevere;
using Guinevere.OpenGL.SilkNET;

var gui = new Gui();
using var win = new GuiWindow(gui);

win.RunGui(() =>
{
    gui.DrawRect(gui.ScreenRect, Color.Blue);
    gui.DrawText("Hello, world!");
});
```

Guinevere processes that callback twice per frame: a build pass resolves identity and layout, then a render pass emits drawing commands. State changes that alter the widget tree should be applied between frames or through a control's own signal, so both passes see the same structure. In idiomatic code this is a non-issue; the layout results are stable from the first frame, with no settle-up period.

## A first screen with layout, animation and input

Most real screens combine layout nodes, explicit geometry and time. The program below centers a panel with a margin, computes a triangle around a node's center every frame, and animates it with elapsed time. The node supplies the anchor point; the drawing code owns the vertex math.

```cs
using Guinevere;
using Guinevere.OpenGL.Raylib;

public class Program
{
    public static void Main()
    {
        var gui = new Gui();
        var win = new GuiWindow(gui);

        win.RunGui(() =>
        {
            gui.DrawRect(gui.ScreenRect, Color.Gray);
            gui.DrawWindowTitlebar();

            using (gui.Node().Expand().Gap(40).Margin(40).AlignContent(0.5f).Enter())
            {
                gui.DrawBackgroundRect(Color.Black, radius: 20);

                float time = gui.Time.Elapsed * 2;
                Vector2 center = gui.Node(200, 200).Rect.Center;
                Vector2 p1 = center + new Vector2(-100 * Cos(time), -100 + Sin(time) * 10);
                Vector2 p2 = center + new Vector2(+100 * Cos(time), -100 - Sin(time) * 10);
                Vector2 p3 = center + new Vector2(0, 100);

                gui.DrawTriangle(p1, p2, p3, Color.Red, Color.Green, Color.Blue);
                gui.DrawText("Hello, Triangle!", color: Color.White, fontSize: 50);
            }
        });
    }
}
```

From here the framework splits into layers you adopt as a screen needs them. Layout computes rectangles. Shapes define geometry. Input attaches interaction. Excalibur supplies finished controls. The rest of this page walks through them in that order, then covers the add-on packages: tables, charts, graphs, text editing, profiling and styling.

## Layout: rectangles your drawing code can use

Layout runs on its own pass and computes geometry independently of drawing and input. Draw without creating layout nodes at all if a screen is pure geometry; ask the engine for rectangles when you want them.

One type, `Size`, covers every distance. Plain numbers are pixels, `Size.Percentage`, `Size.Ratio`, `Size.FitContent`, `Size.Expand` and `Size.FitLargest` describe the flexible cases, and contributions compose with ordinary operators:

```cs
// A continuous move from a fixed width to half the parent.
var width = Size.Lerp(Size.Pixels(120), Size.Percentage(0.5f), progress);
gui.Node().Width(width).Height(80);

// Contributions compose directly; padding can follow the parent too.
gui.Node()
    .Width(Size.FitContent() + Size.Pixels(24))
    .Padding(Size.Percentage(0.02f));
```

Because sizes are values rather than mode flags, the same expression can cross from content-based sizing to expansion mid-animation, something CSS layouts cannot express:

```cs
gui.Node().Width(Size.Lerp(Size.FitContent(), Size.Expand(), t));
```

A `Size` can also take a fraction of another node's resolved size. The reference is resolved during layout, which reports stale or cyclic references instead of misrendering:

```cs
var width = Size.PercentOf(otherNode, 0.5f);
gui.Node().Width(width).Height(Size.PercentOf(otherNode, 0.25f));
```

Free space distributes through expanding gaps and margins, and alignment is a plain float from 0 to 1, so it can be driven by anything:

```cs
using (gui.Node().Expand().Direction(Axis.Horizontal).Gap(Size.Expand()).Margin(30).Enter())
{
    gui.Node().AlignContentX(0.5f + 0.5f * MathF.Sin(time));
}
```

Layout nodes carry four rectangle views for every purpose: `Rect` with padding, `OuterRect` with padding and margin, `InnerRect` without them, and `ContentRect`. A node is a handle you can pass around; another function can add children, change properties, reparent it or remove it during the frame, and re-entering a node later restores the drawing state it had when its scope was created:

```cs
gui.SetZIndex(1);
gui.SetFontSize(13);
using (gui.Node().Enter())
{
    gui.SetZIndex(30);
    gui.SetFontSize(40);
    // drawn large and on top
}
// Font size is 13 and z-index is 1 again, at any nesting level.
```

Representative layout trees resolve with zero steady-state allocations, and deep chains scale linearly at roughly 48 to 49 nanoseconds per node on the benchmark machine [^1]. Details such as wrapping, pivots, offsets and flow direction follow the same `Size` model.

[^1]: Fixture-specific measurements, not a timing guarantee for an arbitrary application.

## Shapes, effects and rendering

Geometry is composed signed distance fields (SDFs), which keeps shape data compact and resolution-independent. A definition is separate from its screen position, so `Shape.Circle(100)` can be drawn in many places, act as a hit area, and clip content, all from one object:

```cs
var center = gui.ScreenRect.Center;

var combined = Shape.Circle(60) + Shape.Rectangle(80, 40);
gui.DrawShape(center, combined);

var hit = gui.GetInteractable(center, Shape.Circle(100));
if (hit.OnHover()) gui.DrawBackgroundRect(Color.LightBlue);
if (hit.OnClick()) Open(hit);

gui.SetClipArea(gui.CurrentNode, Shape.Circle(80));
```

Drawing overloads that take an explicit color emit direct primitive commands; geometry-only overloads return a mutable shape that effects stack onto, in declaration order:

```cs
gui.DrawShape(center, Shape.Circle(100))
    .LinearGradientColor(Color.Red, Color.Blue, 45f)
    .InnerShadow(Color.Black, new Vector2(0, 2), blurRadius: 5, spread: -2)
    .OuterShadow(Color.Gray, new Vector2(2, 2), blurRadius: 8, spread: 0);
```

Shapes at the same z-index share a draw call, including their stacked effects. Node scopes restore color, font, transform and z-index on exit.

The drawing API records commands in each node's `DrawList`; a rendering integration replays those lists, sorted by z-index, onto a Skia canvas. Custom drawing plugs in as an `IDrawable`, and rendering is on-demand by default: an unchanged frame does not submit work again.

One cost to budget for: composing many shapes or stacking effects increases fragment work, and each offset shadow may re-evaluate the shape per fragment. Large thin shapes can also spend work on pixels outside their visible area. SVG icons through the Svg package cover iconography; a general vector-mesh API is planned.

## Input: three levels, from raw keys to controller focus

Raw device state exposes cursor positions, held keys, joystick axes and key transitions:

```cs
if (gui.Input.OnKeyDown(Key.Space)) Jump();
```

DOM-style events register in the build pass and dispatch at the start of the next frame, with capture, target and bubble phases. `PreventDefault` hides a handled edge from polled input and `StopPropagation` ends bubbling; an element can also receive events even after another element consumes them:

```cs
using (gui.Node().Cursor(PointerCursor.Hand).Enter())
{
    gui.On<ClickEvent>(e => Select(e.TargetId));
}
```

Interactables handle hit testing and gestures over rectangles or shapes, with input ordering following z-index and draw order, so overlapping elements block each other predictably. Beyond the pointer and keyboard, controllers expose semantic accept, cancel, context and directional edges with remapped glyphs, and touch contacts support independent capture, pressure where available, and optional tap, swipe, pinch and rotation gestures. Focus uses navigation scopes, so popups and dialogs can keep Tab cycling inside their visible controls.

## Excalibur: the application control set

[`MASS4.Guinevere.Excalibur`](https://www.nuget.org/packages/MASS4.Guinevere.Excalibur/) packages the controls Turian Studio and Gaya are built on: buttons, inputs, menus, trees, tables, tabs, dialogs, toasts and docking. Add the package and call its extension methods on `Gui`.

```powershell
dotnet add package MASS4.Guinevere.Excalibur
```

Widgets take `Content` for text, icons or nested widgets, return their layout node, and accept optional `id` and `classes` at the end of the parameter list. Interactive widgets return a `ControlNode`, which converts to `bool` for any event and carries signals like `Clicked`, `Changed` and `Submitted` after a fluent chain:

```cs
if (gui.Button("Run").Width(120).Clicked) Run();
gui.Checkbox(ref _enabled, "Enable feature");
gui.TextInput(ref _name, placeholder: "Your name");

if (gui.ButtonGroup(["Cut", "Copy", "Paste"], out var clicked)) Run(clicked);
gui.ButtonGroup(ref _align, ["Left", "Center", "Right"]);

gui.Tabs(ref _activeTab, tabs =>
{
    tabs.Tab("Home", () => gui.DrawText("Home content", 12, Color.Gray));
    tabs.Tab("Settings", () => gui.DrawText("Settings content", 12, Color.Gray));
});
```

The set spans actions (`Button`, `ButtonGroup`, `ImageButton`), selection (`Checkbox`, `Toggle`, `RadioButton`, `RadioGroup`, `Dropdown`, `MultiDropdown`, `EnumDropdown`), text and values (`TextInput`, `PasswordInput`, `TextArea`, `NumberField`, `Slider`, `ObjectField`, `ColorPicker`, `NineSliceEditor`), display (`Image`, `ProgressBar`, `WrappedText`, `Toast`), navigation (`Tabs`, `TabBar`, `TabStrip`, `PillTabs`, `VerticalTabs`, `Breadcrumb`, `TreeView`, `FileBrowser`, `AppBar`), menus and overlays (`MenuBar`, `Flyout`, `CascadeMenu`, `ContextMenu`, `Popup`, `ModalPopup`, `Dialog`, `Tooltip`) and data layout (`Table`, `Splitter`, `DockSpace`, `DockLayout`).

Menus, docking and the file dialog are the parts application shells lean on hardest:

```cs
gui.MenuBar(menus => menus.Collapsible()
    .Menu("File", file =>
    {
        file.Item("New", NewFile, "Ctrl+N");
        file.CheckItem("Autosave", () => _autosave, v => _autosave = v);
        file.Submenu("Export", export => export.Item("PNG", () => Export("png")));
    }));
```

Docking supports persistent split, tab, floating and reorderable layouts, and the asynchronous, virtualized file dialog keeps directory loading out of the frame loop, including for custom filesystem providers:

```cs
var layout = new DockLayout
{
    Root = new DockSplit(Axis.Horizontal, new DockLeaf("files"), new DockLeaf("editor"), 0.4f)
};
gui.DockSpace(layout,
    panelInfo: id => new DockPanelInfo("Files"),
    renderPanel: (id, g) => g.DrawText(id));

var files = new FileDialogState();
files.Open(new FileDialogRequest { Mode = FileDialogMode.OpenFile, Title = "Open scene" });
gui.FileDialog(files);
```

![The Excalibur control gallery, with dockable panels, themed widgets and the text editor](controls.webp)

## Tables, one widget among many

`Table` is an Excalibur widget like any other, sized and styled through the same layout and PSS systems. Its specialization is scale: rows come from a `ITableViewSource<TRow>` that answers the frame's count and visible-range queries, so a million-row collection costs the same as a pageful. Typed columns read their values directly from each row, without boxing or string dispatch:

```cs
var columns = new TableColumns<Item>(
[
    TableColumn<Item>.Of("Name", x => x.Name, width: TableLength.Star(2)),
    TableColumn<Item>.Of("Size", x => x.Size, width: 90f, classes: ["end"]),
    TableColumn<Item>.Row("Actions", renderer: new ActionsRenderer()),
]);
var source = new ListTableSource<Item>(items, x => x.Id);

gui.Table(_tableState, source, columns);
```

Selection, sorting and column settings track row identity rather than positions, so they survive sorting and refresh. Headers support resize, reorder, hide and multi-key sort, and `TableState.Save()` and `Restore()` persist column choices between sessions. `StreamingTableSource<TRow>` accepts thread-safe appends in fixed-size chunks for data that arrives while the table is on screen.

## Charts: data, plots and traces

[`MASS4.Guinevere.Charts`](https://www.nuget.org/packages/MASS4.Guinevere.Charts/) draws Cartesian lines, bars, scatter plots, bubbles and histograms, plus pie, donut, radar, timeline and flame views, into Guinevere's own drawing pipeline. It provides geometry, transforms and hit tests rather than a parallel plot model: chart results map back to source indices, so a hover on a point is a hover on your datum.

![The Guinevere charts gallery with a line series, a reference series and a hover tooltip](charts.webp)

Cartesian ranges support pan, pointer-anchored zoom, numeric ticks, grids and scales on any edge. Bars group, stack or group-stack in either orientation; pie and donut segments share one API for partial arcs and concentric rings; radar axes scale independently so one view can compare different units; timeline and flame views clip intervals to rows and time ranges and build breadcrumb paths back to the selected source event.

Large ordered series use `CartesianTransforms.DecimateVisible`, which retains bucket highs and lows without dropping spikes and returns indices into the original data:

```sh
dotnet run --project Examples/Example-04-Charts
```

## Graphs: editable node canvases

[`MASS4.Guinevere.Graphs`](https://www.nuget.org/packages/MASS4.Guinevere.Graphs/) supplies the virtualized graph canvas shown in the shots below, over the headless `MASS4.Graph` model that owns topology, payloads, validation and history. The GUI package carries no parallel document model: what you see is a view description of live graph state.

```sh
dotnet run --project Examples/Example-02-Graph
```

![The graph playground showing a material graph with previews](graphs.webp)

The camera works in world coordinates and only visible elements build layout controls, though every element stays available for logical navigation and accessibility metadata. Keyboard and pointer editing run through the same commands: marquee selection, group move, align and distribute, clipboard cut/copy/paste, connection previews with validation diagnostics, and undoable layout changes. Nodes, links, badges and ports are styled with ordinary PSS selectors, so brick or plug-in authors can theme a graph without touching graph code.

Domain payloads stay opaque to the package. The shader and video-compositor samples show how a domain plugs in its own presenters and previews without adding engine dependencies.

## Text editing, rich text and Markdown

The optional [`MASS4.Guinevere.Excalibur.TextEditor`](https://www.nuget.org/packages/MASS4.Guinevere.Excalibur.TextEditor/) package keeps large documents in SumTree v2 persistent buffers and lays out only the visible lines. It is a full editor control: gutter with folds and line highlights, find and replace, multiple carets, rectangular selection, indentation and comment commands, line moves and undo groups. Every command is named, so menus, scripts and tests run exactly what a key press runs.

```cs
var editor = new TextEditorState(source, LanguageServices.ForLanguage("glsl"));

// Every frame:
gui.TextEditor(editor);
```

`LanguageServices` supplies syntax highlighting plus asynchronous diagnostics, folding, completion and hover providers over immutable snapshots. One shared text layout and shaper feeds `DrawText`, `DrawRichText`, wrapped labels, streaming Markdown and the editor, so code blocks in a still-arriving document highlight as tokens arrive. The built-in shaper maps one glyph per character with kerning; the optional [`MASS4.Guinevere.TextShaping`](https://www.nuget.org/packages/MASS4.Guinevere.TextShaping/) package adds full OpenType shaping through HarfBuzz, covering ligatures, mark positioning and complex scripts:

```cs
gui.TextShaper = ComplexTextShaper.Instance;
```

Editor colors come from PSS, including syntax token kinds and diagnostic states, so a theme re-skins the editor along with everything else.

## DevTools: a profiler that docks

`MASS4.Guinevere.Profiling` captures scoped frame timings and counters from an attached application. `MASS4.Guinevere.DevTools` inspects them in a GUI with its own clock, input and stylesheets, so pausing to inspect a slow frame does not become part of that frame's work.

![The Guinevere profiler showing frame history, a flame timeline and dockable panels](profiler.webp)

Pick a frame from the 300-frame history strip, then walk its flame timeline and per-scope min/median/max table. Search a trace, follow parent breadcrumbs, pause on frames over a threshold, step one frame at a time, or export and import a capture for later analysis. Panels dock, split, float and persist; F6 moves panel focus, F8 pauses, F10 steps. Skins are ordinary PSS sheets, and light and dark themes ship built in.

```sh
dotnet run --project Examples/Example-03-Profiler -- --headless preview.png
```

Because profiles are captures rather than screen state, capture from any application: the profiler view is replaceable, and the capture format works above the target UI.

## Styling: themes as files

[`MASS4.Guinevere.Styling`](https://www.nuget.org/packages/MASS4.Guinevere.Styling/) adds runtime `.pss` stylesheets with nested selectors, `>` child selectors, custom modifiers, layered `$tokens`, `@const` metadata and `#inherit(...)` variants. Excalibur's default dark base sheet lives under every application sheet, so a color theme is just a token sheet layered on top; built-in light, mono-light and mono-dark overlays are also plain `.pss` files.

```cs
gui.StyleSheets.Add(StyleSheet.Parse("""
    $accent = #88c0d0;
    button.danger { background-color = #dc3545; color = #ffffff; :hover { background-color = #c82333; } }
    """));

if (gui.Button("Delete", classes: ["danger"])) Delete();
```

Tokens inherit into subtrees, so a scoping block can restyle everything it contains:

```cs
using (gui.Node().Enter())
{
    gui.SetStyleToken("surface", Color.FromArgb(255, 40, 44, 52));
    gui.Button("Dark");
}
```

And ordinary selectors reach the visual internals of built-in controls, no control-code changes required:

```pss
slider.volume > track { height = 8; border-radius = 4; }
slider.volume > thumb { width = 18; height = 18; border-radius = 50%; }
slider.volume:focus > thumb { outline = 2px solid $accent; outline-offset = 3; }
```

Value expressions include arithmetic, `calc()`, `min`/`max`/`clamp` and color functions; keyframes, springs, tweens and property transitions work today. Reload is safe by construction: a failed reload keeps the last valid sheet. Each control publishes the element name, classes, states and properties it reads, so themes can be authored against a contract rather than by reading control source. `ExcaliburStyles.ValidateBaseSheet` checks a base-sheet replacement before `SetBaseSheet` accepts it.

## Headless checks and screenshots

The `MASS4.Guinevere.Scripting` package drives a real frame loop with no window. A script moves the pointer, presses keys, drags, dumps a frame and asserts a result, and the same player runs in CI:

```json
{
  "width": 1400,
  "height": 900,
  "steps": [
    { "action": "move", "x": 40, "y": 59 },
    { "action": "press", "button": "left" },
    { "action": "move", "x": 1220, "y": 300 },
    { "action": "dump", "path": "mid-drag.png" },
    { "action": "release", "button": "left" }
  ]
}
```

```cs
var script = InputScript.FromJson(File.ReadAllText(path));
var player = new InputScriptPlayer(input, outputDirectory: "artifacts");
var passed = player.Play(script, gui, DrawMyUi);
```

The chart gallery, profiler and drawing benchmarks all have software-surface runs, so the screenshots in this document come from Examples 50, 04, 02 and 03, rendered through the same software path a CI job uses.

## Packages

```powershell
dotnet add package MASS4.Guinevere
dotnet add package MASS4.Guinevere.OpenGL.SilkNET
```

| Package | Adds |
| --- | --- |
| [`MASS4.Guinevere`](https://www.nuget.org/packages/MASS4.Guinevere/) | Immediate-mode engine, SkiaSharp drawing, layout, interaction, text, platform contracts |
| [`MASS4.Guinevere.Excalibur`](https://www.nuget.org/packages/MASS4.Guinevere.Excalibur/) | Application controls: menus, inputs, tables, tabs, dialogs, docking |
| [`MASS4.Guinevere.Excalibur.TextEditor`](https://www.nuget.org/packages/MASS4.Guinevere.Excalibur.TextEditor/) | Virtualized editor, SumTree buffers, highlighters, async language providers |
| [`MASS4.Guinevere.Styling`](https://www.nuget.org/packages/MASS4.Guinevere.Styling/) | Runtime `.pss` stylesheets, tokens, fonts, icon themes |
| [`MASS4.Guinevere.Charts`](https://www.nuget.org/packages/MASS4.Guinevere.Charts/) | Chart transforms, geometry, hit testing, decimation |
| [`MASS4.Guinevere.Graphs`](https://www.nuget.org/packages/MASS4.Guinevere.Graphs/) | Virtualized node canvas over `MASS4.Graph` |
| [`MASS4.Guinevere.Profiling`](https://www.nuget.org/packages/MASS4.Guinevere.Profiling/) | Frame scope and counter capture |
| [`MASS4.Guinevere.DevTools`](https://www.nuget.org/packages/MASS4.Guinevere.DevTools/) | Dockable profiler GUI, flame timeline, capture import/export |
| [`MASS4.Attributes`](https://www.nuget.org/packages/MASS4.Attributes/), [`MASS4.Autoformers`](https://www.nuget.org/packages/MASS4.Autoformers/), [`MASS4.Autoformers.Excalibur`](https://www.nuget.org/packages/MASS4.Autoformers.Excalibur/) | Plain C# objects reflected into labelled Excalibur editors |
| [`MASS4.Guinevere.Svg`](https://www.nuget.org/packages/MASS4.Guinevere.Svg/), [`MASS4.Guinevere.Scripting`](https://www.nuget.org/packages/MASS4.Guinevere.Scripting/), [`MASS4.Guinevere.TextShaping`](https://www.nuget.org/packages/MASS4.Guinevere.TextShaping/) | SVG icons, scripted input and frame dumps, HarfBuzz shaping |

| Rendering integration | Graphics API | Host library |
| --- | --- | --- |
| [`MASS4.Guinevere.OpenGL.SilkNET`](https://www.nuget.org/packages/MASS4.Guinevere.OpenGL.SilkNET/) | OpenGL | Silk.NET |
| [`MASS4.Guinevere.Vulkan.SilkNET`](https://www.nuget.org/packages/MASS4.Guinevere.Vulkan.SilkNET/) | Vulkan | Silk.NET |
| [`MASS4.Guinevere.OpenGL.OpenTK`](https://www.nuget.org/packages/MASS4.Guinevere.OpenGL.OpenTK/) | OpenGL | OpenTK |
| [`MASS4.Guinevere.OpenGL.Raylib`](https://www.nuget.org/packages/MASS4.Guinevere.OpenGL.Raylib/) | OpenGL | Raylib-cs |

Each integration supplies the platform services; application code uses the same layout, drawing and input APIs throughout.

## Source & License

- **Source**: [github.com/MASS4ORG/Guinevere](https://github.com/MASS4ORG/Guinevere)
- **NuGet**: start with [`MASS4.Guinevere`](https://www.nuget.org/packages/MASS4.Guinevere/)
- **License**: MIT

---

*Developed by [MASS4](/) as part of the [MEGA4 initiative](/mega4).*
