# CADInspector

[English](README.md)

CADInspector 是一个面向 Windows x64 的 STEP 模型命令行检测工具。项目使用 C++17 和 Open CASCADE Technology（OCCT）7.9.3，提供 B-Rep 拓扑统计、几何属性计算、基本模型有效性检查和局部几何质量检测。项目展示了 CAD/CAE 和工业软件自动化所需的几何处理、诊断设计及回归验证能力。

**本仓库仅用于项目展示。** 源码、测试代码、可执行文件及样例文件暂不公开。下文记录开发构建中实际运行的命令及输出。

## 项目亮点

- **STEP 与 B-Rep 检测** — 导入全部候选 STEP 根，统计唯一拓扑实体，报告几何属性及基本模型有效性。
- **几何质量检测** — 独立设置短边和小面阈值，报告逐实体诊断及规则检测完整性。
- **Windows x64 工具链** — C++17、OCCT 7.9.3、MSVC、CMake、Ninja、vcpkg 和 CTest。
- **回归验证** — Debug 通过 78/78 项 CTest 测试，Release 通过 78/78 项。

## 项目背景

我有约 16 年软件研发经验，其中 14 年以上在 MSC Software 工作。我的职业经历包括涉及商业 Parasolid 几何内核的研发工作。CADInspector 是我独立发起并主导的个人项目，基于 OCCT 开发。我负责确定项目范围、作出工程决策、审查源码变更，并在 AI 辅助研发流程中完成阶段验收。

## 技术架构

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

静态核心库负责 STEP 转换和几何分析。CLI 负责 Unicode 参数接收、选项解析、退出码和 UTF-8 报告。C++ 测试复用核心接口，CTest 集成用例直接运行 CLI。构建使用 CMake、Ninja、MSVC 和 vcpkg 的 `x64-windows` triplet。

## 工程设计

| 模块 | 设计与价值 |
| --- | --- |
| STEP 导入 | 检查读取状态、加载诊断和全部候选根的传输结果，全部通过才返回形体。类型化导入错误区分文件访问与转换失败。按模型转换单位，使不同 STEP 输入单位统一按毫米报告。 |
| B-Rep 拓扑身份 | 用 OCCT 的 TShape 和累积 Location 去重。共享实体只计一次，单独改变 Orientation 不改变身份，独立创建的重合形体分别计数。 |
| 几何与有效性 | 计算体积、体积加权中心、面面积总和、轴对齐包围盒及其尺寸和对角线。可选属性区分零值与不可用结果。遇到体积不可信的实体时，总体积及中心标为不可用，面积与包围盒独立计算。OCCT 几何有效性检查和质量规则分别报告。 |
| 质量规则 | Short Edge 测量曲线弧长，按规则跳过退化边。Small Face 计算考虑孔洞的裁剪面面积。两条规则可独立启用，各自校验有限正数阈值，实测值严格小于阈值才告警。CLI 采用可往返还原的浮点格式，保留边界判断所用的数值。 |
| 逐实体诊断 | 每个候选归入已测量、已跳过或测量失败。可恢复失败记录实体级诊断，其余实体继续检测。`Complete` 允许按规则跳过，`Incomplete` 表示存在测量失败。边和面的编号仅在本次报告中有效。 |

## 已验证的 CLI 示例

以下 PowerShell 命令使用 Release 开发构建运行，输入为 OCCT 生成的 10 × 20 × 30 mm 长方体。

```powershell
.\build\release\CADInspectorCLI.exe samples/box.step
.\build\release\CADInspectorCLI.exe samples/box.step --min-edge-length 11
.\build\release\CADInspectorCLI.exe samples/box.step --min-face-area 201
.\build\release\CADInspectorCLI.exe samples/box.step --min-edge-length 11 --min-face-area 201
.\build\release\CADInspectorCLI.exe samples/box.step --min-edge-length 11mm
$LASTEXITCODE
```

默认报告摘录，退出码为 `0`。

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

单独启用短边和小面规则时，分别报告 4 条和 2 条警告。合并运行的退出码为 `0`，并追加以下质量检测内容。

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

退出码 `0` 表示 CLI 完成运行并生成报告。此时仍可能出现模型无效、质量警告、按规则跳过候选实体或测量不完整。评估结果时应结合模型有效性、警告、规则状态及候选统计。

阈值带单位后缀时，CLI 在访问文件前拒绝该参数，向 stderr 输出以下信息，退出码为 `1`。

```text
Argument error: --min-edge-length: expected a decimal number without extra characters
Usage: CADInspectorCLI <STEP file> [--min-edge-length <mm>] [--min-face-area <mm^2>]
```

## 自动化回归

| Windows x64 构建配置 | CTest 结果 |
| --- | ---: |
| Debug | 78/78 通过 |
| Release | 78/78 通过 |

测试采用在 `NDEBUG` 下仍有效的运行时检查。覆盖真实 Unicode 路径、单根及多根 STEP、部分根转换失败、实际毫米和英寸 STEP、拓扑身份、方向冲突、属性不可用、阈值边界、缝边与退化边、裁剪面及逐实体失败隔离。CLI 集成用例核验参数、报告内容和退出码。

## ChatGPT 与 Codex 辅助研发

开发者使用 ChatGPT 梳理需求和讨论技术方案，使用 Codex 辅助实现、定位源码和执行测试。开发者审查源码变更、核对自动化回归结果，并按需求完成阶段验收。Git 用于管理开发变更和记录已验收的里程碑。

本次展示整理中，Codex 按实现核对技术描述，运行 Release CLI，并核验 CTest 结果。应用中的检测由 C++ 和 OCCT 的确定性规则执行。AI 辅助解释模型报告仍是后续候选方向。

## 当前范围与路线图

当前实现在 Windows x64 上每次只读检查一个 STEP 文件。面积及体积按各自唯一实体求和，独立且相互重叠的实体体积分别计入。基本有效性与阈值警告提供检测依据。模型修复及后续布尔运算或倒圆角成功性验证超出当前范围。

| 候选方向 | 状态 |
| --- | --- |
| JSON 结构化报告 | 规划中／尚未实现 |
| Python 工具调用层 | 规划中／尚未实现 |
| CAD 模型批量检测 | 规划中／尚未实现 |
| AI Agent 工具调用 | 规划中／尚未实现 |
| AI 辅助几何质量分析与报告解释 | 规划中／尚未实现 |
