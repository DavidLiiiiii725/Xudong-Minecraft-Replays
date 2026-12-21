# Xudong · Dual-Horizon A 结构预测 × DeepSeek-Flash

仅供获授权者读取。此仓库仅包含 A 组五局，包含未完工的 mirror-188。压缩包格式为 mc-view/1，保留原始 Nagi 回放 ID。五局共 845 步，4 局完工。请保持仓库私有。

## 在 145 上拉取和校验

使用有权限的个人账号，在主目录运行一次

```bash
cd ~
umask 077
git clone git@github.com:DavidLiiiiii725/Xudong-Minecraft-Replays.git
cd Xudong-Minecraft-Replays
sha256sum -c xudong-dual-horizon-a-20261220.mcview.zip.sha256
```

后续更新可在该目录运行 `git pull --ff-only` 并重新校验。保留压缩包，无需解压。

## 观看回放

在 145 的 Minecraft-Collaborative-Agent 仓库根目录使用现有 Nagi 只读查看器

```bash
python3 view-dashboard.py history --no-open --port 18795 --pack "$HOME/Xudong-Minecraft-Replays/xudong-dual-horizon-a-20261220.mcview.zip"
```

在本机使用自己的 145 登录账号转发端口

```bash
ssh -N -L 127.0.0.1:18795:127.0.0.1:18795 145
```

打开 http://127.0.0.1:18795/?experiments=all&f.source=Torch ，在历史列表点击「打开 3D 回放」。145 是本机 SSH 别名。另一种方式是在个人电脑拉取两个仓库，在本地运行同一查看命令。
