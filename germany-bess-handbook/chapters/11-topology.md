# 控制拓扑与权限仲裁

## 全功能参考架构
![德国储能控制系统拓扑](../docs/assets/topology.svg)

| 路径 | 功能 |
|---|---|
| VNB → FNN/RTU → EZA | 馈电/PQ 等电网控制 |
| VNB → SMGW/Steuerbox → EMS | 适用 §14a 取电控制 |
| Marketer/Optimizer → EMS → EZA | 市场目标 |
| NAP Meter → EZA | 实时反馈 |
| EZA → Cabinet EMS → PCS | 最终 P/Q 执行 |
| BMS/PCS → 上级控制 | 实际状态和设备能力 |
| NA-Schutz/ÜKES → Kuppelschalter | 独立保护跳闸 |

## 三种有效架构
A：第三方 EMS 计算目标，EZA 实施闭环、唯一写入机柜执行值（新建项目优先考虑）。B：第三方 EMS 保留机柜主站，向 EZA 提交目标，接收并按规定转发 EZA 输出；验证延迟、刷新、故障响应与认证边界。C：独立目标/限值/执行值通道由经验证的仲裁器管理。禁止两个控制器无协调写同一 P_Setpoint。

ECI（External Control Interface）是本手册定义的外部控制功能集合，不是 VDE 规定的盒子。可集成于机柜 EMS、站级 EMS、EZA 或工业网关。内容包括物理接口、协议、权限、仲裁、心跳、有效期、备用值和反馈。

## 功率计算与边界
约定馈电为正，P_NAP=P_PV+P_BESS−P_Load。若 VNB 允许馈电 50 kW，PV 40 kW、负荷 60 kW，则 BESS 放电上限 70 kW；市场请求 100 kW 时仍要受 BMS/PCS 能力限制。若 PV 太高而电池充电能力不足，须协调 PV 或其他获准措施。不能仅靠 clamp 让不可行约束变成可行。

## 功能优先级
独立保护及硬件安全不可覆盖；法定电网控制和规定的并网支撑必须得到实现；设备 P/Q/S 和电池边界始终有效；市场承诺与本地削峰由合同协调。具体冲突、降额、不可行状态、指令有效期、恢复方式和告警写入 FDS。此分层不是法定固定优先级表。
