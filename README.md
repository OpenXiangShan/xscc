# 香山编译器（XiangShang Compiler Collection, XSCC）发布说明

**版本**：`v1.0.0`  

---

## 概要

香山编译器（XiangShang Compiler Collection, **XSCC**）是一款基于香山开源高性能RISC-V处理器研发的高性能编译器，依托LLVM框架开发，专注于访存优化、分支预测改进、循环展开与自动矢量化等微架构级性能提升策略。目前，与香山昆明湖配合使用时，相比于LLVM 19.1.0工具链，XSCC在SPECint2006 上可带来 6% 的基准性能提升，在 SPECfp2006 上基准性能可提升 10%。

当前香山编译器仍在持续迭代与优化中，欢迎社区通过 Issues 提交反馈、报告问题。我们高度重视社区的建议，并会在后续发布中持续吸纳改进。

---

## 性能基准

> 测试环境：昆明湖v2r2-RTL
>
> 编译选项：-march=rv64gc_zba_zbb_zbs_zbc -O3 -ffast-math -flto -jemalloc

| SPECint2006    | Ratio/GHz | SPECfp2006    | Ratio/GHz |
| -------------- | --------- | ------------- | --------- |
| 400.perlbench  | 12.32     | 410.bwaves    | 23.22     |
| 401.bzip2      | 8.40      | 416.gamess    | 14.32     |
| 403.gcc        | 11.98     | 433.milc      | 18.19     |
| 429.mcf        | 18.89     | 434.zeusmp    | 16.87     |
| 445.gobmk      | 10.11     | 435.gromacs   | 10.07     |
| 456.hmmer      | 15.41     | 436.cactusADM | 21.74     |
| 458.sjeng      | 10.33     | 437.leslie3d  | 15.97     |
| 462.libquantum | 82.86     | 444.namd      | 11.54     |
| 464.h264ref    | 20.46     | 447.dealII    | 24.34     |
| 471.omnetpp    | 12.04     | 450.soplex    | 18.37     |
| 473.astar      | 9.67      | 453.povray    | 18.24     |
| 483.xalancbmk  | 25.67     | 454.calculix  | 11.24     |
| GEOMEAN        | 15.49     | 459.GemsFDTD  | 17.33     |
|                |           | 465.tonto     | 9.74      |
|                |           | 470.lbm       | 40.19     |
|                |           | 481.wrf       | 12.57     |
|                |           | 482.sphinx3   | 18.01     |
|                |           | GEOMEAN       | 16.65     |

> **说明**：上述测试使用 SimPoint 对程序进行采样，基于 checkpoint 格式制作检查点镜像，Simpoint 聚类的覆盖率为 100%。上述分数为基于程序片段的分数估计，非完整 SPEC CPU2006 评估，和真实芯片实际性能可能存在偏差。

---

## 贡献者与致谢

感谢香山团队、LLVM 社区的持续支持。

---

## 联系方式

如需帮助、报告 bug 或提交改进建议，欢迎在 issue 中报告差异或提交复现脚本。


