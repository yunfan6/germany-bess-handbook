# 电网结构与并网点

## 公共电网与客户内部电网
| 电压等级 | 常见值 | 技术规则 |
|---|---|---|
| Niederspannung 低压 | 230/400 V | 4100、4105 |
| Mittelspannung 中压 | 10/20/30 kV | 4110 |
| Hochspannung 高压 | 110 kV | 4120 |
| Höchstspannung 超高压 | 220/380 kV | 4130 |

NAP（Netzanschlusspunkt）是接入点，PCC 是公共耦合点；正式项目还需要区分 Netzverknüpfungspunkt、产权分界点、测量点和结算点。以实际公共电网接入位置为出发点，而非机柜输出电压。工厂拥有 20/0.4 kV 变压器时，400 V 储能柜仍可能处于中压客户设施中。

![低压与中压并网示意](../docs/assets/connection.svg)

## 功率平衡
忽略损耗：P_NAP = P_PV + P_BESS − P_Load。光伏 80 kW、储能放电 60 kW、工厂负荷 100 kW，则 NAP 馈电 40 kW。零馈电时要控制整个站点，不是简单把 PCS 设为零。若光伏过剩且电池充满，必须有其他获准的调节手段，例如光伏降功率。

## 设计前确认
公共接入电压、NAP、产权、变压器、短路容量、CT/VT 位置、合同取电及馈电功率、既有光伏及其他电源。
