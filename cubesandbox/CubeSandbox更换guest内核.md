# Guest 内核更换操作手册（CubeSandbox BM / OLK-6.6）

本文档记录当前节点的 guest 内核构建、部署、模板绑定、验证和回滚流程。按顺序执行即可。

> 适用节点：`192.168.20.61`  
> 服务端目录：`/usr/local/services/cubetoolbox/`  
> 内核源码目录：`/root/kernel_sandbox_base_build/src`  
> 示例新版本：`6.6.0-cube.bm.guest.005`（按需改成自己的版本号，全文保持一致）  
> 仅替换 BM 内核 `vmlinux-bm`，不要动 `vmlinux-pvm`，不要动 `cube-sandbox-mysql`，不要删除旧模板和旧 inventory。

---

## 0. 准备与检查

登录目标节点（使用团队现有 SSH 凭据，端口 `8700`）。

### 0.1 确认没有活跃沙箱

```bash
curl --noproxy '*' -s http://127.0.0.1:3000/sandboxes
# 必须返回 []
```

### 0.2 检查当前节点上报的内核版本

```bash
python3 - <<'PY'
import json, urllib.request
for n in json.load(urllib.request.urlopen('http://localhost:3010/internal/v1/nodes')):
    print([v for v in n.get('Versions', []) if v.get('component') == 'kernel'])
PY
```

### 0.3 备份当前内核、manifest 和 inventory

```bash
TS=$(date +%Y%m%d-%H%M%S)
BK=/root/kernel_guest_backup_$TS
mkdir -p "$BK"
cp -a /usr/local/services/cubetoolbox/cube-kernel-scf "$BK/"
cp -a /usr/local/services/cubetoolbox/release-manifest.json "$BK/"
cp -a /data/cubelet/root/component_versions/cube-kernel-scf "$BK/component_versions-cube-kernel-scf"
echo "$BK" > /root/kernel_guest_backup_path.txt
echo "backup=$BK"
```

---

## 1. 准备内核源码与配置

### 1.1 检出源码

全新环境：

```bash
mkdir -p /root/kernel_sandbox_base_build
cd /root/kernel_sandbox_base_build
git clone https://gitcode.com/juneuu/kernel_sandbox_base.git src
cd src
git checkout 34ad318213d2c403e2d7a86936c1478f2c206424
```

如果服务器上已经有 `/root/kernel_sandbox_base_build/src`，且想保留本地代码修改，就不要重新 clone/checkout，直接进入下一步；仅同步配置。

### 1.2 以 openeuler_defconfig 为基础生成配置

```bash
cd /root/kernel_sandbox_base_build/src
cp arch/x86/configs/openeuler_defconfig .config
```

设置版本号和必须内置的驱动/配置：

```bash
./scripts/config \
  --set-str LOCALVERSION "-cube.bm.guest.005" \
  --enable PVH \
  --enable VIRTIO --enable VIRTIO_PCI --enable VIRTIO_BLK --enable VIRTIO_NET \
  --enable VIRTIO_CONSOLE --enable VIRTIO_PMEM --enable VIRTIO_FS \
  --enable VSOCKETS --enable VSOCKETS_DIAG --enable VSOCKETS_LOOPBACK \
  --enable VIRTIO_VSOCKETS --enable VIRTIO_VSOCKETS_COMMON \
  --enable FUSE_FS --enable EXT4_FS --enable OVERLAY_FS \
  --enable NET_9P --enable NET_9P_VIRTIO --enable NET_9P_FD \
  --enable 9P_FS --enable 9P_FS_POSIX_ACL \
  --enable LIBNVDIMM --enable BLK_DEV_PMEM --enable ND_PFN \
  --enable DEV_DAX --enable DEV_DAX_PMEM --enable DEV_DAX_HMEM --enable DEV_DAX_KMEM \
  --enable DAX --enable FS_DAX --enable ZONE_DEVICE \
  --disable CGROUP_DMEM \
  --disable XCU_SCHED_CFS \
  --disable DEBUG_INFO_BTF

make ARCH=x86 LOCALVERSION= olddefconfig
```

> 注意：`make` 命令中的 `LOCALVERSION=` 必须显式置空，否则最终版本号可能被追加 `+`。

### 1.3 检查关键配置

```bash
grep -E '^CONFIG_(LOCALVERSION|PVH|VIRTIO|VIRTIO_PCI|VIRTIO_BLK|VIRTIO_NET|VIRTIO_CONSOLE|VIRTIO_PMEM|VIRTIO_FS|VIRTIO_VSOCKETS|VIRTIO_VSOCKETS_COMMON|VSOCKETS|VSOCKETS_DIAG|VSOCKETS_LOOPBACK|FUSE_FS|NET_9P|NET_9P_VIRTIO|NET_9P_FD|9P_FS|9P_FS_POSIX_ACL|EXT4_FS|OVERLAY_FS|LIBNVDIMM|BLK_DEV_PMEM|ND_PFN|DEV_DAX|DEV_DAX_PMEM|DEV_DAX_HMEM|DEV_DAX_KMEM|DAX|FS_DAX|ZONE_DEVICE)=' .config | sort
grep -E 'CGROUP_DMEM|XCU_SCHED_CFS' .config
```

确认：

- 上述驱动/文件系统/DAX/9P/virtio/vsock 配置均为 `=y`，不能是 `=m`。
- `CONFIG_PVH=y`（VMM 启动必需，否则报 `Kernel lacks PVH header`）。
- `CONFIG_VSOCKETS`、`CONFIG_VIRTIO_VSOCKETS` 等为 `=y`（否则报 `VsockServerReady / VmShutdown`）。
- `# CONFIG_CGROUP_DMEM is not set`、`# CONFIG_XCU_SCHED_CFS is not set`。
- `CONFIG_LOCALVERSION` 等于你设置的版本，如 `"-cube.bm.guest.005"`。

---

## 2. 编译并验证内核

```bash
cd /root/kernel_sandbox_base_build/src
LOG=/root/kernel_sandbox_base_build/build-$(date +%Y%m%d-%H%M%S).log
make ARCH=x86 LOCALVERSION= -j"$(nproc)" vmlinux >"$LOG" 2>&1
echo "build_rc=$?"
tail -20 "$LOG"
```

生成最终部署文件并去掉调试段：

```bash
NEW=/root/kernel_sandbox_base_build/vmlinux-cube-bm-guest-005
cp /root/kernel_sandbox_base_build/src/vmlinux "$NEW"
strip --strip-debug "$NEW"
```

验证内核标识、PVH 入口和哈希：

```bash
# 必须有 Xen 0x12 note（XEN_ELFNOTE_PHYS32_ENTRY / PVH 入口）
readelf -n "$NEW" | grep -A2 '0x00000012'

# 确认版本字符串
strings "$NEW" | grep -m1 '^Linux version '

# 计算部署用哈希
SHA=$(sha256sum "$NEW" | awk '{print $1}')
VER="sha256-${SHA:0:12}"
DIG="sha256:$SHA"
echo "SHA=$SHA"
echo "VER=$VER"
echo "DIG=$DIG"
stat -c 'size=%s' "$NEW"
```

---

## 3. 部署新内核到节点

### 3.1 替换当前激活的 `vmlinux-bm`

```bash
ACTIVE=/usr/local/services/cubetoolbox/cube-kernel-scf
cp "$NEW" "$ACTIVE/.vmlinux-bm.tmp"
chown runner:runner "$ACTIVE/.vmlinux-bm.tmp"
chmod 644 "$ACTIVE/.vmlinux-bm.tmp"
mv -f "$ACTIVE/.vmlinux-bm.tmp" "$ACTIVE/vmlinux-bm"

# 当前版本信息文件写入完整 sha256 digest
printf 'sha256:%s\n' "$SHA" > "$ACTIVE/.version.tmp"
chown runner:runner "$ACTIVE/.version.tmp"
chmod 644 "$ACTIVE/.version.tmp"
mv -f "$ACTIVE/.version.tmp" "$ACTIVE/version"

# 确认符号链接仍指向 vmlinux-bm
ls -l "$ACTIVE/vmlinux"
# 如缺失则重建：
# ln -sfn vmlinux-bm "$ACTIVE/vmlinux"
```

> `vmlinux-pvm` 保持原样，不要覆盖。

### 3.2 更新 `version.json` 和 `release-manifest.json`

```bash
SHA="$SHA" VER="$VER" python3 - <<'PY'
import json, os
sha = os.environ["SHA"]
ver = os.environ["VER"]
dig = "sha256:" + sha

# 更新激活目录 version.json 中的 bm 变体，保留 pvm 原值
p = "/usr/local/services/cubetoolbox/cube-kernel-scf/version.json"
d = json.load(open(p))
d["variants"]["bm"] = {"version": ver, "digest_sha256": dig}
tmp = p + ".tmp"
open(tmp, "w").write(json.dumps(d, indent=2) + "\n")
os.replace(tmp, p)

# 更新 release-manifest 中的 bm 信息，保留 pvm 原值
p = "/usr/local/services/cubetoolbox/release-manifest.json"
d = json.load(open(p))
d["kernel"]["version"] = ver
d["kernel"]["vmlinux_digest_sha256"] = dig
tmp = p + ".tmp"
open(tmp, "w").write(json.dumps(d, indent=2) + "\n")
os.replace(tmp, p)
PY

chown runner:runner "$ACTIVE/version.json"
chmod 644 "$ACTIVE/version.json"
```

### 3.3 创建新的 inventory 目录

```bash
INV=/data/cubelet/root/component_versions/cube-kernel-scf
NEWINV="$INV/$VER"
mkdir -p "$NEWINV"

cp "$ACTIVE/vmlinux-bm"       "$NEWINV/vmlinux-bm.tmp"
cp "$ACTIVE/vmlinux-pvm"      "$NEWINV/vmlinux-pvm.tmp"
cp "$ACTIVE/version.json"     "$NEWINV/version.json.tmp"
cp "$ACTIVE/version"          "$NEWINV/version.tmp"

chown runner:runner "$NEWINV"/*.tmp "$NEWINV"
chmod 644 "$NEWINV"/*.tmp

mv -f "$NEWINV/vmlinux-bm.tmp"   "$NEWINV/vmlinux-bm"
mv -f "$NEWINV/vmlinux-pvm.tmp"  "$NEWINV/vmlinux-pvm"
mv -f "$NEWINV/version.json.tmp" "$NEWINV/version.json"
mv -f "$NEWINV/version.tmp"      "$NEWINV/version"
ln -sfn vmlinux-bm "$NEWINV/vmlinux"

# 不要删除旧 inventory 目录
ls -la "$INV"
cat "$ACTIVE/version.json"
```

### 3.4 等待节点重新上报内核版本

```bash
sleep 5
python3 - <<'PY'
import json, urllib.request
for n in json.load(urllib.request.urlopen('http://localhost:3010/internal/v1/nodes')):
    for v in n.get('Versions', []):
        if v.get('component') == 'kernel':
            print(v)
PY
```

期望输出类似：

```text
{'component': 'kernel', 'version': 'sha256-<12位>@sha256:<64位>', 'source': 'component-json', 'variant': 'bm'}
```

如果还没有变化：确认 `GET http://127.0.0.1:3000/sandboxes` 为空后，只重启 Cubelet：

```bash
systemctl restart cube-sandbox-cubelet
systemctl is-active cube-sandbox-cubelet
```

> 不要重启/停止 `cube-sandbox-mysql`。

---

## 4. 新建模板并绑定新内核

旧模板不要删除、不要改；新建别名，保留旧模板即可。

### 4.1 检查源镜像和 envd

```bash
export CUBE_API_URL=http://127.0.0.1:3000
export CUBE_API_KEY=e2b_000000

curl --noproxy '*' -s http://127.0.0.1:5000/v2/_catalog
echo
curl --noproxy '*' -s http://127.0.0.1:5000/v2/java-settings-1224/tags/list
echo

ENVD=/data/density-bench-single/repo/runners/density-native/bases/microsoft__mssql-jdbc-1838/usr/bin/envd
"$ENVD" -version   # 期望 0.5.13
```

如果 `java-settings-1224` 的 tag 不存在，需要先重新 push 本地已有镜像：

```bash
docker images --format '{{.Repository}}:{{.Tag}} {{.ID}}' | grep -E 'java-replay-(jdbc|openrefine)'
# 当前节点本地镜像：
docker tag fbc25c1d41fa 127.0.0.1:5000/java-settings-1224:mssql
docker push 127.0.0.1:5000/java-settings-1224:mssql
docker tag 44f22e5c4d07 127.0.0.1:5000/java-settings-1224:refine
docker push 127.0.0.1:5000/java-settings-1224:refine
curl --noproxy '*' -s http://127.0.0.1:5000/v2/java-settings-1224/tags/list
```

### 4.2 创建 6 个新模板

以下命令保留原模板参数（`writable-layer-size=10Gi`、`cpu=2000`、`memory=4096`、探针 `49983`、原 expose port，以及前四个用例的 envd 注入），仅把别名换成 `-k005`。

**datree**

```bash
cubemastercli template create-from-image \
  --image 'http://127.0.0.1:5000/single-x86-datreeio-datree:401-044fe5f' \
  --alias single-x86-datree-044fe5f-k005 \
  --instance-type cubebox --network-type tap --writable-layer-size 10Gi \
  --expose-port 49983 --cmd /bin/sleep --arg infinity \
  --cpu 2000 --memory 4096 --probe 49983 \
  --enable-inject-envd --envd-path "$ENVD" --node 192.168.20.61
```

**konstraint**

```bash
cubemastercli template create-from-image \
  --image 'http://127.0.0.1:5000/single-x86-plexsystems-konstraint:275-044fe5f' \
  --alias single-x86-konstraint-044fe5f-r2-k005 \
  --instance-type cubebox --network-type tap --writable-layer-size 10Gi \
  --expose-port 49983 --cmd /bin/sleep --arg infinity \
  --cpu 2000 --memory 4096 --probe 49983 \
  --enable-inject-envd --envd-path "$ENVD" --node 192.168.20.61
```

**urql**

```bash
cubemastercli template create-from-image \
  --image 'http://127.0.0.1:5000/single-x86-formidablelabs-urql:410-044fe5f' \
  --alias single-x86-urql-044fe5f-k005 \
  --instance-type cubebox --network-type tap --writable-layer-size 10Gi \
  --expose-port 49983 --cmd /bin/sleep --arg infinity \
  --cpu 2000 --memory 4096 --probe 49983 \
  --enable-inject-envd --envd-path "$ENVD" --node 192.168.20.61
```

**vuex-smart-module**

```bash
cubemastercli template create-from-image \
  --image 'http://127.0.0.1:5000/single-x86-ktsn-vuex-smart-module:243-044fe5f' \
  --alias single-x86-vuex-smart-module-044fe5f-k005 \
  --instance-type cubebox --network-type tap --writable-layer-size 10Gi \
  --expose-port 49983 --cmd /bin/sleep --arg infinity \
  --cpu 2000 --memory 4096 --probe 49983 \
  --enable-inject-envd --envd-path "$ENVD" --node 192.168.20.61
```

**jdbc（mssql）**

```bash
cubemastercli template create-from-image \
  --image 'http://127.0.0.1:5000/java-settings-1224:mssql' \
  --alias java-mssql-offline-settings-1224-k005 \
  --instance-type cubebox --network-type tap --writable-layer-size 10Gi \
  --expose-port 49983 --expose-port 49999 \
  --cpu 2000 --memory 4096 --probe 49983 \
  --node 192.168.20.61
```

**refine**

```bash
cubemastercli template create-from-image \
  --image 'http://127.0.0.1:5000/java-settings-1224:refine' \
  --alias java-refine-offline-settings-1224-k005 \
  --instance-type cubebox --network-type tap --writable-layer-size 10Gi \
  --expose-port 49983 --expose-port 49999 \
  --cpu 2000 --memory 4096 --probe 49983 \
  --node 192.168.20.61
```

### 4.3 检查模板和 replica 内核版本

```bash
docker exec cube-sandbox-mysql mysql -ucube -pcube_pass cube_mvp -e "
select t.display_name, t.template_id, t.status, r.node_id, r.spec, r.kernel_version
from t_cube_template_definition t
left join t_cube_template_replica r on r.template_id = t.template_id
where t.display_name like '%-k005'
order by t.display_name;"
```

每个新模板应为 `READY`，且 `r.kernel_version` 为 `sha256-<新哈希前12位>`（如 `sha256-99f3bf2b660a`）。

也可用 CLI 查看单个模板：

```bash
cubemastercli template info --json <template_id>
```

> 如果模板创建失败，先用 `cubemastercli template delete <failed_template_id>` 清理失败模板，再重新创建。

---

## 5. 创建测试沙箱并验证新内核

```bash
TPL=<新datree模板ID>
RESP=$(curl --noproxy '*' -s -X POST http://127.0.0.1:3000/sandboxes \
  -H 'Authorization: Bearer e2b_000000' \
  -H 'Content-Type: application/json' \
  -d "{\"templateID\":\"$TPL\"}")
echo "$RESP"

SID=$(python3 -c 'import json,sys; print(json.loads(sys.argv[1])["sandboxID"])' "$RESP")
IP=$(CUBE_API_URL=http://127.0.0.1:3000 CUBE_API_KEY=e2b_000000 \
  cubemastercli info -s "$SID" | awk '$1=="SANDBOX_IP"{print $2}')
echo "SID=$SID IP=$IP"
```

通过 envd 在沙箱内执行验证：

```bash
TPL="$TPL" SID="$SID" IP="$IP" \
PYTHONPATH=/root/cube-workspace/CubeSandbox/sdk/python python3 - <<'PY'
import os
from cubesandbox import Sandbox, Config

cfg = Config(
    api_url="http://127.0.0.1:3000",
    api_key="e2b_000000",
    proxy_node_ip=os.environ["IP"],
    proxy_port=49983,
    timeout=60,
)
s = Sandbox(dict(sandboxID=os.environ["SID"], templateID=os.environ["TPL"]), cfg)
cmd = (
    "uname -r; "
    "cat /proc/version; "
    "findmnt -no FSTYPE,SOURCE,OPTIONS /; "
    "cat /sys/fs/cgroup/cgroup.controllers 2>&1 || true"
)
r = s.commands.run(cmd, user="root", cwd="/", timeout=60)
print("EXIT", r.exit_code)
print(r.stdout)
print(r.stderr)
PY
```

期望看到：

- `uname -r` 为 `6.6.0-cube.bm.guest.005`（以你设置的 `LOCALVERSION` 为准）。
- `/proc/version` 中包含 `Linux version 6.6.0-cube.bm.guest.005 ...`。
- 根挂载为 `overlay`（`overlay2`）。

验证后删除测试沙箱：

```bash
curl --noproxy '*' -s -o /dev/null -w 'DELETE %{http_code}\n' \
  -X DELETE "http://127.0.0.1:3000/sandboxes/$SID" \
  -H 'Authorization: Bearer e2b_000000'

sleep 2
curl --noproxy '*' -s http://127.0.0.1:3000/sandboxes
# 必须返回 []
```

---

## 6. 回滚方法

如果新内核启动异常，恢复备份：

```bash
BK=$(cat /root/kernel_guest_backup_path.txt)
ACTIVE=/usr/local/services/cubetoolbox/cube-kernel-scf
INV=/data/cubelet/root/component_versions/cube-kernel-scf

# 先确保无活跃沙箱
curl --noproxy '*' -s http://127.0.0.1:3000/sandboxes

# 恢复激活内核、version.json、version、release-manifest
cp -a "$BK/cube-kernel-scf/." "$ACTIVE/"
cp -a "$BK/release-manifest.json" /usr/local/services/cubetoolbox/release-manifest.json

# 恢复旧 inventory 目录内容
cp -a "$BK/component_versions-cube-kernel-scf/." "$INV/"
```

如回滚后节点上报版本未变：

```bash
sleep 5
python3 - <<'PY'
import json, urllib.request
for n in json.load(urllib.request.urlopen('http://localhost:3010/internal/v1/nodes')):
    print([v for v in n.get('Versions', []) if v.get('component') == 'kernel'])
PY
# 仍未更新且确认无活跃沙箱时：
# systemctl restart cube-sandbox-cubelet
```

旧模板本身绑定旧 kernel version，无需把新模板重命名回旧名字；若不用新模板，可用 `cubemastercli template delete <new_template_id>` 删除新建模板即可。

---

## 7. 常见错误与处理

| 现象 | 原因 | 处理 |
|---|---|---|
| `Boot vm failed: Kernel lacks PVH header` | 没开 `CONFIG_PVH=y` | 开启 `PVH=y` 重新编译，`readelf -n` 应看到 Xen `0x00000012` note |
| `expected:VsockServerReady, actual:VmShutdown` | `VSOCKETS` / `VIRTIO_VSOCKETS` 为模块或未开启 | 将 `VSOCKETS*`、`VIRTIO_VSOCKETS*` 设为 `=y` 重新编译 |
| 启动失败 / rootfs 挂载失败 | 必要 virtio/pmem/dax/ext4/overlay/9p/fuse 为 `=m` 或未开 | 按第 1.2 节全部设为 `y`，重新 `olddefconfig` 并检查 |
| cgroup 操作报 `EPERM` | `CGROUP_DMEM` 或 `XCU_SCHED_CFS` 未关闭 | `--disable CGROUP_DMEM --disable XCU_SCHED_CFS` |
| 版本号末尾多 `+` | `make olddefconfig` / `make` 时没带 `LOCALVERSION=` | 两条 `make` 命令都加 `LOCALVERSION=` |
| envd 注入报错 | 没传 `--envd-path` 或路径不存在 | 使用 `/data/.../bases/microsoft__mssql-jdbc-1838/usr/bin/envd`，版本 0.5.13 |
| aliases 冲突 / 失败模板残留 | 旧别名被占用或失败模板还在 | 使用新别名，或 `cubemastercli template delete <id>` 后重建 |
| 节点版本一直不更新 | Cubelet 未重新采集 | 确认无活跃沙箱后只重启 `cube-sandbox-cubelet` |

---

## 8. 本次已执行记录（2026-12-30）

- 当前激活内核：`6.6.0-cube.bm.guest.004`
- 内核 sha256：`99f3bf2b660a3230d97ed6695710e6e5dc5eaac0aa32fa844bcf5d1052c748ca`
- inventory key：`sha256-99f3bf2b660a`
- 旧内核 inventory 保留：`sha256-3ea4a05e2b74`
- 备份路径：`/root/kernel_guest_backup_20261230-095216`（记录在 `/root/kernel_guest_backup_path.txt`）
- 已创建的新模板：

| 用例 | 模板 ID | 别名 |
|---|---|---|
| datree | `tpl-2d5b18e3e1a9481996ec847b` | `single-x86-datree-044fe5f-k004` |
| konstraint | `tpl-fef7c85b381d4697a444e918` | `single-x86-konstraint-044fe5f-r2-k004` |
| urql | `tpl-97430e9b4db04decae5c1012` | `single-x86-urql-044fe5f-k004` |
| vuex-smart-module | `tpl-9fb3a8aa3b9e4d09b354d707` | `single-x86-vuex-smart-module-044fe5f-k004` |
| jdbc | `tpl-b3695fd12431474d93fa9dc0` | `java-mssql-offline-settings-1224-k004` |
| refine | `tpl-c9ea7ccee76a47b3a5ac98db` | `java-refine-offline-settings-1224-k004` |
