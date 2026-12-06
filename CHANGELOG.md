# Changelog / 变更记录

## 0.1.0 — 2026-12-06

### Added / 新增

- 中文 README：惯性约束聚变与实验室聚变点火（NIF）的研究背景、待解命题、预期贡献、局限与风险、关键资料 References、仓库结构与许可。
- English README: background, proposition, expected contribution, limits and risks, references, repository structure and license, aligned section by section with the Chinese README.
- Topic.lean: Lean 4 open-problem stub in namespace NobelDaily; candidateStatement : Prop := True; theorem candidate : candidateStatement := by sorry.
- lakefile.toml with lean_lib NobelDaily; lean-toolchain pinned to leanprover/lean4:v4.37.0-rc1; .gitignore for build artifacts.

### Notes / 说明

- This is an open conjecture only. The sorry in Topic.lean marks an open goal, not a completed proof; the file is not verified against Mathlib in the cloud runtime, and a lake build is not guaranteed to pass.
- 本仓库的选题判断基于公开研究热度、里程碑成果与既有荣誉，不构成对未来诺贝尔奖的预测，也不代表原创科研成果。
