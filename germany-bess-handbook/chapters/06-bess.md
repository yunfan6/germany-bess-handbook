# 机柜内部设备

## 设备字典
| 设备 | 中文 / 作用 |
|---|---|
| Cell / Module / Rack | 电芯、模组、电池簇 |
| BMS | Battery Management System：电芯电压、温度、SOC、SOH、功率边界及保护 |
| PCS | Power Conversion System：双向 AC/DC、有功及无功执行 |
| Cabinet EMS | 机柜 EMS：PCS/BMS 协调、远程执行、设备状态 |
| HVAC / TMS | 热管理 |
| FSS | 火灾探测、告警及适用消防功能 |
| DC contactor / fuse | 直流通断及过流保护 |
| AC breaker | 交流保护及切断 |
| IMD / SPD | 适用的绝缘监测、浪涌保护 |
| E-Stop / Aux supply | 紧急停机、辅助供电 |

## SOC、SOH、SOP
SOC 是剩余电量比例，SOH 是电池健康状态，SOP 是当前功率能力。SOC 80% 并不保证可以满功率放电；BMS 可能因电芯电压、温度及老化降低可用功率。上级 EMS 应读取可用充电/放电功率与能量，而不只读取 SOC。

BMS/PCS 安全限制不能被商业指令覆盖。保留 PCS 本地规定的并网响应，不要因启用 Remote Mode 而关闭必要功能。
