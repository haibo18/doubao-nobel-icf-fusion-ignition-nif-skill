# 惯性约束聚变与实验室聚变点火（NIF）

- 日期 / date: 2026-12-06 09:12 (Asia/Shanghai)
- 学科 / field: Physics（物理学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

惯性约束聚变（inertial confinement fusion, ICF）利用高功率激光（或其他驱动源）把毫米级氘氚（D-T）靶丸向内压缩、加热，在极短时间内靠燃料自身惯性约束住高温高密度等离子体，使轻核发生聚变反应。美国劳伦斯利弗莫尔国家实验室（Lawrence Livermore National Laboratory, LLNL，位于加州 Livermore）的国家点火装置（National Ignition Facility, NIF）是世界上规模最大、能量最高的激光装置，采用间接驱动路线：192 束激光照射金制黑腔（hohlraum）内壁，产生强 X 射线烧蚀靶丸外壳，使燃料像火箭一样向内加速内爆。

点火（ignition）指聚变反应产生的 alpha 粒子（氦核）在热点内沉积的加热功率克服 X 射线损失、电子传导与内爆膨胀等冷却效应；当 alpha 加热对燃料加热的贡献占主导时，形成燃烧等离子体（burning plasma），聚变燃烧波向周围冷燃料传播并放大能量输出。

关键公开里程碑（均来自 LLNL、NIF 与 Nature 公开资料）：

- 2021 年 8 月 8 日，NIF 打出首个燃烧等离子体状态的实验：约 1.35 MJ 聚变能量输出，约为靶吸收激光能量 1.92 MJ 的 70%。相关燃烧等离子体设计与结果发表于 Nature（2022 年 1 月 26 日在线），论文 lead authors 为 Annie Kritcher 与 Chris Young。
- 2022 年 12 月 5 日，NIF 首次实现聚变点火：向靶上输送 2.05 MJ 激光能量，产生 3.15 MJ 聚变能量输出，靶上增益约 1.5（输出约为入射激光能量的 154%）；2022 年 12 月 13 日由美国能源部（DOE）/ 国家核安全管理局（NNSA）公布。
- 2023 年后续重复与刷新：2023 年 7 月 30 日 2.05 MJ 激光输入对应 3.88 MJ 聚变输出；2023 年 10 月 8 日第三次点火，1.9 MJ 激光输入对应 2.4 MJ 输出；2023 年 10 月 30 日 NIF 首次在点火靶上打出 2.2 MJ 激光能量纪录。

早期奠基与代表性人物（公开机构资料）：

- John Hopkins Nuckolls：1955 年加入 LLNL；1972 年在 Nature 发表奠基性论文 “Laser Compression of Matter to Super-High Densities: Thermonuclear (CTR) Applications”（Nature 219, 139）；1988–1994 年任 LLNL 第七任主任；获 1969 年 E.O. Lawrence 奖、1981 年美国物理学会等离子体物理 James Clerk Maxwell 奖、1991 年美国核学会 Edward Teller 奖章，并获 2024 年 Enrico Fermi 总统奖。
- John D. Lindl：NIF 首席科学家（chief scientist），长期从事 ICF 靶设计、水力学不稳定性与内爆对称性研究；获 1993 年 Edward Teller 奖、1994 年 E.O. Lawrence 奖、2007 年 James Clerk Maxwell 奖。
- Omar Hurricane：ICF 首席科学家（Chief Scientist，2021 年公开报道职务），参与 2021 年燃烧等离子体系列实验。

## 待解命题

本仓库把该方向作为一个开放的形式化目标登记，而非已完成的证明。核心开放问题可朴素表述为：在给定激光驱动能量、靶丸几何与材料、内爆对称性与混合水平的条件下，如何定量刻画 alpha 加热主导的燃烧等离子体到自持续点火的判据，并预测靶上增益。

靶上增益可朴素写为 G = E_fusion / E_laser-on-target，即聚变输出能量与入射到靶上的激光能量之比；注意这一口径尚未计入激光器从电网取电到靶上激光的整体壁插效率。本仓库的 Lean 4 文件仅给出开放命题 stub，不声称对上述判据或增益模型给出了形式化证明。

## 预期贡献

- 基础科学：在实验室条件下研究 alpha 粒子主导的高温高密度等离子体、燃烧波传播与高能量密度物理，补充恒星与行星核心、爆炸过程相关的物理认识。
- 能源前景：点火是惯性聚变能（inertial fusion energy, IFE）的科学可行性证明；若未来在重复频率激光、低成本靶丸、高增益放大与材料寿命等环节取得突破，可能为低碳基荷能源提供一条技术路径。
- 交叉技术：高功率激光、靶丸制造、等离子体诊断、大规模模拟与流体力学不稳定性控制等方向的协同推进。

## 局限与风险

- 选题判断边界：本仓库仅基于公开研究热度、里程碑成果与既有荣誉做选题梳理，“有望获奖”不构成对未来诺贝尔奖的预测，也不代表本仓库取得了原创科研成果。
- 成果归属：2022 年点火是 LLNL 与国际合作团队数十年、成百上千人共同完成的装置级成果；诺奖通常授予个人，具体个人贡献如何界定尚无定论，本仓库不臆造获奖归属。
- 增益口径：已报道增益以靶上激光能量为分母，未计入激光器电—光效率、重复频率与靶丸成本；距离可商用的惯性聚变能仍有大量工程与科学难点。
- 可重复性与放大：点火实验次数有限，增益随靶设计、驱动对称性、冲击波时序、烧蚀层混合等参数高度敏感；从单次高增益实验走向稳定、重复、高增益燃烧仍需验证。
- 形式化边界：云端运行环境没有 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 表示开放目标，不代表已完成证明。

## 关键资料 References

- LLNL: Lawrence Livermore National Laboratory achieves fusion ignition — https://www.llnl.gov/article/49306/llnl-achieves-fusion-ignition
- NIF & Photon Science: Achieving Fusion Ignition — https://lasers.llnl.gov/science/achieving-fusion-ignition
- Nature: Burning plasma achieved in inertial fusion — https://www.nature.com/articles/s41586-021-04281-w
- LLNL: Nature Physics paper describes burning plasma target and laser designs — https://lasers.llnl.gov/news/nature-physics-paper-describes-burning-plasma-target-laser-designs
- U.S. DOE Office of Science: 2024 Enrico Fermi Presidential Award Laureate John Hopkins Nuckolls — https://science.osti.gov/fermi/Award-Laureates/2020s/John-Hopkins-Nuckolls
- LLNL: Laser fusion pioneer Lindl celebrates five decades at LLNL — https://lasers.llnl.gov/news/laser-fusion-pioneer-lindl-celebrates-five-decades-at-llnl

## 仓库结构

- README.md：中文摘要（本文件）
- README.en.md：英文摘要，与中文章节逐条对齐
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily）
- lakefile.toml：Lake 工程配置，lean_lib 名为 NobelDaily
- lean-toolchain：Lean 4 工具链版本
- .gitignore：忽略构建产物
- CHANGELOG.md：版本变更记录（中英双语）

## 许可 / License

本仓库内容以 Apache-2.0 许可发布；参考文献与图片版权归原机构与原作者所有。
