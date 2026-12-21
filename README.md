# Xudong · Minecraft 合作回放

本仓库公开提供 10 组助手的 44 局回放。用 `xudong-all.mcview.zip` 在 Nagi 中同时查看全部对局。单组包与合并包内容重复，按原始 Nagi ID 去重。

| 助手 × DeepSeek-Flash | 建成 | 放对 / 实放 | 精度 | 净贡献 | 未建成图纸 | 单组包 |
|---|---:|---:|---:|---:|---|---|
| Dual-Horizon A 结构预测 | 4/5 | 319/343 | 93.00% | +295 | mirror-188 | `xudong-dual-horizon-a-20261220.mcview.zip` |
| CNN Mix · 阈值 0.85 | 4/5 | 296/338 | 87.57% | +254 | L2-038 | `xudong-cnn-mix-five.mcview.zip` |
| Cross-View JEPA Focal 三种子集成 | 4/5 | 255/261 | 97.70% | +249 | infill-163 | `xudong-crossview-focal-ensemble.mcview.zip` |
| Cross-View JEPA Focal 单模型 9494 | 3/5 | 280/299 | 93.65% | +261 | infill-110, mirror-188 | `xudong-crossview-focal-single.mcview.zip` |
| Qwen3.5-0.8B 两阶段 SFT | 2/4 | 144/722 | 19.94% | -480 | L3-027, L2-038 | `xudong-qwen35-0.8b-two-stage-sft.mcview.zip` |
| Qwen3.5-2B 两阶段 SFT | 1/4 | 142/803 | 17.68% | -553 | L3-012, L3-027, L2-038 | `xudong-qwen35-2b-two-stage-sft.mcview.zip` |
| Qwen3.5-4B 两阶段 SFT | 1/4 | 137/964 | 14.21% | -689 | L3-002, L3-027, L2-038 | `xudong-qwen35-4b-two-stage-sft.mcview.zip` |
| Qwen3.5-9B 两阶段 SFT | 1/4 | 218/754 | 28.91% | -382 | L3-012, L3-027, L2-038 | `xudong-qwen35-9b-two-stage-sft.mcview.zip` |
| Qwen3.5-27B 两阶段 SFT | 4/4 | 186/529 | 35.16% | -157 | 无 | `xudong-qwen35-27b-two-stage-sft.mcview.zip` |
| Qwen3.5-35B-A3B 两阶段 SFT | 3/4 | 160/874 | 18.31% | -524 | L2-038 | `xudong-qwen35-35b-a3b-two-stage-sft.mcview.zip` |

前四组使用同一套五图，目标、开局方块、保留方块和双方初始位置逐图相同。六组 Qwen3.5 均取四图主表（L3-002、L3-012、L3-027、L2-038），每个尺寸每图一局，共 24 局，完整建成 12 局。保留未完工对局。四图与五图的总分不宜直接比较，可在历史表中筛选共同图纸 L3-027 或 L2-038。

## 在 145 上拉取和校验

在主目录运行一次

```bash
cd ~
umask 077
git clone https://github.com/DavidLiiiiii725/Xudong-Minecraft-Replays.git
cd Xudong-Minecraft-Replays
sha256sum -c *.sha256
```

后续更新可在该目录运行 `git pull --ff-only` 并重新校验。保留压缩包，无需解压。

## 观看回放

在 145 的 Minecraft-Collaborative-Agent 仓库根目录使用现有 Nagi 只读查看器

```bash
python3 view-dashboard.py history --no-open --port 18795 --pack "$HOME/Xudong-Minecraft-Replays/xudong-all.mcview.zip"
```

在本机使用自己的 145 登录账号转发端口

```bash
ssh -N -L 127.0.0.1:18795:127.0.0.1:18795 145
```

打开 http://127.0.0.1:18795/?experiments=all&f.source=Torch ，在历史列表点击「打开 3D 回放」。145 是本机 SSH 别名。另一种方式是在个人电脑拉取两个仓库，在本地运行同一查看命令。
