```yaml
---
version: "1.0"
protagonist:
  name: 李长风
  personalityLock: [杀伐果断, 利益驱动, 极度理智, 恩怨分明]
  behavioralConstraints: [绝不无故留活口, 不接无收益任务, 遇险优先计算撤退路线, 资源结算必写明细]
genreLock:
  primary: xuanhuan
  forbidden: [都市日常腔, 轻小说吐槽腔, 机械系统播报腔]
numericalSystemOverrides:
  hardCap: 武神境(武道极限)/化神初期(转修上限)
  resourceTypes: [气血值, 灵石/灵材, 剑意熟练度, 系统权限点, 寿元]
  decayFormula: 同质吞噬收益 = 基础值 × max(0.3, 1 - 0.15×(N-1))
  trackingRule: 所有资源变动必须列明期初/增量/消耗/期末，禁止跳跃结算
prohibitions:
  - 同质资源全额结算
  - 无铺垫能力觉醒
  - 主角突然仁慈/降智/讲武德
  - 战力数值跨越一个数量级不写过程
  - 搜尸/清点段落清单式列举
chapterTypesOverride: []
fatigueWordsOverride: []
additionalAuditDimensions: [体感力量描写优先, 意象渲染限两轮, 钩子每章必留]
enableFullCastTracking: false
---

## 叙事视角
采用第三人称有限视角（紧贴主角李长风），战斗与资源获取以“动作-反馈-结算”链条驱动。力量量级通过肌肉紧绷度、剑锋破风声、骨骼承受力、环境碎裂痕迹落地，禁用抽象数字堆砌。同一高潮段内，同一意象域（如“剑气如霜”“血气蒸腾”）渲染不超过两轮，第三轮必须切入战术变招或环境异变。

## 核心冲突驱动
利益生存驱动+系统反噬博弈。主角行为始终围绕“资源获取/风险对冲/规则利用”展开。冲突升级遵循“试探→误判→反扑→碾压”逻辑，核心对手具备独立算计能力（如赵无极以宗门大比筛选容器、玄机子借皇脉气运干扰系统刷新）。小冲突三章内必兑现反馈（打脸/收益/信息反转/地位变化），不无限后置爽点。
```