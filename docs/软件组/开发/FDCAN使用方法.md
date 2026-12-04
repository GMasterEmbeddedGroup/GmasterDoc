# FDCAN 与 GSRL_H7 使用指南

---

## 1. FDCAN 简介

### 1.1 一句话

**FDCAN = CAN FD 控制器**。协议上就是 "CAN with Flexible Data-rate"：仲裁阶段和经典 CAN 完全一样，但在数据段可以切换到更高的速率。

对我们来说，它带来的唯一实际收益是：**同样一帧数据，传输时间更短**。

### 1.2 和经典 CAN 的区别

| 项目 | 经典 CAN | CAN FD |
|---|---|---|
| 仲裁段速率 | 1 Mbps（典型） | 1 Mbps（不变） |
| 数据段速率 | 与仲裁段相同 | 可切换（本项目 5 Mbps） |
| 最大负载 | 8 字节 | 64 字节（**本项目仍只用 8 字节**） |
| CRC | 15 位 | 17 / 21 位 |
| 远程帧 | 支持 | 不支持 |
| 需要额外配置 | — | 数据段时序 + TDC |

### 1.3 速度提升从哪来

FD 帧里有一个 **BRS 位**（Bit Rate Switch）：

```text
经典帧：  [仲裁段 1M] [数据段 1M] [CRC/ACK 1M]
FD 帧：   [仲裁段 1M] [BRS=1] [数据段 5M] [回到 1M 收尾]
```

所以：

- **仲裁段仍是 1 Mbps** —— 总线的优先级仲裁逻辑和经典 CAN 完全一样；
- **只有数据段加速** —— 8 字节负载在 5 Mbps 下传输，整帧耗时明显缩短。

8 字节帧耗时（估算）：

| 帧类型 | 耗时 |
|---|---|
| 经典 CAN，1 Mbps | ≈ 111–130 µs |
| CAN FD，1M 仲裁 / 5M 数据 | ≈ 50–60 µs |

即大约 **2~2.5 倍** 的提升。1 kHz 控制周期下，总线占用从 ~12% 降到 ~5%。

> 负载越长收益越大，但达妙 MIT 协议固定 8 字节，所以我们不追求长帧。

### 1.4 两个必须记住的前提

**① FD 节点能收经典帧，经典节点收不了 FD 帧。**

```text
电机在 FD 模式  ←  收到经典帧：✅ 能收（仲裁段都是 1M）
电机在经典模式  ←  收到 FD 帧：❌ 判为格式错误 → 不发 ACK → TEC 飙升 → bus-off
```

这条不对称性是最容易踩的坑：**发 FD 帧之前，必须确认对端确实在 FD 模式**。

**② 同一条总线上的帧格式必须统一。**

一个节点发 FD、另一个只支持经典，整条总线都会进入错误状态。所以库里的帧格式是按"总线"配置的，不是按"电机"随便配。

### 1.5 为什么我们只用 8 字节

达妙电机的 MIT 协议固定 8 字节（位置/速度/KP/KD/力矩打包），所以：

- `DataLength` 固定 `FDCAN_DLC_BYTES_8`；
- 不使用 64 字节长负载；
- 收益只来自"数据段 5 Mbps"。

---

## 2. GSRL_H7 中的 FDCAN

### 2.1 分层结构

```text
应用层（Task）
   │  CAN_Init / CAN_Send_Data / CAN_SwitchBaud
   ▼
驱动层 drv_can.c
   │  通用CAN传输：初始化、收发、同步请求、按计划发帧
   ▼
设备层 dvc_motor.*
   │  Motor：帧模式（CLASSIC / FD_NO_BRS / FD_BRS）
   │  MotorDamiao：达妙协议（MIT 打包、反馈解析、寄存器帧生成）
   ▼
HAL / CubeMX（fdcan.c）
```

**职责划分**（很重要）：

- 驱动层**不认识任何具体电机**，只认"帧"和"时序"；
- 电机层**不持有 CAN 句柄**，只生成协议帧；
- 应用层负责把两者接起来。

### 2.2 驱动层 API（`drv_can.h`）

| 函数 | 作用 |
|---|---|
| `CAN_Init(hfdcan, callback)` | 初始化滤波器、启动外设、注册接收回调（每路总线调用一次） |
| `CAN_Send_Data(hfdcan, &header, data)` | 发送一帧（经典/FD 由 header 决定） |
| `CAN_FillClassicTxHeader(&header, id)` | 填一个"标准帧 + 经典格式 + 8 字节"的发送头 |
| `CAN_Request(...)` | **同步请求**：发一帧，等一帧匹配的回复，超时返回 |
| `CAN_Query(hfdcan, &query, &value)` | 在 `CAN_Request` 基础上按偏移取出一段字节（小端） |
| `CAN_SwitchBaud(hfdcan, &plan)` | **通用速率切换**：先查 → 按阶段发帧 → 回读校验 |

关键数据结构：

```c
typedef struct {
    FDCAN_RxHeaderTypeDef header;
    uint8_t data[8];
} can_rx_message_t;              // 接收帧（传给回调）

typedef struct {
    FDCAN_TxHeaderTypeDef header;
    uint8_t data[8];
} CAN_Frame_t;                   // 待发送的一帧（内容由上层定义）
```

### 2.3 接收路径

```text
FDCAN2 接收中断
   ├─ 若该帧匹配"正在等待的同步请求" → 直接交给请求方，不再往下传
   └─ 否则 → 放入队列 + 调用注册的回调
```

所以：**普通反馈帧走回调；寄存器回复帧被同步请求截走**，不会污染电机的反馈解析。

> 驱动内部还有一个 16 深的队列，但本工程实际使用的是回调路径；写业务时建议统一用回调。

### 2.4 帧模式（设备层）

```cpp
enum class CanFrameMode : uint8_t {
    CLASSIC = 0,   // 经典 CAN
    FD_NO_BRS,     // FD 帧但不加速（数据段仍 1M）
    FD_BRS         // FD 帧 + BRS（数据段 5M，本项目的目标模式）
};

void setCanFrameMode(CanFrameMode mode);   // public
```

两种设置方式：

```cpp
// ① 构造时确定（推荐）
MotorDM4310 motor(0x08, 0x04, PMAX, VMAX, TMAX, &pid, Motor::CanFrameMode::FD_BRS);

// ② 运行期切换（例如波特率改过之后）
motor.setCanFrameMode(Motor::CanFrameMode::FD_BRS);
```

> 电机对象发出的控制帧会**自动带上当前帧模式**，业务代码不需要管 header。

### 2.5 达妙寄存器 / 波特率能力（`MotorDamiao`）

`MotorDamiao` 是达妙协议层，`MotorDM4310 / DM4340 / DM8009P` 都继承它。

| 接口 | 作用 |
|---|---|
| `buildBaudSwitchPlan5M(BaudPlan&)` | 生成"切到 5 Mbps FD"的完整帧计划（纯数据） |
| `buildBaudSwitchPlan1M(BaudPlan&)` | 生成"退回 1 Mbps 经典"的帧计划 |
| `buildBaudQuery(CAN_Query_t&)` | 生成"读当前波特率"的查询帧 |
| `setMotorZeroPosition()` | 设置零点 |

> `BaudPlan` 必须由调用者持有（内部是指针），生命周期要覆盖 `CAN_SwitchBaud` 调用。
> 达妙官方手册中"CAN Baud Rate Configuration"章节说明了码值与切换行为，链接见第 6 节。

---

## 3. 典型用法

### 3.1 初始化 + 周期收发

```cpp
/* ① 初始化总线（每路一次） */
CAN_Init(&hfdcan2, dm4310CanRxCallback);

/* ② 构造电机，指定帧模式 */
MotorDM4310 motor(0x08, 0x04, 3.1415926f, 30.0f, 10.0f,
                  &pid, Motor::CanFrameMode::FD_BRS);

/* ③ 接收回调（中断里调用） */
extern "C" void dm4310CanRxCallback(can_rx_message_t *pRxMsg)
{
    motor.decodeCanRxMessageFromISR(pRxMsg);
}

/* ④ 周期任务：1 kHz 发控制帧 */
void controlTask()
{
    motor.openloopControl(0.0f);          // 或角度/速度/力矩闭环
    CAN_Send_Data(&hfdcan2,
                  (FDCAN_TxHeaderTypeDef *)motor.getMotorControlHeader(),
                  (uint8_t *)motor.getMotorControlData());
}
```

### 3.2 切换波特率（5M ⇄ 1M）

```cpp
/* 应用层编排：电机生成帧 → 驱动执行 → 同步帧格式 */
static bool setBaud5M(MotorDamiao &motor)
{
    MotorDamiao::BaudPlan plan;
    if (!motor.buildBaudSwitchPlan5M(plan)) {
        return false;
    }
    CAN_SwitchResult_t r = CAN_SwitchBaud(&hfdcan2, &plan.plan);
    if (r == CAN_SWITCH_OK || r == CAN_SWITCH_ALREADY) {
        motor.setCanFrameMode(Motor::CanFrameMode::FD_BRS);
        return true;
    }
    return false;
}
```

要点：

1. **必须先确认电机在线**（读得到寄存器），否则返回 `CAN_SWITCH_TIMEOUT`；
2. 已是目标值时返回 `CAN_SWITCH_ALREADY`，**不会发任何配置帧**；
3. 切换成功后**一定要 `setCanFrameMode`**，否则帧格式对不上会 bus-off；
4. 整个过程会阻塞约 0.5 s，**只在初始化阶段调用**。

---

## 4. 常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| 一发 FD 帧就 bus-off | 对端还在经典模式 | 先改对端波特率，再切帧模式 |
| 完全收不到任何反馈，`ECR.TEC` 持续上涨 | 无节点 ACK：电机没上电 / 线没接 / 收发器异常 | 先查供电和接线，再跑内部回环（见 `tsk_test.cpp` 的 `DM_TEST_LOOPBACK`） |
| 读寄存器超时 | 电机未就绪 / ID 错 / 仲裁速率不匹配 | 上电后轮询 2~3 s 再判断 |
| MCU 复位后前 1 秒没有反馈 | 电机需要约 1 s 才恢复响应 | 初始化时轮询读成功后再启动控制 |
| 回调里收到奇怪数据 | 没有按 ID 过滤 | 每帧先判断 `header.Identifier` |
| `CAN_Request` 返回 `BUSY` | 同一路总线有另一个同步请求 | 串行调用，不要并发 |

### 阻塞调用说明

`CAN_Request` / `CAN_Query` / `CAN_SwitchBaud` 都是**阻塞**的（内部 `vTaskDelay` 轮询）：

- 只能在 FreeRTOS **任务上下文**调用；
- 不能在中断、定时器回调、调度器启动前调用；
- 建议只在初始化阶段使用。

---

## 5. 速查

### 5.1 返回码

`CAN_RequestResult_t`：

| 值 | 含义 |
|---|---|
| `CAN_REQ_OK` | 收到匹配回复 |
| `CAN_REQ_TIMEOUT` | 超时 |
| `CAN_REQ_BUSY` | 总线已有请求 |
| `CAN_REQ_NO_BUS` | 实例未注册 |
| `CAN_REQ_TX_FAIL` | 发送失败 |

`CAN_SwitchResult_t`：

| 值 | 含义 |
|---|---|
| `CAN_SWITCH_OK` | 切换并校验通过 |
| `CAN_SWITCH_ALREADY` | 已是目标值，未发配置帧 |
| `CAN_SWITCH_TIMEOUT` | 查询无回复 |
| `CAN_SWITCH_BUSY` | 总线忙 |
| `CAN_SWITCH_TX_FAIL` | 发帧失败 |
| `CAN_SWITCH_VERIFY` | 回读不一致 |
| `CAN_SWITCH_INVALID_ARG` | 参数非法 |

### 5.2 达妙波特率码值（寄存器 `0x23`）

| 码值 | 波特率 | 码值 | 波特率 |
|---:|---|---:|---|
| 0 | 125K | 5 | 2M（FD） |
| 1 | 200K | 6 | 2.5M（FD） |
| 2 | 250K | 7 | 3.2M（FD） |
| 3 | 500K | 8 | 4M（FD） |
| 4 | **1M（经典，默认）** | 9 | **5M（FD）** |

> 码值 > 4 时电机进入 CAN FD；≤ 4 为经典 CAN。

### 5.3 错误寄存器

**ECR（`0x40`）**

| 位 | 名称 | 含义 |
|---|---|---|
| 7:0 | TEC | 发送错误计数器（持续上涨 = 没人 ACK） |
| 14:8 | REC | 接收错误计数器 |
| 23:16 | CEL | 历史错误日志计数 |

**PSR（`0x44`）**

| 位 | 名称 | 含义 |
|---|---|---|
| 2:0 | LEC | 上次错误码（0 无错、3 ACK、…） |
| 5 | EP | 错误被动 |
| 6 | EW | 错误警告 |
| 7 | BO | bus-off |

### 5.4 位时序公式

```text
位时间 = Prescaler × (1 + TimeSeg1 + TimeSeg2) / f_kernel
采样点 = (1 + TimeSeg1) / (1 + TimeSeg1 + TimeSeg2)
TDC 偏移 = DataTimeSeg1 × DataPrescaler      （仅数据段）
```

本项目 `f_kernel = 120 MHz`，仲裁段 1 Mbps、数据段 5 Mbps，采样点均 75%。

---

## 6. 参考

### 6.1 达妙官方手册

各型号用户手册位于官方 GitHub 仓库的 `manual/` 目录，**修改 CAN 波特率请看其中的 "CAN Baud Rate Configuration" 章节**（约第 20 页，随版本可能略有变化）：

| 型号 | 仓库 |
|---|---|
| DM-J4310-2EC | https://github.com/dmBots/DM-J4310-2EC |
| DM-J4340-2EC | https://github.com/dmBots/DM-J4340-2EC |
| DM-J4340P-2EC | https://github.com/dmBots/DM-J4340P-2EC |
| DM-J8009P-2EC | https://github.com/dmBots/DM-J8009P-2EC |

该章节的内容与本文档一致：写入寄存器 `0x23` 的码值（`9` = 5 Mbps）→ 电机先按旧波特率回一帧反馈，再切换到新波特率；码值 > 1 Mbps 时进入 CAN FD。

### 6.2 代码位置

| 内容 | 路径 |
|---|---|
| 驱动实现 | `GSRL_H7/GSRL/Driver/src/drv_can.c` |
| 电机与协议实现 | `GSRL_H7/GSRL/Device/src/dvc_motor.cpp` |
| 测试代码（回环自检 + 往返切换） | `GSRL_H7/Task/src/tsk_test.cpp` |
