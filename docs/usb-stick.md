# 让 Android 手机像 U 盘一样工作

## SimpleBoot 3.3 的 USB 设计说明

---

## 1. 问题

SimpleBoot 通过 Linux 的 configfs + `f_mass_storage` 把手机模拟成一个 USB 大容量存储设备（U 盘）。实际使用中有两类场景：

| 场景 | 表现 |
|---|---|
| 先让主机开机，再插入手机 | 通常可用 |
| 线一直连着，主机冷启动 / 重启 | 主机固件（bootloader、引导器、启动菜单）经常发现不了这个盘 |

第二类场景才是“像 U 盘一样”的真正要求：**不依赖任何手动时序，不需要重插线，主机每次上电都应该发现它。**

目标因此很明确：让手机在电气层和协议层都表现得和一只普通 U 盘没有区别，尤其要能通过主机固件阶段（此时 Android 用户态和 SimpleBoot App 可能都还没运行）的枚举。

---

## 2. 真 U 盘与手机的本质区别

USB-C 的发现链条是固定的，**供电方向由主机决定**：

```
设备呈现 Rd（CC 下拉，表示“我是设备，请给我 VBUS”）
  → 主机检测到 Rd，切换到 source，输出 5V VBUS
    → 设备检测到 VBUS，接上 D+ 上拉（或 SS 端接）
      → 主机 xHCI 检测到 connect，开始枚举
```

真 U 盘在整条链路上是一个**完全被动的器件**：

| 维度 | 真 U 盘 | 未修改的 Android 手机 |
|---|---|---|
| 供电 | 无源，完全由主机 VBUS 供电 | 自供电，始终有电 |
| CC 呈现 | 只有 Rd，永远不驱动 Rp | 默认 DRP，会周期性翻转，可能变成 source |
| PD 通信 | 不参与 | PD 引擎会协商 |
| USB 角色 | 永远不是 host | 可能进入 host（xHCI） |
| 状态 | 掉电即彻底复位 | 跨 VBUS 掉电/上电保留状态 |
| 数据角色切换 | 不存在 | 存在 host↔peripheral 切换 |

手机“更聪明”，恰恰是它在主机固件眼里不像 U 盘的原因。

---

## 3. 根因分析

### 3.1 Type-C 角色反转

手机和主机（尤其是同样支持 DRP 的设备）都可能在 CC 上竞争 source 角色。一旦手机先赢了，手机成为 source/host，主机反而成为 sink/device，主机端自然看不到任何 U 盘。

真 U 盘没有这个问题：它只呈现 Rd，永远把 source 角色留给主机。

### 3.2 状态残留：DRP 会被反复恢复

即使通过 `port_type` 把端口强制成 sink，PD 引擎也会在**每次断开事件**中把 CC 重新设回 DRP（`POWER_SUPPLY_TYPEC_PR_DUAL`）。而“主机冷启动”对手机来说正是一次 VBUS 掉电 + 上电：

```
主机断电 → VBUS 消失 → PD 引擎处理 disconnect → CC 恢复 DRP
主机上电 → 手机开始 DRP 翻转 → 主机看到一个“会自己变 source 的设备”
         → 主机固件的端口策略可能选择不给 VBUS / 不枚举
```

真盘没有状态机：VBUS 消失它就彻底没电，VBUS 回来它从零开始只呈现 Rd。

### 3.3 host → peripheral 切换本身是脆弱的

如果手机已经进入 host 模式（xHCI host 栈已启动），再切回 device，需要拆掉整个 host 控制器。这条路径涉及 hub 的断开、工作队列的 flush 和大量时序，比“一直做 device”复杂得多，也更容易丢事件或卡住。

而真 U 盘根本不存在“切换角色”这件事。

---

## 4. 设计原则

让手机**退化**成一只被动 U 盘：

1. 端口从内核启动起就是**固定 sink**，只呈现 Rd，永不 DRP、永不 Rp；
2. **永不输出 VBUS**，供电完全由主机决定；
3. **永不初始化 host / xHCI**，从根源上消除角色切换；
4. VBUS 掉电/上电不改变端口的 sink 身份，主机每次上电看到的都是同一个“哑设备”；
5. 大容量存储 gadget 由 SimpleBoot 独占，避免 Android 的 USB 栈改写。

前四条是内核职责，第五条是 App 职责。

---

## 5. 内核改动：device-only 端口

文件：`drivers/usb/pd/policy_engine.c`

新增模块参数：

```c
static bool device_only = true;
module_param(device_only, bool, 0644);
MODULE_PARM_DESC(device_only, "Keep the Type-C port a fixed sink (device only)");
```

默认开启。运行时可通过
`/sys/module/policy_engine/parameters/device_only` 读写。

在 `device_only` 为真时，PD 引擎做以下约束：

### 5.1 probe 阶段即固定 sink

Type-C class 端口注册完成后、状态机启动前，直接把充电器的
`POWER_SUPPLY_PROP_TYPEC_POWER_ROLE` 写成 `PR_SINK`。

这样在用户态（Android、SimpleBoot App）还没起来之前，端口就已经是 sink。
这一点很关键：主机固件的启动往往早于 Android 用户态。

### 5.2 永不请求 source

`set_power_role()` 中，任何 `PR_SRC` 请求都被改写为 `PR_SINK`。

### 5.3 不抢 source

`usbpd_process_typec_mode()` 检测到对端是 sink（对方呈现 Rd）时，
`device_only` 模式下不再把 `current_pr` 切成 `PR_SRC`，直接返回。

### 5.4 不启动 host 栈

`start_usb_host()` 在 `device_only` 模式下直接返回，不写 `EXTCON_USB_HOST`，
不触发充电器的 OTG 升压，也不会创建 xHCI host。

于是 USB 控制器从启动起就停留在 peripheral 模式，不存在 host→device 的切换。

### 5.5 断开事件后保持 sink

PD 引擎原本在每次 disconnect 时：

```c
if (pd->forced_pr != PR_NONE)
        val = pd->forced_pr;
else
        val = POWER_SUPPLY_TYPEC_PR_DUAL;   /* 恢复 DRP */
```

`device_only` 模式下改为：

```c
else if (device_only)
        val = POWER_SUPPLY_TYPEC_PR_SINK;   /* 永远保持 sink */
```

并且不再清除 `forced_pr`，让它持续为 `PR_SINK`。这样 VBUS 掉电/上电、
主机重启都不会把端口带回 DRP。

### 5.6 port_type 写入的语义

`port_type`（`/sys/class/typec/portN/port_type`）是标准 Typec class 接口：

- 写 `dual`：`device_only` 模式下仍保持 sink，不恢复 DRP；
- 写 `sink`：直接把充电器配置为 sink（`set_power_role(PR_SINK)`），
  跳过原本“先断开、等重连、超时回退”的流程；
- 任何超时回退路径也保持 sink，绝不回 DRP。

### 5.7 效果

从内核 probe 开始，端口就满足：

- CC：稳定 Rd；
- VBUS：不输出；
- 角色：device/peripheral；
- host 栈：不存在；
- 跨 VBUS 周期：身份不变。

在主机看来，这和一只真 U 盘的电气表现一致。

---

## 6. App 改动：SimpleBoot 3.3

内核负责“端口像 U 盘”，App 负责“设备像 U 盘”。

### 6.1 自建 gadget，不复用 Android 的 g1

- 独立的 gadget 目录：`/config/usb_gadget/simpleboot`
- 明确的 VID/PID、`MaxPower = 500`、`bmAttributes = 0x80`
- 描述符和功耗声明与真实大容量存储设备一致

### 6.2 UDC 独占

挂载时：

1. 记录当前占用 UDC 的 gadget（victim）及其 UDC；
2. 短暂 detach，确保 Android 的 USB 栈不会同时操作；
3. 创建并绑定 SimpleBoot 自己的 gadget；
4. 卸载时反向恢复 victim。

### 6.3 守护服务

Android 的 `UsbDeviceManager` / USB Gadget HAL 可能在 VBUS 事件后重新施加
functions，覆盖 SimpleBoot 的 gadget。前台守护服务定期校验：

- gadget 仍绑定在 UDC 上；
- LUN 仍指向目标镜像；
- 配置链接仍然存在。

发现被改写就重新断言。

### 6.4 角色提示（双保险）

- 挂载时：写 `/sys/class/typec/port0/port_type = sink`
- 卸载时：写回 `dual`，恢复手机正常的 DRP 行为

内核的 `device_only` 已经保证端口从启动起就是 sink，这一层用于：
App 运行期间被外部改写后的自愈，以及卸载时恢复原状。

### 6.5 状态持久化

保存 victim gadget/UDC、USB 模式、LUN 等状态，
进程被杀或重新挂载后可以正确恢复。

### 6.6 CD-ROM 上限

`f_mass_storage` 的 CD-ROM 容量上限为 `256 × 60 × 75` 扇区（约 2.2 GiB），
超过则拒绝挂载并给出提示。

---

## 7. 改动后的冷启动流程

线一直连着，主机断电/上电：

```
主机断电
  └─ VBUS 消失
     └─ 手机：端口仍为 sink（Rd），gadget 已绑定但 UDC 未 attach
        （没有 VBUS，不接 D+ 上拉，符合规范）

主机上电
  └─ 主机检测到 Rd，切 source，输出 VBUS
     └─ 手机检测到 VBUS，接上 D+ 上拉
        └─ 主机 xHCI 枚举，读取 mass storage LUN
           └─ 主机固件/系统看到 U 盘

主机再次断电/上电
  └─ 重复上述过程，无需拔插
```

整个过程中手机没有角色切换、没有 VBUS 输出、没有 DRP 翻转。

---

## 8. 取舍与恢复 host 模式

`device_only=1` 时，手机不能作为 USB host（OTG）使用。这是有意的：
U 盘不会去当 host。

需要 OTG 时：

1. `echo 0 > /sys/module/policy_engine/parameters/device_only`
2. `echo dual > /sys/class/typec/port0/port_type`
3. 再连接 OTG 设备

也可以修改内核默认值（`device_only = false`）重新编译。
SimpleBoot 挂载期间应保持 `device_only=1`。

---

## 9. 限制

- `f_mass_storage` 只支持 BOT、单 LUN；CD-ROM 上限约 2.2 GiB。
- 本方案不改变主机侧行为：主机必须愿意 source VBUS。
  正常的 PC、笔记本、支持 USB 启动的固件都满足这一点。
- 某些主机的 Type-C 数据 mux 由主机侧固件/驱动控制，
  设备无法干预；这不属于设备端能解决的范围。
- 手机仍会以 sink 身份参与 PD 协商（这是合规且必要的），
  只是不再竞争 source 角色。

---

## 10. 关键代码位置

内核：

- `drivers/usb/pd/policy_engine.c`
  - `device_only` 模块参数
  - `usbpd_probe()`：注册后固定 sink
  - `set_power_role()`：source 请求改写为 sink
  - `usbpd_process_typec_mode()`：不抢 source
  - `start_usb_host()`：不启动 host
  - disconnect 处理：保持 sink、保留 `forced_pr`
  - `usbpd_typec_port_type_set()`：DRP/SNK 语义

App：

- `MountController`：gadget 创建/绑定/恢复、UDC 独占、`port_type` 提示
- `MountGuardService`：前台守护、重新断言
- `MountStateStore`：挂载状态持久化
- `AndroidManifest.xml`：前台服务与通知权限

---

## 11. 相关仓库

- 内核补丁（本仓库）：<https://github.com/acd407/android-usbpd-fixed-sink>
  （`patches/0001-usbpd-device-only-sink.patch`，README 中有 apply/编译/验证说明）
- App：<https://github.com/acd407/SimpleBoot>

App 侧改动可以独立使用；内核补丁负责“从 probe 起就是固定 sink”，
两者合起来才能做到不拔线的冷启动。

---

## 12. 一句话总结

> 真 U 盘之所以“任何电源时序都能用”，是因为它没有状态、没有角色、永远只呈现 Rd。
> SimpleBoot 3.3 做的事，就是让手机的 Type-C 端口在电气层退化回同样被动的 sink，
> 并把大容量存储 gadget 从 Android 的 USB 栈手里接管过来。
