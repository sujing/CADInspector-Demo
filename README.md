# CADInspector

[简体中文](README_CN.md)

CADInspector is a Windows x64 command-line tool for inspecting STEP models. It uses C++17 and Open CASCADE Technology (OCCT) 7.9.3 to report B-Rep topology, geometric properties, basic model validity, and local geometry quality. The project demonstrates geometry processing, diagnostic design, and regression testing for CAD/CAE and industrial software automation.

**Showcase repository.** Source code, test code, binaries, and sample files are currently private. The commands and output below document observed behavior in the development build.

## Project Highlights

- **STEP and B-Rep inspection** — import all candidate STEP roots and report unique topology, geometric properties, and basic model validity.
- **Geometry quality** — detect short edges and small faces with independent thresholds, per-entity diagnostics, and rule completion status.
- **Windows x64 toolchain** — C++17, OCCT 7.9.3, MSVC, CMake, Ninja, vcpkg, and CTest.
- **Verified regression** — 78/78 CTest cases passed in Debug and 78/78 passed in Release.

## Project Background

I have about 16 years of software R&D experience, including more than 14 years at MSC Software. My professional background includes R&D involving the commercial Parasolid geometry kernel. I started and lead CADInspector as an independent personal project built on OCCT. I define the scope, make engineering decisions, review source changes, and accept each development phase in an AI-assisted workflow.

## Architecture

```mermaid
flowchart TD
    STEP["STEP file"] --> Importer
    CLI["CADInspectorCLI"] --> Importer
    CLI --> Analysis
    Tests["CTest / CADInspectorTests"] --> Importer
    Tests --> Analysis
    Tests -. "integration checks" .-> CLI
    subgraph Core["CADInspectorCore · C++17"]
        Importer["Importer"] --> Shape["OCCT B-Rep shape"]
        Shape --> Analysis["Topology · Geometry · Validator · GeometryQuality"]
    end
    Analysis --> Report["CLI text report"]
```

The static core library owns STEP translation and geometry analysis. The CLI handles Unicode arguments, option parsing, exit codes, and UTF-8 reporting. C++ tests use the same core interfaces, and CTest integration cases exercise the executable. The build uses CMake, Ninja, MSVC, and vcpkg's `x64-windows` triplet.

## Engineering decisions

| Area | Design and rationale |
| --- | --- |
| STEP import | Checks read status, load diagnostics, and transfer results for every candidate root before returning a shape. Typed import errors distinguish access and translation failures. Per-model unit conversion gives consistent millimetre-based reports across STEP input units. |
| B-Rep identity | Deduplicates by OCCT TShape and accumulated location. Shared entities count once, orientation alone leaves identity unchanged, and independently created coincident entities remain distinct. |
| Geometry and validity | Reports volume, volume-weighted centre, summed face area, and axis-aligned bounds, dimensions, and diagonal. Optional properties distinguish zero from unavailable measurements. Untrustworthy solid volume suppresses the aggregate volume and centre while area and bounds are evaluated independently. OCCT's geometric validity check is reported separately from the quality rules. |
| Quality rules | Short Edge measures arc length and intentionally skips degenerated edges. Small Face measures trimmed face area, including holes. Each rule has its own optional finite positive threshold. A warning requires a measured value strictly below the threshold. Round-trip formatting preserves the measured floating-point value in the report. |
| Diagnostics | Each enabled rule accounts for every candidate as measured, skipped, or failed. Recoverable failures have per-entity diagnostics and leave other measurements available. `Complete` allows intentional skips and `Incomplete` indicates a measurement failure. Report-local indices identify the affected edges or faces. |

## Verified CLI examples

These PowerShell commands ran against the Release development build. The input was an OCCT-generated 10 × 20 × 30 mm box.

```powershell
.\build\release\CADInspectorCLI.exe samples/box.step
.\build\release\CADInspectorCLI.exe samples/box.step --min-edge-length 11
.\build\release\CADInspectorCLI.exe samples/box.step --min-face-area 201
.\build\release\CADInspectorCLI.exe samples/box.step --min-edge-length 11 --min-face-area 201
.\build\release\CADInspectorCLI.exe samples/box.step --min-edge-length 11mm
$LASTEXITCODE
```

Default report excerpt. Exit code `0`.

```text
Topology Statistics
-------------------
Solids:    1
Faces:     6
Edges:     12
Vertices:  8

Geometry Properties
-------------------
Volume:                6000 mm^3
Surface Area:          2200 mm^2
Bounding Box Min:      (0, 0, 0) mm
Bounding Box Max:      (10, 20, 30) mm
Dimensions:            (10, 20, 30) mm
Bounding Box Diagonal: 37.41657387 mm
Center of Volume:      (5, 10, 15) mm

Model Validation
----------------
Is Valid: True
```

The individual rules emitted four Short Edge warnings and two Small Face warnings respectively. The combined run exited with code `0` and appended the following section.

```text
Geometry Quality
----------------
Rule Summary
Short Edge
  Threshold: 11 mm
  Status: Complete
  Candidate Count: 12
  Measured Count: 12
  Skipped Count: 0
  Failed Count: 0
  Warning Count: 4
Small Face
  Threshold: 201 mm^2
  Status: Complete
  Candidate Count: 6
  Measured Count: 6
  Skipped Count: 0
  Failed Count: 0
  Warning Count: 2

Quality Warnings
  ShortEdge | Edge #9 | Measured: 10 mm | Threshold: 11 mm
  ShortEdge | Edge #10 | Measured: 10 mm | Threshold: 11 mm
  ShortEdge | Edge #11 | Measured: 10 mm | Threshold: 11 mm
  ShortEdge | Edge #12 | Measured: 10 mm | Threshold: 11 mm
  SmallFace | Face #5 | Measured: 199.99999999999997 mm^2 | Threshold: 201 mm^2
  SmallFace | Face #6 | Measured: 199.99999999999997 mm^2 | Threshold: 201 mm^2

Diagnostics
  None

Entity indices are local to this report.
```

Exit code `0` means the CLI completed and produced a report. It can accompany model invalidity, quality warnings, intentionally skipped candidates, or incomplete measurements. Review validity, warnings, rule status, and candidate counts to assess the result.

A threshold with a unit suffix produced the following stderr output and exit code `1` before file access.

```text
Argument error: --min-edge-length: expected a decimal number without extra characters
Usage: CADInspectorCLI <STEP file> [--min-edge-length <mm>] [--min-face-area <mm^2>]
```

## Regression results

| Windows x64 configuration | CTest result |
| --- | ---: |
| Debug | 78/78 passed |
| Release | 78/78 passed |

Tests use runtime checks that stay active under `NDEBUG`. Coverage includes Unicode paths, single and multiple STEP roots, rejection of partial transfers, real millimetre and inch STEP inputs, topology identity, orientation conflicts, unavailable properties, threshold boundaries, seam and degenerated edges, trimmed faces, and entity-level failure isolation. CLI integration cases check arguments, report content, and exit codes.

## ChatGPT and Codex in development

The developer uses ChatGPT to clarify requirements and discuss technical options, and Codex to assist with implementation, source navigation, and test execution. The developer reviews source changes, evaluates automated regression results, and accepts each phase against its requirements. Git tracks development changes and accepted milestones.

For this showcase, Codex checked the technical descriptions against the implementation, ran the Release CLI, and verified CTest results. The application runs deterministic C++ and OCCT checks. AI-assisted model interpretation remains a candidate for future development.

## Scope and roadmap

The implemented scope is read-only inspection of one STEP file per invocation on Windows x64. Face areas and solid volumes are summed over unique entities, so overlapping independent solids contribute separately. Basic validity and threshold warnings are inspection signals. Model repair and downstream Boolean or fillet verification are outside the current scope.

| Candidate direction | Status |
| --- | --- |
| Structured JSON reports | Planned / Not Implemented |
| Python tool invocation layer | Planned / Not Implemented |
| Batch CAD inspection | Planned / Not Implemented |
| Tool invocation by AI agents | Planned / Not Implemented |
| AI-assisted geometry quality analysis and report interpretation | Planned / Not Implemented |
