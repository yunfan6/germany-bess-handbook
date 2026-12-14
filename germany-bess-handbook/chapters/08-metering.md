# SMGW、FNN Steuerbox 与 §14a

## 计量设备并非同义词
| 术语 | 意义 |
|---|---|
| Stromzähler / Zweirichtungszähler | 电表 / 双向电表 |
| mME | Moderne Messeinrichtung，现代计量装置 |
| iMSys | 智能计量系统，计量装置与 SMGW 组成 |
| SMGW | Smart Meter Gateway，安全通信与授权访问 |
| RLM | Registrierende Leistungsmessung，负荷曲线计量 |
| NAP Meter | 并网点实时控制用测量，不自动等于结算表 |
| Erzeugungszähler / Speicherzähler | 发电及储能支路计量 |

SMGW 不是普通 4G 路由器。WAN 连接授权后台，LMN 连接计量装置，HAN/CLS 支持本地系统及相关安全控制链路。MSB/GWA 管理相应基础设施。FNN Steuerbox 负责接收授权控制指令，并通过继电器/DI 或 EEBUS 等项目指定接口传递；本身通常不做 P/Q 闭环。KNX 等接口按适用版本和设备能力判断。

## MsbG §29
重点部署类别：年用电量 >6000 kWh、存在 §14a 协议的终端用户、装机 >7 kW 且属于适用定义的设施。具体需查 §45 部署时间、§30 经济条件及 MSB；不能由纯储能功率直接推断立即安装。§29(5) 另有针对永久零馈电并向基础 MSB 作书面形式声明的控制装置例外，带四年限制；不自动豁免 iMSys 或 §14a 取电侧义务。

## EnWG §14a（低压取电控制）
重点判断 2024-01-01 起投运、低压接入、可控用电设施的网侧接入功率 >4.2 kW，含储能充电。既有设施及改造需审查过渡规定。只允许光伏充电的软件设置不必然排除适用性。该机制针对网侧取电，不是要求储能向网放电。基本最低功率 4.2 kW 是特定控制场景的概念，不是永久充电上限；多设备 EMS 的最低功率按具体规则计算。

- 直接控制：FNN/控制装置 → 单个受控设备。
- EMS 控制：FNN/控制装置 → 站级 EMS → 储能、充电桩等；根据可控设施总体约束和现场自发电分配功率。

示例：PV 50 kW、普通负荷 20 kW、储能是唯一受控设备、允许网侧取电 4.2 kW，忽略损耗时充电可能达到 34.2 kW。必须区分整个 NAP 功率与适用可控设施的网侧取电定义。

参考：[MsbG §29](https://www.gesetze-im-internet.de/messbg/__29.html) · [BNetzA §14a FAQ](https://www.bundesnetzagentur.de/DE/Vportal/Energie/SteuerbareVBE/artikel.html)。
