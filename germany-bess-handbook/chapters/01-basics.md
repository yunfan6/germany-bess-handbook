# 电力与储能基础

## 从充电与放电开始
储能 BESS（Battery Energy Storage System）通过电池储存能量，PCS 双向转换 AC/DC。充电时表现为负荷（Verbraucher），放电时表现为电源（Erzeuger）；因此要同时审查取电及馈电条件。AC 耦合项目中光伏和储能有独立变流器，共用交流母线；DC 耦合项目中二者可共用逆变器，需按实际单元能力和证书确定累计方式。

| 单位 | 德语 / 英语 | 含义 |
|---|---|---|
| kW | Wirkleistung / Active power | 充放电速度 |
| kWh | Energie / Energy | 储存或交换的电量 |
| kVA | Scheinleistung / Apparent power | 变流器或变压器的视在功率能力 |
| kvar | Blindleistung / Reactive power | 无功功率，用于电压等支撑 |
| Hz | Frequenz / Frequency | 交流频率，德国标称 50 Hz |

## 三个必须会算的公式
- 理论运行时间 = 可用电量（kWh）÷ 有功功率（kW）。125 kW / 261 kWh 柜按标称容量为 2.088 h；实际需扣除 SOC 窗口、效率和辅助耗电。
- 正弦稳态下 S²=P²+Q²；125 kVA PCS 输出 50 kvar 时，理想有功能力约 114.6 kW。实际依据 P-Q 能力曲线、电流、电压和温度。
- 三相平衡条件下 S=√3×线电压×线电流。125 kVA 在 400 V 时约 180 A，仅供理解，不作为电缆或开关选型依据。

## 本章记忆
法规门槛大多看 kW 或 kVA，而不是 kWh。功率符号必须约定：本教材中储能放电为正、充电为负，NAP 馈电为正、取电为负。
