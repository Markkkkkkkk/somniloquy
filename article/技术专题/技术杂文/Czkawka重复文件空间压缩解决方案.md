---
category: [技术杂文]
tag: [Czkawka,重复文件,空间压缩,群晖,NAS]
postType: post
status: publish
---

## 前言

为了存储日常资料，自己弄了个群晖，主要存看过比较好的书籍、视频、办公文档，以及一些历史资料。总共 7 块大容量机械硬盘，里面最多的文件就是收藏的书籍，看过以及提前准备的各大培训机构视频，供以后学习使用。但是文件多了，难免里面有重复文件，而且随着存储空间逐渐耗尽，一块 20T 硬盘动辄两千多，就在想有没有一种能减少空间占用、又不影响正常使用的方案。

如果像传统思路那样用 CPU 把资料打成 `.zip` / `.7z` 压缩包，用的时候再解压，体验其实非常差：不仅耗时，更致命的是**极不利于检索**——实测群晖自带的 Universal Search 完全不支持搜索压缩包内的文件名和内容，Everything 只有 1.5 测试版勉强支持索引压缩包内文件名，而 Anytxt Searcher 虽然能搜内容，但在 Windows 本地索引 NAS 压缩包时必须经由 SMB 把整个压缩包拉进本地内存解压，几十上百 GB 资料能把内网跑满算上几天。自己曾悟到的一个道理就是：**如果资源不能方便地随取随用且实际使用的话，那么它就不是你的。**

又无意间看文章得知网盘普遍采用“秒传/引用计数”技术：大家存储的文件只要内容完全一致，底层就只存一份物理数据，每个人各自持有一条引用；如果有人删除了，就只是去掉他自己的引用，只有当没有任何引用指向这份数据时，底层文件才会被真正删除。基于这样的原理，我从 2022 年入手群晖开始就一直在找类似的套件或组件，却长期没有找到既直观又安全落地的方案。

折腾了一大圈之后，终于找到了完美契合这一原理的平民级终极解法——**在群晖 Docker（Container Manager）中部署全图形界面的 Czkawka 网页版，配合底层 Btrfs 文件系统的硬链接（Hard Link）实现“零感知去重、无损省空间”**。

本文结合我自己在 **DS920+（从 DSM 7.1.1-42962 Update 4 升级至 DSM 7.4.1-90080 Update 2，Btrfs 文件系统）** 上部署、踩坑、调优与全盘实操的完整一线记录，把原理、避坑、生产级 `compose.yaml` 配置、排除规则、全盘体检以及快照空间释放机制一次讲透。

---

## 原理拆解：为什么选择 Czkawka 加硬链接

### 硬链接如何做到“文件都在，空间减半”

很多人对硬链接（Hard Link）有误解，以为它是 Windows 里那种“快捷方式”。其实在 Linux / Btrfs 文件系统底层，**文件由“目录项（文件名）”和“Inode（指向物理数据块的索引节点）”两部分组成**，硬链接的本质正是我在前言里设想的**“引用计数”**：

1. 当 `目录A/课程.mp4` 和 `目录B/课程_备份.mp4` 内容完全一致（各占 1GB）时，Czkawka 通过 **Blake3 哈希算法**比对文件内容确认二者 100% 相同；
2. 执行 **硬链接（Hardlink）** 后，Czkawka 会在底层先删除重复文件（`unlink`），紧接着在原路径创建一个指向保留文件同一 Inode 的硬链接（`link`）；
3. **最终效果**：在 File Station 或电脑共享盘里，两个文件依然稳稳躺在各自原来的文件夹里，文件名、路径、修改时间全都没变，双击任意一个都能直接打开；但在硬盘底层，它们共享同一份 1GB 物理数据，Inode 引用计数变为 `2`。日后你删除其中任意一个，只是把引用计数减 1，另一个依然完好无损；只有当所有硬链接全部被删、引用计数归零时，物理空间才会被释放。

而且因为不需要搬运数据，**建立硬链接本身只需几毫秒**，真正的耗时仅在前期计算文件哈希阶段。更妙的是，它与群晖 Btrfs 共享文件夹自带的**透明文件压缩（zstd）**处于完全不同的层级，两者不仅不冲突，还能**正交叠加**：Czkawka 负责减少重复文件的**“份数”**，Btrfs 压缩负责缩小留存下来的那份数据的**“体积”**。

```mermaid
flowchart LR
    A["目录A/资料.pdf<br/>(逻辑大小 100MB)"] --> I["共享同一个 Inode<br/>(硬链接引用计数 = 2)"]
    B["目录B/资料副本.pdf<br/>(逻辑大小 100MB)"] --> I
    I --> C["Btrfs 透明压缩层<br/>(zstd 实时压缩)"]
    C --> D["物理硬盘数据块<br/>(实际占用约 30MB)"]
```

以我群晖上的主数据共享文件夹（下文配置中统一用 `MyData` 作为示例名，请按你的实际共享文件夹名称替换）实测为例（下图）：在总逻辑容量 `6.19 TB` 的混合资料（书籍、文档、代码、视频）中，单靠 Btrfs 透明压缩（`zstd`）就已经先省下 **`535.50 GB（8.4%）`**；在此基础上再叠加 Czkawka 硬链接去重，就能把冗余空间压榨到极致。

![主数据共享文件夹 Btrfs 文件压缩实测节省 535.50 GB](https://image.hyly.net/i/2026/12/23/e54ea0ce11122420e014c4a96e7648c0-0.webp)

### 主流空间优化方案横向对比

在最终敲定方案之前，我把群晖上所有常见的去重与省空间方案都做了一次横向对比：

| 方案 | 原理与层级 | 是否影响日常检索/打开 | DS920+ 支持情况 | 优缺点与适用结论 |
| :--- | :--- | :---: | :---: | :--- |
| **Czkawka（Docker 网页版）+ 硬链接** | 文件级哈希比对 + Inode 共享 | 完全无感，随取随用 | 完美支持 | **首选方案**：算力留在 NAS 本端，Rust 引擎极速且不常驻内存，删除任一副本均不影响其余引用 |
| **Czkawka + 软链接（Symlink）** | 文件级路径快捷方式 | 显示小箭头图标，易分辨 | 支持 | 直观可见“谁是替身”，但强依赖原路径——**移动或删除原文件会导致所有软链接变成死链** |
| **群晖原生“卷级数据重复数据删除”** | Btrfs 数据块级自动重删 | 完全透明 | **官方不支持** | 群晖严格锁定在企业级机型（FS/SA/HD/XS+），且强制要求全原厂 SSD 存储池 + 16GB 起步内存；社区破解脚本在机械盘上会产生极高随机 I/O，极易把主力 NAS 卡死 |
| **群晖共享文件夹“文件压缩”** | Btrfs 底层 zstd 透明压缩 | 完全透明 | 支持（建文件夹时勾选） | 对文档、电子书、代码省空间显著（对已压缩的 MP4/JPG 收益极低）；**与 Czkawka 硬链接完全互补，可同时开启** |
| **群晖官方“存储空间分析器”** | 定时扫描并生成重复报告 | 不自动处理 | 支持 | 仅能出报表后人工逐个勾选删除，**不支持一键创建硬链接**，大批量处理效率低 |
| **PC 端 Czkawka 经 SMB 扫描** | 电脑跨局域网读文件算哈希 | 易卡顿、易报权限错 | 勉强可用 | 数十 TB 文件全走 SMB 拉进电脑内存算哈希耗时极长，且 Windows 跨 SMB 建 Linux 硬链接极易触发权限异常 |

---

## 部署前必须踩平的前置坑

### DSM 版本演进与跨大版本手动升级

刚准备部署时就遇到了第一个小插曲：在 DSM 7.1.1 的套件中心里搜不到很多教程提到的 **Container Manager**，只能看到 **Docker** 套件。

其实两者底层完全一致——群晖只是从 **DSM 7.2** 起把旧版 `Docker` 更名升级为 `Container Manager`，并在网页端补齐了原生的“项目（Docker Compose）”管理能力（下图即为升级前套件中心里显示的旧版 `Docker` 套件）：

![DSM 7.1 时期套件中心中仍显示为 Docker 套件](../../../.agents/temp/picture/used/dsm-installed-packages.png)

不过在从 `DSM 7.1.1-42962 Update 4` 升级到新版本（当前已升至 `DSM 7.4.1-90080 Update 2`）时，群晖控制面板里直接点“下载”经常毫无反应或进度条重置。这是因为群晖跨大版本升级需要**过渡跳板包**，网页端自动下载往往无法直跨多级版本。正确做法是：
1. 访问群晖官方下载中心，选择对应型号（如 **DS920+**）；
2. 在“操作系统”页填好**现有版本**和**目标版本**，页面会自动生成按顺序排列的 `.pat` 离线升级跳板清单；
3. 依次下载 `.pat` 文件，回到 **控制面板 > 更新和还原 > 手动更新 DSM** 逐个上传安装即可。跨过 DSM 7.2 后，原有容器、网络与数据卷会被 Container Manager 无损继承。

### 最致命的 Docker 挂载陷阱：跨设备链接报错

在 Docker 中用 Czkawka 建立硬链接，有三条底层铁律必须提前牢记：
1. **硬链接不能跨存储卷（Volume）**：例如 `/volume1` 和 `/volume2` 之间无法建立硬链接；
2. **硬链接只针对文件，不能针对文件夹**；
3. **群晖“加密共享文件夹”（底层 `ecryptfs`）物理级不支持硬链接**，只有普通共享文件夹可用。

而 Docker 部署中最容易踩的坑，是把同一个存储卷下的多个共享文件夹分别挂载成容器内的多个目录。在宿主机上它们虽然都在 `/volume1`，但在容器视角里，**每一个独立的 Bind Mount 都是一个独立文件系统**，跨挂载点建硬链接会直接报 `Cross-device link` 错误。

```mermaid
flowchart TB
    subgraph W["错误示范：分拆挂载（报 Cross-device link）"]
        H1["宿主机 /volume1/Media"] -->|"独立挂载点 1"| C1["容器内 /media"]
        H2["宿主机 /volume1/Books"] -->|"独立挂载点 2"| C2["容器内 /books"]
        C1 -.->|"跨挂载点建硬链接失败"| C2
    end
    subgraph R["正确示范：统一父目录单根挂载（硬链接成功）"]
        H3["宿主机 /volume1/MyData<br/>(或直接挂载 /volume1)"] -->|"单一挂载点"| C3["容器内 /storage"]
        C3 --> C4["/storage/目录A/文件.pdf"]
        C3 --> C5["/storage/目录B/文件.pdf"]
        C4 <-->|"同一文件系统，秒级共享 Inode"| C5
    end
```

> [!WARNING]
> **严禁写相对路径！**
> 在群晖界面看到的 `MyData`（或你自定义的其他名称）只是共享文件夹显示名，在 `compose.yaml` 里必须写成底层绝对物理路径 `/volume1/MyData:/storage:rw`。如果只写 `MyData:/storage:rw`，Docker 会把它当成相对路径，在项目配置目录下新建一个空文件夹，根本扫不到你的真实数据。

### 国内镜像拉取慢与界面卡死处理

国内直连 Docker Hub 拉取 `jlesage/czkawka:v24.05.1`（镜像约 528MB）经常极慢甚至卡死在 `pulling...`，而且 Container Manager 网页端一旦卡在拉取阶段，“停止”按钮往往会失效。实战中总结了三套破局手段：

1. **配置镜像加速源**：在 `/var/packages/ContainerManager/etc/dockerd.json` 的 `registry-mirrors` 数组中配置国内可用加速镜像，或在 `compose.yaml` 的 `image:` 前直接加加速前缀（如 `docker.nju.edu.cn/jlesage/czkawka:v24.05.1`、`docker.1panel.live/jlesage/czkawka:v24.05.1`、`docker.m.daocloud.io/jlesage/czkawka:v24.05.1`，镜像站偶尔轮替失效时换一个即可）。
2. **导出离线镜像包兜底**：镜像拉取成功后，强烈建议在 Container Manager 映像管理中导出一个离线归档（如保存在 `/volume1/docker/czkawka/jlesage-czkawka(v24-05-1).syno.tar`，约 508 MiB）。以后重装或迁移时直接离线导入，彻底告别弱网焦虑。
3. **网页端拉取卡死的强杀恢复**：通过 SSH 登录群晖并 `sudo -i` 提权后，直接强杀挂起的 compose 进程并清理重建：
   ```bash
   pkill -f "docker-compose up"
   docker compose -f /volume1/docker/czkawka/compose.yaml down
   ```

---

## 群晖 Container Manager 生产级部署实战

### 准备目录、中文字体与查询真实 UID/GID

在 Container Manager 中新建项目时，会要求填写“路径”——注意**这里的路径仅用于存放 `compose.yaml` 配置文件**，千万不要误选成你要查重的数据共享文件夹。

1. **创建专属项目目录结构**：在共享文件夹 `docker` 下新建 `czkawka` 目录，并在其内部建好 `config` 和 `fonts` 两个子目录：
   - `/volume1/docker/czkawka/`：存放编排文件 `compose.yaml`；
   - `/volume1/docker/czkawka/config/`：持久化 Czkawka 的 GUI 配置、哈希缓存与导出的扫描报告；
   - `/volume1/docker/czkawka/fonts/`：存放本地中文字体。
2. **准备本地中文字体（彻底告别乱码“豆腐块”）**：
   `jlesage/czkawka` 基于精简的 Alpine Linux，默认不含中文字体，直接切中文语言或扫描中文路径会满屏显示方块字。从 Windows 电脑的 `C:\Windows\Fonts` 拷贝一份 **黑体（`simhei.ttf`，约 9.7MB）** 或微软雅黑（`msyh.ttc`），通过 File Station 上传到 `/volume1/docker/czkawka/fonts/` 目录中。
3. **在群晖本机查询真实 UID / GID**：
   注意必须在 SSH 登录到**群晖内部**后执行查询（不要在自己电脑上查）。如果之前按安全规范把群晖 SSH 端口从默认 `22` 改到了高位自定义端口（建议在 `10000–65535` 范围内自行挑选，下文以 `<SSH端口>` 示意），直接连 22 端口会报 `Connection refused`，需要显式加上 `-p <SSH端口>` 登录：
   ```bash
   id <群晖管理员账号>
   ```
   输出类似 `uid=1024(<账号名>) gid=100(users) groups=100(users),101(administrators)`（不同机器的管理员 UID 一般从 `1024` / `1026` 起递增，以你本机实测输出为准），记下对应的 UID 和 `100`（实操过程如下图所示）：

![PowerShell 通过 SSH 自定义高位端口登录群晖查询 UID 与 GID](../../../.agents/temp/picture/used/ssh-custom-port-uid-check.png)

### 经实测验证的 compose.yaml 配置

下面是我群晖上目前稳定运行的最终版 `/volume1/docker/czkawka/compose.yaml`（其中 UID 与共享文件夹路径已替换为通用示例值，请按实际情况修改）：

```yaml
version: '3.8'
services:
  czkawka:
    image: jlesage/czkawka:v24.05.1
    container_name: czkawka
    restart: unless-stopped
    ports:
      - "5800:5800" # Web GUI 访问端口
    environment:
      - USER_ID=1024          # 示例 UID，请替换为 id 命令在群晖本机查到的实际值（切勿写成 PUID！）
      - GROUP_ID=100          # 群晖 users 组的 GID（切勿写成 PGID！）
      - TZ=Asia/Shanghai
      - WEB_LISTENING_PORT=5800
      # - ENABLE_CJK_FONT=1   # 已挂载本地字体，务必注释掉，否则每次重建都会联网拉字体耗时数分钟
      - LANG=zh_CN.UTF-8      # 强制容器语言环境为简体中文
    volumes:
      - /volume1/docker/czkawka/config:/config:rw                # 持久化配置、缓存与报告
      - /volume1/MyData:/storage:rw                              # 单一父目录挂载（替换为实际共享文件夹名），保障硬链接可用
      - /volume1/docker/czkawka/fonts:/usr/share/fonts/custom:ro # 挂载本地中文字体（simhei.ttf）
```

这段不到 20 行的配置背后，藏着我在实战中踩出来的**三个最核心的坑**：

> [!CAUTION]
> **最大暗坑：`USER_ID` / `GROUP_ID` 绝对不能写成 `PUID` / `PGID`！**
> 网上大量教程习惯套用 LinuxServer.io 镜像的 `PUID` 和 `PGID`，但 **`jlesage/*` 系列镜像底层（`cinit`）完全不识别 `PUID`/`PGID`**，只认 `USER_ID` 和 `GROUP_ID`！
> 如果误写成 `PUID=1024` 甚至 `PUID=0`，容器会默默退回默认 UID `1000` 运行。而群晖共享文件夹 `/volume1/MyData` 底层 POSIX 权限是 `d---------+`，完全依赖群晖 ACL 放行指定管理员账号（如示例 UID `1024`）与 `administrators` 组，UID `1000` 根本不在白名单里，启动日志就会直接报：
> `/startapp.sh: cd: line 10: can't cd to /storage: Permission denied`，扫描时也会持续报 `Permission denied (os error 13)`。
> 改成正确的 `USER_ID=<你的UID>` + `GROUP_ID=100` 后，容器内进程精准匹配共享文件夹 ACL，**根本不需要把容器降级为高危的 `0:0`（root）权限**，既安全又丝滑。

> [!TIP]
> **本地字体挂载后，务必注释掉 `ENABLE_CJK_FONT=1`**
> `jlesage` 镜像的初始化脚本 `15-cjk-font.sh` 逻辑非常“死板”：只要检测到 `ENABLE_CJK_FONT=1`，哪怕你已经挂载了本地字体目录，它依然会在容器重建时强行访问国外 Alpine CDN 下载 `font-wqy-zenhei`，国内网络动辄耗时 8 分钟甚至超时失败。挂载 `simhei.ttf` 到 `/usr/share/fonts/custom:ro` 并把 `ENABLE_CJK_FONT=1` 注释掉后，容器冷启动实测仅需约 **2 秒**，中文字体清晰无方块。

另外两个新手高频小坑也一并提醒：
- **YAML 语法容错为零**：全角冒号 `：`、中文短横 `－`、漏写 `- ` 或缩进错位，都会导致容器看似启动成功但内部服务秒退、5800 端口完全打不开；
- **形近字符拼写检查**：把 `/volume1` 错打成小写字母 `/volumel` 会直接触发 `Bind mount failed: '/volumel/...' does not exist`。

### DSM 7.4 网页端修改配置与网页门户取舍

在 Container Manager 创建项目向导中，有一个 **“网页门户设置（通过 Web Station 为容器提供 HTTP/HTTPS 服务）”** 选项——**直接保持不勾选即可**。`ports: - "5800:5800"` 已经把端口映射到了群晖局域网 IP，容器启动后直接访问 `http://<群晖IP>:5800` 是最直接的方式，没必要叠一层 Web Station 增加端口冲突风险。

如果升级到 **DSM 7.4.1** 后想修改已经建好的 `compose.yaml`，会发现 Container Manager 项目的“操作”菜单里隐藏了直接编辑 YAML 的入口（只看得到“构建”）。这时有两种最顺手的修改方式：
- **网页端修改法**：在套件中心安装群晖官方免费的 **文本编辑器（Text Editor）**，去 File Station 打开 `/docker/czkawka/compose.yaml` 直接改完保存，再回到 Container Manager 选中该项目（停止状态）点击 **操作 > 构建（Build）**；
- **SSH 命令行法（更推荐）**：通过 SSH 编辑 `/volume1/docker/czkawka/compose.yaml` 后执行 `docker compose up -d`。

> [!NOTE]
> **千万注意**：修改完 `compose.yaml` 后，在 Container Manager 里仅仅点“停止”再“启动”**并不会加载新配置**，必须执行**构建（Build）**或命令行 `docker compose up -d` 重建容器才会生效。

---

## 图形界面实战：查重硬链接与全盘体检

容器启动后，在浏览器打开 `http://<群晖IP>:5800` 即可看到全中文的 Czkawka 图形界面。建议按下面这套标准闭环流程操作（首次操作强烈建议先挑一个包含少量测试文件的小子目录练手）：

```mermaid
flowchart TD
    S1["添加扫描路径<br/>仅从 /storage 下选择"] --> S2["配置排除目录与通配符<br/>保护 #recycle / @eaDir / 代码库"]
    S2 --> S3["设置查重参数<br/>Blake3 哈希 + 启用缓存 + 隐藏硬链接"]
    S3 --> S4["点击搜索<br/>等待全盘或分目录哈希比对完成"]
    S4 --> S5["智能勾选副本<br/>选择: 除最旧/除最新的全部选中"]
    S5 --> S6["点击底部 硬链接<br/>严禁误点红色 删除 按钮"]
    S6 --> S7["按 Alt+F4 优雅退出软件<br/>触发配置持久化落盘"]
    S7 --> S8["等待快照轮转或手动删旧快照<br/>真正释放 Btrfs 物理空间"]
```

### 排除规则黄金配置：保护系统与代码工程

在真正按下搜索之前，**把排除规则配对是最重要的保命步骤**。Czkawka 的排除机制分为两栏，它们的工作时机完全不同，**不能混为一谈**：

1. **`排除的目录（--excluded_directories）`——绝对路径，进门前直接剪枝**
   不支持通配符，用于让扫描器连目录门都不要推开。除了 Linux 容器自带的系统虚拟目录 `/proc`、`/dev`、`/sys`、`/run`、`/snap` 必须保留外，群晖下务必加上：
   ```text
   /storage/#recycle
   /storage/@eaDir
   ```
   **为什么必须把 `#recycle` 写在这里，而不是只写通配符 `*/#recycle/*`？**
   实测群晖共享文件夹开启“回收站仅限管理员访问”后，`/volume1/MyData/#recycle` 的 ACL **只授予了 `group:administrators`（GID `101`）**，而容器运行时仅传入了主组 `GROUP_ID=100`（`users`），并未附带附加组 `101`。通配符规则是在扫描器先执行 `opendir` 打开目录之后才做匹配的，所以只要一碰 `#recycle` 就会在“推门瞬间”被系统踢出 `Permission denied (os error 13)`！把它加入绝对路径的**排除的目录**后，扫描器直接跳过，告警立刻清零。
   同理，群晖自带的 `@eaDir`（存放 Photos 缩略图、人脸识别索引与 Mac 元数据）和 `@tmp` 绝对不能动，否则会导致相册缩略图破损和索引错乱。

2. **`排除的项目（--excluded_items）`——支持通配符，全局拦截代码与运维缓存**
   如果你的 NAS 里同时存了 Java、Python、Go、Node.js 项目代码、容器数据卷或日志归档，盲目对编译产物或依赖目录做硬链接极易导致跨项目污染甚至服务异常。以下是我实测沉淀下来的完整防御清单（用英文逗号隔开，直接粘贴即可）：
   ```text
   */.git/*,*/node_modules/*,*/lost+found/*,*/Trash/*,*/.Trash-*/*,*/snap/*,/home/*/.cache/*,*/target/*,*/build/*,*/dist/*,*/vendor/*,*/venv/*,*/.venv/*,*/__pycache__/*,*/.idea/*,*/logs/*,*/log/*,*/@eaDir/*,*/@tmp/*,*/#recycle/*
   ```

> [!TIP]
> **两个极实用的操作技巧：noVNC 剪贴板与宿主配置文件直改**
> 1. **跨浏览器复制粘贴**：Czkawka 网页版底层走的是 noVNC，默认不与本地电脑共享剪贴板。把鼠标移到网页**最左侧边缘**滑出隐藏工具栏，点开 **剪贴板（Clipboard）** 图标，先把上面的长排除串 `Ctrl+V` 粘进中转框，再回到 Czkawka 输入框右键粘贴即可；反向从容器里复制报错同理。
> 2. **直接编辑宿主配置文件**：`jlesage/czkawka` 不支持通过 `compose.yaml` 环境变量注入 GUI 排除项，且遵循 XDG 目录规范，真实配置文件位于群晖的：
>    `/volume1/docker/czkawka/config/xdg/config/czkawka/czkawka_gui_config_4.txt`
>    （注意不是网传的 `.config/czkawka/czkawka_gui_config.txt`）。先停止容器，用文本编辑器或 SSH 直接修改其中的 `--excluded_directories` 与 `--excluded_items` 后再启动容器，同样百分百生效。

### 重复文件扫描、硬链接与配置持久化

1. **添加扫描目录（避开“参考文件夹”死锁坑）**：
   在顶部 **包含的目录** 中移除默认的 `/` 或 `/config`，点击 **添加** 选中 `/storage`（或 `/storage` 下的具体子目录）。
   注意条目右侧的 **参考文件夹（Reference folder）** 选项：它代表“只作比对基准、绝不允许修改删除的黄金库”。如果手滑把所有包含目录都勾成了参考文件夹，点击搜索会直接报错 **“当所有目录被设置为参考文件夹时，无法开始搜索”**——取消勾选或移除重加即可。
2. **核心扫描参数建议（对照实测配置）**：
   - **检查方法**：务必选 **哈希（Hash）**（默认采用极速的 **Blake3** 算法），只认真实内容，同名不同内容绝不误判，异名同内容精准揪出；
   - **启用缓存（`--use_cache true`）**：扫描后会在 `/volume1/docker/czkawka/config/xdg/cache/czkawka/` 生成二进制缓存（实测我全盘重复文件缓存 `cache_duplicates_Blake3_70.bin` 约 35.7 MiB），二次扫描耗时大幅缩短；
   - **隐藏硬链接（`--hide_hard_links true`）**：强烈建议开启，避免已经处理成硬链接的文件在下次扫描时重复刷屏；
   - **最小文件大小**：默认 16KB（`16384` 字节）或调至 `1 MB` 以上，过滤掉成千上万的碎片小文件，省时又高效。

   下图为在 DS920+ 上实际运行全盘查重时的界面：挂载本地黑体后全中文显示清晰无方块，顶部 `/storage` 未勾选“参考文件夹”，采用 **哈希 + Blake3** 正在高速分析 **`993,372`（近百万）个文件** 的部分哈希：

![Czkawka 网页版全中文界面 Blake3 哈希扫描近百万文件进度](../../../.agents/temp/picture/used/czkawka-scanning-blake3.png)

3. **智能勾选与执行硬链接**：
   扫描完成后不要人工逐条勾选，点击列表下方的 **选择 > 除最旧的全部选中**（或 **除最新的全部选中**），让每组自动保留一份不打勾的本体，其余副本全部打勾。确认无误后，点击底部的 **硬链接（Hardlink）**（**千万别点错成旁边的删除 Delete！**）。

   来看一下我全盘首轮扫出来的震撼战果（下图）：**在 `142,437` 个重复组中，一共揪出 `237,011` 个重复文件，整整占用了 `898.67 GiB` 的冗余空间！** 排在最前面的就是多份重复存放的 10.05 GiB CentOS 系统镜像、5.51 GiB Windows 镜像、3+ GiB 数据库备份包，以及大量重复收藏的培训视频和电子书。底部工具栏从左到右依次为 `选择`、`排序`、`删除`、`移动`、`保存`、`软链接`、`硬链接`，操作前务必盯准最右侧的 **`硬链接`** 按钮：

![Czkawka 全盘查重实测结果：发现 237011 个重复项共占 898.67 GiB](../../../.agents/temp/picture/used/czkawka-duplicates-result-898gib.png)
4. **优雅退出保存配置（无 `X` 关闭按钮怎么办？）**：
   Czkawka 是桌面 GTK 程序，所有设置先存在内存中，只有正常退出才会写入硬盘（`--save_at_exit true`）。如果直接点 Container Manager 强停容器，刚配好的规则就会丢。
   由于容器内的 Openbox 隐藏了窗口标题栏，右上角看不到 `X` 按钮——正确姿势是：**鼠标在 Czkawka 界面内点一下获取焦点，按键盘快捷键 `Alt + F4`（或 `Ctrl + Q`）**，软件会正常落盘关闭，2–3 秒后守护进程自动将其重新拉起，配置即永久写入磁盘。
5. **关于扫描结果不跨重启保留**：
   Czkawka 本身不会在重启后还原上一次的扫描结果列表。因此面对 TB 级数据，建议**按子目录小批量分批扫描、当场硬链接处理**；如需留档复核，可点击结果区的 **保存（Save）** 按钮，将 `.txt` / `.json` 报告直接导出到宿主机 `/volume1/docker/czkawka/config/` 目录。

### 进阶全盘体检：损坏文件与错误扩展名

除了主力查重外，Czkawka 还顺手自带了**相似图片**、**相似音乐**、**损坏的文件**和**错误的扩展名**等实用体检模块（我也在群晖上顺带跑了一遍全盘体检，缓存分别生成在 `config/xdg/cache/czkawka/` 下）。这里有两个极易误操作的坑必须提前说明：

- **损坏的文件（Broken Files）——能打开的图片为什么报损坏？**
  我全盘实测扫出了 **871** 条告警（生成了约 145 MiB 的 `cache_broken_files_70.bin` 缓存），导出报告后发现主要是三类：`invalid JPEG format: first two bytes are not an SOI marker`（JPEG 文件头异常）、`malformed GIF header`（GIF 头畸形）以及 `invalid Zip archive: Could not find central directory end`（压缩包尾部不完整）。
  很多标为“损坏”的图片，用 Windows 照片或浏览器其实**完全能正常打开**。原因在于看图软件容错极强，而 Czkawka 底层的 Rust 解码库极其严苛，只要命中以下任意一条就会标红：
  1. 文件尾部数据缺失（如 JPEG 缺少 `FF D9` 结尾标记）；
  2. 后缀名与文件真实编码不符（如 PNG 强行改名 `.jpg`）；
  3. EXIF 或 ICC 色彩配置文件局部损坏；
  4. 罕见的色彩空间或容器变种（如印刷用 CMYK JPEG）。
  **处理原则：绝对不要盲目一键删除！** 肉眼确认有用的图片，右键“从列表中移除”忽略即可；有强迫症的可以用画图工具或 PS 打开后“另存为”重新封装一遍。

- **错误的扩展名（Bad Extensions）——切忌无脑批量改名！**
  它的判定逻辑非常严谨：无视表面后缀，直接读取文件开头的十六进制 **魔数（Magic Bytes）**（例如 `FF D8 FF` 对应 JPEG、`89 50 4E 47` 对应 PNG、`50 4B 03 04` 对应 ZIP、`25 50 44 46` 对应 PDF），与当前后缀比对不一致即列出。
  我全盘实测一共扫出 **19,119** 条记录，导出 `/volume1/docker/czkawka/config/results_bad_extensions.txt` 复核后发现主要分两类：
  1. **确实起错名的普通文件**：比如实际是 PNG 却被改成 `.jpg` 的证件照或网页存图，这类可以放心用 Czkawka 的批量改名功能修正；
  2. **专有封装格式的“合理误报”**：例如某些行业软件生成的业务归档包（如 `.AIR`、部分自定义扩展名安装包），底层本质就是 RAR 或 ZIP，因此会被 Czkawka 识别为“应改为 `.rar` / `.zip`”。**这类文件千万不要一键改名**，否则原业务软件将无法识别打开！

---

## 效果验证、空间释放与日常避坑

### 为什么硬链接做完了，可用空间却没立刻变大

这是 Btrfs + 快照用户最常疑惑的现象：明明把几百 GB 重复文件做成了硬链接，回头看群晖“存储管理器”，可用空间却纹丝不动。

**根因在于 Btrfs 快照的“时间锁定”机制**：
- 群晖 **Snapshot Replication** 拍下的快照是数据块级只读时间点（比如我当前 `/volume1` 上就保留着 51 个历史快照）。即便今天 Czkawka 删掉了重复文件 B 并改成了指向 A 的硬链接，**昨天的旧快照依然牢牢锁定着 B 原本占用的物理数据块**，以保证你随时能回滚到昨天。
- 至于回收站（`#recycle`），它通常只拦截 SMB 和 File Station 的删除动作；Docker 内 Czkawka 调用的是底层 Linux `unlink`，默认会直接绕过回收站。

**如何真正拿回释放出来的空间？**
- **稳妥方案（推荐）**：什么都不用做，等待快照按既定保留策略自然滚动过期；等早于本次硬链接操作时间点的老快照全部淘汰后，物理空间会自动释放。
- **立刻释放方案**：打开 **Snapshot Replication > 快照 > 快照列表**，手动删掉执行硬链接**之前**的旧快照，再立刻手动补拍一张最新的干净快照，刷新存储管理器即可立竿见影。

对照上文主数据共享文件夹逻辑容量 `6.19 TB` 与下面存储管理器的实时面板可以看到：在 Btrfs 透明压缩、硬链接去重与历史快照共同作用下，当前 `存储空间 1`（总计 `41.88 TB`）的实际物理已用空间控制在 **`5.67 TB（14%）`**，剩余可用空间高达 `36.21 TB（86%）`：

![群晖存储空间 1 Btrfs 物理已用空间与可用容量实测面板](../../../.agents/temp/picture/used/storage-volume1-btrfs.png)

### 通过 SSH 验证硬链接是否真正生效

因为硬链接在 File Station 里没有任何角标，想亲眼确认硬链接确实建成了，最权威的方法是通过 SSH 执行只读检查（将 `MyData` 替换为你的实际共享文件夹名）：

```bash
# 查看指定目录下所有硬链接数大于 1 的文件（权限字段后的数字即为硬链接数）
find /volume1/MyData/你的测试目录 -type f -links +1 -exec ls -li {} \;

# 对比两个文件的第一列 Inode 编号，数字完全一致即证明共享同一份物理数据
ls -li /volume1/MyData/目录A/文件.mp4 /volume1/MyData/目录B/文件.mp4
```

如果想快速统计某个目录下硬链接的组数与实际省下的空间（跳过 `#recycle` 和 `@eaDir`），也可以跑一段只读统计命令：

```bash
find /volume1/MyData/你的目标目录 \
  \( -name '#recycle' -o -name '@eaDir' \) -prune \
  -o -type f -links +1 -printf '%i\t%s\n' | \
  awk -F'\t' '{
    total++;
    if (!seen[$1]++) { groups++; uniq += $2 } else { saved += $2 }
    logical += $2
  } END {
    printf "硬链接文件数=%d, 独立Inode组=%d, 逻辑总大小=%.2f GB, 实际物理占用=%.2f GB, 净节省=%.2f GB\n",
      total+0, groups+0, logical/1073741824, uniq/1073741824, saved/1073741824
  }'
```

### 硬链接日常使用的三大隐患

享受“零成本翻倍空间”的同时，必须清楚硬链接在日常使用中的三个边界：

1. **原地编辑会“牵一发而动全身”**：直接就地改写其中一个硬链接（如修改文档或剪辑覆盖），所有指向同一 Inode 的分身都会同步变化——**硬链接不是独立备份**。而像 Photoshop 或部分代码编辑器采用“写临时文件再替换”的安全保存机制，则会让编辑后的文件脱离硬链接，重新占用独立空间。
2. **跨卷移动或外接硬盘拷贝会触发“容量膨胀”**：在同一个存储空间（如 `/volume1`）内任意剪切、重命名硬链接都完全无损；但一旦把文件移到 `/volume2`，或拷贝到外接移动硬盘、不支持硬链接的网盘时，系统无法跨文件系统保留硬链接，会把每个分身都按独立文件做完整物理复制！原本在群晖里只占 10GB 的目录，拷到移动硬盘里可能膨胀成 30–50GB。同时牢记 **Btrfs 90% 容量红线**（超过 90% 性能断崖下跌，超过 95% 甚至可能被锁为只读），无论是往 NAS 写数据还是往移动硬盘倒数据，都务必留足 10%–15% 冗余。
3. **严禁对运行态数据库与代码构建目录建硬链接**：MySQL/MongoDB 数据目录、Docker 卷、Java `target`、Python `venv`、Node.js `node_modules` 必须彻底排除，不要为了几十兆空间冒拖垮业务的风险。

### 外网访问与安全边界

很多人习惯在家用 `http://<群晖内网IP>:5800` 访问，出门就下意识尝试把地址改成 `https://your-nas.cn4.quickconnect.cn:5800`——**这是绝对打不开的**。QuickConnect 只转发群晖内置官方套件的预设端口，不会代理第三方 Docker 容器的自定义端口。

更重要的是：**Czkawka 网页版默认没有任何密码认证，而且挂载了核心共享文件夹的读写删除权限，绝对不能裸奔暴露在公网上！**

推荐的访问安全优先级如下：
1. **首选（最安全）**：仅在家庭局域网通过 `http://<群晖内网IP>:5800` 访问，平时清理完直接停止容器，随用随开；
2. **远程刚需**：通过 Tailscale / WireGuard 等私有 VPN 拨入家庭内网后再访问内网端口；
3. **如确需通过群晖反代公网访问**：不要用裸反代！必须先在 **控制面板 > 登录门户 > 高级 > 访问控制配置文件** 中新建开启身份验证的配置文件（加一道原生账号密码锁），再到 **反向代理服务器** 中将 `HTTPS` 外网自定义高位端口（如 `<自定义高位反代端口>`，切勿照搬常见或教程固定端口）反代至 `http://localhost:5800`，同时**绑定该访问控制配置文件**并在“自定义标题”里新增 **WebSocket** 支持（避免 noVNC 长连接卡顿）。**且务必在用完后立即禁用该反代规则。**

---

## 常见报错与踩坑速查表

| 现象 / 报错信息 | 真正根因 | 实测解决方案 |
| :--- | :--- | :--- |
| `can't cd to /storage: Permission denied` / `os error 13` | `jlesage/czkawka` 忽略 `PUID`/`PGID`，退回 UID `1000` 触发群晖 ACL 拦截 | 改用 **`USER_ID=<你的UID>`**（如示例 `1024`）、**`GROUP_ID=100`** 并重建容器（`compose up -d`） |
| 扫空目录或全盘时仅 `/storage/#recycle` 报 `os error 13` | `#recycle` 仅放行 `administrators`（GID `101`），通配符挡不住 `opendir` | 将 `/storage/#recycle` 和 `/storage/@eaDir` 加入绝对路径的 **排除的目录** |
| 切中文后界面与中文路径全是“方块/豆腐块” | 容器内无中文字体，且 `ENABLE_CJK_FONT=1` 在国内易下载超时 | 拷贝 `simhei.ttf` 到 `fonts/` 挂载 `/usr/share/fonts/custom:ro`，并注释 `ENABLE_CJK_FONT=1` |
| 容器每次重建都要卡 8 分钟才启动 | 保留了 `ENABLE_CJK_FONT=1`，`15-cjk-font.sh` 强制在线拉取 Alpine 字体 | 挂载本地字体后删除/注释 `ENABLE_CJK_FONT=1`，2 秒冷启动 |
| 建立硬链接报 `Cross-device link` | 把同一卷下的多个子目录分拆成了多个 Docker 挂载点，或试图跨卷/加密盘操作 | 统一将父目录 `/volume1/MyData`（或 `/volume1`）单根挂载为 `/storage` |
| `Bind mount failed: '/volumel/...' does not exist` | 数字 `1` 误打成小写字母 `l`，或写了相对路径 | 修正为绝对路径 `/volume1/...` 并确认宿主配置目录已创建 |
| 网页里复制粘贴不进 Czkawka 输入框 | noVNC 虚拟桌面与本地浏览器剪贴板默认隔离 | 鼠标移至网页最左边缘呼出侧边栏，用 **剪贴板（Clipboard）** 中转 |
| 重启容器后排除规则全部丢失 | 未优雅退出落盘，或之前改权限导致配置文件属主错乱 | 界面内点一下按 **`Alt + F4`** 优雅退出；若曾用 root 跑过则 `chown -R <你的UID>:100` |
| 提示“当所有目录被设置为参考文件夹时，无法开始搜索” | 包含目录全被误勾为“参考文件夹”，没有可处理的普通目录 | 在“包含的目录”中取消参考标记（或移除后重新添加） |
| 做完硬链接后群晖可用空间几乎没变化 | Btrfs 历史快照锁定了旧数据块 | 等待快照保留策略轮转，或在 Snapshot Replication 手动删掉操作前的旧快照 |

---

## 总结

回头看从 2022 年起一直寻找的“群晖无感去重方案”，其实核心就落在三件事上：

1. **选对底层机制**：用 Rust 编写的 Docker 网页版 **Czkawka + 文件系统硬链接**，不破坏目录结构、不牺牲检索速度，把算力留在 NAS 本端，还能与 Btrfs 透明压缩完美叠加，真正做到“资源随取随用，空间绝不浪费”；
2. **踩平部署细节**：单根父目录挂载防跨设备报错、用 `USER_ID`/`GROUP_ID` 精准对接群晖 ACL、挂载本地 `simhei.ttf` 并关闭在线字体下载实现秒开，再把 `/storage/#recycle` 和 `/storage/@eaDir` 放进绝对路径排除列表；
3. **敬畏数据边界**：代码工程与运行态服务坚决排除、损坏文件与错误扩展名先导出复核绝不盲删盲改、理解 Btrfs 快照空间释放周期与外接拷贝膨胀规律，并守住 Czkawka 不裸奔公网的安全底线。

一套配置理顺之后，平时只需要在资料归档完按需启动容器跑一轮查重硬链接，就能稳稳把几十上百 TB 资料库里的“水分”榨干。
