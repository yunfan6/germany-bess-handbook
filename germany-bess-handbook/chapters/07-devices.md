# 外部设备与保护

## NA-Schutz（Netz- und Anlagenschutz）
低压电网及设备保护，监测规定位置的电压、频率等，在保护动作条件满足时通过符合要求的独立路径触发切断。根据 4105:2026-03 官方 FAQ，相关最大视在功率之和 >30 kVA 时需要中央 NA-Schutz；≤30 kVA 不表示免除保护。不要用普通 Modbus 停机代替规定跳闸。

## Kuppelschalter（并网切断开关）与 ÜKES
Kuppelschalter 执行实际电气切断，开关形式、动作时间、冗余、位置反馈由保护方案确定。ÜKES = Übergeordneter Entkupplungsschutz，上级解列保护，常涉及中压项目；不得简单等同于低压 NA-Schutz。中压过流、接地等保护还须按项目设计。

## EZA-Regler / PPC
EZA = Erzeugungsanlage（设施）；EZE = Erzeugungseinheit（单元）。PPC 读取 NAP 测量，将 P/Q 目标与实际值比较，协调各 PCS / PV 逆变器。在允许的设备能力内满足 VNB 指令、限馈及相应电压无功要求。它不负责电价预测。功能可由经认可的集成控制器承担，不一定独立采购。

## PAV,E 监控 / Schutz
正常限馈控制与超限监控/保护是不同功能。PAV,E 是约定馈电功率；安装功率较大、合同限馈较小时，要确认规定的监控、独立性、保护动作与测试证明。不能用任意 EMS 的 Maximum Export 参数替代规定保护。新版 4105 FAQ 还描述特定 EAAV 项目的替代 PAV,E 保护证明路径，应按具体适用条件审查。

## Fernwirkgerät / RTU
远动终端将 VNB 调度中心指令传到站内并反馈实际值、开关位置、告警及状态。IEC 60870-5-104 是常见协议，但应按当地 TAB/点表。RTU 不天然承担 EZA 闭环；二者可在满足要求时集成。

## NAP Meter / Netzanalysator
实时读取 P/Q/U/I/f，为 EZA 提供闭环数据。与法定结算表可能分开。CT（Stromwandler）、VT（Spannungswandler）用于电流/电压测量转换，保护和计量回路须独立审查。

![控制与保护拓扑](../docs/assets/topology.svg)

参考：[4105 官方 FAQ](https://www.vde.com/de/fnn/themen/tar/tar-niederspannung/erzeugungsanlagen-am-niederspannungsnetz-vde-ar-n-4105-2018) · [EAAV §3](https://www.gesetze-im-internet.de/eaav/__3.html)。
