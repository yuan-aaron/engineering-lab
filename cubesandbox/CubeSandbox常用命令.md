# CubeSandbox 常用命令

日常运维和测试常用命令汇总，按使用场景分组。

## 使用约定

- 命令中的 `tpl-xxxxxxxx` 等占位符需替换为实际值；模板 ID 统一通过 `CUBE_TEMPLATE_ID` 传入。
- 不同版本的 CLI 子命令可能略有差异，可通过 `--help` 确认。
- 破坏性操作会单独标注警告，执行前确认当前环境。

## 服务

### 查看 CubeSandbox 服务状态

```bash
systemctl list-units 'cube-sandbox-*' --all --no-pager
```

## 模板

### 查看模板信息

```bash
export CUBE_TEMPLATE_ID=tpl-xxxxxxxx
cubemastercli tpl info --template-id "$CUBE_TEMPLATE_ID"
```

### 验证模板内核

创建临时沙箱并查看内核版本、启动参数，用于确认模板绑定的 guest 内核。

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

## 沙箱

### 清理沙箱

> 警告：会强制删除当前可管理范围内的全部沙箱，执行前确认没有需要保留的沙箱。

```bash
cubecli unsafe rm -a -f
```

## 维护约定

- 新增命令按场景归入对应小节，标题使用动词短语。
- 命令块保持可直接复制，变量统一使用 `CUBE_*` 环境变量或明确占位符。
- 有风险或依赖前提的命令，在代码块前补充说明或警告。
