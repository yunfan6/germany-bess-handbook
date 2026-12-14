# 工程检查清单与易错点

## 项目前期检查（可直接复制）
- [ ] VNB、公共电网电压、NAP、产权及计量边界
- [ ] TAB、标准版本、申请及投运日期
- [ ] 设备数量、最大 P/S、充放电能力、容量、既有 PV/CHP
- [ ] PAV,E、PAV,B、零馈电、负荷及 EV/热泵
- [ ] NA-Schutz/ÜKES、开关、PAV,E 监控及保护回路
- [ ] EZA、第三方 EMS、FNN/SMGW、RTU、NAP Meter 的功能及型号
- [ ] 4105/4110/NELEV/EAAV 证明路径、ZEREZ ID、软件版本
- [ ] §14a、EEG §9/§10b、Redispatch、MaStR、计量及市场角色
- [ ] 调度优先权、最终写入设备、功率方向、指令有效期、故障恢复
- [ ] FAT/SAT、证书、点表、网络安全、运维与更新责任

## 外部设备选型速查
| 设备 | LV 4105 | MV 4110 | 通常责任方 |
|---|---|---|---|
| NA-Schutz / ÜKES | >30 kVA 等条件 | 中压保护方案 | EPC/设计方 |
| Kuppelschalter / 保护开关 | 按方案 | 按方案 | EPC |
| EZA-Regler | 条件性 | 常见 | EPC/控制器厂家 |
| FNN Steuerbox | 按规定和部署 | 不默认 | MSB/VNB |
| SMGW | 条件性 | 条件性 | MSB |
| RTU | 按 TAB | 常见 | VNB/EPC |
| PAV,E 监控 | 按条件 | 按条件 | EPC |
| NAP Meter / CT/VT | 控制测量需求 | 控制测量需求 | EPC |
| 法定结算计量 | 需要适用计量 | 同左 | MSB |
| 第三方 EMS | 可选 | 可选 | 客户/EPC |
| Trading Gateway | 合同/法规 | 同左 | 交易商 |
| Redispatch 功能 | 适用时 | 适用时 | 运营方/EIV/VNB |
| Regelenergie 接口 | 参与市场时 | 同左 | BSP |
| 防火墙/交换机/UPS | 按设计 | 按设计 | EPC |

## 常见误区
400 V PCS 不代表公共低压；135 kW 不是唯一分界；500限到270不改变安装功率；30是 kVA；FNN不是保护；RTU不是闭环；CE不等于并网；ZEREZ不是运行许可；零馈电不等于离网；§14a不是强制放电；市场网关不是法定必装盒子；P(f)不等于FCR资格；Modbus兼容不等于控制兼容。
