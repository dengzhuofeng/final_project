# AI 协作记录

|问题与提示词摘要|建议|采纳或拒绝理由|验证结果|提交编号|
|---|---|---|---|---|
|阅读课程仓库的 `PROTOCOL.md`、`public_cases.py`、`simulator.py`，编写 `docs/SPEC.md`（输入、状态、动作、验收条件）和 `docs/PLAN.md`（任务拆分），提交并推送。|整理事件表、节点与任务状态、动作顺序、FIFO/依赖/故障/超时规则、五种策略、验收矩阵与三周计划。|采纳。逐条对照教师协议和公开用例核对；只写设计文档，未改评测文件；`custom` 标为初版策略，留待实验调优。|`docs/SPEC.md`、`docs/PLAN.md` 提交；初始 `student.py` 公开测试 0/30（预期）；已推送 `my-switch`。|1aa8ac1|
|只改 `student.py` 实现 `Switch.step(event)` 与 `Switch.snapshot()`：返回动作列表（无动作 `[]`）；只使用标准库和 `baselines.py`；标准输出只用于协议；目标公开测试 30/30。|实现节点/任务状态、等待队列、活动映射、重复请求与重复回执过滤、依赖汇合、超时/取消/下线改派，以及 static/random/round_robin/least_load/custom 五种策略。|采纳。核心逻辑保持单文件；无调试输出；未读取评测文件。`custom` 初版只对预计可在截止前完成的候选调度，其他策略按协议行为。|Python 3.12.10：`run_public_tests.py` 通过 30/30、基础功能 50.00/50；指定节点验收场景通过；`demo.py --group 2 --size 2000 --seed 42` 四种策略约 4.04 s。|7ff78d3|
|编写至少 3 个自拟测试，其中 2 个保留先失败后通过的真实记录；补充 `docs/ACCEPTANCE.md`。|编写 6 个 `unittest` 用例，覆盖基本交换、容量队列/取消、故障改派/旧回执、依赖汇合、截止/重复请求、重复注册保留占用；用 `1aa8ac1` 的占位 `student.py` 复跑同一测试集得到失败记录。|采纳。测试只依赖 `student.py` 和标准库；失败证据来自真实加载历史版本，不伪造输出；证据路径写入 README 和验收记录。|实现前：6 tests、6 failures；实现后：6 tests、OK；公开测试输出见 `student_tests/evidence/public_30_of_30.txt`。|7ff78d3（被测代码）；自测与记录随本次提交|
|按任务书完成第三阶段实验：用 `simulator.simulate` 比较 random、round_robin、least_load、custom，保留四张图、原始数据、参数与复现脚本。|设计到达率、节点数、故障比例、策略成本四组实验和 8 类场景汇总；用进程内适配器记录成功任务的交付时刻，用 Pillow 绘制带坐标轴、单位和图例的 PNG。|采纳。实验不改 `student.py`；数据生成只用标准库；每个实验点固定事件序列和种子；绘图脚本单独依赖 Pillow；所有指标来自 `simulator.simulate` 与真实事件日志。|`py -3.12 -B results/run_experiments.py` 生成 28/20/24/4/32 行数据；四张 PNG 生成；`raw/` 与 `figures/` 齐全；主要观测见 `results/README.md`。|7ff78d3（受测代码）；实验脚本、数据与图随本次提交|
