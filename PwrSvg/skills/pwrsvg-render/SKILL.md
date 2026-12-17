---
name: pwrsvg-render
description: "Read when rendering an SVG to PNG from PowerShell, when the user mentions PwrSvg, ConvertTo-Png or Out-ConsoleSvg, or when an SVG should be shown in a terminal with Sixel graphics. Covers ConvertTo-Png's file and string inputs, the MemoryStream it returns without -OutFile, sizing and background options, why Out-ConsoleSvg is for a person's Sixel-capable terminal and not an agent's shell, the Sixel module dependency that must not be removed, and the Windows PowerShell 5.1 and pwsh builds in one package. Not for raster image editing or for other vector formats."
---

# PwrSvg - SVG to PNG, and SVG in the terminal

A binary module (SkiaSharp and Svg.Skia) that renders SVG without a browser
or a native install. One package carries a `net8` build for pwsh and a
`net48` build for Windows PowerShell 5.1; the manifest loads the right one.

```powershell
Install-PSResource PwrSvg    # also installs its dependency, Sixel
```

## ConvertTo-Png

```powershell
ConvertTo-Png -Path .\chart.svg -OutFile .\chart.png
ConvertTo-Png -Path .\chart.svg -OutFile .\chart.png -Width 800 -Height 600 -BackgroundColor White
ConvertTo-Png -SvgContent $svgText -OutFile .\chart.png
$png = ConvertTo-Png -Path .\chart.svg      # no -OutFile: a read-only MemoryStream
```

- Input is `-Path` (a file) or `-SvgContent` (the SVG text). A size not given
  comes from the SVG itself.
- `-BackgroundColor` takes `Transparent` (the default), a colour name or
  `#RRGGBB`. `-Quality` is 0-100 (default 95).
- Without `-OutFile` the PNG stays in memory, which is what a pipeline into
  another image tool wants; with it, a file is written and nothing is
  returned to the pipeline.

To look at a rendered PNG yourself, write it with `-OutFile` and open the
file with your own image-reading tool.

## Out-ConsoleSvg is for people

```powershell
'<svg width="100" height="100"><circle cx="50" cy="50" r="40" fill="#ff6b6b"/></svg>' | Out-ConsoleSvg
Get-Content .\logo.svg -Raw | Out-ConsoleSvg -Width 300
```

It renders the SVG and writes it to the console as Sixel graphics, so the
image appears only in a terminal that draws Sixel (Windows Terminal, WezTerm,
foot, mlterm and others). An agent's captured output gets escape sequences,
not a picture: give the user the command instead, or use `ConvertTo-Png`.

## Gotchas

- **Keep the Sixel module installed.** It is a required module of PwrSvg;
  without it `Import-Module PwrSvg` fails, so a cleanup of "unused" modules
  must leave Sixel alone.
- Pipe whole documents. `Get-Content file.svg` without `-Raw` sends one
  line at a time; use `-Raw` or `-Path`.
