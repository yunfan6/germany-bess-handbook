# Germany BESS Handbook | 德国储能并网技术知识库

中文学习手册，覆盖 VDE-AR-N 4105 / 4110、设备、法规、项目参与方及边界条件。适合储能新人、产品经理、售前及系统集成商。资料基准：2026-12-14。

## 阅读方式

- 本地：双击 `docs/index.html`（完整离线搜索，不依赖 CDN）。
- GitHub：按 `chapters/` 内的 Markdown 目录逐章阅读。
- GitHub Pages：创建仓库（建议先设 Private），上传本项目全部内容；若选择发布，进入 **Settings → Pages → Build and deployment → Deploy from a branch → main → /docs → Save**。注意 Pages 的可见性可能与仓库不同，且私有仓库发布受计划限制。不要将企业技术资料无意公开。

## 快速入口
- [01 电力与储能基础](chapters/01-basics.md)
- [02 电网结构与并网点](chapters/02-grid.md)
- [03 法规、标准与机构](chapters/03-law.md)
- [04 VDE 4105 与 4110](chapters/04-vde.md)
- [05 项目相关方与责任](chapters/05-roles.md)
- [06 机柜内部设备](chapters/06-bess.md)
- [07 外部设备与保护](chapters/07-devices.md)
- [08 SMGW、FNN Steuerbox 与 §14a](chapters/08-metering.md)
- [09 Direktvermarkter 与市场交易](chapters/09-market.md)
- [10 Redispatch 与辅助服务](chapters/10-redispatch.md)
- [11 控制拓扑与权限仲裁](chapters/11-topology.md)
- [12 功率门槛与简化证明](chapters/12-thresholds.md)
- [13 认证、ZEREZ 与版本](chapters/13-certification.md)
- [14 项目实施与交付文件](chapters/14-process.md)
- [15 五种项目案例](chapters/15-cases.md)
- [16 产品接口与故障策略](chapters/16-interface.md)
- [17 工程检查清单与易错点](chapters/17-checklist.md)
- [18 中英德术语及自测](chapters/18-glossary.md)
- [19 法规索引与维护记录](chapters/19-sources.md)

## 更新与维护

Markdown 为内容源，网页是生成物。修改章节后运行 `python -m pip install -r requirements.txt` 与 `python tools/build.py`，提交 Markdown 和生成的 `docs/index.html`。GitHub Actions 校验网页是否与 Markdown 同步。新增法规时记录原文链接、版本、发布日期、生效/过渡日期、计算对象与适用范围。参见 CHANGELOG.md。

## 范围和限制

基于此前18章教材重组并压缩重复内容，新增官方来源索引；不复制 VDE 完整标准，不提供保护整定或施工设计。部分法规及关键阈值重新查证，未逐项获得付费标准原文。实际并网、证书及项目条件由 VNB、设计方、认证机构确认。未添加许可证，发布前由所有者决定授权及保密范围。
