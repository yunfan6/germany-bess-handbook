# Redispatch 与辅助服务

## Redispatch（再调度）
电网拥堵或安全需要时，依法要求相关设施改变原运行计划。EnWG §13a 涉及额定功率 ≥100 kW 的发电或储能设施，以及电网运营商可随时远控的其他相关设施；可能调整有功/无功发电或有功取电。配电侧相关义务还应查 §14。100/125 kW 单柜就值得核查；不能用整个 NAP 的简单总功率替代法定资源定义。

Duldungsfall：容许电网侧实施调整（VNB→RTU→站级控制）；Aufforderungsfall：运行方按要求执行（VNB→EIV→EMS→控制器）。具体市场流程、资源登记、基线、结算及数据交换按 BNetzA/VNB 要求；不必购买名为 Redispatch Box 的独立设备。EIV、BTR、BKV 角色可委托但须明确职责。

## 商业平衡服务
| 类型 | 英文 / 德语 | 功能 |
|---|---|---|
| FCR | Frequency Containment Reserve / Primärregelleistung | 频率偏差响应 |
| aFRR | Automatic Frequency Restoration Reserve / Sekundärregelleistung | 自动激活 |
| mFRR | Manual Frequency Restoration Reserve / Minutenreserve | 调度激活 |

BSP / Aggregator 与 ÜNB 对接，参与市场需要适用 PQ（Präqualifikation），关注响应速度、计量、数据、可用性、SOC 和冗余。PCS 的法定 P(f) 并不等同于商业 FCR 资格。快速 FCR 响应可能本地实现，不应强制经过所有云端控制层。

来源：[EnWG §13a](https://www.gesetze-im-internet.de/enwg_2005/__13a.html) · [Regelleistung.net](https://www.regelleistung.net/)。
