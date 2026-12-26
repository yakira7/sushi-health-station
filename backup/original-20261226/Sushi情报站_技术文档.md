# Sushi情报站 · 技术复刻文档

> 本文档供工程师完整复刻「Sushi情报站」工作台。涵盖设计风格、工作逻辑、页面功能、数据格式四大部分。仅凭本文档 + 一份导出 CSV，即可在新实现中原样恢复全部数据与体验。
>
> - 源实现：`index.html`（单文件，约 969 行，零依赖）
> - 文档版本对应功能基线：2026-08（排尿标签为「尿团偏小/血尿/频繁蹲猫砂盆」，便便含「明显毛团」、无「糊状」）

---

## 0. 技术概览

| 项    | 说明                                                   |
| ---- | ---------------------------------------------------- |
| 形态   | 单文件 HTML 应用（HTML + 内联 CSS + 原生 JS），**无任何外部依赖、无构建步骤** |
| 运行方式 | 浏览器直接打开；或静态托管后手机访问；支持「添加到主屏幕」（PWA-lite）              |
| 目标设备 | 手机优先（iOS Safari 为主），单手可操作，最大内容宽度 520px               |
| 数据存储 | 全部存于浏览器 `localStorage`，两个 key；CSV 导出/导入做备份与迁移        |
| 语言   | 中文（`lang="zh-CN"`）                                   |
| 页面数  | 4 个 Tab 页，底部固定导航切换，无路由、无服务端                          |

`<head>` 关键 meta：

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Sushi情报站">
<link rel="icon" href="icon.png">
<link rel="apple-touch-icon" href="icon.png">
```

> 注意：`maximum-scale=1.0, user-scalable=no` 禁用了捏合缩放（已知无障碍妥协，复刻时可选择保留原行为或放开）。`apple-mobile-web-app-capable=yes` 使主屏图标以独立 WebApp 形态运行——**主屏图标与浏览器内打开是两个独立的 localStorage 源，数据不互通**，这是刻意（或者说平台固有）行为，文档使用者须知。

---

## 1. 设计风格

### 1.1 设计语言

- **风格关键词**：暖色马卡龙、圆角、柔和投影、emoji 驱动、拟人化猫口吻文案。
- **整体气质**：像一本可爱的猫咪手账，而非医疗工具。所有文案用第二人称哄猫口吻（如「今天Sushi吃得怎么样呀？」「这个文件Sushi看不懂哦」）。
- **图形语言**：无图片图标库，**全部图标为 emoji**；装饰元素是 `opacity:.13` 的大号 emoji（🐾🐟🐱 等）作为卡片水印（`.deco`，`pointer-events:none`）。

### 1.2 配色方案

全部主题色定义在 `:root` CSS 变量中：

| 变量                           | 色值                                | 用途                          |
| ---------------------------- | --------------------------------- | --------------------------- |
| `--orange`                   | `#F9A66C`                         | 主色：选中 chip、图表柱、主按钮渐变起点      |
| `--orange-deep`              | `#F08A3C`                         | 主色加深：强调文字、tabbar 选中、主按钮渐变终点 |
| `--orange-light`             | `#FFE8D6`                         | 主色浅底：步进按钮底、今日日历格底、tabbar 顶边 |
| `--cream`                    | `#FFF9F2`                         | **全局背景色**                   |
| `--card`                     | `#FFFFFF`                         | 卡片背景                        |
| `--pink` / `--pink-deep`     | `#FFD9E1` / `#F2A0B5`             | 粉色系：看板渐变、「回到今天」按钮、事件标签      |
| `--blue` / `--blue-deep`     | `#CDE8F6` / `#7FB8D8`             | 蓝色系：软性告警、导入按钮、图表达标虚线        |
| `--green` / `--green-deep`   | `#D9F0DC` / `#7BC97E`             | 绿色系：导出按钮、达标徽章、达标柱色、日历绿点     |
| `--yellow` / `--yellow-deep` | `#FFF3CE` / `#F5C542`             | 黄色系：警告告警、高亮行、日历黄点           |
| `--purple` / `--purple-deep` | `#EBDEF7` / `#B48CD9`             | 紫色系：驱虫相关、日历紫点               |
| `--red-soft` / `--red-deep`  | `#FCDCD4` / `#F08080`             | 红色系：删除按钮、异常柱/红点             |
| `--text`                     | `#5C4A3D`                         | **主文字色（暖深棕）**               |
| `--text-light`               | `#A08A78`                         | 次要文字色（hint、图例、单位）           |
| `--radius`                   | `18px`                            | 卡片统一圆角                      |
| `--shadow`                   | `0 4px 14px rgba(240,138,60,.10)` | 卡片统一投影（暖橙染色）                |

**常用硬编码色**（未纳入变量，复刻时直接照抄）：边框 `#F3E2D3`、输入框底 `#FFFDFA`、看板深棕标题 `#8A5A3B`、看板副文案 `#A5765A`、相伴行 `#C46A8A`、网格线 `#F5EADF`、图表轴文字 `#B8A190`、tooltip 底 `#FFF7EF` / 边 `#E9C9A8` / 字 `#8A5A3B`、页脚 `#C4A895`、小卡标签 `#B08A6E`、徽章文字 `#3E8A48`（绿）/ `#9C7B1D`（黄）/ `#3E6E8C`（蓝）、删除红 `#C0564A`。

**看板渐变**：`linear-gradient(135deg,#FFE8D6 0%,#FFD9E1 100%)`（橙→粉）。  
**小卡渐变**：`linear-gradient(150deg,#FFEDD9 0%,#FFDDE6 55%,#DCEFFB 100%)`（橙→粉→蓝）。  
**水量总卡渐变**：`linear-gradient(135deg,#E3F2FB,#F0F9FF)`（浅蓝）。  
**主按钮渐变**：`linear-gradient(135deg,#F9A66C,#F08A3C)`。

### 1.3 字体与字号

- **字体族**：`-apple-system, BlinkMacSystemFont, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif`（纯系统字体，无 Web Font）。
- **基准字号**：body `15px`。

| 场景                   | 字号                   | 字重       |
| -------------------- | -------------------- | -------- |
| 页面大标题 `h2.pageTitle` | 20px                 | 900      |
| 看板主句 `.board .big`   | 21px（年龄数字 30px 橙色加粗） | 800      |
| 小卡名字                 | 24px                 | 900      |
| 卡片标题 `h3`            | 15.5px               | 默认（继承加粗） |
| 日历月标题                | 18px                 | 800      |
| chip 选项              | 13.5px               | 选中 600   |
| 正文/表单                | 13.5–15px            | —        |
| hint 提示              | 12px                 | —        |
| tabbar 文字            | 11.5px               | 选中 600   |
| 日历星期                 | 11.5px               | 600      |
| 图表轴/图例               | 10.5–11px            | —        |
| 小卡字段标签               | 10.5px               | —        |

### 1.4 间距与布局体系

- **容器**：`#app{max-width:520px; margin:0 auto; min-height:100vh}`，桌面端居中、手机端全宽。
- **页面内边距**：`.tab-page{padding:14px 14px 96px}`（底部 96px 为 tabbar 留位）。
- **卡片**：`.card{padding:16px; margin-bottom:13px; border-radius:18px; box-shadow:var(--shadow); overflow:hidden}`。
- **chips 组**：`display:flex; flex-wrap:wrap; gap:8px`。
- **底部 tabbar**：`position:fixed; bottom:0; height:74px; max-width:520px; 背景 rgba(255,255,255,.96) + backdrop-filter:blur(10px); border-top:1.5px solid #FFE3CC; padding-bottom:env(safe-area-inset-bottom)`。4 个按钮均分（`flex:1`）。
- **日历网格**：`grid-template-columns:repeat(7,1fr); gap:3px`，格子 `aspect-ratio:1; border-radius:12px`。
- **统计网格**：`grid-template-columns:1fr 1fr; gap:11px`（2 列，最后一项跨整行）。
- **小卡信息网格**：`grid-template-columns:1fr 1fr; gap:8px`，`.wide` 项 `grid-column:1/-1`。

### 1.5 组件样式规范

**chip（选项药丸）**——全站最核心的交互元件：

- 默认：`padding:9px 14px; border-radius:999px; border:1.5px solid #F3E2D3; background:#FFFDFA; font-size:13.5px`。
- 选中 `.sel`：`background:var(--orange); border-color:var(--orange); color:#fff; font-weight:600; box-shadow:0 3px 8px rgba(249,166,108,.35)`。
- 按下：`:active{transform:scale(.93)}`。
- chip 内可含 `<small>`（如 `+60ml`），`opacity:.75; font-size:11px`。

**文本输入 `.tin`**：`width:100%; border:1.5px solid #F3E2D3; border-radius:12px; padding:10px 12px; background:#FFFDFA; font-size:14px; outline:none; margin-top:9px`；`:focus{border-color:var(--orange)}`；textarea 版 `resize:none; min-height:64px`。

**迷你输入 `.miniIn`**：`width:88px; padding:7px 9px; border-radius:10px; text-align:center`，日期版 `.dateIn{min-width:130px}`。

**步进器 `.stepper`**：左右 `44×44px` 圆角 14px 按钮（浅橙底 + 深橙字，22px/700），中间数字输入 `76×44px`（19px/700 居中）。按下 `scale(.88)`。

**主按钮 `.btn-main`**：`flex:1.6; padding:15px 8px; border-radius:17px; 橙色渐变; color:#fff; font-size:16px; font-weight:800; box-shadow:0 6px 16px rgba(240,138,60,.35)`；按下 `scale(.95)`。

**次按钮 `.btn-sub`**：`flex:1; padding:15px 8px; border-radius:17px; border:1.5px solid #F3D9C2; background:#fff; color:var(--orange-deep); font-size:14px; font-weight:600`。

**数据按钮（导出/导入）**：`.dataBtns` 两枚均分；导出绿底 `#D9F0DC/#3E8A48`，导入蓝底 `#CDE8F6/#3E6E8C`。

**toast**：`position:fixed; left:50%; bottom:120px; 背景 rgba(92,74,61,.92); color:#fff; padding:13px 22px; border-radius:999px; font-size:14px`，淡入上滑，**2 秒自动消失**。

**告警条 `.alertbar`**：`border-radius:14px; padding:11px 14px; font-size:13px`，两档：`.warn`（黄底黄字）与 `.soft`（蓝底蓝字）。

**徽章 `.badge`**：`padding:5px 11px; border-radius:999px; font-size:12px; font-weight:700`；`.ok` 绿 / `.no` 黄。

### 1.6 图标风格与交互反馈

- **图标**：全部 emoji，无 icon font / SVG 图标库（图表除外）。
- **页面切换动画**：`pageIn .28s ease`（opacity 0→1 + translateY(8px)→0）。
- **tabbar 选中**：图标 `scale(1.18)`，文字变橙加粗；按下 `scale(.92)`。
- **chip/按钮按下**：统一 `scale(.93~.95)` 回弹。
- **图表柱**：hover `brightness(1.06)`；点击时柱子短暂 `scaleY(1.08)` 回弹（150ms），tooltip 以 `barPop .25s`（上滑淡入）出现。

---

## 2. 工作逻辑

### 2.1 架构总览

```
┌────────────────────────────────────────────┐
│  index.html（单文件）                        │
│  ├─ <style>   全部样式（CSS 变量驱动）        │
│  ├─ <body>    4 个 <section class=tab-page> │
│  │            + <nav id=tabbar> + #toast    │
│  └─ <script>  工具函数 / 数据层 / 选项表      │
│               / 表单生成器 / 4 个 Tab 渲染器   │
│               / CSV 导入导出 / 启动序列       │
└────────────────────────────────────────────┘
         ↕ 唯一持久层：localStorage（2 个 key）
```

### 2.2 数据层

```js
const REC_KEY='sushi_records', PRO_KEY='sushi_profile';
let records = JSON.parse(localStorage.getItem(REC_KEY)||'{}');   // { 'YYYY-MM-DD': rec, ... }
let profile = Object.assign(默认值, JSON.parse(localStorage.getItem(PRO_KEY)||'{}'));
const saveRecords = ()=>localStorage.setItem(REC_KEY, JSON.stringify(records));
const saveProfile = ()=>localStorage.setItem(PRO_KEY, JSON.stringify(profile));
```

**单条记录字段（`blankRec()`，顺序即 CSV 语义）**：

| 字段           | 类型          | 含义               |
| ------------ | ----------- | ---------------- |
| `appetite`   | string      | 食欲（单选）           |
| `foods`      | string[]    | 进食选项（多选）         |
| `foodNote`   | string      | 进食备注             |
| `water`      | string      | 主动饮水（单选）         |
| `extraWater` | number      | 额外饮水 ml          |
| `peeCount`   | number      | 尿团个数             |
| `peeNote`    | string      | 排尿备注（快捷标签以「、」拼入） |
| `poopCount`  | number      | 便便次数             |
| `poopType`   | string      | 便便性状（单选）         |
| `poopNote`   | string      | 便便备注             |
| `supp`       | string[]    | 补充剂（多选）          |
| `suppNote`   | string      | 补充剂备注            |
| `mood`       | string      | 精神状态（单选）         |
| `abNote`     | string      | 异常事件描述           |
| `weight`     | number | '' | 体重 kg            |

**profile 字段及默认值**：`{photo:'', cycleExt:60, cycleInt:120, foodPref:'', allergy:'', history:'', vaccines:[], checkupDate:'', checkupResult:''}`。`photo` 为 base64 JPEG dataURL。

**硬编码猫常量**：`BORN='2017-07-28'`（生日）、`HOME='2017-10-19'`（到家日）。

### 2.3 选项表（复刻必须逐项照抄）

```js
const OPT={
  appetite:[['食欲正常','😋'],['少量进食','🥄'],['拒食','🙅'],['暴饮暴食','🍖']],
  foods:[['加水湿粮',60],['加水汤包',56],['猫条',10],['干粮',0],['冻干',0]],   // 第二项=折算水量ml
  water:[['正常饮水',80,'💧'],['饮水偏少',30,'🥤'],['无主动饮水',0,'😿']],        // 第二项=折算水量ml
  peeTags:['尿团偏小','血尿','频繁蹲猫砂盆'],          // 快捷标签：点击把文字以「、」拼入 peeNote
  poop:[['干硬成型','🪨'],['正常成型','👌'],['软便','😟'],['明显毛团','🧶'],['水样腹泻','🚨'],['无排便','⭕']],
  supp:[['鱼油','🐟'],['益生菌','🦠'],['化毛片','🌿'],['处方药','💊'],['保健品','✨'],['体外驱虫','🛡️'],['体内驱虫','🪱']],
  mood:[['活泼正常','😸'],['安静嗜睡','😴'],['萎靡不爱动','🙀'],['焦躁不安','😾']],
  abTags:['呕吐','打喷嚏','呼吸急促','频繁舔毛','软便'], // 快捷标签：拼入 abNote
};
const POOP_BAD=['软便','明显毛团','水样腹泻','无排便'];  // 计入「排便异常」的性状
```

### 2.4 核心计算规则

**① 当日总摄水量 `calcWater(r)`**：

```
总摄水量 = Σ(foods 中各项折算ml) + water 单选折算ml + extraWater
达标判定：总摄水量 >= 160 ml（全站统一阈值：表单徽章、日历绿点、水量图参考线）
```

**② 表单内联动**：

- 饮水卡任何变化 → 重算 `总摄水量` 数字 + 徽章（≥160 显示绿色「饮水达标✨」，否则黄色「记得多补水💧」）。
- 体重输入 → 与**该日期之前最近一条有体重的记录**比较，显示「较上次（日期）↑/↓ X.XX kg / 持平⚖️ / 第一次记体重，先立个基准～」（差值 <0.005 视为持平）。

**③ 告警规则 `renderAlerts()`（Tab1 顶部）**：

| 条件                           | 档位     | 文案要点           |
| ---------------------------- | ------ | -------------- |
| 距上次体外驱虫 ≥ cycleExt 天（默认 60）  | warn 黄 | 「记得安排哦～」       |
| 距上次体内驱虫 ≥ cycleInt 天（默认 120） | warn 黄 | 同上             |
| 昨天+前天连续 `无主动饮水`              | soft 蓝 | 「连续 2 天没有主动喝水」 |
| 最近 3 天 poopType 均为 软便/水样腹泻   | soft 蓝 | 「连续 3 天便便偏软」   |
| 今天 peeCount ≤ 昨天×0.5 且昨天 ≥2  | soft 蓝 | 「尿团比昨天少了一半以上」  |

**④ 日历圆点 `dayFlags(r)`**：绿点=饮水达标；黄点=无主动饮水；红点=abNote 非空；紫点=supp 含体内/外驱虫。一天可多点并存。

**⑤ 图表规则 `svgBar(data,{ref,red,unit,prefix})`**：

- 画布 `viewBox="0 0 640 260"`，padding 左 40/下 34/上 18/右 10；纵轴 5 条网格线；横轴标签每 `ceil(n/8)` 个显示一个（`M/D` 格式）。
- 量程 `max = max(ref, 所有值, 10) × 1.15`；柱宽 `min(34, 可用宽/n×0.62)`，圆角 rx=5。
- 柱色三态：`red()` 命中→红 `#F08080`；否则 `v>=ref` 且有 ref→绿 `#7BC97E`；否则橙 `#F9A66C`。
- 参考线：蓝色 `#7FB8D8` 虚线（dasharray 6 5）+ 右端文字 `160ml 达标线`。
- **点击交互**：每柱挂 `onclick="sushiBarTap(this,'{prefix}',i)"`，切换对应 `<g id="btip-{prefix}-{i}">` 的显隐（tooltip：药丸形白底 + `数值+单位`）。**prefix 必须区分两张图（'w'/'p'）**，否则 id 冲突（历史上踩过的 bug）。
- 无数据的日期：该天无柱（`v=null`），不参与红色判定链。

**⑥ 尿团红色规则**：与前一个**有记录**的日子比，`前 ≥2 且 今 ≤ 前×0.5` → 红。

**⑦ 异常事件分类 `classifyEv(txt)`**（正则，顺序匹配）：

- 泌尿类：`/尿|猫砂|膀胱|蹲/`；消化类：`/吐|便|拉|腹泻|呕|食欲|吃/`；精神类：`/萎靡|嗜睡|焦躁|精神|不爱动|躲/`；其余→其他。

**⑧ 看板计算**：

- 年龄 `ageSince(birth,now)`：逐字段借位算出「X岁X个月X天」。
- 生日倒计时：今年 7-28，若已过则取明年；当天/≤7 天有专属文案。
- 相伴天数：`今天 - 2017-10-19` 的天数差。

### 2.5 页面跳转与状态变化

**Tab 切换**（底部导航，无路由）：

```
点击 tabbar 按钮 → 切换 .active（页面）与 .on（按钮）→ window.scrollTo(0)
  → tab-calendar: renderCal()
  → tab-stats:    renderStats()
  → tab-card:     renderCard()
  → tab-today:    renderBoard() + renderAlerts()
```

**渲染联动矩阵**（哪个动作触发哪些重渲染）：

| 动作          | 触发                                                                             |
| ----------- | ------------------------------------------------------------------------------ |
| 保存今日        | renderAlerts + refreshCardAuto                                                 |
| 日历页保存某日     | renderCal + renderStats + renderAlerts + refreshCardAuto（若改的是今天，另 renderToday） |
| 小卡字段 change | saveProfile + refreshCardAuto + renderAlerts                                   |
| 疫苗增/改/删     | saveProfile + renderVacs                                                       |
| 换头像         | saveProfile + renderCard                                                       |
| 导入 CSV      | renderToday + renderCal + renderStats + refreshCardAuto                        |
| 切时间范围/事件筛选  | renderStats                                                                    |

**启动序列**：`initCal() → renderToday() → renderCal() → renderStats() → renderCard()`（全部立即执行，四个页面首帧即有内容）。

### 2.6 用户操作路径（典型流）

1. **每日记录**：打开即 Tab1 → 依次点选 8 张卡 → 实时看总摄水量 → 「💾 保存今日档案」→ toast 确认。
2. **快速补记**：「📋 复制昨日记录」→ 表单回填（**不写库**，内存暂存后即恢复原值，仅作回填）→ 用户改完点保存才落库。
3. **补历史**：Tab2 点无记录的日期 → 「给这天补一份记录」→ 内联编辑器 → 保存。
4. **回顾**：Tab3 切时间范围 → 看两张图 + 5 张统计卡 + 异常清单（可按类筛选）。
5. **档案维护**：Tab4 改周期/偏好/病史（change 即存）、管理疫苗日期、换头像、导出/导入 CSV。

---

## 3. 页面功能说明

### 3.1 Tab1 今日喵况（`#tab-today`）

**用途**：记录/修改「今天」的健康数据。

**布局结构（自上而下）**：

1. **时光看板 `.board`**（橙粉渐变圆角大卡，含 2 个装饰 emoji 水印 🐾🐟）：
   - 主句左对齐：`🍣 Sushi今天已经` 换行 `<b>年龄</b> 啦🎉`
   - 副句右对齐（margin-top:22px）：`距离Sushi的生日还有 N 天🎂`（临近/当天有变体文案）
   - 第三句右对齐：`和Sushi相伴的第 N 天💕`
2. **告警区 `#alertBox`**：0~n 条黄/蓝告警条。
3. **记录表单 `#todayFormWrap`**：8 张卡片——
   - 🍚 进食：食欲单选 chips（4 项）→ 进食多选 chips（5 项，带 +Xml 角标）→ 备注输入
   - 💧 饮水：饮水单选 chips（3 项，带 ml 角标）→ 额外饮水 ml 数字输入 → 浅蓝总摄水量卡（大数字 + 达标徽章）
   - 🚽 猫砂盆：尿团步进器（−/＋）→ 3 个快捷标签 chip（点击拼入备注，**非选中态**）→ 备注输入
   - 💩 便便：次数步进器 → 性状单选 chips（6 项）→ 备注输入
   - 💊 补给：多选 chips（7 项，含体内/外驱虫）→ 备注输入
   - 😸 心情：单选 chips（4 项）
   - 📝 特殊情况：5 个快捷标签 chip → 多行 textarea
   - ⚖️ 体重：kg 数字输入（两位小数）→ 与上次对比文案行
4. **底部操作条**：`📋 复制昨日记录`（次按钮）+ `💾 保存今日档案`（主按钮，宽 1.6 倍）。

**操作与结果**：点 chip 单选可再点取消、多选自由切换；保存后写 localStorage 并 toast「已收好🐱」；表单回显当日已存数据。

### 3.2 Tab2 爪印日历（`#tab-calendar`）

**用途**：按月回看与补录。

**布局结构**：标题行（「🐾 爪印日历」+ 右侧粉色「回到今天」浮动按钮）→ 月度小结条（本月共 N 天、达标/异常/驱虫计数）→ 日历卡（`‹ 年 月 ›` 翻月头 + 7 列网格 + 四色图例）→ 详情区 `#calDetail`（默认引导文案）。

**交互**：

- 点 `‹`/`›` 或**在日历上左右滑动**（阈值 55px，`touch-action:pan-y` 不劫持纵向滚动）切月。
- 每格显示日号 + 圆点组合；非本月日期淡化；今天浅橙底；选中格橙色描边。
- 点有记录的日期/今天 → 直接展开内联编辑器（与 Tab1 同一表单生成器 + 「保存这天的记录」）。
- 点无记录的历史日期 → 先显示「这天还没有记录哦～」+「给这天补一份记录 ✍️」按钮。
- 编辑器展开时 `scrollIntoView` 平滑滚动到位。

### 3.3 Tab3 健康图鉴（`#tab-stats`）

**用途**：趋势可视化与异常归档。

**布局结构**：页面标题 → 时间范围 chips（近 7 天/近 30 天/本月/上月，默认近 7 天）→ 💧 每日总摄水量柱状图卡（含 160ml 虚线与提示文案）→ 🚽 每日尿团数量柱状图卡（红色规则 + 提示文案）→ 统计卡网格（2 列：😿无主动饮水天数 / 💩排便异常天数 / 🛡️体外驱虫次数+最近日期 / 🪱体内驱虫次数+最近日期 / 😸精神状态分布[跨整行]）→ 📋 异常事件小本本卡（5 个筛选 chip：全部/泌尿类/消化类/精神类/其他 + 事件列表，每项=橙色日期 + 文本 + 粉色分类标签；空态有鼓励文案）。

**交互**：点范围/筛选 chip 即重渲染；点图柱看当天数值（再次点击收起）。

### 3.4 Tab4 Sushi小卡（`#tab-card`）

**用途**：猫的静态档案 + 数据仓库。

**布局结构**：

1. **身份卡 `.idCard`**（三色渐变，3 个装饰水印）：头像（112×112 圆角 38px 白框，默认 🍣，点击换照片，底部「点我换照片」提示条）→ 名字 24px → 一句话签名 → 2 列信息格（生日/品种/花色/性别 + 跨行芯片号，全部静态写死）。
2. **🩺 健康基线卡**：近期体重（自动取最新记录）、上次体外/体内驱虫（自动取最新 + N 天前，超周期整行变黄高亮）、体外/体内驱虫周期数字输入、日常主食偏好、食物/药物过敏史。
3. **💉 医疗备忘卡**：既往病史/手术史输入、疫苗接种记录列表（每条=💉 + date 输入 + ✕ 删除钮；「＋添加一次接种日期」虚线按钮，新条目默认今天）、上次体检时间（date）、体检结果（textarea）。
4. **🗃️ 数据小仓库卡**：导出 CSV（绿）/ 导入 CSV（蓝）按钮、覆盖式导入勾选框（`导入前先清空旧数据`）、备份提示。
5. **页脚**：`🐾 Sushi只管吃睡撒娇，健康快乐就好。🐾`

**头像处理**：FileReader→Image→canvas 等比放大到长边约 400–800px→`toDataURL('image/jpeg',0.82)`→存 profile.photo。

---

## 4. 输出及读取数据格式

> 目标：**当前工作台导出的 CSV 可被复刻版无缝导入**。以下格式必须逐字节遵守。

### 4.1 CSV 导出规范

- **编码**：UTF-8 **带 BOM**（`\uFEFF` 前缀，保证 Excel 正确识别中文）。
- **换行**：`\r\n`（CRLF）。
- **转义**：字段含 `,` `"` 或换行时，整段用双引号包裹，内部 `"` 双写（`""`）。
- **行序**：表头 1 行 + 数据按日期**升序**排列。
- **文件名**：`Sushi健康档案_YYYYMMDD.csv`（导出当天日期，无连字符）。
- **多值字段**（进食选项、补充剂）：以 `|` 竖线连接，如 `加水湿粮|猫条`。

**表头 17 列（固定顺序）**：

```
日期,进食情况,进食选项,进食备注,饮水情况,额外饮水ml,当日总摄水量ml,尿团个数,尿团备注,便便次数,便便性状,便便备注,补充剂,补充剂备注,精神状态,异常事件,体重kg
```

**列与字段映射**：

| 列号 | 表头       | 来源字段         | 说明                       |       |
| -- | -------- | ------------ | ------------------------ | ----- |
| 0  | 日期       | key          | `YYYY-MM-DD`             |       |
| 1  | 进食情况     | appetite     | 选项原文                     |       |
| 2  | 进食选项     | foods        | \`                       | \` 连接 |
| 3  | 进食备注     | foodNote     | 自由文本                     |       |
| 4  | 饮水情况     | water        | 选项原文                     |       |
| 5  | 额外饮水ml   | extraWater   | 数字                       |       |
| 6  | 当日总摄水量ml | calcWater(r) | **导出时计算；导入时忽略**（导入端自行重算） |       |
| 7  | 尿团个数     | peeCount     | 数字                       |       |
| 8  | 尿团备注     | peeNote      | 自由文本                     |       |
| 9  | 便便次数     | poopCount    | 数字                       |       |
| 10 | 便便性状     | poopType     | 选项原文                     |       |
| 11 | 便便备注     | poopNote     | 自由文本                     |       |
| 12 | 补充剂      | supp         | \`                       | \` 连接 |
| 13 | 补充剂备注    | suppNote     | 自由文本                     |       |
| 14 | 精神状态     | mood         | 选项原文                     |       |
| 15 | 异常事件     | abNote       | 自由文本                     |       |
| 16 | 体重kg     | weight       | 数字或空                     |       |

**示例数据行**：

```
2026-08-14,食欲正常,加水湿粮|猫条,,正常饮水,20,170,3,,1,正常成型,,鱼油,,活泼正常,,4.52
```

### 4.2 CSV 导入规范（复刻端必须实现）

1. 去 BOM；用支持**引号内换行/逗号**的完整 CSV 解析器（源实现为手写的状态机解析器，逻辑见下）。
2. **格式校验**：首行首列必须严格等于 `日期`，否则整体拒绝并提示。
3. **行过滤**：仅接收第 0 列匹配 `^\d{4}-\d{2}-\d{2}$` 的行，其余静默跳过。
4. **字段映射**：按上表列号读入（跳过第 6 列）；数字字段 `Number(x)||0`；体重列非空才 `Number`，否则空串；foods/supp 按 `|` split 并去空。
5. **合并策略**：**按日期覆盖**（同日期新行替换旧值，不同日期并存）。勾选「覆盖式导入」时先清空全部记录再导入。
6. 完成后全量重渲染并提示成功条数。

**源实现解析器要点**（状态机）：遍历字符；引号内遇 `""` 视为转义引号；引号外 `,` 切列、`\n`/`\r\n` 切行；空行（全空字段）丢弃。

### 4.3 localStorage 键值（迁移的另一种途径）

复刻版若直接读写同一 origin 的 localStorage，使用相同键名即可共享数据：

- `sushi_records` → JSON 对象 `{ "YYYY-MM-DD": {appetite, foods[], foodNote, water, extraWater, peeCount, peeNote, poopCount, poopType, poopNote, supp[], suppNote, mood, abNote, weight}, ... }`
- `sushi_profile` → JSON 对象 `{photo, cycleExt, cycleInt, foodPref, allergy, history, vaccines[], checkupDate, checkupResult}`

> ⚠️ 注意：profile（头像、周期、病史、疫苗、体检）**不在 CSV 导出范围内**——CSV 只承载每日记录。跨设备完整迁移需另行复制 `sushi_profile`（当前产品未提供该入口，复刻时可考虑补齐）。

### 4.4 兼容性保证清单

为保证「旧 CSV → 新工作台」无损导入，复刻端只需做到：

- [ ] 表头第 0 列校验为 `日期`；列序与 §4.1 一致；
- [ ] 选项字符串与 §2.3 `OPT` 完全一致（含「尿团偏小」「明显毛团」等最新枚举；未知字符串可原样透传存库，不影响展示）；
- [ ] `|` 多值分隔、BOM、CRLF、引号转义规则一致；
- [ ] 忽略第 6 列总摄水量，导入后用同一公式重算（Σ食物ml + 饮水ml + 额外ml，≥160 达标）。

---

## 5. 复刻验收清单

- [ ] 单文件 / 零依赖可运行（或等价技术栈），手机端 520px 内正常
- [ ] 4 个 Tab 与底部导航样式、选中/按下动效一致
- [ ] 8 张记录卡 + 全部选项枚举 + 快捷标签「拼入备注」行为一致
- [ ] 摄水量公式与 160ml 达标线在三处（表单徽章/日历绿点/图鉴虚线）一致
- [ ] 5 条告警规则、日历四色圆点、尿团红色规则、事件四类正则表示一致
- [ ] 看板三句文案与年龄/倒计时/相伴天数计算一致（BORN=2017-07-28, HOME=2017-10-19）
- [ ] 图表点击出数值 tooltip（双图 prefix 隔离）一致
- [ ] CSV 导出格式与 §4.1 逐字节一致；导入符合 §4.2
- [ ] 小卡自动字段（近期体重/驱虫距今/超周期高亮）一致
- [ ] toast 2 秒消失；复制昨日不落库只回填

---

*文档基于 `index.html`（2026-08 基线）逆向整理，供工程复刻使用。*
