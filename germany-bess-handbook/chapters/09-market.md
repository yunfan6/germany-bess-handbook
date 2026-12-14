# Direktvermarkter 与市场交易

## 谁决定何时充放电？
Direktvermarkter 是直接营销可再生电力的市场参与方；纯储能常由 Stromhändler、Speicheroptimierer 或 Aggregator 优化交易。同一公司可承担多个角色，但市场调度不能覆盖法定电网控制。

| 收益模式 | 解释 |
|---|---|
| Peak shaving | 降低需量峰值 |
| Eigenverbrauch | 增加本地光伏自用 |
| Day-Ahead / Intraday | 日前/日内交易 |
| Multi-use | 协调本地与市场用途 |
| FCR / aFRR / mFRR | 符合 PQ 的商业平衡服务 |

例：购买 200 kWh × €0.06=€12，往返效率90%时出售180 kWh × €0.18=€32.40，交易毛差 €20.40；尚未扣电网费、税费、衰减及交易费用。

## EEG §10b
适用的直接营销设施安装功率 >25 kW 时，须提供实际馈电读取及远控调节能力，允许满足条件的多个设施共用技术装置。自 2028-01-01 起且已安装 iMSys 的适用设施，通过 SMGW 实现规定功能；还要查 §100 等过渡适用条件。§10b(3) 保障电网运营商法定控制权。纯网电储能不自动适用 EEG 直接营销规则。

Direktvermarktungsbox / Trading Gateway / VPP Gateway 是商业实现方式，并非全国统一强制硬件。安全 API/VPN、现场网关或 EMS 接口皆可能，但适用 §10b 的项目需规划 SMGW 路径。

## EEG §9 与混合充电
§9 是发电设施电网控制要求，具体按投运时间、功率与过渡条款判断，不等同 §10b。常规有偿 EEG 支持中 >100 kW 是直接营销重要门槛，有例外；不能直接套在纯储能。PV 与网电混充时应按 EEG §19、MiSpeL 适用规则及实施时间确定电量归属、15 分钟计量及结算方式；不能把全部储能馈电认定为享受 EEG 支持。

来源：[EEG §10b](https://www.gesetze-im-internet.de/eeg_2014/__10b.html) · [EEG §9](https://www.gesetze-im-internet.de/eeg_2014/__9.html) · [EEG §19](https://www.gesetze-im-internet.de/eeg_2014/__19.html)。
