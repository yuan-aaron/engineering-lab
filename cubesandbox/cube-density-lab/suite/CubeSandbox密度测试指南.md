# CubeSandbox密度测试指南

## 概述

本文以鲲鹏950服务器为例，介绍基于真实Agent操作轨迹对CubeSandbox进行不同超分比批量沙箱回放的密度测试方法，包括环境准备、envd镜像制作、模板创建、测试执行和结果查看。

> [!NOTE] 说明<br>
> 本文测试模式为exec_ephemeral，单沙箱规格为2vCPU/4GiB。文中命令的路径、IP和仓库地址以实际部署为准。

## 测试目的

- 验证单机在不同超分比下运行大量Sandbox的能力。
- 评估单命令平均时延、P95/P99时延、命令超时和执行错误情况。
- 结合宿主机CPU、内存等资源指标，定位高密度场景的性能瓶颈。
- 在**镜像、轨迹、沙箱规格、网络和测试配置一致**的前提下，比较不同平台或内核优化前后的性能。

## 操作系统与软件要求

下表列出本测试环境的操作系统、内核及软件配置。内核版本应根据测试方案确定，对比不同内核时需记录完整版本号，并保持其他测试条件一致。

**表 1**  操作系统与软件要求

| 组件 | 版本或配置说明 | 获取方式 |
|---|---|---|
| 操作系统 | 本测试节点使用openEuler 24.03 LTS-SP3，架构为AArch64 | 按目标平台准备对应架构的操作系统镜像 |
| 宿主机内核 | 由 kernel_sandbox_base + PR2 + PR3 编译 | [kernel_sandbox_base仓库](https://gitcode.com/juneuu/kernel_sandbox_base)、[PR2](https://gitcode.com/juneuu/kernel_sandbox_base/pull/2)、[PR3](https://gitcode.com/juneuu/kernel_sandbox_base/pull/3)，按测试方案准备对应内核安装包 |
| Guest | 由 kernel_sandbox_base + PR2 + PR3 编译 | [kernel_sandbox_base仓库](https://gitcode.com/juneuu/kernel_sandbox_base)、[PR2](https://gitcode.com/juneuu/kernel_sandbox_base/pull/2)、[PR3](https://gitcode.com/juneuu/kernel_sandbox_base/pull/3)，按测试方案准备对应内核安装包 |
| Docker | 本测试节点使用27.5.1，用于镜像构建、探活及推送 | 按操作系统安装Docker Engine |
| Python | 驱动要求3.10及以上，本测试环境使用3.11.6 | 按操作系统安装Python及虚拟环境组件 |
| CubeSandbox | 使用BoostKit仓库`v0.7.1`分支；本测试节点主要组件对应源码提交`51f48102082f9c153c113786a124d0547a8cceaa`的构建产物，构建时存在工作区修改 | [BoostKit CubeSandbox仓库](https://gitcode.com/boostkit/CubeSandbox) |
| agent_vm_bench | 本地核对版本为`main`分支，提交`b8f5ee98852c36874455327903d5b28d0ce60a9f`（2026年11月10日），工作区无未提交修改 | [agent_vm_bench仓库](https://github.com/JackWeiw/agent_vm_bench) |
| CubeSandbox SDK与httpx | 已核对的测试虚拟环境分别使用0.7.3和0.28.1 | 通过Python虚拟环境安装并记录依赖版本 |
| Registry | 本测试节点使用`registry:2.8.3`，存储envd适配镜像 | 启动方法请参见[环境准备](#环境准备) |

## 前期准备

### 环境准备

1. 部署CubeSandbox。

    按照CubeSandbox部署文档安装并启动平台，确保CubeAPI、CubeMaster、Cubelet、Registry等实际使用的组件正常运行。部署方法请参见[CubeSandbox部署指南](https://gitcode.com/boostkit/cloud-native/blob/br_26.2.RC1_devel/docs/zh/cubesandbox_deployment_user_guide.md)。

    检查平台服务及资源。

    ```shell
    systemctl list-units 'cube-sandbox-*' --all --no-pager
    cubecli --help
    uname -m && uname -r
    nproc && free -h && df -h
    ```

2. 获取并安装agent_vm_bench。

    使用Python虚拟环境隔离依赖。将`LAB_ROOT`设为`suite/`所在的父目录。直接使用本仓库时，取`cubesandbox/cube-density-lab`的绝对路径。以下统一以`/home/cube-density-lab`为路径示例，完整的agent_vm_bench仓库应放在`$LAB_ROOT/agent_vm_bench`。

    ```shell
    export LAB_ROOT=/home/cube-density-lab
    cd "$LAB_ROOT"
    python3 --version
    python3 -m venv .venv
    source .venv/bin/activate
    python -m pip install --upgrade pip
    python -m pip install -e './agent_vm_bench[cubesandbox]'

    # 检查命令是否安装成功
    oversub-bench --help
    python -m pip show cubesandbox httpx
    ```

3. 获取轨迹与镜像。

    本文测试使用54个原始镜像，因此后续命令使用[manifest-54.csv](manifest-54.csv)。如需选择其他案例的镜像，请查看完整镜像清单[manifest.csv](verified-384/manifest.csv)。

    使用`$LAB_ROOT/suite/manifest-54.csv`和`$LAB_ROOT/suite/verified-384/replays/`中的轨迹文件。清单中的案例与[本轮ARM64轨迹映射](trajectory-templates-arm64-54-pvon-mvnfix-3fbaa1a9462f.json)一致，已排除`hipparchus-math__hipparchus-266.replay.json`。回放时，Benchmark根据模板映射从轨迹目录中选出对应案例。

    轨迹文件名与`manifest-54.csv`的`replay_file`列对应。轨迹和镜像的版本、案例数量应保持一致。后续推送到本地Registry的是用于创建模板的含envd镜像。

    1. 单个镜像拉取示例。

        以`alangpierce__sucrase-800.replay.json`为例。ARM64使用`--platform linux/arm64`和`image_arm64`列中的地址。

        ```shell
        docker pull --platform linux/arm64 \
          swr.cn-north-4.myhuaweicloud.com/kunpeng-ai/swerebench-arm64-alangpierce-sucrase:800-328cc66
        ```

        拉取同一案例的x86镜像时，将`--platform`改为`linux/amd64`，并使用`image_x86`列中的地址。

        ```shell
        docker pull --platform linux/amd64 \
          swr.cn-north-4.myhuaweicloud.com/kunpeng-ai/swerebench-x86-alangpierce-sucrase:800-328cc66
        ```

    2. 批量拉取本轮的54个ARM64原始镜像。

        在测试根目录运行`suite/`中的`build_template.py`。

        ```shell
        cd "$LAB_ROOT"
        python3 suite/build_template.py --provider cubesandbox \
          --manifest suite/manifest-54.csv --arch arm64 --phase pull
        ```

        批量拉取x86镜像时，将`--arch arm64`改为`--arch x86`。脚本会读取`image_x86`列，并使用`linux/amd64`平台参数拉取。

4. 检查平台与测试目录。

    ```shell
    cd $LAB_ROOT
    ls agent_vm_bench/config/common/
    ls agent_vm_bench/config/oversub/
    ls -ld suite/manifest-54.csv suite/verified-384/replays/ suite/build_template.py
    ```

5. 启动并检查本地Registry。

    已有可用Registry时可跳过创建，直接检查服务。以下参照[Registry部署说明](https://distribution.github.io/distribution/about/deploying/)，使用Docker启动本地Registry，将宿主机5500端口映射到容器5000端口，并将镜像数据持久化到`$LAB_ROOT/registry`。

    ```shell
    mkdir -p "$LAB_ROOT/registry"
    docker run -d \
      --name cube-density-registry \
      --restart unless-stopped \
      -p 127.0.0.1:5500:5000 \
      -v "$LAB_ROOT/registry:/var/lib/registry" \
      registry:2.8.3
    ```

    示例采用当前测试节点使用的`registry:2.8.3`。

    若此前已创建同名容器且当前处于停止状态，使用`docker start cube-density-registry`启动，无需重复创建。

    检查Registry接口及仓库列表。

    ```shell
    curl -fsS http://127.0.0.1:5500/v2/
    curl -fsS 'http://127.0.0.1:5500/v2/_catalog?n=1000' | python3 -m json.tool
    ```

    `/v2/`接口正常时返回`{}`；新建仓库的镜像列表可以为空。示例仅监听本机回环地址，适用于单机测试；跨节点部署时，应按实际部署配置可达的监听地址，并同步修改后续镜像引用和Registry访问配置。

## 创建沙箱模板

### 制作envd镜像

先选择一个案例检查镜像、推送到本地Registry并验证单沙箱回放，再处理完整测试集合。

1. 检查已有镜像是否包含envd。

    将`IMAGE`设为本地待检查的镜像地址和标签，例如通过`docker load`导入后的镜像引用。命令输出版本号时，表示镜像中的`/usr/bin/envd`可执行。

    ```shell
    IMAGE='<镜像地址:标签>'
    docker run --rm --entrypoint /usr/bin/envd "$IMAGE" -version
    ```

    如果已有envd和`/testbed`，且镜像启动后`49983`端口的`/health`返回HTTP 204，设置以下公共参数后可直接进入第3步。第3步的`smoke`阶段会检查探活和工作目录。

    后续命令在同一个Bash终端中执行。以下以ARM64为例，Registry、CubeMaster地址、镜像版本后缀及案例ID需按实际环境修改。调整镜像或沙箱规格时，应使用新的构建目录，避免复用旧模板任务。

    ```shell
    cd "$LAB_ROOT"
    source .venv/bin/activate

    INSTANCE=alangpierce__sucrase-800
    BUILD_ARGS=(
      --provider cubesandbox
      --arch arm64
      --manifest suite/manifest-54.csv
      --langs go,ts,java
      --max-wall 2100
      --registry 127.0.0.1:5500 --registry-http
      --envd-image ghcr.io/tencentcloud/cubesandbox-base:2026.16
      --image-suffix cube-envd-2026.16-testbed
      --cube-url http://127.0.0.1:8089
      --cpu 2000 --memory 4096
      --writable-layer-size 10G
      --build-dir "$LAB_ROOT/build/envd-2026.16-testbed"
      --template-timeout 3600 --jobs 1 --verbose
    )

    python suite/build_template.py "${BUILD_ARGS[@]}" \
      --instance "$INSTANCE" --list
    ```

    `--arch arm64`适用于ARM64平台；若目标平台为x86，将其改为`--arch x86`。脚本会分别读取`manifest-54.csv`中的`image_arm64`或`image_x86`列，需提前准备对应架构的原始镜像。

    `--cube-url`为CubeMaster地址，应与回放配置中的CubeAPI地址区分。目标Registry需可被构建节点及平台拉取镜像的组件访问；仅使用HTTP Registry时添加`--registry-http`，该参数不会修改Docker或平台的Registry信任配置。

2. 制作envd镜像。

    需要注入envd时，确认本地原始镜像的标签和架构与清单一致。构建还需能获取`--envd-image`指定的基础镜像并访问原始镜像使用的apt软件源。先预览构建命令，核对原始镜像、架构和构建后的标签。

    ```shell
    python suite/build_template.py "${BUILD_ARGS[@]}" \
      --instance "$INSTANCE" \
      --phase build \
      --dry-run
    ```

    确认预览后执行构建。脚本会复制envd和入口脚本、安装运行所需工具，并准备`/testbed`。

    ```shell
    python suite/build_template.py "${BUILD_ARGS[@]}" \
      --instance "$INSTANCE" \
      --phase build
    ```

    若原始镜像尚未导入或拉取，将构建命令改为`--phase pull,build`。批量制作时，可重复传入`--instance`指定需要制作的案例。全部案例都需要制作时，去掉`--instance "$INSTANCE"`。

3. 探活并推送到本地Registry。

    第2步构建的镜像已带有目标标签。复用本地镜像时，先预览推送命令，核对其中的目标标签。若本地镜像使用其他标签，用`docker tag "$IMAGE" '<目标镜像地址:标签>'`补上预览中的标签。

    ```shell
    python suite/build_template.py "${BUILD_ARGS[@]}" \
      --instance "$INSTANCE" \
      --phase push --dry-run
    ```

    启动临时容器探活，通过后推送到`--registry`指定的本地Registry。

    ```shell
    python suite/build_template.py "${BUILD_ARGS[@]}" \
      --instance "$INSTANCE" \
      --phase smoke,push
    ```

    已探活的镜像可用`--phase push`直接推送。已探活且已按目标标签推送的镜像可进入模板创建。全部镜像准备好后，去掉`--instance "$INSTANCE"`即可批量推送。ARM64和x86按上述清单及筛选参数均会选中54个案例。

### 创建单个模板

将包含envd的镜像转换为CubeSandbox Template，沙箱规格如下。

**表 2**  沙箱规格

| 配置项 | 规格 |
|---|---|
| vCPU | **2vCPU**（2000 millicores） |
| 内存 | **4GiB**（4096MiB） |
| 可写层 | 10GiB |
| 镜像架构 | 与目标宿主机一致（ARM64/X86） |

1. 沿用前一步的公共参数，创建所选案例的模板。

    ```shell
    python suite/build_template.py "${BUILD_ARGS[@]}" \
      --instance "$INSTANCE" \
      --phase cube \
      --json-out "$LAB_ROOT/one-template.json"
    ```

    `cube`阶段使用已推送的envd镜像创建模板。镜像引用带Tag时，脚本将该Tag直接提交给CubeMaster，由CubeMaster从Registry拉取镜像。若旧构建目录已记录按Digest提交的任务，改用Tag创建模板时需指定新的`--build-dir`。

2. 确认模板状态及映射文件。

    ```shell
    python -m json.tool "$LAB_ROOT/one-template.json"
    ```

    脚本确认任务和模板均为READY后，才会将真实Template ID写入映射文件。应同时核对模板实际使用的镜像Tag/Digest、架构、CPU和内存规格。映射文件应仅包含所选案例的轨迹文件名及其Template ID。

### 单沙箱回放验证

使用单个模板完成一条轨迹回放，确认镜像及模板满足测试要求后，再批量创建模板。

1. 根据[修改配置文件](#修改配置文件)准备单轨迹回放配置，另存为`$LAB_ROOT/agent_vm_bench/config/common/replay-precheck-cubesandbox.yaml`。将`replay.template_manifest`设为`one-template.json`的实际绝对路径，`sandbox.total_count`、`replay.running_concurrency`、`test.round_size`和`test.round_count`均设为1，`test.benchmark_mode`设为`round_robin`，`replay.mode`设为`exec_ephemeral`，工作目录设为`/testbed`。
2. 执行单轨迹回放，`test.duration`应足够覆盖完整轨迹，不能将提前截断的回放视为验证通过。

    ```shell
    bench-core --provider cubesandbox \
      --config "$LAB_ROOT/agent_vm_bench/config/common/replay-precheck-cubesandbox.yaml" \
      --vm-monitor false
    ```

3. 核对命令执行数、返回码、超时和异常。轨迹本身可能包含预期的非零返回码，应结合对应基线判断；若缺少依赖，请参见[镜像缺少依赖](#镜像缺少依赖)，根据测试目的决定是否修复。
4. 确认Sandbox可正常销毁，且没有本次验证遗留的资源。

### 批量创建模板

单沙箱回放验证通过后，为本轮选中的全部案例创建模板并生成完整映射。

1. 核对完整测试集合。

    ```shell
    python suite/build_template.py "${BUILD_ARGS[@]}" --list
    ```

    不指定`--instance`时，脚本按`--arch`、`--langs`和`--max-wall`筛选清单。核对实际案例数量，并按[制作envd镜像](#制作envd镜像)确认每个案例的镜像都已按目标标签推送到本地Registry。

2. 批量创建模板。

    ```shell
    python suite/build_template.py "${BUILD_ARGS[@]}" \
      --phase cube \
      --json-out "$LAB_ROOT/trajectory-templates-arm64.json"
    ```

    此命令会处理完整筛选集合，包括已验证的单个案例。模板阶段会根据构建目录中的任务记录查询已有任务。若镜像、目标环境或规格发生变化，需更换构建目录及镜像版本后缀。

3. 检查模板和完整映射。

    脚本会将成功创建且状态为READY的模板汇总到同一个JSON文件，无需手工合并单案例文件。若有案例失败，文件中可能仅包含部分成功结果，应补齐后再进行正式测试。

    本轮使用的映射文件为`$LAB_ROOT/trajectory-templates-arm64.json`。确认其中的54个轨迹文件名与`suite/manifest-54.csv`的`replay_file`列一致。

    - 核对映射非空、覆盖全部所选轨迹，且Template ID格式正确、无重复。
    - 检查各模板的READY状态、镜像Tag/Digest、架构和资源规格，保存“轨迹/Template ID/镜像Tag/Digest”对照记录。
    - 原始镜像和依赖修复镜像应分别生成映射文件，并在回放配置中选择本轮对应的映射。

    映射文件结构示例如下，示例ID不可直接用于测试。

    ```json
    {
      "<轨迹文件名1>": "tpl-<真实模板ID1>",
      "<轨迹文件名2>": "tpl-<真实模板ID2>"
    }
    ```

## 执行密度测试

### 超分比说明

本测试以宿主机内存容量和单沙箱配置内存计算基准沙箱数，再按超分倍数增加沙箱槽位数。本文将“宿主机内存容量∶沙箱配置内存总量”记为`1:k`，其中`k`为超分倍数，对应扫描配置`ratios`中的取值。

计算方式如下。

```text
基准沙箱数N = 宿主机内存容量 / 单沙箱配置内存（向下取整）
超分倍数k下的沙箱槽位数 = N × k
沙箱配置内存总量 = N × k × 单沙箱配置内存
```

以下按标称内存**1536GiB（1.5TiB）**、单沙箱配置内存**4GiB**举例，计划基准为`N=384`，`1:1`对应384个沙箱槽位。标称容量与操作系统报告的`MemTotal`可能不同；若按操作系统可见容量计算，应以实际值向下取整，并同步调整后续的`running_concurrency`。跨平台对比时需统一基准口径。

**表 3**  内存配置超分比与沙箱槽位数

| 内存配置超分比 | 超分倍数k | 沙箱槽位数 | 沙箱配置内存总量 |
|---|---:|---:|---:|
| 1:1 | 1 | 384 | 1.5TiB |
| 1:2 | 2 | 768 | 3TiB |
| 1:3 | 3 | 1152 | 4.5TiB |
| 1:4 | 4 | 1536 | 6TiB |
| 1:5 | 5 | 1920 | 7.5TiB |
| 1:6 | 6 | 2304 | 9TiB |
| 1:7 | 7 | 2688 | 10.5TiB |
| 1:8 | 8 | 3072 | 12TiB |
| 1:9 | 9 | 3456 | 13.5TiB |
| 1:10 | 10 | 3840 | 15TiB |

扫描时，驱动将每轮的`sandbox.total_count`设为`N × k`。在`exec_ephemeral`模式下，`running_concurrency`是扫描基准，不是同时运行沙箱数的硬上限。`multiplier`决定每个槽位的回放次数，例如`N=384`、`k=3`、`multiplier=2`时计划回放2304次。实际同时存活的沙箱数及内存占用应结合监控确认。

表中内存为配置值总量，不代表实际内存占用；本轮使用的54个案例也不是沙箱数量上限。

### 修改配置文件

配置回放参数和超分比扫描参数，用于执行exec_ephemeral模式的密度测试。

1. 复制回放配置文件，并修改CubeSandbox连接信息、轨迹路径和监控参数。

    ```shell
    cp $LAB_ROOT/agent_vm_bench/config/common/replay-ephemeral.yaml \
       $LAB_ROOT/agent_vm_bench/config/common/replay-ephemeral-cubesandbox.yaml
    ```

    `replay-ephemeral-cubesandbox.yaml`的部分配置示例如下。

    ```yaml
    workflow_type: replay
    cubesandbox:
      timeout: 86400  # 沙箱空闲TTL，单位秒，不是整轮测试时长
      sandbox_ids_file: "sandboxs_replay_cube.txt"
      allow_internet_access: false  # 禁用沙箱外网访问，使用前需确认参数支持情况
      env:
        CUBE_API_URL: "http://127.0.0.1:3000"
        CUBE_API_KEY: ""
        CUBE_SANDBOX_DOMAIN: "cube.app"

    sandbox:
      total_count: 384  # 1:1超分比下的基准沙箱数
      detect_existing: false
      create_only: false

    # exec_ephemeral不使用批量预创建，此配置保留但不控制每轮创建节奏
    create_batch:
      size: 5
      interval: 1

    task_batch:
      size: 5
      interval: 1

    replay:
      # 轨迹目录，填写实际绝对路径
      trajectory_dir: "/home/cube-density-lab/suite/verified-384/replays"
      trajectory_glob: "*.replay.json"

      # 本轮测试实际使用54个轨迹，已排除hipparchus-math__hipparchus-266.replay.json
      template_manifest: "/home/cube-density-lab/trajectory-templates-arm64.json"

      # 指定轨迹命令的执行目录
      workdir: "/testbed"
      mode: exec_ephemeral
      action_timeout: 300  # 单条命令超时，单位秒
      delay_scale: 1.0  # 保留轨迹中的原始思考延迟
      launch_interval_sec: 0.0  # 每次创建的启动间隔，单位秒；0表示不额外限速
      # 配置包管理工具的离线选项，减少联网等待
      env:
        NPM_CONFIG_OFFLINE: "true"
        NPM_CONFIG_PREFER_OFFLINE: "true"
        NPM_CONFIG_UPDATE_NOTIFIER: "false"
        NPM_CONFIG_FETCH_RETRIES: "0"
        COREPACK_ENABLE_NETWORK: "0"
        YARN_ENABLE_NETWORK: "false"

    monitor:
      enabled: true
      vmm: auto
      interval: 2
      capture: auto
      numa: all
      # 填写CubeSandbox数据盘对应的物理盘名称
      # 使用"all"自动发现全部物理盘，或用逗号分隔多个盘名，如sda,nvme0n1
      disks: nvme0n1
    ```

    > [!NOTE] 说明<br>
    > 示例中的连接信息、轨迹目录、映射文件和磁盘名称需按实际环境修改。YAML中的`/home/cube-density-lab`需统一替换为`LAB_ROOT`所指目录的实际绝对路径，不要直接写`$LAB_ROOT`并假定加载器会展开。

    本轮采用`allow_internet_access: false`和示例中的包管理工具离线配置。确认当前Benchmark版本支持将`allow_internet_access`传给SDK，并通过[单沙箱回放](#单沙箱回放验证)验证外网访问限制和回放命令的执行情况。

2. 复制超分比扫描配置文件，并设置基准沙箱数、测试超分比和测试模式。

    ```shell
    cp $LAB_ROOT/agent_vm_bench/config/oversub/exec-ephemeral-1to3.yaml \
       $LAB_ROOT/agent_vm_bench/config/oversub/exec-ephemeral-cubesandbox.yaml
    ```

    `exec-ephemeral-cubesandbox.yaml`的部分配置示例如下。

    ```yaml
    base_config: /home/cube-density-lab/agent_vm_bench/config/common/replay-ephemeral-cubesandbox.yaml
    provider: cubesandbox
    running_concurrency: 384  # 1:1超分比下的基准沙箱数，按宿主机内存/单沙箱配置内存计算
    ratios: [1, 2, 3]  # 分别对应1:1、1:2、1:3超分比
    modes: [exec_ephemeral]
    multiplier: 2  # 每个槽位回放2次，每轮计划回放次数为N × k × 2
    repeats: 1  # 每个超分比重复1轮
    shards: auto  # 当前驱动按超分倍数自动分片

    test_duration: 7200  # 每轮测试的时间上限，单位秒
    ```

    将`base_config`替换为步骤1中回放配置文件的实际绝对路径，并根据宿主机内存和测试计划调整`running_concurrency`及`ratios`。`multiplier`决定每个槽位的回放次数，`repeats`决定每个超分比的测试轮数；`test_duration`为单轮时间上限，需确认所有计划轨迹能在该时限内完成。

### 测试前环境配置

启动本轮密度测试前，先配置并验证以下三项。修改宿主机和服务配置需要root权限，已达到测试要求的配置可直接验证。

1. 配置宿主机临时端口范围。以下为本轮测试的配置示例。

    ```shell
    cat > /etc/sysctl.d/99-oversub-ports.conf <<'EOF'
    net.ipv4.ip_local_port_range = 10000 65535
    EOF

    sysctl -p /etc/sysctl.d/99-oversub-ports.conf
    sysctl net.ipv4.ip_local_port_range
    ```

2. 配置并验证CubeAPI服务的文件描述符上限。

    ```shell
    mkdir -p /etc/systemd/system/cube-sandbox-cube-api.service.d

    cat > /etc/systemd/system/cube-sandbox-cube-api.service.d/override.conf <<'EOF'
    [Service]
    LimitNOFILE=65536
    EOF

    systemctl daemon-reload
    systemctl restart cube-sandbox-cube-api.service
    systemctl show cube-sandbox-cube-api.service -p LimitNOFILE
    ```

3. 核对Cubelet配额。根据本轮测试的最大超分比和单沙箱规格，确认`mcpu_limit`、`mem_limit`和`mvm_limit`可容纳计划分配的总量。

    ```shell
    vim /usr/local/services/cubetoolbox/Cubelet/dynamicconf/conf.yaml
    ```

    历史环境参考值如下。

    ```yaml
    host:
      scheduler_label: "default-cluster"
      quota:
        mcpu_limit: 7708000
        mem_limit: "15Ti"
        mvm_limit: 5000
    ```

    修改`conf.yaml`后重启Cubelet。待节点重新注册后，查询`QuotaMem`确认内存配额已生效。以下查询适用于单节点环境。

    ```shell
    systemctl restart cube-sandbox-cubelet
    ```

    ```shell
    curl -s http://127.0.0.1:3010/internal/v1/nodes | python3 -c \
      "import json,sys; print(json.load(sys.stdin)[0]['QuotaMem'])"
    ```

### 执行测试

完成[测试前环境配置](#测试前环境配置)后，按配置的超分比执行密度测试。

1. 进入agent_vm_bench目录，激活虚拟环境，并设置当前终端的文件描述符数量上限。

    ```shell
    cd $LAB_ROOT/agent_vm_bench
    source $LAB_ROOT/.venv/bin/activate
    ulimit -n 1048576
    ```

    若`ulimit`设置失败，应检查当前用户的硬限制，确认文件描述符数量满足测试要求后再继续。

2. 以root权限关闭宿主机Swap，清除当前终端的代理环境变量，并指定CubeSandbox代理节点。示例IP和端口需替换为实际值。

    ```shell
    swapoff -a
    swapon --show

    unset http_proxy https_proxy all_proxy
    unset HTTP_PROXY HTTPS_PROXY ALL_PROXY
    unset no_proxy NO_PROXY

    # 以实际宿主机IP为准
    export CUBE_PROXY_NODE_IP=192.168.20.31
    # 代理HTTP端口使用默认80，无需额外设置CUBE_PROXY_PORT_HTTP
    ```

    `swapoff -a`作用于宿主机，`swapon --show`无输出表示当前没有启用的Swap。SDK使用`CUBE_PROXY_NODE_IP`直接连接代理节点，绕过代理域名解析。代理使用80端口时，可执行`unset CUBE_PROXY_PORT_HTTP`恢复默认值。代理监听其他端口时，将`CUBE_PROXY_PORT_HTTP`设为实际端口。

3. 启动测试。

    ```shell
    oversub-bench \
      --provider cubesandbox \
      --sweep-config config/oversub/exec-ephemeral-cubesandbox.yaml
    ```

    高密度场景建议从低超分比开始逐级测试，并观察CPU、内存、RunQ、Sandbox数量及错误率。若节点持续异常，应先定位原因，再决定是否提高超分比。

4. 查看测试结果。

    默认测试结果目录为`$LAB_ROOT/agent_vm_bench/results/oversub`，实际路径需根据部署用户和工作目录调整。在该目录下找到本轮测试结果，检查各分片目录中的`driver.log`是否出现`ERROR`；如有错误，应结合上下文定位原因。测试数据请查看`replay_ephemeral_bench_obs.xlsx`。

    以下为测试结果目录结构示例，以`ratio-01`为例展示。批次名称、超分比、重复轮次及分片数量以本轮输出为准。

    ```text
    /home/cube-density-lab/agent_vm_bench/results/oversub/
    └── oversub-N384-20261117-190758/
        └── exec_ephemeral/
            └── ratio-01/
                └── repeat-00/
                    ├── merged/
                    │   ├── replay_ephemeral_bench_gantt.png
                    │   ├── replay_ephemeral_bench_lifecycle_series.jsonl
                    │   ├── replay_ephemeral_bench_obs.xlsx
                    │   ├── replay_ephemeral_bench_run_summary.json
                    │   └── trajectories/
                    ├── shard-00/
                    │   ├── driver.log
                    │   ├── replay_ephemeral_bench_20261117-190759/
                    │   └── shard.yaml
                    ├── trial.yaml
                    └── vm_monitor/
    ```

    除检查`ERROR`外，还应检查批次根目录的`trial-summary.csv`中各轮`valid`、完成数和失败数，并结合`merged/replay_ephemeral_bench_run_summary.json`核对命令超时及执行异常。日志中没有`ERROR`不能单独证明测试完成且有效。

    `merged`为合并结果目录，测试数据位于`merged/replay_ephemeral_bench_obs.xlsx`；`vm_monitor`为监控数据目录。示例仅展示`shard-00`分片，其日志位于`repeat-00/shard-00/driver.log`；若本轮生成多个分片，应检查各分片日志。

### 清理测试资源

测试结束后检查是否存在遗留Sandbox。仅在确认测试任务已经结束、目标节点没有需要保留的其他沙箱时，执行以下命令。

```shell
# 危险操作：将强制删除当前可管理范围内的全部Sandbox
cubecli unsafe rm -a -f
```

> [!WARNING] 警告<br>
> 该命令可能清理非本轮创建的沙箱。共享测试环境中应优先按本次测试记录的Sandbox ID定向清理，不要直接执行全量删除。清理后确认沙箱数量、进程、资源占用回到合理水平。

## 故障排除

### 代理域名解析延迟

**问题现象**

轨迹回放时，部分exec调用额外耗时约2s或4s，连续执行的调用则较快。本次排查中，`strace`显示额外耗时集中在`cube.app`子域名的DNS AAAA查询等待阶段。

**原因分析**

历史排查中，DNS请求经dnsmasq转发到CoreDNS。CoreDNS仅为`cube.app`及其子域名配置了A记录模板，AAAA查询被转发到上游DNS服务器`114.114.114.114`；当时上游不可达，等待后返回SERVFAIL。2026年11月30日复核时，仍存在域名解析延迟或失败，具体耗时和返回状态应以当次查询为准。

在历史排查使用的SDK及httpx配置下，连接空闲约5s后过期；下次请求新建连接时触发域名解析，从而引入AAAA查询等待。连续请求复用TCP连接时，不触发新的DNS查询。

**解决方案**

核对代理节点的实际IP和HTTP端口，并按[执行测试](#执行测试)中的步骤在当前终端设置代理节点。SDK通过`IPOverrideTransport`直接连接该IP。

### 临时端口不足

**问题现象**

高并发网络连接时报错`cannot assign requested address`。

**原因分析**

本机临时端口范围不足，也应排查源IP、连接数与TIME_WAIT状态。

**解决方案**

按[测试前环境配置](#测试前环境配置)核对临时端口范围。若仍出现错误，继续检查出站连接使用的源IP、并发连接数和`TIME_WAIT`连接数。

### 文件句柄不足

**问题现象**

执行过程中出现`EMFILE`错误。

**原因分析**

`EMFILE`通常表示单个进程打开的文件描述符数量触及限制。除检查当前Shell的`ulimit -n`，还应检查CubeAPI服务的实际限制。

**解决方案**

按[执行测试](#执行测试)核对运行测试的Shell上限，并按[测试前环境配置](#测试前环境配置)验证CubeAPI服务的`LimitNOFILE`。

### 资源配额不足

**问题现象**

出现`no more resource`错误。

**原因分析**

资源不足或配额受限，通常涉及磁盘空间、Template/Sandbox状态或Cubelet配额配置。

**解决方案**

依次排查以下内容。

1. 磁盘空间与inode：执行`df -h`、`df -i`，以及检查镜像、快照、日志占用。
2. Template/Sandbox状态：Template是否READY，是否有大量遗留沙箱占用资源。
3. 按[测试前环境配置](#测试前环境配置)核对Cubelet配额，确认计划的配置总量在配额之内。

### 沙箱创建失败

**问题现象**

测试过程中出现`gateway-502`或`create failed`错误。

**原因分析**

需检查模板状态及是否存在遗留沙箱，结合平台日志定位具体原因。

**解决方案**

1. 检查是否存在测试遗留沙箱，确认无需保留后，参见[清理测试资源](#清理测试资源)进行清理。
2. 检查平台日志及对应模板状态，必要时尝试重新创建模板。使用`build_template.py`重新创建时应指定新的`--build-dir`；原构建目录会继续查询已记录的任务，不会自动重新提交失败任务。确认新模板为READY后，更新轨迹映射文件中的Template ID。
3. 使用新模板进行单沙箱回放验证，确认创建和回放正常后再重新执行测试。若仍然失败，应结合平台日志继续排查。

### 沙箱命令访问外网

**问题现象**

在可访问外网的环境中，镜像内的npm、npx、Maven等命令可能在轨迹回放期间访问外网，使测试受到外部网络和远端仓库状态的影响。

**原因分析**

编译或测试命令可能触发依赖下载、版本检查等联网操作。是否允许沙箱访问外网，应根据测试目的确定。

**解决方案**

按[修改配置文件](#修改配置文件)核对沙箱外网访问限制和包管理工具的离线选项。若断网后出现依赖错误，参见[镜像缺少依赖](#镜像缺少依赖)。

### 镜像缺少依赖

**问题现象**

轨迹回放过程中，部分镜像因缺少依赖导致编译或测试命令执行失败。

**原因分析**

不同镜像的依赖完整性可能存在差异，需以实际使用的镜像为准。轨迹的主要负载来自编译和测试命令，缺少依赖可能使这些命令提前失败，导致实际回放负载减小，影响密度测试结果。

**解决方案**

1. 结合回放日志和实际镜像，确认缺失的依赖及其影响的命令。
2. 根据测试目的决定是否修复依赖。若需评估完整编译和测试负载下的性能，应补齐依赖并重新验证回放；若保留原始镜像，应记录依赖缺失及其对负载的影响。
3. 对比不同轮次或平台的结果时，确保镜像和依赖状态一致。

## 参考资料

- [CubeSandbox SWE轨迹回放密度测试说明](https://github.com/North-C/materials/blob/main/ai_sandbox/cubesandbox/benchmark/swe-replay-density/CUBESANDBOX.md)
- [CubeSandbox部署指南](https://gitcode.com/boostkit/cloud-native/blob/br_26.2.RC1_devel/docs/zh/cubesandbox_deployment_user_guide.md)
- [agent_vm_bench仓库](https://github.com/JackWeiw/agent_vm_bench)
