# CatChess V2-pro-sparse-activation

CatChess V2-pro-sparse-activation —— 面向中国象棋（Xiangqi）的超稀疏激活树价值网络 UCI 引擎，总参数 **2,488,480**，每次评估只激活 **1/16 个专家（6.25%）**，单次激活参数 **133,222**。

本仓库是 CatChess V2-pro-sparse-activation 的单独发布仓库，包含完整模型权重、验证/对弈报告、以及提前编译好的 Windows x64 可执行文件。V2-flash 发布在独立仓库 `CatChess-V2-flash`，二者不混放。

## 文件与校验

| 文件 | 说明 | 字节 | SHA-256 |
| --- | --- | ---: | --- |
| `v64_weights.h` | 共享表示权重（Shared 60,480 + Palace 272,160 + Relation 24,192 + Bias 96 = 356,928 参数；继承自 V6.2 v64，旧稠密头数组在 V2-pro 中不使用） | 1,286,458 | `754e7f84f1eeded3ce8cc1d8e5558b65d30b1b23c76a4dc25bc7f157d613ded5` |
| `v2pro_weights.bin` | 16 个路由叶专家权重（每叶 `main280 + geo180 = hidden460`；文件头 20 B + 16 × 269,208 B） | 4,307,348 | `003a771af81e45f58e30cf89061a5e8d4c5031f4df1994f819a7f67cf21a2bbd` |
| `v2pro_report.json` | V2-pro 架构/数据/验证与 92 局对弈报告 | 1,918 | `dfdd9d22602c225943b05010d7ba002d42910bb25eb77e36ab2645baa35a395e` |
| `v2pro_8t_vs_v2flash_timed100_92g.json` | V2-pro 默认 8 线程 vs V2-flash 等时 100ms 不限深度 92 局完整记录 | 278638 | `b7e595206c744de060a03e8e2fa7e35409182e7a02360fbf2f19d1ca272e15f0` |
| `CatChess-V2-pro.exe` | Windows x64 UCI 可执行文件（默认 8 线程，AVX-512BW/VNNI，权重已内嵌） | 11,942,400 | `66d0b132b59685ff93d24e735c286135060e938f0e07b55aab17a7e50b963fd1` |
| `CatChess-V2-pro-1t.exe` | 单线程对弈版（便于多局并行测试，搜索与 8 线程版同源） | 11,936,768 | `91bbd24a737c17c75358cef8111c9a90b0428b231b42ad2882bc39a5f70d8760` |
| `CatChess-V2-pro-windows-x64.zip` | Windows x64 打包文件（含两个 exe 与许可证文件） | 8,805,294 | `b1f19ba48dd9b84c9abe0062b5dc51f499578656e2b9c182c050468dbb8fc1fc` |

合计模型参数：`356,928 + 16 × 133,222 = 2,488,480`，是 V2-flash（622,816）的 **4.00 倍**、v64 稠密头（371,410）的 **6.70 倍**。单次激活参数 133,222，是 V2-flash（16,618）的 **8.02 倍**。

## V2-pro 架构

- **共享嵌入**：沿用 V6.2 compact 表示 —— Shared 词汇 1,260 × 48、Palace 词汇 11,340 × 24、Relation 词汇 1,008 × 24，两视角 96×2 + 16 维乘积 = 208 维，再拼接 160 维几何输入（96 维基础几何 + 64 维线几何），总计 368 维输入；内层平方激活（`h²/4`），open/end 相位混合头。
- **两级确定性稀疏激活树**（不读权重、纯整数比较）：
  - 根节点：占用棋子数 3..32 分 8 桶，阈值 `[10, 15, 20, 24, 27, 29, 30]`；
  - 二级节点：桶 0..5 按强子数（马/车/炮）阈值 `[2, 4, 6, 8, 10, 11]` 二分；桶 6..7 按兵数阈值 `[9, 10]` 二分；
  - 叶子：`bucket × 2 + sub`，共 16 个专家，每次只激活 1 个（6.25%）。
- **叶子专家宽度**：`main 280 + geo 180 = hidden 460`。单叶激活权重 269,208 B；加 736 B 量化输入与 1,840 B 激活缓存，工作集 271,784 B（265.4 KiB，超过 256 KiB L2 口径）。整套打包权重 4,307,348 B（约 4.11 MiB）常驻内存。
- **评估端**：AVX-512BW/VNNI 精确 int16 稀疏头（输入 `*512`、权重 `*4096`，与 AVX2/Go 量化口径相同，无额外精度损失），8 线程 Lazy SMP + 256MB 共享置换表，约 0.95–1.02M nps。**需要支持 AVX-512F/BW/VL/DQ/VNNI 的 x86-64 CPU**。
- **节点稀疏激活树（NSAT）搜索裁剪**：`depth < 10` 保持完整正常搜索；`depth 10..11` 每节点最多激活 5 个安静分支；`depth >= 12` 最多 3 个；吃子、将军永远激活；激活走法失败高仍全深度复搜；10 层以上跳过奇数层（10→12→14）。
- 起点实测（默认 8 线程）：200ms depth 9（208,384 节点，约 1.02M nps）；500ms depth 10；**1000ms depth 14**（1,030,656 节点）。14 层为节点稀疏激活树下的选择性名义深度。

## 训练与验证

### 训练数据

- 源数据：`data/v11_training.bin`，**781,237 行**；每行 96 B（棋盘、分组、行棋方、标签 cp）。
- 4 倍棋盘对称增强：对每一行做恒等、左右镜像、180°旋转+换色+换边、垂直翻转+换色+换边，扩展到 **3,124,948 行**；每个变体由 C++ 导出器重新计算几何/先验/相位/教师输入，投影为 748 B/行 V6.2 训练格式（`vpro_training_teacher.bin`，2,337,461,104 B，sha256 `4a512e12de4d81fd705969246df952bbe0b24533c07037e84322e55a50af47c7`）。
- 按原始行索引隔离 train/validation 切分，严禁对称副本跨 split 泄漏；训练 2,836,988 行，验证仍取原始对称 0 的 **71,990 行**（v112 验证集）。
- 训练：共享嵌入冻结自 v64；每叶从 V2-flash 热启动（旧 36+20 单元完整复制；新增 244+160 单元复制原单元权重+小噪声、bias=0.5 保持激活、初始输出权重 0，使初始函数等于 V2-flash）；AdamW，lr 5e-4 余弦，batch 4096，6 个 epoch，逐叶按验证集保留最优；8 线程，约 205 秒。

### 验证集误差（Go 精确 int16 量化口径，v112 验证集 71,990 行，单位 cp）

| 评估器 | 全验证 MAE | base 子集（27,789 行） | extended 子集（44,201 行） |
| --- | ---: | ---: | ---: |
| V6.2 v64 稠密头 | 73.1284 | 41.9697 | 92.7178 |
| V2-flash（16 叶 main36+geo20） | 71.4753 | — | — |
| **V2-pro（16 叶 main280+geo180）** | **70.5171** | **41.1683** | **88.9686** |

相对 v64 降低 **2.6113 cp**，相对 V2-flash 再降低 **0.9582 cp**；extended 验证集相对 v64 降低 **3.7492 cp**。

### 对弈成绩（vs v64）

| 对局 | 胜 / 和 / 负（V2-pro） | 得分率 | 配对 Bootstrap 95% CI |
| --- | ---: | ---: | ---: |
| 不限时固定深度 8，92 局（46 开局 × 红黑互换，单线程） | **21 / 59 / 12** | **54.89%** | **[50.00%, 60.33%]** |

92 局用时 177 秒；完整记录在报告仓库的 `match/` 数据中，汇总见 `v2pro_report.json`。此前把稀疏激活/LMR 阈值设在 5 层会污染浅层搜索，固定深度 8 仅 30.98%；把阈值移到 `depth >= 10` 后全量重赛得到 54.89%。

### 等时 92 局 vs V2-flash（100ms 不限深度，V2-pro 默认 8 线程）

| 对局 | 胜 / 和 / 负（V2-pro） | 得分率 | 配对 Bootstrap 95% CI |
| --- | ---: | ---: | ---: |
| 限时 100ms 不限深度，92 局（46 开局 × 红黑互换；V2-pro 默认 8 线程 vs V2-flash 单线程） | **32 / 53 / 7** | **63.59%** | **[58.15%, 69.02%]** |

- 第 1 批 46 局：18 胜 27 和 1 负 = 68.48%；第 2 批 46 局：14 胜 26 和 6 负 = 58.70%。
- 总用时 627.8 秒；完整 92 局记录见 `v2pro_8t_vs_v2flash_timed100_92g.json`。
- 对照：同一时间规则下若把 V2-pro 限制为单线程（`CatChess-V2-pro-1t.exe`），仅 9 胜 43 和 40 负 = 33.15%，说明 V2-pro 的优势依赖默认 8 线程多线程搜索。
## 训练数据来源与皮卡鱼声明

本模型的训练数据中包含**来自皮卡鱼的蒸馏评估标签**，具体使用的教师为：

- 皮卡鱼引擎：`Pikafish-Windows-x86-64-universal.exe`，SHA-256 `0d57d64c212e78f96cba9e5e4f140d8872f8faa42ea631a27ab6c5db08509da3`；官方仓库 <https://github.com/official-pikafish/Pikafish>
- 皮卡鱼权重：`pikafish.nnue`，SHA-256 `7d13d73569a9b571ba0eb20cf1596247bc2a42738967e61afef6482b231e900e`
- 每标签搜索节点数：**30,000 nodes**

V2-pro 使用 `data/v11_training.bin`（781,237 行）训练。显式新增皮卡鱼 30,000 节点标签共 **29,358 条**：v9 阶段 11,358 条（`v9-teacher.jsonl` 2,186 + `v9b-teacher.jsonl` 9,172）、v10 阶段 8,000 条（`v10-teacher.jsonl`）、v11 阶段 10,000 条（`v11-teacher.jsonl`）；其余基础数据来自此前 CatChess 数据管线（同样包含更早阶段由皮卡鱼蒸馏的标签），经 4 倍棋盘对称增强扩展为 3,124,948 行。

> A portion of the training labels was distilled from Pikafish evaluations (30,000 nodes per position). Pikafish served as the teacher engine; 29,358 explicit new labels (v9: 11,358; v10: 8,000; v11: 10,000) plus earlier Pikafish-distilled base labels were used to train the V2-pro evaluation network. See [PIKAFISH-NNUE-LICENSE.md](PIKAFISH-NNUE-LICENSE.md) and <https://github.com/official-pikafish/Pikafish>.

## 许可协议

- **模型权重（`v64_weights.h`、`v2pro_weights.bin` 及其衍生版本）与内嵌权重的可执行文件 / ZIP 包**：沿用 **Pikafish 权重条款（NNUE-License）** —— **仅限合法用途，未经许可不得用于商业用途**（Pikafish 官方列明的个人与机构除外，见 <https://pikafish.org/list.html>）。完整条款见 [LICENSE.md](LICENSE.md) 与上游原文 [PIKAFISH-NNUE-LICENSE.md](PIKAFISH-NNUE-LICENSE.md)。
- **引擎搜索代码**：`CatChess-V2-pro.exe` / `CatChess-V2-pro-1t.exe` 的搜索/规则核心衍生自 CatChess V6.2 C++ 代码（其上游包含 Pikafish/Stockfish 系 GPL-3.0 代码），引擎二进制按 **GNU GPL v3** 分发，完整许可证文本见 [GPL-3.0.txt](GPL-3.0.txt)。再分发二进制时请保留本声明与许可证文件。

使用本仓库权重或二进制即表示同意上述条款。再次分发时必须保留本说明、来源声明与上游许可证全文。

## 使用方式

Windows x64（需要 AVX-512F/BW/VL/DQ/VNNI；推荐 Intel Tiger Lake 及更新架构）：

```powershell
.\CatChess-V2-pro.exe
```

UCI 握手：

```text
uci
isready
position startpos moves h2e2 h9g7
go movetime 1000
quit
```

返回 `id name CatChess-V2-pro(8T)` 与 `info string shared geometric search, 8 threads`。`go depth N` / `go movetime N` / `go nodes N` 均可用；`CatChess-V2-pro-1t.exe` 为单线程版本。

---