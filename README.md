# 基于SpringBoot+Vue的乡村民宿联盟分销与结算系统

**项目编号** `NEW-048`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-048，基于SpringBoot+Vue的乡村民宿联盟分销与结算系统」。具体材料以回复为准。

## 项目简介

联盟统一房源与订单池，按规则自动分配房源与归因分销，订单完成后自动生成各民宿与分销员的对账单，支持提现与争议处理。

乡村民宿各自为战，联盟统一对外接单后，谁家的房、卖了多少、该分多少钱，月底对账要打电话核半天。分销佣金也常因归属不清起纠纷。

#### 适用角色

- **联盟运营**　房源审核、规则配置、订单调度。
- **民宿主**　房态维护、接单、查看结算。
- **分销员**　推广专属链接、查看佣金。

#### 核心功能

**房源与订单**

- **统一房源池**　多民宿房源统一展示。
- **分单规则**　按距离、价格、评分分配。

**结算与争议**

- **月度结算**　自动生成双向结算单。
- **争议处理**　锁定订单，运营介入。

#### 业务流程与规则

**核心业务流程**

民宿加入联盟，提交房源与房态，运营审核。联盟统一展示与接单，按规则分配给具体民宿。分销员生成专属推广链接，订单按链接归因。客人入住完成，订单进入待结算。系统按月生成民宿结算单与分销佣金单。争议订单由运营介入，处理后锁定结算。

**关键业务规则**

订单归属以支付时的推广码为准，事后不可更改。联盟抽成 = 订单金额 × 民宿抽成比例，分销佣金另计。争议订单未关闭前不可打款。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **联盟民宿**　相关记录包括民宿名、民宿主、地址、房间数、联盟抽成比例、结算账户、待审、正常、暂停。
- **联盟房源**　相关记录包括民宿、房型、价格、可住人数、库存。
- **联盟订单**　相关记录包括订单号、房源、承接民宿、分销员、客人、入住、金额。
- **分销员**　相关记录包括姓名、电话、推广码、佣金比例、累计佣金。
- **结算单**　相关记录包括结算单号、民宿、分销员、结算对象、月份、订单数、结算金额、待确认、已确认、已打款、争议。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用联盟民宿、联盟房源、联盟订单定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-048/10.jpg)

### 功能要点

- 房源与订单

- 分销

- 结算与争议

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-048」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
