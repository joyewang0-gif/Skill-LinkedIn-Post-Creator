# 去 AI 味检查表

> **本文件属于 `linkedin-coldstart` 技能（v2.0，新增）。**
> 主文件「出稿自检表」之后，或用户说"这稿有点 AI 味"时，读本文件。
> **读完本文件后，回到主文件交付，不要停在这里。**

## 这个文件解决什么

主文件和 `writing-structure.md` 告诉你**怎么写**。本文件告诉你**怎么验**。

**AI 味不是一个缺点，是一组可以被逐条数出来的信号。** 每条都能改。改不了就重写。

本文件所有示例都来自对真实账号 20 篇帖子的量化统计，不是凭感觉。

---

# 一、先做一个统计（诊断任何稿子前必做）

**不要凭印象说"有点像 AI"。用六个数字说话。**

| 统计项 | 怎么数 | 危险阈值 |
|---|---|---|
| 结尾是提问的篇数 | 最后一句有 `?` | **> 50%** |
| `X is not Y. It is Z.` 的篇数 | `not` + `It is / They need / It becomes` | **> 30%** |
| 抽象论断开头的篇数 | 第一句是 `A ... should/is/does` | **> 60%** |
| 第一人称具体故事开头的篇数 | 第一句有具体时间/地点/人物 | **< 25%** |
| 中段是编号清单的篇数 | `1. 2. 3.` 或 `• ` | **> 70%** |
| 破折号 ≥3 处的篇数 | 数 `—` | **> 25%** |

**真实案例（20 篇的实测结果）：**

| 项 | 实测 | 判断 |
|---|---|---|
| 结尾提问 | 12/20 = 60% | ❌ 超过 50% |
| `not Y but Z` | 6/20 = 30% | ⚠️ 临界 |
| 抽象开头 | 9/20 = 45% | ⚠️ 偏高 |
| 第一人称故事 | 3/20 = 15% | ❌ 低于 25% |
| 编号清单 | 2/20 = 10% | ✅ 健康 |
| 破折号 ≥3 | 5/20 = 25% | ⚠️ 临界 |

**结论：** 这个号的 AI 味来自「抽象开头 + 提问结尾」这个组合，不是来自清单或数据。

**不同的号，问题不一样。先数，再改。**

---

# 二、句式黑名单（逐条查）

## 1. `X is not Y. It is Z.`

**为什么是 AI 味：** 这个句式在制造"深刻感"，但成本极低——只要否定一个常见说法，再给一个听起来更聪明的说法。**AI 最爱它，因为它不需要任何事实。**

**实测：** 20 篇里出现 6 篇 8 次。最高频的有：

> `SKU reduction is not less choice. It is less friction.`
> `Christmas buyers do not need more newness. They need newness with a clear job.`
> `A sensory range does not become stronger when buyers add more shapes. It becomes stronger when every SKU has a different job.`

**规则：全篇最多 1 次。**

**如果必须用，改成带具体条件：**

❌ `SKU reduction is not less choice. It is less friction.`
✅ `Cutting 20 SKUs at once usually means losing a price tier you needed. Cutting the 6 that overlap means the buyer can finally see the range.`

**区别：** 前者是对仗，后者是描述一个具体动作的后果。

## 2. `which comes first: A or B?`

**实测：7 篇同款。** 这是最高频的结尾句式。

**规则：连续三篇内不许重复。**

**替换池：**

| 原句式 | 替换 |
|---|---|
| `Which comes first: price or quality?` | `If you had to drop one — the sample round or the factory visit?` |
| `Which matters more: X or Y?` | `Where does this break first for you: on the shelf, or in the supply chain?` |
| `Which creates more value: A or B?` | `Last time you chose A over B, did it hold?` |

## 3. 其他禁用的开场/填充

| 禁用 | 替代 |
|---|---|
| `Let me be clear` | 直接说那句话 |
| `To be honest` | 删掉 |
| `Here's the thing` | 删掉 |
| `In today's fast-paced world` | 删掉整句 |
| `In an era of X` | 换成具体年份 + 具体事 |
| `It's not just about X, it's about Y` | 与第 1 条合并，最多 1 次 |
| `The real question is` | 三篇内最多 1 次 |
| `Here are N things` | 直接给，不要报数 |
| `Let's break it down` | 删掉 |
| `I'd like to share` | 直接说 |
| `In this post, I'll explain` | 删掉 |

---

# 三、结构黑名单

## 1. 每段都是「小标题 + 两句解释」

**为什么：** 这是 PPT 结构。人在说话时不会把每句话都先起个标题。

❌
> `1. Sensory experience`
> `Does the texture feel distinctive enough to earn a repeat squeeze?`
> `2. Collection logic`
> `A single generic stress ball is easy to copy.`

**问题：** 四个点，四个「名词 + 一句反问」，节奏完全一样。

✅
> `I start with whether the texture survives the second squeeze. Not the first — the first is a demo. The second is what tells you if it's a toy or a habit.`
> `Then whether the range survives losing one SKU. If cancelling a single item breaks the whole set, it was never a collection.`

**区别：** 后者有「我怎么做」和「为什么这么判断」，不是「这个维度是什么」。

## 2. 每段都以 `For buyers, ...` / `For retailers, ...` 起

**实测：一篇里出现 3 次。**

**规则：连续三段不许都用这个结构。** 交替用「买家视角 / 我的操作 / 一个反例」。

## 3. 每篇都是「论断 → 三点 → 金句 → 提问」

**规则：连续三篇出现同一结构 = 读者会认定这是 AI 写的。**

**用三骨架轮换（见 `writing-structure.md` 第八节）。**

## 4. 段落长度均匀

**AI 的段落长度极其整齐**：每段 2–3 行，或每段正好一句话。

**规则：至少制造一次长短差。**

> `So the screw stayed.`（一句，独立成段）
> `On February 19, 2026, the CPSC announced a recall of JJGoo LED Balloon Lights, citing easily accessible button cell batteries and missing required warnings.`（长句）

**这种不匀称本身就是人味。**

## 5. 三段连续短句轰炸

**反过来也是一个坑。** 骨架 C（反问版）最容易犯。

**规则：连续不超过 5 个短问句，中间必须插一句陈述。**

---

# 四、词汇黑名单

## 英文（一篇里一共最多出现 2 个）

`leverage` `robust` `seamless` `holistic` `paradigm` `delve` `navigate` `landscape`（作比喻时）`realm` `crucial` `pivotal` `vital` `underscore` `showcase` `testament` `tapestry` `game-changer` `deep dive` `unlock` `empower` `elevate` `streamline` `cutting-edge` `best-in-class` `synergy` `ecosystem`（滥用时）

## 中文（一篇里一共最多出现 2 个）

`赋能` `抓手` `闭环` `颗粒度` `维度`（作抽象名词时）`链路` `打法` `沉淀` `对齐` `耦合` `痛点`（作名词滥用时）`赛道` `护城河` `降本增效`

## 替换示例

| AI 词 | 换成 |
|---|---|
| `leverage our network` | `use the two factories we already work with` |
| `robust QC process` | `AQL 2.5 on the line, plus unannounced checks` |
| `seamless communication` | `one contact, answers within a day` |
| `holistic approach` | `we look at the whole order, not just the unit price` |
| `empower buyers` | `let the buyer see the factory's quote` |
| `优化流程` | `把第一次验货提前到生产 30% 的时候` |

**规律：AI 词的特点是「听起来对，但换一个人说也一样」。换成具体动作后，只有你一个人会这么说。**

---

# 五、标点黑名单

| 项 | 规则 | 实测 |
|---|---|---|
| 破折号 `—` | 一篇 ≤3 处 | 5/20 篇超标 |
| 冒号 + 列表 | 一篇 ≤2 处 | — |
| emoji | 一个都不留 | 2/20 篇有 |
| 整句加粗（`**...**`） | 禁用 | 营销腔 |
| 全大写单词 | 禁用 | — |
| `...` 三点省略 | 一篇 ≤1 处 | — |

---

# 六、必须有的五样（反过来的硬约束）

**每篇至少命中两条，一条都没命中就不合格。**

| # | 要素 | 例子 |
|---|---|---|
| 1 | 一个具体场景（时间 + 地点 + 在场的人） | `Last week a client asked me for 7% off.` |
| 2 | 一句引号里的原话 | `"Why do you give all the high-margin orders to other suppliers?"` |
| 3 | 一个只有当事人知道的操作细节 | `±3% tolerance measured at three points`、`AQL 2.5`、`拼柜`、`装柜顺序` |
| 4 | 一个当时的错误判断 | `I wanted that saving too.` |
| 5 | 一个具体代价（钱 / 时间 / 关系） | `损失了 50 万`、`三个月后客户跑了`、`跟单为这个柜子道歉了四次` |

**为什么这五条有效：** 它们都无法从公开资料里编出来。**只有当事人在现场。**

**AI 的危险不是文笔差，是它能生成一段「结构完美但没有这五样任何一种」的稿子。**

---

# 七、改写对照表（真实样本）

## 例 1：抽象开头 → 事件开头

**原文（130 曝光）**
> `Anyone can film a showroom. I went to the floor.`

**其实这句开头是好的**（简短、有对比）。问题在后面：

> `What I was looking for wasn't whether the plant looks good. It's whether it can hold up when something goes wrong.`

**+ `not ... It's ...` 句式。**

**改法：** 保留开头，把 `not...It's...` 换成具体动作。

> `Anyone can film a showroom. I went to the floor.`
> （空行）
> `I pulled samples off the line that they hadn't picked for me.`
> `Then I asked the line supervisor what happens when a batch fails the wall-thickness check. He had an answer ready. That was the part I actually wanted.`

## 例 2：论断开头 → 场景开头

**原文**
> `A product catalogue should not make the buyer assemble the product in their head.`

**问题：** 正确、清楚、但没有任何人在里面。

**改法：**
> `I spent 40 minutes on a catalogue last week trying to work out whether two bottle lids fit the same body.`
> （空行）
> `The answer was three pages apart.`
> （空行）
> `That's a small thing, but it tells you who the catalogue was made for.`

**区别：** 前者是一个主张，后者是一次经历。**经历可以被质疑细节，主张只能被同意或不同意。**

## 例 3：假脆弱 → 真失误

**原文（假脆弱）**
> `When I first started in this industry, I made a lot of mistakes.`

**问题：** 有年份，没有内容。任何人可以这样说。

**改法（真失误）**
> `My first year, I signed off a colour match under daylight only.`
> （空行）
> `The buyer opened the carton under warm light and the reds were two shades off.`
> `We re-did 8,000 units.`

**区别：** 前者在暗示自己吃过苦，后者在交代一件具体的事。

## 例 4：清单当交付 → 判断当交付

**原文**
> `2. Collection logic: A single generic stress ball is easy to copy.`
> `3. Retail-ready presentation: ASMR and unboxing may create discovery online.`

**问题：** 每个点都是一句「这是什么」，没有「我怎么判断」。

**改法**
> `2. Collection logic: I ask whether the range survives losing one SKU. If cancelling one item breaks the whole set on shelf, it was never a collection — it was five products that happened to ship together.`
> `3. Retail-ready: unboxing gets you the first sale. The shelf gets you the second one. I check whether the packaging still explains the product with no video around it.`

---

# 八、跨篇检查（最重要的一节）

**单看一篇看不出 AI 味，连着看三篇就出来了。**

## 三篇连查

| 检查 | 不合格信号 |
|---|---|
| 三篇的开头方式 | 三篇都是抽象论断 → **重写两篇的开头** |
| 三篇的结尾方式 | 三篇都是提问 → **换两种** |
| 三篇的中段形态 | 三篇都是编号清单 → **至少一篇改成过程推进** |
| 三篇的金句位置 | 三篇都在倒数第二段 → **打散** |
| 三篇的第一人称密度 | 三篇都没有 `I` 开头 → **至少一篇要有** |

## 十条连查（用户已发 5 篇以上时）

把最近 10 篇的开头和结尾各取一句，排成一列看：

**如果十行读起来像同一个人在同一天写的 → 问题不在这一篇，在于没有变化。**

**改法：** 建一个「已用清单」，记录用过的开头句式和结尾句式，下一篇从没用过的里面选。

---

# 九、终检：读三遍

**改完不要直接交，读三遍，每遍只查一件事。**

| 遍 | 只查 | 问自己 |
|---|---|---|
| 1 | 画面 | 读完能不能在脑子里看见一个地方、一个人、一个动作？看不见 → 第 3 层有问题 |
| 2 | 声音 | 大声读出来，有没有一句是「你会对朋友这么说」的？一句都没有 → 全是书面语 |
| 3 | 判断 | 有没有一个观点是只有在这个行业待过的人才会说的？没有 → 在讲常识 |

## 最后一问

> **如果把这篇的作者名字换成任何一篇文章的作者，还成立吗？**
>
> 成立 → 这篇没有你的指纹。
> 不成立 → 可以发。

**这是整套检查里唯一真正重要的一个问题。前面所有条目都在服务它。**

---

# 十、常见误判（不要过度矫正）

## 1. 不要因为「有清单」就说 AI 味

**真实的行业帖需要清单。** 问题不是清单，是清单里全是名词没有判断。

## 2. 不要因为「用了数据」就说 AI 味

**数据是信任来源，不是 AI 信号。** AI 味来自「没有来源的数字」和「总结式的数据」。

## 3. 不要为了去 AI 味而故意写得粗糙

**粗糙不是人味，含糊才是问题。**

真实的人写得具体，不是写得乱。

## 4. 不要每篇都塞故事

**如果用户那天没有值得写的事，就写分析型。** 硬编故事是最严重的违规（见主文件铁律：不许编故事）。

## 5. 不要把「短句」当成万能解药

**全是短句会让读者窒息。** 长短交替才是人味。