# 说重点 · shuo-zhongdian

> 你说不到重点，不是因为话多，而是把「思考稿」直接发出去了。
> 思考是自下而上的，表达必须倒过来。

一个 Claude Code skill：把你要发给**客户 / 甲方 / 合作方**的消息，重构成**重点先行、对方一眼看懂、知道该做什么**的表达。丢一段草稿进来，拿一条可以直接复制发送的微信消息出去。

**这不是压缩工具。** 压缩类（越改越短）和去 AI 味类（越改越自然）工具已经很多了。「说重点」做的是它们都不做的三件事：

1. **受众换位是显式步骤**——对方是谁、TA 最关心什么（钱/时间/风险/效果）、看完要 TA 做什么，先回答这三问再动笔
2. **按沟通目的分型**——进度汇报 / 提方案 / 报价 / 坏消息 / 超范围加钱 / 催办，六种目的六套重点摆法
3. **中文微信「重点前置但不失礼」**——缓冲的是语气，不是结论出现的时间点

---

## 效果示例

**改前（真实草稿的样子）：**

> 王总您好！最近一直在忙咱们这个系统，中间遇到不少坑，我先是试了用 A 方案做数据抓取但是发现反爬太严了，后来换了 B 方案用官方接口，又研究了两天鉴权，现在终于跑通了，数据已经能自动进库了。对了后台界面我也顺手优化了一下。不过后面对接支付那块可能还需要一点时间，因为他们文档写得不太清楚。您看还有什么需要注意的吗？

**改后：**

> 王总您好，同步一下进度：整体正常🟡（数据入库已跑通，支付对接还需要一些时间）。
>
> 本周完成：
> 1）数据抓取改用官方接口，已跑通，数据能自动进库
> 2）后台界面做了一版体验优化
>
> 接下来：
> 1）对接支付。对方接口文档不够清楚，理清楚后第一时间给您精确时间点
>
> 【需要您】暂时无需您操作，支付对接时间确定后我再同步。

改了什么：删掉 A/B 方案试错的过程叙事（那是讲给自己听的）、状态判断放第一句、开放式收尾「还有什么需要注意的吗」换成明确的【需要您】。

---

## 架构

```mermaid
flowchart TB
    IN["输入：草稿原文 或 「我想跟客户说 X」"] --> S0

    subgraph FLOW["六步工作流"]
        S0["Step 0 · 输入判定<br/>改写模式 / 起草模式<br/>5 项信息缺口检查（缺了才问，一轮问完）"]
        S1["Step 1 · 受众换位（显式三问）<br/>权力位置 / TA 最关心什么 / 看完第一反应"]
        S2["Step 2 · 双闸门路由<br/>痛点闸门：对方没认痛点 → 拦截，先问不说<br/>单一目的闸门：一条消息只留一个 ask"]
        S3["Step 3 · 金字塔倒转<br/>结论→理由→细节；删过程叙事；≤3 信息点"]
        S4["Step 4 · 中文微信礼貌层<br/>缓冲语气不缓冲时间点；一条消息；【】标动作"]
        S5["Step 5 · 五道自检闸门<br/>第一句测试 / So What / 唯一 ask / 限定词保留 / 形态"]
        S0 --> S1 --> S2 --> S3 --> S4 --> S5
    end

    S2 -->|探索期拦截| ASK["输出探索式提问<br/>（SPIN：客户没认痛点，先问）"]

    subgraph SCENES["六大场景模板"]
        A["A 进度汇报<br/>红绿灯+做了+接下来+需要您"]
        B["B 提方案要决策<br/>推荐+2-3 选项+代价结果"]
        C["C 报价<br/>痛点确认→精确数字先出价"]
        D["D 坏消息<br/>下一步先行，不是道歉先行"]
        E["E 超范围加钱<br/>认可→引用约定→两个选项"]
        F["F 催办请求<br/>请求+截止时间在第一句"]
    end

    S2 --> SCENES --> S3
    S5 --> OUT["输出：可直接复制发送的成品<br/>+ ≤3 行改动说明<br/>（敏感场景给直接版+软化版）"]
```

---

## 安装

```bash
# Claude Code（个人级，所有项目可用）
git clone https://github.com/duliangkuan/shuo-zhongdian.git
cp -r shuo-zhongdian ~/.claude/skills/shuo-zhongdian
```

装完对 Claude 说「说重点」「帮我改这条消息」「延期怎么跟客户讲」，或者直接丢一段要发给客户的草稿让它「帮我看看」，skill 自动触发。

---

## 方法论从哪来

这个 skill 不是拍脑袋写的 prompt。构建前先跑了 5 路并行调研（70+ 来源，全部标注 URL 和可信度分级），完整调研笔记就在 [`references/research/`](references/research/)：

| 调研 | 提炼出什么 |
|---|---|
| [金字塔原理（Minto）](references/research/01-pyramid-minto.md) | 结论先行 / Why so·So What 自检 / 「思考自下而上、表达自上而下」的强制倒转 |
| [BLUF + Smart Brevity](references/research/02-bluf-brevity.md) | 美陆军 AR 25-50 写作条令 / 首句即目的 / 认知科学依据（工作记忆 3-5 组块、F 型阅读、首因效应） |
| [客户沟通方法论](references/research/03-client-communication.md) | SPIN 痛点闸门 / 状态汇报结构 / 三明治话术已被证伪（Ivey 2025）/ 精确数字锚定（PON Harvard）/ 2-3 选项优于开放提问（MESO 六实验） |
| [中文微信语境](references/research/04-chinese-wechat-context.md) | 中文直接≠不礼貌（Yang & Zhen 2017，变量是权力关系）/ 对甲方禁语音 / 长内容合并一条发 |
| [竞品扫描](references/research/05-existing-tools.md) | 压缩类和去 AI 味类已饱和；「目的分型 × 受众换位 × 中文礼貌层」的交集无人做 |

调研里发现的**反直觉结论**，都编进了规则：

- 「表扬-批评-表扬」三明治话术已被研究证伪——对方能识破表扬是缓冲垫。缓冲要用**真实原因**，不用无关好话
- 中文≠必须委婉。学术证据表明直接≠不礼貌，真正的变量是**权力关系**——所以对甲方加厚礼貌层，但结论永远不拖到消息后半段
- 报价用精确数字（¥28,600）强于整数（¥30,000）强于「两三万左右」——精确暗示这是算出来的
- 该删的是废话和寒暄，**不是复杂性**——为了短删掉「但是/除非/前提是」，比啰嗦贵得多

skill 建成后经过 3 用例实测（进度汇报 / 延期坏消息 / 探索期陷阱拦截）+ 双 Agent 结构评审，引用逐条核实无编造。

---

## 它不做什么（诚实边界）

- 探索期对话、需要悬念的说服叙事、纯寒暄——不适用结论先行，skill 会主动拦截或拒绝
- 只动结构和措辞，**不动事实**——你没给的数字它不编，缺了会问你要
- 结构对了不等于事成——它保证「话说到点上」，不保证客户答应

---

## 联系

| 渠道 | 地址 |
|---|---|
| 📰 **公众号** | 研究 Agent 的云（微信搜索关注） |
| 💬 **微信号** | `FengYunAgent`（加好友请备注「来自 GitHub」） |
| 📧 **邮箱** | 2330304961@qq.com |
| 🐙 **GitHub** | [@duliangkuan](https://github.com/duliangkuan) |

## 📱 公众号 · 个人微信 · 交流群 · 支持作者

> **如果这个 skill 帮你把话说到了点上：**
> 关注公众号 → 看它和一整套 AI 内容系统怎么协同干活；
> 加个人微信 → 1v1 聊技术或客户沟通，备注「来自 GitHub」优先通过；
> 加交流群 → 和其他 AI 主理人一起聊；
> 觉得值 → 请我喝杯咖啡 ☕，但 star 更值钱。

<table align="center">
  <tr>
    <th align="center">关注公众号</th>
    <th align="center">加个人微信</th>
    <th align="center">加交流群</th>
    <th align="center">请我喝咖啡 ☕</th>
  </tr>
  <tr>
    <td><img src="assets/wechat_official_qr.png" width="180" alt="公众号 研究 Agent 的云"></td>
    <td><img src="assets/wechat_personal_qr.png" width="180" alt="风云个人微信"></td>
    <td><img src="assets/wechat_group_qr.png" width="180" alt="AI 公众号交流群"></td>
    <td><img src="assets/wechat_reward_qr.png" width="180" alt="赞赏码"></td>
  </tr>
  <tr>
    <td align="center"><sub>研究 Agent 的云</sub></td>
    <td align="center"><sub>FengYunAgent · 备注 GitHub</sub></td>
    <td align="center"><sub>群活码 · 不定期更新</sub></td>
    <td align="center"><sub>这一杯让我少发一条「在吗」</sub></td>
  </tr>
</table>

---

## 致谢

- 本 skill 由 [女娲 · Skill 造人术](https://github.com/alchaincyf/nuwa-skill) 生成，感谢 [花叔](https://x.com/AlchainHust)
- 感谢赛博禅心

## 📜 License

[MIT](LICENSE) · Copyright (c) 2026 风云（GitHub: duliangkuan）
