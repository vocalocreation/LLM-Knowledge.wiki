目标：通过扫码打卡、自动算工、数据实时同步、智能分析排名，替代人工统计，减少差错、降低管理成本，实现生产过程可追溯、效率可量化、质量可管控，全面支撑辉控科技生产管理智能化升级。（为了解决...问题，要实现...功能）
概述：使用 SpringBoot3+Vue3 技术框架，结合 Cursor、trae等开发工具与 Harness CI/CD 方法，开发前后端分离的设备装配行业 MES 系统，支撑车间全流程数字化管理。系统分为PC端管理后台和移动端小程序，支持基础档案管理、扫码打卡、自动算工、数据实时同步、智能分析排名等功能。

详细流程：1. 与公司员工交流获得需求文档（人工）；2. 通过analyze agent梳理工厂主数据、生产计划、工单流转、报工工时、质检流程、售后维修、效率分析等业务需求；3. 由Database Agent（扮演数据库专家）设计 MySQL 库表结构，覆盖主数据、工单、计划、报工、质检等模块；4. 由Coding Agent通过Springboot+Vue3实现主数据维护、计划派工看板、工单报工、工时报表、质检录入、售后管理、效率分析看板等组件模板与 API 请求代码（总之就是写代码）；5. 通过anaylze agent从需求文档生成测试用例文档；6. 通过Instructor agent结合数据库构造和测试用例文档规划具体测试步骤，并调用Test Agent执行测试并提交测试报告；7. Revise Agent负责修改代码并返回Test Agent，直到所有测试用例全部通过；8. 在完成PC端后，继续由Agent完成移动端建设，思路同PC端；9. 系统落地，验证核心业务流程的正确性与稳定性，完成上线部署与用户培训。

技能：Vue3、Vue Router、Element Plus、Axios、ECharts；Spring Boot、MyBatis、PageHelper、RESTful API；SQL 编写、MySQL 库表设计；Cursor AI 辅助开发、Harness CI/CD、自动化构建部署