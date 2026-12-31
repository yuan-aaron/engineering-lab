# 修正后的完整 Guest Kernel 替换流程

建议以后统一使用下面这套步骤。

## ① 解压并校验安装包

```bash
cd /tmp

echo "943cb314ad063d8d9f803be82c6223bb7018aeac13b21a5e4d085c7e7716731d  cube-kernel-olk-6.6.0-cube.bm.guest.003-arm64.tar.gz" \
  | sha256sum -c

tar -xzf cube-kernel-olk-6.6.0-cube.bm.guest.003-arm64.tar.gz

cd cube-kernel-olk-6.6.0-cube.bm.guest.003-arm64
```

校验必须返回 `OK`，否则不要继续。

## ② 检查沙箱并备份原内核

```bash
curl --noproxy '*' -s http://127.0.0.1:3000/sandboxes
```

确认返回 `[]`，且没有正在进行的模板构建任务。

```bash
K=/usr/local/services/cubetoolbox/cube-kernel-scf
BK=/root/cube-kernel-scf-backup-$(date +%Y%m%d-%H%M%S)

cp -a "$K" "$BK"

echo "Backup: $BK"
```

## ③ 替换激活目录中的内核

```bash
install -o 1001 -g 1001 -m 0644 \
  cube-kernel-scf/vmlinux-bm "$K/vmlinux-bm"

install -o 1001 -g 1001 -m 0644 \
  cube-kernel-scf/version "$K/version"

install -o 1001 -g 1001 -m 0644 \
  cube-kernel-scf/version.json "$K/version.json"

ln -sfn vmlinux-bm "$K/vmlinux"
```

## ④ 创建完整的 Inventory

直接根据内核文件计算版本号，不再手动写死 SHA256。

```bash
SHA=$(sha256sum "$K/vmlinux-bm" | awk '{print $1}')
VER="sha256-${SHA:0:12}"

D="/data/cubelet/root/component_versions/cube-kernel-scf/$VER"

mkdir -p "$D"

cp -a "$K/vmlinux-bm" "$D/"
cp -a "$K/version" "$D/"
cp -a "$K/version.json" "$D/"

ln -sfn vmlinux-bm "$D/vmlinux"

printf 'bm\n' > "$D/variant"

chown -R 1001:1001 "$D"

ls -lh "$D"
sha256sum "$D/vmlinux-bm"
```

## ⑤ 检查节点上报

```bash
python3 - <<'PY'
import json, urllib.request

for n in json.load(urllib.request.urlopen(
    'http://localhost:3010/internal/v1/nodes'
)):
    for v in n.get('Versions', []):
        if v.get('component') == 'kernel':
            print(v)
PY
```

如果没有更新，再考虑重启 Cubelet。

## ⑥ 创建新模板及 Sandbox 验证

```bash
export CUBE_TEMPLATE_ID=tpl-xxxxxxxx

python3 - <<'PY'
import os
from cubesandbox import Sandbox

with Sandbox.create(
    template=os.environ["CUBE_TEMPLATE_ID"],
    timeout=60
) as sb:
    print("Sandbox ID:", sb.sandbox_id)
    result = sb.commands.run(
        "uname -a; cat /proc/version; cat /proc/cmdline"
    )
    print(result.stdout)
PY
```
