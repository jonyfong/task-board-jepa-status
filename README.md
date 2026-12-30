# 任务看板实时快照

- 更新时间：2026-12-30T12:01:04+08:00
- 数据来源：本机 task-board 只读接口（仅看板状态元数据；不含日志、命令、文件内容、环境变量、研究数据）
- 项目数：1
- 状态自检：通过（无敏感字样、无本机绝对路径）

## 项目总览

| 项目 | 标题 | 最近运行 | 开始时间 | 节点数 | 未开始 | 执行中 | 待验收 | 验证通过 | 等待人工检查 | 前置任务阻塞 | 执行失败 |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [growing-jepa-v21-r2](state/growing-jepa-v21-r2.json) | Growing JEPA V21-R2（Prime 多智能体研发） | waiting | 2026-12-30T11:55:07.622+08:00 | 37 | 7 | 0 | 0 | 28 | 1 | 0 | 1 |

## 状态颜色图例

| 状态 | 含义 | 颜色 |
| --- | --- | --- |
| not_started | 未开始 | `#8b93a1` |
| running | 执行中 | `#2563eb` |
| pending_acceptance | 待验收 | `#7c3aed` |
| verified | 验证通过 | `#16a34a` |
| waiting_human | 等待人工检查 | `#eab308` |
| blocked | 前置任务阻塞 | `#f97316` |
| failed | 执行失败 | `#dc2626` |

---

## growing-jepa-v21-r2 · Growing JEPA V21-R2（Prime 多智能体研发）

- 目标：在有限预算内取得真实证据——隐空间预测、知识写回和持续学习能否带来相对强基线的、可重复的能力净提升；首轮纵向打通 X01–X12 交付 V0.1，真实负结果一律保留。 读法：看板绿色节点含筹备、签核与只读监控，不等同于科研实验通过；各节点分别标注工程与科研状态。
- 最近运行：`035NSRN1hCf2a9UvrTIbrB` · 状态 `waiting` · 开始 2026-12-30T11:55:07.622+08:00 · 结束 2026-12-30T12:00:53.383+08:00 · 耗时 345.76 s
- 节点数：37（阶段 15）
- 颜色计数：未开始 7 · 执行中 0 · 待验收 0 · 验证通过 28 · 等待人工检查 1 · 前置任务阻塞 0 · 执行失败 1
- 数据文件：[state/growing-jepa-v21-r2.json](state/growing-jepa-v21-r2.json)

### 流程图

```mermaid
flowchart LR
  classDef st_not_started fill:#8b93a1,stroke:#5b6270,stroke-width:1px,color:#ffffff
  classDef st_running fill:#2563eb,stroke:#1e3a8a,stroke-width:1px,color:#ffffff
  classDef st_pending_acceptance fill:#7c3aed,stroke:#4c1d95,stroke-width:1px,color:#ffffff
  classDef st_verified fill:#16a34a,stroke:#14532d,stroke-width:1px,color:#ffffff
  classDef st_waiting_human fill:#eab308,stroke:#854d0e,stroke-width:1px,color:#1f2937
  classDef st_blocked fill:#f97316,stroke:#9a3412,stroke-width:1px,color:#ffffff
  classDef st_failed fill:#dc2626,stroke:#7f1d1d,stroke-width:1px,color:#ffffff
  subgraph ph_p_w0 ["W0 · 项目建档、只读盘点、H1 复核包（C0 + A1 + A3 + A11）"]
    nd_w0_build["W0 建档/盘点/H1 复核包（state.json 核对…"]
    nd_h1_gate["H1 人工门：SEEK 已真实签核（reviews/H1.…"]
  end
  subgraph ph_p_w1 ["W1 · X01 真实基座（A1；A11 独立审计）"]
    nd_x01["X01 真实基座（工程 VALID；科研 NOT_TEST…"]
  end
  subgraph ph_p_w2 ["W2 · X02 空模块接入（A2；A11 后续审计）"]
    nd_x02["X02 空模块接入（工程 VALID；科研 NOT_TES…"]
  end
  subgraph ph_p_w3 ["W3 · X03 因果性与缓存（A2 + A3；A11）"]
    nd_x03["X03 因果性与缓存（工程限定协议 PASS：FP32 1…"]
  end
  subgraph ph_p_w4 ["W4 · X04 梯度与更新（A3；A11）"]
    nd_x04["X04 梯度与更新（工程 PASS 29/29；科研 NO…"]
  end
  subgraph ph_p_w5 ["W5 · X05 断点恢复与无损拆除（A3 + A2；A11 → H2）"]
    nd_x05["X05 断点恢复与无损拆除（工程 PASS 23/23；科…"]
    nd_a11_x02_x05["A11 独立复核 X02–X05（全量复核 PASS；X0…"]
    nd_h2_gate["H2 人工门：SEEK 2026-12-28 23:19:…"]
  end
  subgraph ph_p_w6 ["W6 · X06 可靠数据与评分（A4 + A5；A11 → H3）+ 数据支线 …"]
    nd_x06_prep["X06 准备范围已获 SEEK 授权（用户私聊卡决定，经转…"]
    nd_h3_ai_delegation["H3 准备：AI 代审（拾一，Dot AI）已登记 · 非…"]
    nd_h3_limited_auth_01["有限 H3 授权 01 已登记（用户私聊卡决定，经转达；正…"]
    nd_a11_x06_review["A11 复核 X06 准备：R2 PASS（0 block…"]
    nd_a11_x06_first_round["A11 首轮审计：X06 首轮正式准备/封存 PASS（0…"]
    nd_w6_d1["W6-D1 算子基础知识与约束数据：准备材料已交付（A4；…"]
    nd_w6_d2["W6-D2 算子历史优化数据提取：准备材料已交付（A4；r…"]
    nd_w6_d3["W6-D3 算子域数据结构/谱系/分组/泄漏审计：准备材料…"]
    nd_w6_a5["W6-A5 评测与盲测方案：材料已交付（A5；r2）"]
    nd_w6_a10["W6-A10 最小实验：W6-A10_03 已交付，哈希新…"]
    nd_w6_residue["W6 残留清理：已交付"]
    nd_h3_gate["H3 人工门：SEEK 2026-12-29 20:50:…"]
    nd_x06["X06 题目隔离与评分器校准：H3 已批准；A11 PAS…"]
    nd_a11_w6["A11 重新审计 W6：REVIEW_03 PASS（h3…"]
  end
  subgraph ph_p_w7 ["W7 · X07 自动找缺口（A6 + A4；A5 独立判定）"]
    nd_x07_eng["X07 仅 CPU 工程骨架：完成（合成夹具，新增 18 …"]
    nd_x07_auth_gate["X07 正式评测授权：SEEK 2026-12-29 22…"]
    nd_x07["X07 首轮正式评测 + 复验 W7_X07_FORMAL…"]
    nd_x07_reverify_20261230["X07 复验（W7_X07_FORMAL_03）：工程 P…"]
    nd_x07_rerun_gate["X07 真实复验授权：AI 负责人受托授权已登记（2026…"]
  end
  subgraph ph_p_w8 ["W8 · X08 两步知识提取与传递（A6 + A5）"]
    nd_x08_standalone_watch_20261230["X08-standalone 只读看板监视：等待 A 段冻…"]
    nd_x08_auth_gate["X08 正式评测授权门（waiting_human/仅 S…"]
    nd_x08["X08 两步知识调用前测（原契约）：硬依赖 X07（req…"]
  end
  subgraph ph_p_w9 ["W9 · X09 针对性课程（A4 + A7 + A3）"]
    nd_x09["X09 针对性课程（未跑；等正式 H3 与 C0 派单）｜…"]
  end
  subgraph ph_p_w10 ["W10 · X10 核心 JEPA 预测实验（A7 + A2 + A3；A5 评测…"]
    nd_x10["X10 核心 JEPA 预测实验（未跑；等正式 H3 与 …"]
  end
  subgraph ph_p_w11 ["W11 · X11 写回因果性（A6 + A7；A5/A11）"]
    nd_x11["X11 写回因果性（未跑；等正式 H3 与 C0 派单）｜…"]
  end
  subgraph ph_p_w12 ["W12 · X12 表征健康、继续学习、V0.1 汇总（A7 + A3 + A11）"]
    nd_x12["X12 表征健康与 V0.1 汇总（未跑；等正式 H3 与…"]
  end
  subgraph ph_p_v02 ["V0.2 · X13–X46 模块级分工（仅阶段 + 人工门，未展开）"]
    nd_v02_gate["用户确认 V0.2 范围与预算（人工门；X13–X46 未…"]
  end
  subgraph ph_p_v03 ["V0.3–V1.0 · 横向精修与稳定版本（仅阶段 + 人工门，未展开）"]
    nd_v03_gate["用户确认 V0.3 精修对象（人工门；V0.3–V1.0 …"]
  end
  nd_x02 --> nd_x03
  nd_x03 --> nd_x04
  nd_x04 --> nd_x05
  nd_x05 --> nd_a11_x02_x05
  nd_a11_x02_x05 --> nd_h2_gate
  nd_h2_gate --> nd_x06
  nd_w6_d1 --> nd_a11_w6
  nd_w6_d2 --> nd_a11_w6
  nd_w6_d3 --> nd_a11_w6
  nd_w6_a5 --> nd_a11_w6
  nd_h3_gate --> nd_x07_eng
  nd_x07_eng --> nd_x07_auth_gate
  nd_h2_gate --> nd_x07
  nd_h3_gate --> nd_x07
  nd_x07_auth_gate --> nd_x07
  nd_x07 --> nd_x07_reverify_20261230
  nd_x07 --> nd_x07_rerun_gate
  nd_h3_gate --> nd_x08_auth_gate
  nd_h3_gate --> nd_x08
  nd_x07 --> nd_x08
  nd_x08_auth_gate --> nd_x08
  nd_x08 --> nd_x09
  nd_x09 --> nd_x10
  nd_x10 --> nd_x11
  nd_x10 --> nd_x12
  nd_x11 --> nd_x12
  nd_x12 --> nd_v02_gate
  nd_v02_gate --> nd_v03_gate
  class nd_w0_build st_verified
  class nd_h1_gate st_verified
  class nd_x01 st_verified
  class nd_x02 st_verified
  class nd_x03 st_verified
  class nd_x04 st_verified
  class nd_x05 st_verified
  class nd_a11_x02_x05 st_verified
  class nd_h2_gate st_verified
  class nd_x06_prep st_verified
  class nd_h3_ai_delegation st_verified
  class nd_h3_limited_auth_01 st_verified
  class nd_a11_x06_review st_verified
  class nd_a11_x06_first_round st_verified
  class nd_w6_d1 st_verified
  class nd_w6_d2 st_verified
  class nd_w6_d3 st_verified
  class nd_w6_a5 st_verified
  class nd_w6_a10 st_verified
  class nd_w6_residue st_verified
  class nd_h3_gate st_verified
  class nd_x06 st_verified
  class nd_a11_w6 st_verified
  class nd_x07_eng st_verified
  class nd_x07_auth_gate st_verified
  class nd_x07 st_verified
  class nd_x07_reverify_20261230 st_verified
  class nd_x07_rerun_gate st_verified
  class nd_x08_standalone_watch_20261230 st_failed
  class nd_x08_auth_gate st_waiting_human
  class nd_x08 st_not_started
  class nd_x09 st_not_started
  class nd_x10 st_not_started
  class nd_x11 st_not_started
  class nd_x12 st_not_started
  class nd_v02_gate st_not_started
  class nd_v03_gate st_not_started
```

### 节点状态（按阶段与依赖排序）

#### W0 · 项目建档、只读盘点、H1 复核包（C0 + A1 + A3 + A11）（`p_w0`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `w0_build` | W0 建档/盘点/H1 复核包（state.json 核对，已完成） | exec | 验证通过 | — | 0.89 | 0 | pid 472425（已退出） · 完成 | 2026-12-30T11:55:08.418+08:00 |
| `h1_gate` | H1 人工门：SEEK 已真实签核（reviews/H1.json… | exec | 验证通过 | — | 0.96 | 0 | pid 472510（已退出） · 完成 | 2026-12-30T11:55:08.493+08:00 |

#### W1 · X01 真实基座（A1；A11 独立审计）（`p_w1`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `x01` | X01 真实基座（工程 VALID；科研 NOT_TESTED；已… | exec | 验证通过 | — | 1.06 | 0 | pid 472545（已退出） · 完成 | 2026-12-30T11:55:08.587+08:00 |

#### W2 · X02 空模块接入（A2；A11 后续审计）（`p_w2`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `x02` | X02 空模块接入（工程 VALID；科研 NOT_TESTED；… | exec | 验证通过 | — | 0.91 | 0 | pid 472459（已退出） · 完成 | 2026-12-30T11:55:08.439+08:00 |

#### W3 · X03 因果性与缓存（A2 + A3；A11）（`p_w3`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `x03` | X03 因果性与缓存（工程限定协议 PASS：FP32 12/12… | exec | 验证通过 | `x02` | 0.52 | 0 | pid 472676（已退出） · 完成 | 2026-12-30T11:55:09.078+08:00 |

#### W4 · X04 梯度与更新（A3；A11）（`p_w4`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `x04` | X04 梯度与更新（工程 PASS 29/29；科研 NOT_TE… | exec | 验证通过 | `x03` | 0.34 | 0 | pid 472742（已退出） · 完成 | 2026-12-30T11:55:09.460+08:00 |

#### W5 · X05 断点恢复与无损拆除（A3 + A2；A11 → H2）（`p_w5`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `x05` | X05 断点恢复与无损拆除（工程 PASS 23/23；科研 NO… | exec | 验证通过 | `x04` | 0.27 | 0 | pid 472778（已退出） · 完成 | 2026-12-30T11:55:09.730+08:00 |
| `a11_x02_x05` | A11 独立复核 X02–X05（全量复核 PASS；X03 限定… | exec | 验证通过 | `x05` | 0.26 | 0 | pid 472795（已退出） · 完成 | 2026-12-30T11:55:09.984+08:00 |
| `h2_gate` | H2 人工门：SEEK 2026-12-28 23:19:54 批… | exec | 验证通过 | `a11_x02_x05` | 0.25 | 0 | pid 472812（已退出） · 完成 | 2026-12-30T11:55:10.239+08:00 |

#### W6 · X06 可靠数据与评分（A4 + A5；A11 → H3）+ 数据支线 D1/D2/D3/A5/A10/残留清理（`p_w6`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `x06_prep` | X06 准备范围已获 SEEK 授权（用户私聊卡决定，经转达；正式… | exec | 验证通过 | — | 0.82 | 0 | pid 472367（已退出） · 完成 | 2026-12-30T11:55:08.227+08:00 |
| `h3_ai_delegation` | H3 准备：AI 代审（拾一，Dot AI）已登记 · 非真人核验… | exec | 验证通过 | — | 0.72 | 0 | pid 472342（已退出） · 完成 | 2026-12-30T11:55:08.102+08:00 |
| `h3_limited_auth_01` | 有限 H3 授权 01 已登记（用户私聊卡决定，经转达；正式 H3… | exec | 验证通过 | — | 0.78 | 0 | pid 472356（已退出） · 完成 | 2026-12-30T11:55:08.163+08:00 |
| `a11_x06_review` | A11 复核 X06 准备：R2 PASS（0 blocking、… | exec | 验证通过 | — | 0.87 | 0 | pid 472409（已退出） · 完成 | 2026-12-30T11:55:08.304+08:00 |
| `a11_x06_first_round` | A11 首轮审计：X06 首轮正式准备/封存 PASS（0 阻塞、… | exec | 验证通过 | — | 0.84 | 0 | pid 472390（已退出） · 完成 | 2026-12-30T11:55:08.262+08:00 |
| `w6_d1` | W6-D1 算子基础知识与约束数据：准备材料已交付（A4；r2） | exec | 验证通过 | — | 1.03 | 0 | pid 472562（已退出） · 完成 | 2026-12-30T11:55:08.586+08:00 |
| `w6_d2` | W6-D2 算子历史优化数据提取：准备材料已交付（A4；rev03） | exec | 验证通过 | — | 0.93 | 0 | pid 472495（已退出） · 完成 | 2026-12-30T11:55:08.456+08:00 |
| `w6_d3` | W6-D3 算子域数据结构/谱系/分组/泄漏审计：准备材料已交付（… | exec | 验证通过 | — | 1.13 | 0 | pid 472614（已退出） · 完成 | 2026-12-30T11:55:08.688+08:00 |
| `w6_a5` | W6-A5 评测与盲测方案：材料已交付（A5；r2） | exec | 验证通过 | — | 0.97 | 0 | pid 472529（已退出） · 完成 | 2026-12-30T11:55:08.543+08:00 |
| `w6_a10` | W6-A10 最小实验：W6-A10_03 已交付，哈希新鲜度 6… | exec | 验证通过 | — | 1.44 | 0 | pid 472629（已退出） · 完成 | 2026-12-30T11:55:09.085+08:00 |
| `w6_residue` | W6 残留清理：已交付 | exec | 验证通过 | — | 1.17 | 0 | pid 472643（已退出） · 完成 | 2026-12-30T11:55:08.817+08:00 |
| `h3_gate` | H3 人工门：SEEK 2026-12-29 20:50:27 批… | exec | 验证通过 | — | 1.1 | 0 | pid 472588（已退出） · 完成 | 2026-12-30T11:55:08.644+08:00 |
| `x06` | X06 题目隔离与评分器校准：H3 已批准；A11 PASS；52… | exec | 验证通过 | `h2_gate` | 0.27 | 0 | pid 472831（已退出） · 完成 | 2026-12-30T11:55:10.503+08:00 |
| `a11_w6` | A11 重新审计 W6：REVIEW_03 PASS（h3_rea… | exec | 验证通过 | `w6_d1`, `w6_d2`, `w6_d3`, `w6_a5` | 0.38 | 0 | pid 472684（已退出） · 完成 | 2026-12-30T11:55:09.138+08:00 |

#### W7 · X07 自动找缺口（A6 + A4；A5 独立判定）（`p_w7`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `x07_eng` | X07 仅 CPU 工程骨架：完成（合成夹具，新增 18 测试，非… | exec | 验证通过 | `h3_gate` | 0.42 | 0 | pid 472699（已退出） · 完成 | 2026-12-30T11:55:09.194+08:00 |
| `x07_auth_gate` | X07 正式评测授权：SEEK 2026-12-29 22:08:… | exec | 验证通过 | `x07_eng` | 0.28 | 0 | pid 472755（已退出） · 完成 | 2026-12-30T11:55:09.516+08:00 |
| `x07` | X07 首轮正式评测 + 复验 W7_X07_FORMAL_03：… | exec | 验证通过 | `h2_gate`, `h3_gate`, `x07_auth_gate` | 0.29 | 0 | pid 472839（已退出） · 完成 | 2026-12-30T11:55:10.531+08:00 |
| `x07_reverify_20261230` | X07 复验（W7_X07_FORMAL_03）：工程 PASS … | exec | 验证通过 | `x07` | 0.31 | 0 | pid 472880（已退出） · 完成 | 2026-12-30T11:55:10.825+08:00 |
| `x07_rerun_gate` | X07 真实复验授权：AI 负责人受托授权已登记（2026-12-… | exec | 验证通过 | `x07` | 0.28 | 0 | pid 472872（已退出） · 完成 | 2026-12-30T11:55:10.817+08:00 |

#### W8 · X08 两步知识提取与传递（A6 + A5）（`p_w8`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `x08_standalone_watch_20261230` | X08-standalone 只读看板监视：等待 A 段冻结件 F… | exec | 执行失败 | — | 345.66 | 3 | pid 472446（已退出） · 完成 | 2026-12-30T12:00:53.360+08:00 |
| `x08_auth_gate` | X08 正式评测授权门（waiting_human/仅 SEEK）… | exec | 等待人工检查/审批 | `h3_gate` | 0.44 | 0 | pid 472707（已退出） · 完成 | 2026-12-30T11:55:09.194+08:00 |
| `x08` | X08 两步知识调用前测（原契约）：硬依赖 X07（require… | exec | 未开始 | `h3_gate`, `x07`, `x08_auth_gate` | — | — | — | — |

#### W9 · X09 针对性课程（A4 + A7 + A3）（`p_w9`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `x09` | X09 针对性课程（未跑；等正式 H3 与 C0 派单）｜WAIT… | exec | 未开始 | `x08` | — | — | — | — |

#### W10 · X10 核心 JEPA 预测实验（A7 + A2 + A3；A5 评测；A11 审计）（`p_w10`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `x10` | X10 核心 JEPA 预测实验（未跑；等正式 H3 与 C0 派… | exec | 未开始 | `x09` | — | — | — | — |

#### W11 · X11 写回因果性（A6 + A7；A5/A11）（`p_w11`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `x11` | X11 写回因果性（未跑；等正式 H3 与 C0 派单）｜WAIT… | exec | 未开始 | `x10` | — | — | — | — |

#### W12 · X12 表征健康、继续学习、V0.1 汇总（A7 + A3 + A11）（`p_w12`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `x12` | X12 表征健康与 V0.1 汇总（未跑；等正式 H3 与 C0 … | exec | 未开始 | `x10`, `x11` | — | — | — | — |

#### V0.2 · X13–X46 模块级分工（仅阶段 + 人工门，未展开）（`p_v02`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `v02_gate` | 用户确认 V0.2 范围与预算（人工门；X13–X46 未展开） | exec | 未开始 | `x12` | — | — | — | — |

#### V0.3–V1.0 · 横向精修与稳定版本（仅阶段 + 人工门，未展开）（`p_v03`）

| 节点 | 短标题 | 类型 | 状态 | 依赖 | 耗时(s) | verify_rc | 运行信息 | 更新时间 |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- |
| `v03_gate` | 用户确认 V0.3 精修对象（人工门；V0.3–V1.0 未展开） | exec | 未开始 | `v02_gate` | — | — | — | — |

