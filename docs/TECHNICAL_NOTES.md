# immortalwrt-rk356x-standalone · 技术档案（踩坑与实现路径可追溯记录）

> 本文件汇总从 README 剥离的**踩坑记录、功能实现路径、构建守卫与不变量**，供查询与复盘学习。
> 面向普通用户的刷机与使用说明见 [README.md](../README.md)；README 只讲「怎么用」，本文讲「怎么做到、为什么这么做」。
>
> 说明：以下内容按当时排查结论与构建实践记录，含历史事故与修复链；固件行为以当前 Release 与 README 为准。

---

## 一、复位键：依赖链、行为层修复与电源灯反馈（排查记录）

> 这一节记录系统运行时复位键恢复出厂的完整链路、2026-11-29 静默盲区修复经过，以及改用电源灯闪烁反馈的选型过程。

#### 复位键依赖链与守卫（进阶；只想知道怎么用可跳过）

系统运行时按复位键，与刷机时长按进 MaskROM，是**两套互不依赖的链路**：后者只由 U-Boot 在上电瞬间采样 SARADC，**完全不经过内核**；前者要穿过下面四层，任何一层缺失都表现为「按键毫无反应」。本仓是完整的 ImmortalWrt 源码树，驱动命名与守卫方式都与 hybrid 系姊妹仓不同，请按本表核对。

| 层 | 组件 | 作用 | 由哪道守卫锁定 |
|---|---|---|---|
| ① U-Boot（上电瞬间） | fork 上游的 SARADC 按键链路（`SARADC_ROCKCHIP` / `SPL_ADC` / `ROCKCHIP_BOOT_MODE_REG` / `CMD_ROCKUSB`） | 长按上电进 MaskROM，供刷机工具识别 | 构建时预编 u-boot 并归档 `.config`；workflow 用 `grep` 断言 `ROCKCHIP_BOOT_MODE_REG` / `ADC` / `SPL_ADC` / `SARADC_ROCKCHIP` / `CMD_ROCKUSB` 等关键符号存在 |
| ② 内核 ADC 驱动 | `defconfig/g68-plus-istoreos.config` 显式选中 `kmod-iio-rockchip-saradc` + `kmod-saradc-rockchip`（ImmortalWrt 命名）+ `kmod-iio-core` | 提供 DTS `<&saradc 0>` 的 io-channel；缺它 `adc-keys` 永远 `deferred probe` | `defconfig` 是 `docs/baseline.sha256` 的**受保护文件**（改动会阻断构建，须执行 `scripts/update-baseline.sh` 重新生成指纹）；最终 `packages.manifest` 实证上述包均在（`g68-plus-2026.11.29-r34` 起已验证） |
| ③ 输入设备与键码 | `adc-keys` + DTS `recovery-key` → `linux,code = <KEY_RESTART>` | 把 ADC 采样转成 `button-hotplug` 能识别的按键事件 | 设备树随 fork 基线冻结，基线指纹覆盖设备层投递；旧版 `KEY_F12` 已修正 |
| ④ 用户态 | `kmod-button-hotplug` + `/etc/rc.button/reset` | `SEEN < 5` 重启、`SEEN ≥ 5` 或 procd 5s timeout 标志触发恢复出厂 | G68 定制脚本由 `docs/baseline.sha256` 冻结指纹；`base-files` 交付，随最终 `packages.manifest` 实证；恢复出厂只清 `/overlay`，不动固件本身 |

> **SARADC 驱动前提（重要）**：② 内核打包 `kmod-iio-rockchip-saradc` / `kmod-saradc-rockchip` 与 ③ DTS 映射 `KEY_RESTART` 必须同时成立。**早期固件（2026-11-28 之前）两项都不满足**——既缺驱动，键码又是 `KEY_F12`（不在 `button-hotplug` 映射表内），系统运行时按复位键完全无反应，**且无法在线补救**（官方 kmods 源没有 vermagic 精确匹配的 ko，内核也未开 `CONFIG_DEVMEM` / `/dev/mem`）；本版本已补齐。若仍在用旧固件又需恢复出厂，请 SSH / TTYD 执行 `firstboot -y && reboot`，或在 LuCI「系统 → 备份/升级 → 执行恢复出厂」操作。
>
> **本仓的守卫方式（与 hybrid 系不同，请勿混用）**：本仓是完整源码树，没有 `scripts/verify-critical.sh` / `scripts/selftest.sh` 那套 config/manifest 双阶段断言；它靠「**冻结基线 + `docs/baseline.sha256` 指纹强校验 + defconfig 显式选包 + 最终 `packages.manifest` 实证**」守住复位键与网络能力。任何受保护文件（defconfig、workflow、scripts、files）被改动都会让 CI 在进入编译前 fail-fast，提示重新生成指纹——因此跟随上游带来的是重新构建与复验，不是守卫退化。核对某个 Release 是否带齐驱动，最直接的办法是看该 Release 的 `packages.manifest` 里有没有 `kmod-iio-rockchip-saradc` / `kmod-saradc-rockchip`。

#### 复位键行为层修复（2026-11-29 真机复验）

> **为什么改用户态脚本**：刷入 11.28-r1 后反馈「按复位键不起作用」。SSH 逐层取证显示内核链路**完全正常**——`CONFIG_KEYBOARD_ADC=y`、`CONFIG_ROCKCHIP_SARADC=m`、`kmod-iio-rockchip-saradc` 已加载，`/dev/input/event0` 上报 `EV_KEY / KEY_RESTART(408)` 的完整按下与释放，`button-hotplug → procd → /etc/rc.button/reset` 分发也在工作（短按确实重启、长按确实恢复出厂）。真正的断点在 `base-files` 默认脚本：只在 `SEEN < 1` 重启、`SEEN ≥ 5` 恢复出厂，**1~4 秒既不动作也不反馈**，用户因此误判按键失效。
>
> 本版本投递 G68 定制 `/etc/rc.button/reset`：任何 `<5s` 的按压都执行重启（盲区归零）；`pressed` 时 `return 5` 让 procd 在 5 秒后以 `ACTION=timeout` 回调，落下长按标志并触发 failsafe LED 提示，`released` 时「标志存在 **或** `SEEN ≥ 5`」即恢复出厂（长按判定不再依赖 `SEEN` 精度）；每次动作都写 `logger -t g68-reset`，可用 `logread | grep g68-reset` 复核。恢复出厂命令按基座自适应（iStoreOS 用 `firstboot -y`，OpenWrt 系用 `jffs2reset -y`）。
>
> **守卫**：`selftest.sh` 断言定制脚本存在、与 `files/` 投递逐字节一致、含 `return 5` / `g68_reboot` / `g68_factory_reset`、且**禁止** `<1s` 专属分支；`verify-critical.sh` 的 `RESET_KEY` 扩为 `kmod-iio-rockchip-saradc` + `kmod-button-hotplug` + `kmod-input-core`（fcm 另含 `kmod-input-adc-keys`），在 defconfig 后的 `.config` 与最终 `packages.manifest` **双阶段 fail-fast**；hybrid/DSA 另校验上游 `config-6.6` 的 `CONFIG_KEYBOARD_ADC=y` / `CONFIG_INPUT_EVDEV=y` / `CONFIG_IIO=y`，防跟随上游时静默退化。standalone 无这套脚本，改由 `docs/baseline.sha256` 冻结新文件指纹。

#### 电源灯频率反馈（2026-11-29）

> **为什么用电源灯**：外壳标 `SYS` 的下方灯在四仓 DTS、三份公开 DTS、飞牛 `fn-g18.dtb`、魔改镜像内 DTB、原机 WayOS SPI 备份里**都没有设备树节点**；SoC GPIO 候选 `gpio0 21 / 23 / 18 / 16` 逐脚受控实测（含 `pwmchip1` 两种极性）均不能点亮，判定它不在 RK3568 的 GPIO 上。为避免继续写运行时 GPIO 造成设备失联，本版本放弃第二颗灯，改用**已声明且内核已实证可控**的 `led-power`（上灯 / 电源灯）。
>
> | 按压阶段 | 电源灯表现 | 松开后动作 |
> | --- | --- | --- |
> | 平时 | **常亮**（`default-on`） | — |
> | 按下（未到 5 秒） | **慢闪** 200ms 亮 / 800ms 灭 | 普通重启，**保留全部配置** |
> | 按住满 5 秒（`ACTION=timeout`） | **快闪** 80ms 亮 / 80ms 灭 | **恢复出厂设置** |
>
> 实现只用 `/sys/class/leds/led-power` 的 `timer` trigger（真机 `/proc/config.gz` 实证 `CONFIG_LEDS_TRIGGER_TIMER=y`），**不写 `/sys/class/gpio`、不改 pinmux、不改 DTS、不触碰第二颗灯**。所有 LED 写操作都静默容错，LED 反馈是附加层，绝不会阻断 `reboot` / `firstboot`。同时不再调用 `/etc/diag.sh` 的 `set_state failsafe`，避免它争抢同一颗灯把两档频率覆盖掉。动作前保留 1 秒闪烁，保证短按也能看清一次完整慢闪。
>
> **守卫**：hybrid 系 `selftest.sh` 锁定 `g68_led_mode`、两档 `delay_on/off` 数值、`default-on` 恢复、`led-power` 路径，并**禁止**脚本出现裸 GPIO 写入、diag.sh 的 failsafe 状态函数或引用未声明的 `led-sys`；standalone 无该脚本，由 `docs/baseline.sha256` 冻结脚本指纹。

> **说明**
> - 恢复出厂只清除用户配置（`/overlay`），**不会抹掉固件本身，也不会退回旧版本**；完成后需重新走初始化设置。
> - 旧版固件因 DTS 把该键映射为 `KEY_F12`，系统运行时按复位键**没有任何反应**；新版本已修复，并在 `scripts/selftest.sh` 加了正向 + 反向守卫（必须为 `KEY_RESTART`、禁止 `KEY_F12` 残留），防止上游更新把它改回去；本仓另由 `docs/baseline.sha256` 基线指纹强校验锁定 defconfig 与设备层，并在最终 `packages.manifest` 实证 SARADC 驱动已进镜像。
> - **MaskROM 与恢复出厂互不冲突**：前者是上电瞬间 U-Boot 的行为，后者是 Linux 系统运行时的行为；因此刷机流程（第五节）保持不变。
> - 判断依据见 G68 定制 `/etc/rc.button/reset`：`SEEN < 5` 重启、`SEEN ≥ 5`（或 5s timeout 标志）恢复出厂；每次动作都会写日志，复核命令 `logread | grep g68-reset`。
> - **旧版固件刷入后不要反复按 2~4 秒**：那正是默认脚本的静默盲区；本版本已消除，若仍在用旧固件请按住满 5 秒再松开，或直接 SSH 执行 `firstboot -y && reboot`。

> **本节是新旧版本差异最容易被忽略的地方，请按序号操作。**

> ⚠️ **首次刷机后请勿着急——full 版需要等待约 5～8 分钟。** full 版首次启动会自动运行内置脚本（初始化 uci-defaults、服务编排、LAN 地址设置等），脚本执行完毕后会**自动重启一次**完成初始化。期间管理页面打不开、网口灯闪烁、看似"没反应"均属正常，**不是固件故障**。请耐心等待 5～8 分钟、待自动重启完成后再开始下面的配置；期间**不要断电、不要反复重启、不要急于判定刷机失败**。generic 版不含这些脚本，无此等待过程。

1. **登录并改密码（第一步）。** 浏览器访问 `http://192.168.100.1` → 系统 → 管理权 → 修改密码（默认是空密码，必须第一时间设置）：

   ```sh
   passwd root
   uci set system.@system[0].timezone='CST-8'; uci set system.@system[0].zonename='Asia/Shanghai'
   uci commit system
   ```

2. **确认上网。** WAN 接上级路由 LAN（默认 DHCP），验证 LAN / DHCP / 外网与软件源：

   ```sh
   ping -c3 223.5.5.5 && opkg update
   ```

3. **磁盘（可选，按需）。** NVMe 有文件系统会自动挂到 `/mnt/nvme0`；空白盘 / 要改分区请手动规划：

   ```sh
   # 方式A：界面  系统 → 挂载点（或 系统 → Partition Expansion）
   # 方式B：命令行（eMMC 划 ext_relay + Data；下面数值仅为示例，请按实际容量调整）
   parted -s /dev/mmcblk0 unit MiB mkpart extended 4598 100%
   parted -s /dev/mmcblk0 unit MiB mkpart logical ext4 4599 55798
   parted -s /dev/mmcblk0 unit MiB mkpart logical ext4 55799 100%
   reboot                                    # 必须！内核才认新分区
   mkfs.ext4 -F -m 0 -L ext_relay /dev/mmcblk0p5
   mkfs.ext4 -F -m 0 -L Data      /dev/mmcblk0p6
   mkdir -p /mnt/ext_relay /mnt/data
   mount -t ext4 /dev/mmcblk0p5 /mnt/ext_relay
   mount -t ext4 /dev/mmcblk0p6 /mnt/data
   block detect > /etc/config/fstab && uci commit fstab
   ```

4. **Docker 数据目录（默认 `/opt/docker` 在 4 GiB overlay，必须改）。**

   ```sh
   uci set dockerd.globals.data_root='/mnt/nvme0/docker'   # 或 /mnt/ext_relay/docker
   uci commit dockerd && /etc/init.d/dockerd restart
   docker info | grep -i 'docker root dir'
   ```

5. **iStore 安装位置。** iStore → 安装弹窗「存储位置」选已挂载的盘（如 `/mnt/nvme0`）；程序本体固定进 `/overlay`，装前看 `df -h /overlay`。
6. **收尾。** `firstboot-status` 全绿 → 系统 → 备份/升级 → 生成配置备份并妥善保存。

> 完整分步（含每个 LuCI 菜单路径）见 [docs/first-boot-checklist.md](docs/first-boot-checklist.md)。

---

## 二、技术实现（进阶）

<!-- 2026-11-29 电源灯双频反馈 --> 复位键的**可视反馈**同样受守卫：hybrid 系 `selftest.sh` 锁定 `led-power` 的慢闪 200/800ms（重启）与快闪 80/80ms（恢复出厂）、`default-on` 恢复路径，并禁止裸 GPIO 写入与 diag.sh 的 failsafe 状态函数争抢；standalone 由 `docs/baseline.sha256` 冻结脚本指纹。该实现零 GPIO 操作、零 DTS 改动，跟随上游时只允许「重建并复验」，不得退回无声按压。

<!-- 2026-11-29 复位键行为层守卫 --> 系统运行时复位键除了「驱动链齐备」，**行为层**同样受守卫：`selftest.sh` 锁定定制 `/etc/rc.button/reset`（消除 1~4s 静默盲区、5s timeout 双触发长按判定、每次动作写 `g68-reset` 日志），`verify-critical.sh` 的 `RESET_KEY` 覆盖 `kmod-iio-rockchip-saradc` / `kmod-button-hotplug` / `kmod-input-core` 全链并做 config + manifest 双阶段断言；standalone 由 `docs/baseline.sha256` 冻结脚本指纹。跟随上游是「重建并复验」，不是守卫退化。

### 10.1 构建与发布

- **自动构建**：GitHub Actions 每周六 **02:00 CST**定时构建，也可在 Actions 手动触发（可改 defconfig / 附加配置 / rootfs 大小）。
- **两个变体**：full 构建成功后自动追加触发 generic 追编，两者发布在**同一个 Release**。
- **产物**：`*.img.gz` + `sha256sums` + `uboot.config`，免登录直链发布到 Release。
- **配置可复现**：冻结基线 + CI 指纹校验（改动会被拦下），上游 feeds / 插件更新在下一次定时构建中自动带入。`docs/baseline.sha256` 覆盖两个 `defconfig`、两个 workflow、`scripts/gen_image_generic.sh` / `release-append-lib.sh` 与 `files/` 下的设备层脚本；任何受保护文件被改动，`build-g68-plus-docker.yml` 会在进入编译前 `sha256sum -c` 失败并阻断，须执行 `scripts/update-baseline.sh` 重新生成指纹后再提交。**改 README / docs 文档不会触发这条校验，也不会触发构建**（`push.paths` 只含两个 defconfig）。

### 10.2 关键机制

- **长按 Reset → MaskROM**：沿用上游设备的按键链路，断电按住 Reset 上电可被 RKDevTool 识别（也支持短接测试点兜底），u-boot 预编并归档 `.config`；workflow 另用 `grep` 断言 `.config` 中 `ROCKCHIP_BOOT_MODE_REG` / `ADC` / `SPL_ADC` / `SARADC_ROCKCHIP` / `CMD_ROCKUSB` 等关键符号存在，防止上游改动悄悄摘掉按键链路。
- **零自动磁盘操作**：不因磁盘操作自动分区 / 格式化 / 重启；只自动挂载已有文件系统，把数据安全交给你。
- **full / generic 裁剪**：构建时按 variant 裁剪内置脚本 / 配置——full 带初始化脚本（首启自动配置并重启一次），generic 为纯应用手动配置。
- **分区表校验**：构建过程校验镜像分区布局，避免写出不可用的整盘镜像。
- **复位键驱动链与守卫**：`defconfig/g68-plus-istoreos.config` 显式选中 `kmod-iio-rockchip-saradc` + `kmod-saradc-rockchip`（ImmortalWrt 命名）+ `kmod-iio-core`，配合 DTS `recovery-key` → `KEY_RESTART` 与 `/etc/rc.button/reset`，系统运行时长按 ≥ 5 秒恢复出厂。本仓是完整 ImmortalWrt 源码树，**没有** hybrid 系 `verify-critical.sh` / `selftest.sh` 的 config/manifest 双阶段断言，改为「冻结基线 + `docs/baseline.sha256` 指纹强校验 + defconfig 显式选包 + 最终 `packages.manifest` 实证」四重锁定：`g68-plus-2026.11.29-r34` 起的 Release manifest 已实证含 `kmod-iio-rockchip-saradc` 与 `kmod-saradc-rockchip`。早期固件缺驱动且键码为 `KEY_F12`，系统运行时复位键无反应、无法在线补救。

### 10.3 构建流水线

```text
触发（schedule 周六 02:00 CST / push defconfig / workflow_dispatch / repository_dispatch）
   │
   ▼
build（单一主作业，顺序执行）
   检出源码 → 单元测试(发布逻辑) → 校验配置与目标
   ▼
安装依赖 → 生成 feeds.conf（官方源）→ 更新并安装官方 feeds
   ▼
引入第三方 feed（选择性安装）+ 本地单包（filetransfer / partexp / menusort）
   ▼
写入构建信息 /etc/g68-build → 按 variant 裁剪内置脚本（full / generic）
   ▼
应用 defconfig + 附加配置 + rootfs 大小 → make defconfig → make prereq → 校验附加包
   ▼
缓存 dl / ccache → 下载源码 → 构建工具链 → 预编 u-boot 并归档 .config
   ▼
编译固件 → 记录 rootfs 占用 → 校验镜像分区表 → 收集固件
   ▼
上传 artifact → 发布到 Release（免登录直链）→ full 成功后自动触发 generic 追编
   ▼
构建失败自动开 issue（同类复用）/ 成功自动关闭失败 issue
```

| 环节 | 职责 |
| --- | --- |
| 触发 | `schedule`（每周六 02:00 CST）、`push`（defconfig / workflow 变更）、`workflow_dispatch`（可改配置 / rootfs 大小）、`repository_dispatch` |
| `build` | 单一主作业：feeds 与第三方包、variant 裁剪、配置归一化与校验、工具链、u-boot 预编、全量编译、镜像分区表校验、发布 Release |
| `publish-release.yml` | 独立发布作业（仅手动 / API 触发）：下载构建产物 → 解出固件与校验文件 → 复用 `release-append-lib` 上传到 Release |
| variant 追编 | full 成功后自动触发 generic 追编，两变体发布在同一个 Release |
| issue 联动 | 构建失败自动开 issue（同类复用不重复），成功时自动关闭失败 issue |

触发方式：`schedule`（每周定时）、`push`（配置变更）、`workflow_dispatch`（手动）、`repository_dispatch`（外部触发）；发布另有独立的 `publish-release.yml`。

### 10.4 仓库结构

```text
defconfig/                g68-plus-docker.config（基础）+ g68-plus-istoreos.config（附加）
files/etc/                品牌、i18n、ttyd、g68 内置脚本与 init.d
docs/                     build-guide / first-boot-checklist / packages / invariants / builtin-list
                          baseline.sha256（冻结基线指纹，改动受保护文件须重新生成）
docs/scripts/             bootstrap-remote.sh / setup-router.sh / docker-apps.sh
.github/workflows/        build-g68-plus-docker.yml（构建）/ publish-release.yml（发布）
config/                   OpenWrt 构建配置框架
```

### 10.5 不变量（任何改动都不得破坏）

1. 设备适配以 fork 上游基线为准，品牌 / 网络 / 按键能力不回退；
2. 不做自动分区 / 格式化，不因磁盘操作自动重启；
3. 默认 LAN `192.168.100.1`、root 空密码（首启提示改密）；
4. 配置基线 + 指纹校验，构建可复现；
5. full / generic 同 Release 发布，差异在 `docs/builtin-list.md` 记录；
6. **复位键与网络能力不回退**：`defconfig/g68-plus-istoreos.config` 必选 `kmod-iio-rockchip-saradc` / `kmod-saradc-rockchip` / `kmod-iio-core`，DTS 复位键必须为 `KEY_RESTART`（禁 `KEY_F12`），最终 `packages.manifest` 必须实证含 SARADC 驱动；任何受保护文件改动先过 `docs/baseline.sha256` 指纹校验，禁止以「跳过校验」方式放行。跟随上游 feeds 带来的是重建与复验，不是守卫退化。

---

## 十一、本地构建

```sh
git clone https://github.com/iiibeloved/immortalwrt-rk356x-standalone.git
cd immortalwrt-rk356x-standalone
cp defconfig/g68-plus-docker.config .config
# 如需 iStoreOS 风格附加配置，合并 defconfig/g68-plus-istoreos.config
cat defconfig/g68-plus-istoreos.config >> .config
make defconfig && make -j"$(nproc)"
```

产物：`bin/targets/rockchip/armv8/*nsy_g68-plus*sysupgrade.img.gz`

> 省事做法：直接在 Actions 页面「Run workflow」手动触发，可在线调整 defconfig / rootfs 大小并自动发布到 Release。

---

---

> 本文为历史排查与实现记录的可追溯归档。若实现细节与 README / 当前代码不一致，以仓库代码与 Release 产物为准。
