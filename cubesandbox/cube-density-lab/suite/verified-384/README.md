# verified-384 — x86/ARM 一致性验证通过的 384 条镜像+轨迹

**名词表**:ATIF = 轨迹文件格式(.replay.json);aenv = AgentEnv 沙箱;对拍 = 同一轨迹
在 x86 与 ARM 镜像上各回放一遍后逐步比较;workload_ok = 无 run_timeout 且
rc/action/缺步零分歧且双侧成功;REAL_DIFF_A = 输出有差异但全部是运行时噪声的
工作量一致层级;NETWORK_A = 输出差异全部是网络表层噪声的工作量一致层级;
rc = return_code。

从三个选片池(380 全量、selected-200 扩容、selected-100 第三批)筛出的
**x86_64 与 arm64 重放逐步对拍工作量一致**子集 384 条,供双架构性能差异分析。
2026-10-13 在 verified-323(323 条)基础上扩编 selected-100 对拍通过的 61 条。

| 来源批 | 条数 | 说明 |
|---|---|---|
| 380 池(184 池) | 184 | `source` 列 `selected_300`(147)/`parquet`(37) |
| selected-200 首批 | 82 | `source` 列 `selected_200` |
| selected-200 修复批 | 57 | `source` 列 `selected_200_fixed`(2026-09-28 镜像返工后重拍) |
| selected-100 第三批 | 61 | `source` 列 `selected_100` |

四批判据一致:双侧正常跑完(无挂死/超时)、每步 action/rc/succeeded/步数完全
一致(workload_ok);输出级一致(IDENTICAL/BENIGN_ONLY)直接可用,rc 一致但
输出有差异的逐条强归一化复核,运行时噪声归 REAL_DIFF_A,网络表层噪声归
NETWORK_A。各批完整判据文档在来源仓库 `KAlbert2233/swerebench-offline-replays`
master 分支:`verified-184/README.md`、`selected-200/verified-x86-arm-README.md`、
`selected-200/image-rework-200.md`、`selected-100/triage-final-verdicts.csv`。

## category 构成(384)

| category | 184 | 82 | 57 | 61 | 合计 |
|---|---|---|---|---|---|
| IDENTICAL | 4 | 2 | 0 | 1 | 7 |
| BENIGN_ONLY | 130 | 49 | 11 | 39 | 229 |
| TRUNCATION_ONLY | 1 | 0 | 0 | 0 | 1 |
| REAL_DIFF_A | 49 | 31 | 33 | 16 | 129 |
| NETWORK_A | 0 | 0 | 13 | 5 | 18 |

输出级一致 237 条(IDENTICAL+BENIGN_ONLY+TRUNCATION_ONLY)可直接逐字节对拍;
REAL_DIFF_A 129 条与 NETWORK_A 18 条做性能分析无影响,做输出对拍需分类器
吸收噪声。

## 内容

- `manifest.csv` — 384 行 × 19 列。列:`instance_id, image_arm64, image_x86,
  language, workdir, steps, replay_file, source, network_category, category`
  + 9 列双侧执行时间(见下)
- `replays/` — 384 条 ATIF 轨迹(.replay.json,两架构共用同一份轨迹),
  `replay_file` 列为裸文件名
- 镜像清单一键拉取脚本在 `../../images/download-images.sh`

**step0 缓存清理**:384 条轨迹的 step0(合成软链步,delay=0)尾部统一追加
构建产物缓存清理——`go clean -cache`、删 `target/dist/build/out/.gradle/
node_modules/.cache`、`__pycache__`、`*.tsbuildinfo`、`*.o`(全部 best-effort
不阻断)。只清构建产物,**不动依赖缓存**(gomodcache/cargo registry/.m2),
首次编译为冷编译,抹平镜像烘焙期留下的缓存冷热不对称。184 条清理于
2026-09-22,其余 200 条于 2026-11-02 补齐(来源仓库
`patch_384_step0_cache.py`);清理段与 184 池字节级一致,未做沙箱复跑验证。

语言分布:ts 103 · python 85 · go 81 · js 34 · rust 31 · java 23 · php 21 · c 4 · cpp 2。

## 执行时间(manifest 末 9 列,单位:秒)

| 列 | 含义 |
|---|---|
| `wall_sec_arm` / `wall_sec_x86` | 单 case **投影墙钟** = 实测(编排开销+纯执行) + token delay |
| `exec_sec_arm` / `exec_sec_x86` | 单 case 纯命令执行合计(各步 `command_sec` 求和,不含推理/编排开销) |
| `max_step_sec_arm` / `max_step_sec_x86` | 单 case 最长单步 `command_sec` |
| `max_step_sec_*_completed` | 单 case 最长单步(**仅正常返回步**,rc≠None) |
| `delay_sum_sec` | 单 case LLM delay 合计(两架构共用同一轨迹,与架构无关) |

delay 标准:`delay = prompt_tokens/3000 + output_tokens/30`(cl100k_base
分词,逐步 token 在轨迹 `prompt_tokens`/`output_tokens` 字段,原 3-10s
随机值在 `delay_time_orig`)。

**全局数字(384 条)**:

- **单步最长(正常返回步)**:ARM **697.5s** / x86 **1392.4s**,同为
  **fhir__sushi-957**——该 case 单步极重,属 REAL_DIFF_A 层级
- **每 case delay 合计**:P50 1458s / max 4498s
- **每 case 投影墙钟**:ARM 均值 1736s / P50 1676s / P95 3048s / max 6174s;
  x86 均值 1687s / P50 1625s / P95 3048s / max 4814s
- **每 case 纯执行**:ARM 均值 132s / P50 58s;x86 均值 158s / P50 83s

## 批次口径差异(混用时必读)

1. **selected-200 的 139 条 arm64 镜像列是原始在线镜像**;对拍实际用的是
   amd64 install_config 转换(57 条另含 2026-09-28 修复)的本地离线镜像。
   离线复跑需按来源仓库 master 分支 `selected-200/Dockerfiles/` 配方重建
   或用 x86 镜像转换。
2. **x86 镜像版本**:57 条修复批中 13 条 C 类的 x86 为 2026-09-28 离线
   preload 重建版(已推 SWR 覆盖同 tag);selected-100 的 61 条双侧均为
   对拍实测 SWR tag,口径干净。
3. **时序口径**:61 条 wall/exec 取 2026-09-29 双侧离线回放日志实测值
   (x86 300s 命令超时,8 例超时以 1800s 补跑成功;ARM 无单命令超时)。
4. **NET_ASYM 环境不对称**:5 条 NETWORK_A 的 ARM 沙箱对部分国内镜像/npm
   有网络出口,x86 DNS 直接失败——rc 一致(都判离线报错),但输出文本不对称。
   做性能分析无影响;做输出对拍需容忍 DNS/代理类错误文本差异。

## 用法

```bash
# 拉镜像(384 arm64 + 384 x86_64,SWR 公开免 login)
bash ../../images/download-images.sh
# 单跑某条:用 replay-aenv 的 replay_agent.py,镜像取 manifest 对应架构列,
# 轨迹取本目录 replays/<replay_file>
```
