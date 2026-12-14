# 产品接口与故障策略

## 接口建议（非法定统一协议）
| 接口 | 推荐协议/方式 | 说明 |
|---|---|---|
| Grid control / External EMS | Modbus TCP | P/Q 指令、状态 |
| Metering | Modbus TCP/RTU 等 | 实时测量 |
| Safety | 规定的独立保护回路、DI/DO | 保护与状态，不能用普通通信代替跳闸 |
| FNN | EEBUS / DI 等 | 根据 MSB/VNB |
| RTU | IEC 60870-5-104 等 | VNB 指定点表 |
| Trading / SCADA | API / OPC UA 等 | 商业及监控 |
| Internal | CAN/Modbus 等 | BMS/PCS |

## 数据字典
| 数据点（示例） | 定义 |
|---|---|
| Control_Mode / Remote_Control_Enable | 授权控制模式 |
| Active_Power_Request / Reactive_Power_Request | 目标值，注明位置、符号 |
| Grid_Import_Limit / Grid_Export_Limit | NAP 网侧约束 |
| Charge_Power_Limit / Discharge_Power_Limit | 设备侧约束 |
| Available_Charge_Power / Available_Discharge_Power | 实时可用功率 |
| Available_Charge_Energy / Available_Discharge_Energy | 实时可用能量 |
| Actual_P / Actual_Q / SOC / SOH | 实际状态 |
| Final_P_Setpoint / Final_Q_Setpoint | 最终执行值 |
| Active_Controller / Curtailment_Reason | 指令来源、受限原因 |
| Redispatch_Active / FNN_Control_Active | 法定控制状态 |
| Market_P_Request / Reserved_FCR_Power | 市场目标和预留 |
| Heartbeat / Timestamp / Setpoint_Valid | 心跳与有效性 |
| Protection_Trip / Breaker_Position / Alarm | 保护状态和告警 |

寄存器还需要地址、类型、字节序、缩放、单位、符号、测量位置、读写权、刷新、有效期及超时动作。Modbus R/W 不天然提供写权限隔离。网络分区、访问控制、审计和远程升级权限必须明确。

## Fallback（故障备用）
| 故障 | 设计原则 |
|---|---|
| 市场平台/第三方 EMS 离线 | 保留有效电网约束，执行约定备用策略 |
| EZA 或 NAP 测量丢失 | 按认证及 VNB 方案处理，避免不受控馈电 |
| FNN 断链 | 按有效期和规定故障行为处理 |
| PCS/BMS 故障 | 本地安全约束、降额或停机 |
| NA/ÜKES 跳闸 | 独立切断，按许可恢复 |
| 通信恢复 | 验证状态、控制权和指令有效性 |

不能一律保持最后值或一律设0；应定义时限、备用值、检测、恢复及测试。
