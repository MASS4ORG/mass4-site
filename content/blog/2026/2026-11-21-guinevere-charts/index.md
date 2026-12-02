---
title: "Charts for Guinevere"
date: 2026-11-21
tags:
  - guinevere
  - dotnet
  - csharp
Params:
  SocialImage: guinevere-charts-line.avif
  summary: "Reusable charts for Guinevere, from a dashboard line series to a flame view of a profiler trace."
---

Guinevere's new profiler shows two different views of a frame. The history strip helps you pick the slow frame. The timeline helps you find the work that made it slow. Both display bars, but the questions they answer differ: a history bar stands for one source item, while a timeline bar occupies a range of time on a particular row.

`MASS4.Guinevere.Charts` is the geometry underneath those views, and for everything else an application wants to plot. It supplies transforms, geometry and hit tests rather than a parallel plot model: your data stays where it is, and every hover or click maps back to an index into the data you supplied. Charts draw into Guinevere's own pipeline and take their colors from the active stylesheet, so they restyle with the rest of the interface.

![The flame view in the Guinevere Charts gallery: nested intervals across lanes, a time scale, a breadcrumb and a selected scope](guinevere-charts-flame.avif)

## Start with a series

The Cartesian API draws lines, bars, scatter plots and bubbles against explicit ranges. Line series can be straight or smooth. Bars arrange in groups, stacks or grouped stacks, in either orientation, with positive and negative totals extending from a shared baseline. Pan and zoom move the visible ranges, and hit tests report an index back into your data rather than a point on the canvas.

Bar views keep each segment tied to its source value. Grouped bars compare series at each category; stacked and grouped-stack views compare both the series and the total. Horizontal orientation runs through the same projection as vertical, so a dashboard can switch axes without touching the data source.

Scales sit on any plot edge, and grid lines, ticks, labels, legends, selection and tooltips are ordinary PSS properties, styled the same way as every other control in the application.

![A line series with a reference series, scales, a legend and a hover tooltip](guinevere-charts-line.avif)

*Line and reference series with ticks, a legend and a hover tooltip.*

![Grouped positive and negative bars with a legend and category scale](guinevere-charts-bars.avif)

*Grouped bars extend above and below a shared baseline.*

## Arcs and axes

Pie and donut views share one segment API, which makes partial arcs and concentric rings ordinary cases rather than special ones. Slice labels appear where they fit inside the sector, and the legend covers the slices too small to label. Radar charts give each axis its own range, so one view can compare measurements with different units. Value changes animate in both views.

![A donut chart with slice labels and a legend](guinevere-charts-donut.avif)

*Donut segments with slice labels, selection and a legend for the source categories.*

![A radar chart comparing two profiles across five differently scaled axes](guinevere-charts-radar.avif)

*Each axis keeps its own range: Speed and Stability 0 to 100, Quality and Usability 0 to 10, Coverage 0 to 1.*

## Decimate data

A line carrying more samples than the screen has pixels wastes fill rate and hides shape at the same time: the spikes you care about are exactly the samples a naive thinning drops. `CartesianTransforms.DecimateVisible` reduces a series to what the display can distinguish while keeping bucket highs and lows and the endpoints, so spikes survive the reduction. It runs on just the visible time range, so panning re-decimates from the source instead of zooming into pre-flattened data.

```cs
// More samples than pixels: reduce the visible span, keeping bucket
// highs and lows plus the endpoints.
var visible = CartesianTransforms.DecimateVisible(series, visibleTimeRange);

// The result carries indices into the original series, so a hover on a
// spike still reports the sample that produced it.
```

That index-keeping matters as much as the thinning itself. DevTools prepares its index when a capture is selected; as you zoom, pan or page through rows, it queries the visible time span and keeps the selection tied to the original interval. Search jumps to a matching scope, and the breadcrumb shows where that scope sits in the trace.

## What it costs

In the test suite, warmed transforms, hit tests and drawing-command recording with pre-sized storage measure **zero managed allocations**. That claim has edges worth knowing: text layout, command-buffer growth and backend replay have their own costs, somewhere below the chart math. The package's headless check exercises all nine views on a software surface, so the same assertions run in CI without a window.

## In your application

```powershell
dotnet add package MASS4.Guinevere.Charts
```

The package targets .NET 10 and .NET 11. `ChartStyle.Resolve` reads axis, grid, label, legend and selection colors from the active PSS cascade, so a theme switch re-skins every chart at once, including a flame view of your own interval data. The gallery in the repository exercises all nine views, headless or windowed.

Follow [Guinevere](/guinevere/) for releases and find the source in the [Guinevere repository](https://github.com/MASS4ORG/Guinevere).
