# CatChess V2-pro

CatChess V2-pro 是一个面向中国象棋（Xiangqi）的 **16 叶超稀疏激活树价值网络** UCI 引擎。单次评估只激活 16 个叶专家中的 1 个，默认启用 **8 线程** 与 256 MB 共享置换表，权重内嵌，Windows x64 解压即用。

- 总参数：**2,488,480**
- 单次激活头参数：**133,222**
- 默认线程：**8**
- UCI 名称：`CatChess-V2-pro(8T)`
- 平台：Windows x64（需要 AVX-512F/BW/VL/DQ/VNNI）

> 本项目仅用于合法的人机/引擎研究与离线分析；请勿用于在线对弈作弊或任何违反平台规则的行为。

## 特性

- **16 叶两级稀疏树**：按棋子数与强子/兵数确定路由，每次只激活 1 个叶专家。
- **宽隐藏层专家**：每叶 `main 280 + geo 180 = 460` 维隐藏层，保留更高的单叶拟合容量。
- **8 线程 Lazy SMP + 256 MB 共享置换表**：默认线程即可发挥多线程搜索优势。
- **节点稀疏激活树（NSAT）**：深层搜索按宽度限制安静分支，吃子/将军分支始终保留并全深度复搜。
- **权重内嵌**：无需额外下载 NNUE 文件。

## 快速开始

### 直接运行（Windows）

```powershell
# 默认 8 线程
.\CatChess-V2-pro.exe

# 指定线程数
.\CatChess-V2-pro.exe --threads 8

# 单线程测试版（便于多局并行）
.\CatChess-V2-pro-1t.exe
```

### UCI 调用示例

```text
uci
isready
position startpos moves h2e2 h9g7
go movetime 1000
quit
```

返回示例：

```text
id name CatChess-V2-pro(8T)
id author GeoLite / CatChess
info string shared geometric search, 8 threads
uciok
readyok
bestmove b2e2
```

### 支持的 UCI 命令

| 命令 | 说明 |
|---|---|
| `uci` / `isready` | 握手与就绪确认 |
| `position startpos [moves ...]` | 设置初始局面 |
| `position fen <fen> [moves ...]` | 设置 FEN 局面 |
| `ucinewgame` | 开始新对局 |
| `go movetime <ms>` / `go depth <n>` / `go nodes <n>` | 搜索 |
| `quit` | 退出引擎 |

### 命令行参数

| 参数 | 默认 | 说明 |
|---|---:|---|
| `--threads <1..8>` | `8` | 搜索线程数 |

## 模型规格

| 项目 | 数值 |
|---|---:|
| 叶专家 | 16（8 个棋子桶 × 2 个二级叶） |
| 单叶隐藏层 | main 280 + geo 180（460） |
| 共享表示参数 | 356,928 |
| 总参数 | 2,488,480 |
| 单次激活头参数 | 133,222 |
| 总参数 / 活跃头参数 | 18.68× |
| 共享置换表 | 256 MB |
| 默认线程 | 8 |
| 权重文件 | `v2pro_weights.bin`（4,307,348 B） |
| 可执行文件 | `CatChess-V2-pro.exe`、`CatChess-V2-pro-1t.exe` |

## 仓库文件

| 文件 | 说明 |
|---|---|
| `CatChess-V2-pro.exe` | Windows x64 默认 8 线程引擎（权重内嵌） |
| `CatChess-V2-pro-1t.exe` | Windows x64 单线程版本 |
| `CatChess-V2-pro-windows-x64.zip` | Windows 发布包（含 exe 与许可证） |
| `v2pro_weights.bin` | 16 叶专家权重二进制 |
| `v2pro_report.json` | 架构、训练与验证报告 |
| `v64_weights.h` | 共享表示权重头文件 |
| `BENCHMARKS.md` | 历史验证与对局记录 |
| `LICENSE.md` / `PIKAFISH-NNUE-LICENSE.md` / `GPL-3.0.txt` | 许可条款 |

## 评测摘要

- 等时 100ms、92 局对 V2-flash 单线程：**63.59%**（32 胜 53 和 7 负，V2-pro 8 线程）
- 同配置 V2-pro 单线程：33.15%（9 胜 43 和 40 负）
- 不限时固定深度 8、92 局对 v64：**54.89%**（21 胜 59 和 12 负）

完整记录见 [BENCHMARKS.md](BENCHMARKS.md) 与 `v2pro_report.json`。

## 许可协议

- **模型权重（`v2pro_weights.bin`、`v64_weights.h` 及衍生版本）与内嵌权重的可执行文件 / ZIP 包**：沿用 **Pikafish 权重条款（NNUE-License）** —— **仅限合法用途，未经许可不得用于商业用途**。详见 [LICENSE.md](LICENSE.md) 与 [PIKAFISH-NNUE-LICENSE.md](PIKAFISH-NNUE-LICENSE.md)。
- **引擎搜索代码**：按 **GNU GPL v3** 分发，详见 [GPL-3.0.txt](GPL-3.0.txt)。该授权不改变权重的 Pikafish NNUE-License。
- 再分发时必须保留来源声明与许可证全文。

## 数据来源与致谢

- [Pikafish（皮卡鱼）](https://github.com/official-pikafish/Pikafish)：教师引擎与蒸馏标签来源
- CatChess / GeoLite 引擎与数据管线的前序工作

完整训练数据来源声明见 [LICENSE.md](LICENSE.md)。