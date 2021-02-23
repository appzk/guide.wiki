# 前端基建Roadmap 2021

2021年了，该是展望未来的时候了。我们通常会花12到18个月的时间，并确定要处理的主题。
我们不是从空白的路线图开始的。我们根据上一个路线图，去年的调查结果以及在问题，面对面的讨论，wiki,git和其他方面的信息来规划它。

在执行路线图时，我们会不断学习并对所列的某些主题进行评估。因此，我们可以随时添加或删除主题。从现在起的12个月内，我们将共同制定下一个路线图。

与往常一样，我们会听取您的反馈并根据需要调整计划。

Legend of annotations:

| Mark | Description |
| ------------- | ------------- |
| bullet | work not started |
| check mark | work completed |
| :runner: | on-going work |
| :muscle: | stretch goal |
| :red_circle: | missing link |


## 研发闭环 前置准备

- [ ] :runner: 梳理业务组件，并确定计划.




## 开发准备阶段 打造研发流程闭环

- [ ] 前端研发平台(混沌研发平台)
   - [ ] 支持创建业务组件.
   - [ ] 开发组件库展示平台
   - [ ] 组件发布流程半自动化
   - [ ] 组件发布流程ci自动化
   - [ ] 允许提交、走流程发布组件.
   - [ ] ---接入规范文档.
     - [x] 编码规范.
     - [x] 命名规范.
     - [x] Git规范.
     - [x] 流程规范.
     - [x] 性能规范.
     - [x] 数据规范.
     - [x] 打点规范.
     - [x] 安全规范.
     - [x] 文档规范.
     - [x] 工程规范.
     - [x] 协作规范.
     - [x] 开源规范.
   - [ ] 文档服务.

## 编码联调阶段

- [x] 基础框架.
   - [ ] 营销应用框架
   - [ ] 中后台应用框架
   - [ ] 组件化工程框架
   - [ ] 移动端应用框架
- [ ] :runner: 物料组件库.
   - [ ] Utils库
   - [ ] UI组件库 antd
   - [ ] 业务组件库 cube
   - [ ] 业务模板库
- [ ] 工程化系统.
   - [ ] CLI
   - [ ] CI/CD
   - [ ] web工具服务
   - [ ] 桌面客户端工具GUI
- [x] 前后端协同
   - [ ] 数据结构文档.
   - [ ] mock
   - [ ] 数据字段、报文结构标准化
   - [ ] 异构数据联合
   - [ ] 数据投放能力


## 调试优化阶段

- [x] web性能.
- [ ] :runner: In the settings editor, provide high-fidelity support for additional settings types, such as colors.
- [ ] 数据埋点.
- [x] 合规检测
   - [ ] eslint检测.
   - [ ] stylelint检测
   - [ ] API检测
   - [ ] 兼容性检测
   - [ ] UI检测
   - [ ] ...检测
- [ ] 自动化测试.
   - [ ] 功能点单测
   - [ ] UI自动化测试
   - [ ] 链路自动化测试

## 构建部署

- [x] 前端打包脚本服务
- [x] jenkins发版部署
- [x] runner 构建 lint
- [ ] runner 构建部署
   - [ ] :runner: 生成资源包 tarball.
   - [ ] 生成sourcemap
   - [ ] 生产时，上传sentry sourcemap
- [ ] 前端打包服务系统
   - [ ] h5 展示
   - [ ] 选环境，展示
- [ ] SSR渲染服务
- [ ] 灰度发布服务能力
- [ ] 一键回滚能力
- [ ] 可视化搭建能力

## 上线后采集

- [ ] 性能采集
- [ ] Error采集
- [ ] 慢接口采集

## 采集后分析

- [ ] 组件使用统计
- [ ] :runner: 前端质量报告
  - [ ] :runner: 前端质量周报 按哨兵api吐出周报
  - [ ] :runner: 前端质量月报
  - [ ] :runner: 前端质量季报
  - [ ] :runner: 前端质量年报
  - [ ] :runner: eslint
  - [ ] :runner: stylelint
- [ ] 报告内容迭代
  - [ ] :runner: 提交次数 来源git
  - [ ] :runner: push次数 来源git
  - [ ] :runner: 人员维度 来源git
  - [ ] :runner: 分支维度 
  - [ ] :runner: 项目维度

 



## Summary

年度基建迭代任务，将会按季度、月度向下拆解