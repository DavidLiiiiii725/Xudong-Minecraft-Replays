# Xudong · Minecraft 合作回放

仅供获授权者读取，请保持仓库私有。用 `xudong-all.mcview.zip` 在 Nagi 中同时查看 10 局。单组包与合并包内容重复，按原始 Nagi ID 去重。

| 助手 × DeepSeek-Flash | 建成 | 放对 / 实放 | 精度 | 净贡献 | 未建成图纸 | 单组包 |
|---|---:|---:|---:|---:|---|---|
| Dual-Horizon A 结构预测 | 4/5 | 319/343 | 93.00% | +295 | mirror-188 | `xudong-dual-horizon-a-20261220.mcview.zip` |
| CNN Mix · 阈值 0.85 | 4/5 | 296/338 | 87.57% | +254 | L2-038 | `xudong-cnn-mix-five.mcview.zip` |

每张图各一局，目标、开局方块、保留方块和双方初始位置逐图相同。保留未完工对局。在历史表中按图纸筛选即可对照。

## 在 145 上拉取和校验

使用有权限的个人账号，在主目录运行一次

```bash
cd ~
umask 077
git clone git@github.com:DavidLiiiiii725/Xudong-Minecraft-Replays.git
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
