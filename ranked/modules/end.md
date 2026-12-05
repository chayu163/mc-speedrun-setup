# End（末地龙战）— MCSR Ranked 1.16.1 技术模块

> 来源：2026-12 调研（WebSearch 交叉验证；minecraft.wiki、reddit 正文抓取受限处已在各项标注）。无法证实的说法一律标**尚未验证**。

## One Cycle（单周期龙杀）

**定义**：龙完成水晶阶段后的第一次落地（perch）期间完整击杀，不让其再次起飞。打两轮以上 perch 称 multi-cycle，垫底方案。

- **稳定 one cycle（safe）**：等龙进入 LANDING_APPROACH 自然落地，站定预摆床位，龙头低垂时引爆。伤害余量大、失误可补救，耗时多几秒。
- **风险 one cycle（risky/greedy）**：压缩引信节奏、贴更近站位、减少床位换秒数，爆点更吃龙头对位。失败常致龙提前起飞，损失大于省时。Ranked 高分段一般取中庸：标准床位 + 稳定节奏。

**主流 setup**（床位相对出口传送门中心 (0,0) 与龙头落点的关系）：front（龙头前方框架）、back（龙头后方）、side（侧面）、offset（错位床）。"1/8 setup"细分位术语**尚未验证**，可能是圈内叫法。

**操作要点**：潜行贴传送门边缘摆床（防坠落）→ 龙落地低头瞬间右键引爆（床在末地右键即爆，无引信）→ 未死切换雪球/弓补刀，无敌帧窗口后再爆下一床。

**代表玩家**：doogile 的 end fight 教学与对局是最常被引用的公开材料（youtube.com/@doogile，具体视频 URL 待补抓）。Feinberg、lowk3y_、Infume 等以 one cycle 为默认目标，个体 setup 细节**尚未验证**。

## Zero Cycle（零周期龙杀）

**原理**：龙入场盘旋时会低空经过出口传送门上方（home position 一带）。预判入场轨迹 → 提前上到传送门床岩顶 → 摆床 → 龙头进入爆炸范围同刻引爆，可吃满 exposure 的爆炸伤害。龙从未 perch，"零个周期"。

**风险**：引爆偏早偏晚都打不满伤害，且常把龙"送进" perch 或激怒其 strafing；失误后转 one cycle 会更乱。与龙的入场 RNG 高度耦合，属高风险高回报选项，通常明确优势时使用。成功率数值**尚未验证**，不要写具体百分比。哪位顶尖玩家在 ranked 常规化使用**尚未验证**。

## Dragon Mechanics（龙的机制）

**相位状态机**（DragonPhaseManager）：HOLDING_PATTERN（绕柱盘旋）→ STRAFING_ATTACK（悬停喷火弹）→ CHARGING_PLAYER（冲撞）→ LANDING_APPROACH（降落）→ SITTING_FLAMING / SITTING_SCANNING（坐姿）→ TAKEOFF（起飞）。

**Perch manipulation（落地引导）**：用箭/雪球/床伤龙，打断盘旋节奏，使其更快进入 LANDING_APPROACH 并在 home position 落座。证据：
- [What is dragon perch manipulation…](https://www.reddit.com/r/minecraftspeedrun/comments/1f4kc3o/what_is_dragon_perch_manipulation_and_what_seeds/)
- [can somebody explain the bedrock perch manipulation?](https://www.reddit.com/r/minecraftspeedrun/comments/10wiwx7/can_somebody_explain_the_bedrock_perch/)
- [how does dragon perch manipulation actually work?](https://www.reddit.com/r/minecraftspeedrun/comments/xo0rv2/how_does_dragon_perch_manipulation_actually_work/)
- [What are "forced perches"?](https://www.reddit.com/r/minecraftspeedrun/comments/14t7xpm/what_are_forced_perches/)

**对站位的影响**：strafing 时龙悬停喷 dragon's breath 云（持续伤害+击退），站位留横移空间；CHARGING_PLAYER 能撞飞玩家（接 MLG 或吃摔伤）；snowball/弓命中龙首可打断冲撞。打断阈值数值**尚未验证**。perch 时长约 30 秒且受伤害影响可提前起飞（打龙头促起飞），精确 tick 数**尚未验证**。

## Bed Timing（床的引信与伤害）

- **无引信**：床在末地/下界右键当刻爆炸；末影水晶被击当刻爆炸。只有 TNT 有 80 tick 引信。
- **爆炸强度**：床 power 5、末影水晶 power 6、TNT power 4（Minecraft Wiki Explosion 页一致记载）。伤害按"爆心到 hitbox 距离 + 视线暴露率（exposure raycast）"计算，贴脸无遮挡最高。爆炸上限约 71（裸伤害公式上限）；"one cycle 一床需 ~95 伤害"之类说法与机制不符，不采用。二连床合并伤害数值**尚未验证**。
- **hitbox**：龙是复合 hitbox（头、颈、身、翼×2、尾×3 独立判定）。爆点对准头部区域收益最大，头部受击也影响起飞决策。
- **无敌帧**：约 0.5 秒受击无敌帧，窗口内只有更高伤害生效——"摆一张爆一张"有收益递减。节奏：爆 → 隔约半秒 → 再爆。摆床时机：龙头越过床位、低头对准传送门的瞬间引爆，宁可略晚不可略早。

## Pearl Clipping 与 Hotbar

**Pearl clip 进 End**：1.16 any% 标准技巧——对准传送门框内侧 bedrock/边角投掷珍珠，利用落点判定卡进方块间隙，替代全清框架。具体教程 URL 待补抓。

**珍珠分配**：Ranked 常见做法是多带珍珠（龙战位移 + 出口 portal clip 都要消耗）；常见"2~3 颗入场、留余量"的说法各来源不一致，**尚未验证**。

**Hotbar 原则**：高频操作靠手最近——床位（1~2 排）+ 雪球（断冲撞/补水晶/保持仇恨）+ 方块（垫脚/挡 breath/搭路）+ 珍珠（位移 + clip）+ 水桶（MLG）。槽位顺序各家差异大，写原则不写统一槽序。个体确切槽序**尚未验证**。

## 特殊情况与终局

- **龙不 perch**：持续 snowball/箭打龙头触发相位切换（perch manipulation 的主动用法）；被 charge 反复冲撞时用方块/柱体脱离 targeting。"卡死节点需重进 End"说法**未找到来源，尚未验证**。
- **末影人管理**：视线管理——准星不停留在末影人头部三格内；被激怒退掩体/搭高台。雕刻南瓜免疫注视激怒（合法机制，遮挡视野故速通少用）；ranked 实战是否有人用南瓜**尚未验证**。
- **摔伤保护**：水桶 MLG；干草捆减伤 80%（Wiki 一致）可预铺在传送门周围落点；1.16 无粉末雪可用（1.17 才有，相关摘要属错误信息，不采用）。Pearl 也可作位移补救。

## 玩家 setup 差异（仅列有证据的）

- **doogile**：公开 end fight 教学视频（spawn 读取、雪球 track、床位与引爆节奏），具体 URL 待补抓。
- **Infume**：搜索摘要显示有 "How to Win the End Fight FAST (Bed Break Tutorial)" 类 ranked 教学视频（摘要级证据，无完整 URL）。
- **Feinberg / lowk3y_ / edcr / silverrruns**：个体 setup 差异未取得一手证据，**尚未验证**，如需分人写差异应以其 VOD 原片核对。

## Ranked 场景

- **机制层面**：未找到任何权威来源表明 ranked.mc 修改了龙的 AI、伤害或 End 生成——默认 vanilla；多人同图带来的只是策略取舍差异。若 server-side 有改动**尚未验证**（需查 ranked 官方 Discord/规则页）。
- **资源留存**：珍珠宁多勿少（掉虚空是常见翻车点）；具体目标数量各说纷纭，**尚未验证**。

## 待补证据（写完后的核对项）

1. minecraft.wiki/w/Ender_Dragon 与 /w/Explosion 原文（本次被 Cloudflare 拦截，数值基于多源一致的摘要）。
2. doogile 频道 end fight 教学原片 URL 与时间戳。
3. 上列 4 条 reddit 帖子正文（URL 已验证，正文未读取）。
4. ranked.mc 官方规则页，确认 End 是否有 server-side 修改。
