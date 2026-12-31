<p align="center">
  <img src="assets/ligong-purge-icon.jpg" width="140" height="140" alt="anti-力工梭哈-skill logo" />
</p>

<h1 align="center">anti-力工梭哈-skill · anti-ligong-suoha-skill</h1>

<p align="center">
  <strong>Stop starving yourself to save up for one big simp payout. Send a photo and a budget, get the 3 upgrades that actually make you hotter — face, body, fit, voice, life — then go get the date.</strong>
</p>

<p align="center">
  <sub>别再省吃俭用攒钱，指望一把砸下去换来喜欢。丢一张照片和一个预算，直接告诉你最该改的 3 件事：脸、身材、穿搭、声音、生活，改完交给 hookup-skill 去约。</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Skills-1%20Router%20%2B%206%20Sub--Skills-111827?style=flat-square" alt="1+6 Skills"/>
  <img src="https://img.shields.io/badge/Works_With-Claude_%7C_Codex_%7C_Cursor_%7C_Gemini_%7C_OpenCode_%7C_Grok-blueviolet?style=flat-square" alt="Compatible Clients"/>
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License"/>
</p>

<p align="center">
  <strong><a href="#english">English</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#中文">中文</a></strong>
</p>

---

<a id="english"></a>

## English

### What this is

A 力工 (ligong) is the guy who is cheap with himself, hoards money, and hopes one big spend — gifts, dinners, a huge bride price — will buy him love. This suite flips that: **keep the kindness, cut the one-sided spending, and put the effort into becoming the guy people are attracted to in the first place.**

Money isn't useless. Across 45 countries women on average rated a partner's financial prospects as more important (Walter et al., 2020). But money doesn't replace looks, posture, voice or presence, and what people *say* they want in a partner doesn't predict who they're actually drawn to in person (Eastwick & Finkel, 2008).

It's the prequel to [hookup-skill](https://github.com/Super-Stud/hookup-skill): this repo upgrades **you**; hookup-skill handles **profiles, texting and dates**. It was built with the fusion workflow of [super-saiyan-skill](https://github.com/Super-Stud/super-saiyan-skill).

### Architecture

```mermaid
flowchart TD
    U[Photo / full-body shot / 30s voice / wardrobe / budget / spending dilemma] --> R[ligong-purge<br/>ROI triage: Top 3 moves]
    R --> M[ligong-mindset<br/>covert contracts, impulse spending]
    R --> F[ligong-face<br/>barber script, beard, skin]
    R --> B[ligong-body<br/>V-taper, fat loss, posture]
    R --> S[ligong-style<br/>fit, silhouette, scent order]
    R --> V[ligong-voice<br/>voice, pace, frame]
    R --> L[ligong-lifestyle<br/>weekly social life, photos]
    M --> T[(~/.ligong-purge/<br/>4-week before/after review)]
    F --> T
    B --> T
    S --> T
    V --> T
    L --> T
    T --> H[hookup-skill<br/>hookup-profile / hookup-chat]
```

| Skill | Job |
| --- | --- |
| `ligong-purge` | Router. Reads whatever you send, finds what drags you down most, returns at most 3 moves, routes to 1–2 sub-skills. |
| `ligong-mindset` | Spots covert contracts, one-sided spending and impulse payouts; redirects money to yourself. |
| `ligong-face` | Front + side photo → 3 cheap, reversible fixes and a script you can read to your barber. |
| `ligong-body` | Branches by build (high body fat / skinny / skinny-fat); shoulders, back, upper chest, fat loss, posture. |
| `ligong-style` | Wardrobe audit first, fit and silhouette over logos, ¥500 / ¥1,500 / ¥3,000 plans, hygiene before cologne. |
| `ligong-voice` | 30-second voice check, one fix at a time, plus short drills for calm boundaries. |
| `ligong-lifestyle` | One repeatable weekly activity, non-cringe photo rules, handoff to hookup-profile. |

### Before & after

**Input:** front photo, full-body photo, "budget ¥1,500, what should I change? Also thinking of buying a ¥900 cologne."

| Plain AI | anti-力工梭哈-skill |
| --- | --- |
| "Exercise regularly, eat healthy, dress well, be confident, and choose a fragrance that suits your personality." | **Biggest drag right now:** high body fat — round face, no jawline, T-shirt hanging off the shoulders.<br>**Top 3:**<br>1. Cut fat + full-body lifting 3x/week, ~1.6 g protein per kg → `ligong-body`<br>2. New haircut, sides faded, top with height. Barber script: "Sides 2 to 1, top 6 cm, textured, fringe to the side." → `ligong-face`<br>3. Kill the oversized logo tee; ¥1,500 on 2 fitted tops, 1 straight-leg trouser, hem the trousers → `ligong-style`<br>**Skip for now:** the ¥900 cologne. Get hygiene and antiperspirant sorted first; scent matters up close, not in photos. |

### Install

```bash
git clone https://github.com/Super-Stud/anti-ligong-suoha-skill.git
cd anti-ligong-suoha-skill
./scripts/install.sh claude   # or: codex | cursor | gemini | opencode | workbuddy | openclaw | agents | all
```

This symlinks all 7 skills into that client's skills folder. Start a new session and say something like "看看我这张照片，预算 1500，先改哪".

### Tracking

If you want it, progress is kept locally in `~/.ligong-purge/`: `profile.md`, `progress-log.md`, `saved-money.md`. Retake photos from the same angle every 4 weeks and review.

### Evidence, not bro-science

- No "1.618 golden ratio". The shoulder-to-waist figure used here is about 1.67, the ratio women preferred in Dixson et al. (2003), and it's a direction, not a requirement.
- Expansive posture is about how others see you (Vacharkulksemsuk et al., 2016, reported as odds). It is not a hormone hack; the testosterone claim didn't replicate (Ranehill et al., 2015).
- Most studies cited used Western samples and describe averages. Adjust to your own face, budget and culture.

### Credits

Ideas and mechanics were studied from these open-source projects; all text here is written from scratch:
[raysvitla/looksmaxxing-skill](https://github.com/raysvitla/looksmaxxing-skill) (MIT),
[jpeslar1/john-peslar-ai-skills](https://github.com/jpeslar1/john-peslar-ai-skills) (MIT),
[shuchuansheng-cmyk/fitness-coach-skill](https://github.com/shuchuansheng-cmyk/fitness-coach-skill) (MIT),
[googlarz/fashion-skill](https://github.com/googlarz/fashion-skill) (CC BY 4.0),
[YixiaJack/feng-ge-skill](https://github.com/YixiaJack/feng-ge-skill) (MIT),
[YixiaJack/dating-master-skill](https://github.com/YixiaJack/dating-master-skill) (MIT),
[weiambt/socialization-practice](https://github.com/weiambt/socialization-practice) (MIT).

Research: Urbaniak & Kilmann (2003, *Sex Roles*); Eastwick & Finkel (2008, *JPSP*); Walter et al. (2020, *Psychological Science*); Dixson & Brooks (2013, *EHB*); Janif, Brooks & Dixson (2014, *Biology Letters*); Coetzee, Perrett & Stephen (2009, *Perception*); Whitehead et al. (2012, *PLoS ONE*); Hughes et al. (2013, *Annals of Internal Medicine*); Sell et al. (2017, *Proc. R. Soc. B*); Dixson et al. (2003, *Archives of Sexual Behavior*); Swami & Tovée (2005, *Body Image*); Schoenfeld et al. (2017, *J. Sports Sciences*); Morton et al. (2018, *BJSM*); Howlett et al. (2013, *JFMM*); Roberts et al. (2009, *IJCS*); Vacharkulksemsuk et al. (2016, *PNAS*); Ranehill et al. (2015, *Psychological Science*); Feinberg et al. (2005, *Animal Behaviour*); Puts (2005, *EHB*); Puts et al. (2016, *Proc. R. Soc. B*); Miller et al. (1976, *JPSP*); Antonakis et al. (2011, *AMLE*); Ward et al. (2018, *JAMA Facial Plastic Surgery*); Willis & Todorov (2006, *Psychological Science*); Moreland & Beach (1992, *JESP*); Sprecher et al. (2013, *JESP*); Sundelin et al. (2013, *Sleep*); Griskevicius et al. (2006, *JPSP*); AAD acne guidelines (Reynolds et al., 2024).

Books and thinkers: Robert Glover, *No More Mr. Nice Guy*; Mark Manson, *Models*; Nietzsche; Baudrillard, *The Consumer Society*; Olivia Fox Cabane, *The Charisma Myth*; Roger Love, *Set Your Voice Free*; Julian Treasure; Geoffrey Miller, *The Mating Mind*; Erving Goffman, *The Presentation of Self in Everyday Life*; Luca Turin & Tania Sanchez, *Perfumes: The A-Z Guide*; Jeff Nippard; Mike Israetel et al., *Scientific Principles of Hypertrophy Training*; Derek Guy (principles only, in our own words).

### License

MIT © 2026 Super-Stud

---

<a id="中文"></a>

## 中文

### 这是什么

力工：平时对自己抠，攒着钱，指望靠送礼、请客、砸彩礼一把换来喜欢。这套 skill 反过来干：**善意留着，单向供血砍掉，把钱和劲儿花在把自己变成别人本来就会被吸引的人。**

钱不是没用。45 国研究里，女性平均更看重对方的经济前景（Walter 等，2020）。但钱补不上外形、体态、声音和状态；而且人嘴上说的择偶标准，预测不了见面时真正的心动（Eastwick & Finkel，2008）。

它是 [hookup-skill](https://github.com/Super-Stud/hookup-skill) 的上篇：这里负责**把你自己改好**，hookup-skill 负责**资料页、聊天和约会**。制作过程用了 [super-saiyan-skill](https://github.com/Super-Stud/super-saiyan-skill) 的融合流程。

### 架构

```mermaid
flowchart TD
    U[照片 / 全身照 / 30 秒语音 / 衣柜 / 预算 / 花钱纠结] --> R[ligong-purge<br/>全局 ROI 排序：只给 Top 3]
    R --> M[ligong-mindset<br/>隐性契约、冲动砸钱]
    R --> F[ligong-face<br/>理发师指令、胡子、皮肤]
    R --> B[ligong-body<br/>倒三角、减脂、体态]
    R --> S[ligong-style<br/>合身、廓形、气味顺序]
    R --> V[ligong-voice<br/>声音、语速、框架]
    R --> L[ligong-lifestyle<br/>每周社交、拍照]
    M --> T[(~/.ligong-purge/<br/>每 4 周前后对比)]
    F --> T
    B --> T
    S --> T
    V --> T
    L --> T
    T --> H[hookup-skill<br/>hookup-profile / hookup-chat]
```

| Skill | 干什么 |
| --- | --- |
| `ligong-purge` | 总路由。看你丢来的东西，找出最拖后腿的地方，最多给 3 件事，派给 1–2 个子 skill。 |
| `ligong-mindset` | 揪出隐性契约、单向花钱和冲动爆金币，把钱转回自己身上。 |
| `ligong-face` | 正面 + 侧面照 → 3 个便宜、可逆的改动，外加能直接念给理发师的指令。 |
| `ligong-body` | 按偏胖 / 偏瘦窄肩 / 瘦胖子分支；肩、背、上胸、减脂、体态。 |
| `ligong-style` | 先盘衣柜，合身和廓形压过 Logo，¥500 / ¥1,500 / ¥3,000 三档清单，先干净再香水。 |
| `ligong-voice` | 30 秒语音体检，一次只改一个问题，附冷静边界的短演练。 |
| `ligong-lifestyle` | 每周一个固定活动，不尴尬的拍照规则，然后交给 hookup-profile。 |

### 改造前后对比

**输入：** 正面照、全身照，“预算 1500，先改哪？另外想买一瓶 900 的香水。”

| 普通 AI | anti-力工梭哈-skill |
| --- | --- |
| “坚持运动、健康饮食、注意穿搭、保持自信，选择适合自己气质的香水。” | **现在最拖后腿的：** 体脂偏高，脸圆没下颌线，T 恤从肩膀上挂下来。<br>**Top 3：**<br>1. 减脂 + 每周 3 次全身力量训练，蛋白质约 1.6 g/kg → `ligong-body`<br>2. 换发型，两侧渐变、顶部做高度。理发师指令：“两侧从 2 号渐变到 1 号，顶部留 6 厘米做纹理，刘海侧分。” → `ligong-face`<br>3. 扔掉那件大 Logo 宽松 T；1500 买 2 件合身上衣、1 条直筒裤，裤脚改短 → `ligong-style`<br>**先别买：** 900 的香水。先把清洁和止汗做好，气味是近距离相处的事，照片里闻不到。 |

### 安装

```bash
git clone https://github.com/Super-Stud/anti-ligong-suoha-skill.git
cd anti-ligong-suoha-skill
./scripts/install.sh claude   # 或：codex | cursor | gemini | opencode | workbuddy | openclaw | agents | all
```

会把 7 个 skill 全部软链到对应客户端的 skills 目录。新开一个会话，直接说“看看我这张照片，预算 1500，先改哪”。

### 进度记录

需要的话，进度只存在本机 `~/.ligong-purge/`：`profile.md`、`progress-log.md`、`saved-money.md`。每 4 周同一角度重拍一次，做前后对比。

### 只留站得住的说法

- 不讲“1.618 黄金比例”。这里用的肩宽约为腰宽 1.67 倍，来自 Dixson 等（2003）里女性最偏好的比例，是方向，不是硬指标。
- 舒展姿态改变的是别人看你的感觉（Vacharkulksemsuk 等，2016，原文说的是几率比），不是激素外挂；力量姿势提升睾酮的说法没有被重复出来（Ranehill 等，2015）。
- 引用的研究大多是欧美样本，说的是平均趋势。按你自己的长相、预算和文化调整。

### 致谢

借鉴了以下开源项目的思路和机制，本仓库文字全部原创：
[raysvitla/looksmaxxing-skill](https://github.com/raysvitla/looksmaxxing-skill)（MIT）、
[jpeslar1/john-peslar-ai-skills](https://github.com/jpeslar1/john-peslar-ai-skills)（MIT）、
[shuchuansheng-cmyk/fitness-coach-skill](https://github.com/shuchuansheng-cmyk/fitness-coach-skill)（MIT）、
[googlarz/fashion-skill](https://github.com/googlarz/fashion-skill)（CC BY 4.0）、
[YixiaJack/feng-ge-skill](https://github.com/YixiaJack/feng-ge-skill)（MIT）、
[YixiaJack/dating-master-skill](https://github.com/YixiaJack/dating-master-skill)（MIT）、
[weiambt/socialization-practice](https://github.com/weiambt/socialization-practice)（MIT）。

论文、著作与专家见上方英文部分的列表。

### 协议

MIT © 2026 Super-Stud
