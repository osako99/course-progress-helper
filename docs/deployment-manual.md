# 智慧树 / 知到课程「刷进度 + 刷掌握度」自动化部署手册

> 这份文档是从一门真实跑通的智慧树《大学英语（三）》课程里沉淀下来的完整操作规程。
> 目标读者：另一个 AI Agent。拿到本手册后，不需要重新摸索平台，按「环境准备 → 盘点 → 铺易项 → 刷测验 → 挂视频 → 收尾复核」的顺序直接执行即可，并可把第 11 节的结构直接落地成一个 Skill。
> 所有选择器、坐标公式、判定口径、踩坑结论均为实测结论；换课程/换平台时按第 12 节做适配。

---

## 0. 一句话原理

每门网课在每张「知识点卡片」上挂着**两个互相独立的指标**：

- **学习进度（资源完成度）**：必学资源（视频、PPT、教材、外链）有没有看完。
- **掌握度（练习正确率）**：知识点测验/练习答对率，**可重复作答，取历史最好成绩**。

自动化只做四件事：**快速点开即完成的资源、把测验答完、把内嵌视频真实播完、把结果写进本地台账断点续跑**。平台的进度上报接口请求体是加密的（`secretStr`），**无法手工伪造提交**，所以一切进度都必须靠真实点击和真实播放产生，不能靠改接口、改参数、拖进度条压缩时长。

---

## 1. 环境与前置条件

### 1.1 必备前提
- 一台本地电脑，上面有一个**已登录目标课程**的内嵌浏览器（自动化 Agent 绑定这个浏览器会话操作标签页）。
- 登录态沿用浏览器会话；**不要在脚本、台账、代码仓库里写账号密码、cookie、token**。
- 如果页面跳到登录页 / 二维码 / 接口 401、403：立即停手，提示用户用对应 APP（智慧树用「知到 APP」）扫码登录，**不要反复自动重试**。

### 1.2 课程标识（以本次课程为示例）
| 字段 | 值 | 说明 |
| --- | --- | --- |
| courseId | `2095080068974321664` | 课程 ID |
| classId | `257717` | 班级 ID |
| 学习页模板 | `https://ai-smart-course-student-pro.zhihuishu.com/learnPage/{courseId}/{pointId}/{classId}` | 直达某张知识点卡片 |
| 目录页 | `https://ai-smart-course-student-pro.zhihuishu.com/singleCourse/knowledgeStudy/{courseId}/{classId}` | 列出全部卡片 |
| 成绩分析页 | `https://ai-smart-course-student-pro.zhihuishu.com/singleCourse/gradeAnalysis/{courseId}/{classId}` | 看整体进度/掌握度基线 |
| 测验历史页 | `https://ai-smart-course-student-pro.zhihuishu.com/masteryHistory/{courseId}/{classId}/{pointId}` | 某卡片的测验记录与补考入口 |

### 1.3 相关域名
- 学习页：`ai-smart-course-student-pro.zhihuishu.com`
- 测验页：`studentexamcomh5.zhihuishu.com`
- 视频源：`wsvideo.zhihuishu.com`

> 换一门课时，只需要替换 courseId / classId；URL 模板和选择器通常沿用。

### 1.4 浏览器自动化原语（与具体工具解耦）
无论 Agent 用的是哪套浏览器工具，都需要以下能力，把它映射到自己的工具上即可：
- `goto(url)`：打开页面。
- `evaluate(js)`：在页面上下文里执行一段 JS，返回结构化结果（读 DOM、读 `<video>` 状态、读/点元素）。
- `click(nx, ny)`：在**归一化视口坐标（0–1000）**上做一次真实点击（不是 JS `.click()`）。
- `wait(ms)`：等待加载 / 等待播放。
- 截图：必要时确认页面状态。

> 坐标口径非常关键：点击工具用的是 **0–1000 归一化视口坐标，不是屏幕像素**。换算公式见 6.3。

---

## 2. 平台机制实测结论（动手前先认口径）

### 2.1 资源分类与完成口径（学习页内 `.basic-info-video-card-container` 卡片）

| 资源类型 | 识别特征 | 完成口径 | 处理方式 |
| --- | --- | --- | --- |
| 内嵌讲解视频 | 播放图标 + 时长（`MM:SS` / `HH:MM:SS`）+ 百分比徽章；视频源 `wsvideo.zhihuishu.com` | **必须真实播到结尾**，徽章变「已完成」，刷新留存 | 走第 6 节视频闭环，最耗时 |
| PPT（.pptx） | 橙色图标，标注「N 页」 | **点开观看器即记完成**，刷新后仍留存，不用翻完 | 批量点开，不等 |
| 教材 / 阅读扫描件 | 绿色书本图标 | 点开即记完成，刷新留存 | 批量点开，不等 |
| 外部链接（B站 / 公众号 / 宣传片 / mp3 等） | 外链图标，可能新开标签 | 点开即记完成 | 点开后关掉外部标签 |

**关键判断：只有内嵌视频需要长时间真实播放；其余资源点开就铺掉，不要在这些上面等待。**

### 2.2 两个指标分别怎么涨
- **进度怎么提高**：把每张卡片「必学 x/y」里的必学资源全部处理完。PPT/文档/外链点开即完成；视频必须真实看完。侧栏「必学 x/y」和卡片徽章**不在页面上实时刷新**，要刷新 / 重进学习页后才显示服务器留存状态。
- **掌握度怎么提高**：进知识点练习答题，每套通常 6 题（判断 / 单选 / 多选）。提交后出掌握度%与答对数；**练习可重复作答，取最好成绩**。低于目标分（示例阈值 90）的卡片列入「补考提分」清单，有余力时重做。

### 2.3 几条已验证的硬机制
- 视频中途**不要刷新页面**：刷新后视觉进度条回到开头（服务器保留累计比例，但容易造成进度缺失）。
- 播放当场徽章可能一直显示 0%，进度在节点（时长比例）或播完时批量回传；**判定完成一律以重进卡片后留存的徽章 / 进度为准**，不看播放当场的百分比。
- 上报接口 `/studyRecord/study`、`/report`、`/completed` 请求体加密，不能伪造；只走真实播放器 / 点击触发。

---

## 3. 全局铁律（必须遵守，违反会掉进度或被风控）

1. **视频全程原速 1x。** 任何 >1x 的倍速（2/3/4/5 倍）都会被平台扣减观看进度，禁止用来赶时间。发现 `playbackRate > 1` 立即调回 1。
2. **视频一律静音。** 起播即 `muted = true`。
3. **不拖进度条、不跳片段、不伪造上报。** 靠自然播放走到结尾。
4. **起播必须用真实点击手势。** 页面 JS 直接 `video.play()` 会被浏览器自动播放策略拦下（`NotAllowedError`）；JS 造的 `.click()` 也不算用户手势。必须先读播放器中心坐标，再用真实坐标点击中央触发起播（详见 6.3）。
5. **结果页闪 0% 不算失败。** 提交测验后结果页可能短暂显示「0% / 总题数 0」的加载抖动；等 3 秒重读，以目录 / 学习页留存的掌握度%为准，不要凭当场数字重复提交。
6. **登录失效即停手。** 跳登录 / 二维码 / 401、403 就停止自动重试，提示用户扫码。
7. **过程性进度不打扰用户**：正常播放、切下一条、完成复核不逐条上报；只有播放失败、登录失效、连续起不来、进度记不上时才通知介入。
8. **错题与规则沉淀到台账**：同类错误不重复试错；题库常在不同知识点间复用，已验证答案可沿用。

---

## 4. 本地台账与断点续跑设计

> 这是「另一个 Agent 接着跑」不重复劳动的核心。每完成一条资源 / 一题就更新台账；续跑前先读台账，从断点指针继续，不要重新盘点。

### 4.1 建议文件（放同一工作目录）
| 文件 | 作用 |
| --- | --- |
| `progress.json` | 主台账：课程标识、每张卡片状态、已完成测验、待补考清单、剩余测验、规则、最近更新时间 |
| `video-queue.json` | 内嵌视频待播队列：逐条 `pid / 标题 / 时长 / 残留百分比`，播完即剔除 |
| `智慧树学习日志.md` | 规则、错题台账、各轮完成记录、断点指针、出错记录 |
| `catalog.json` | 目录快照（66 卡 id / 标题 / 掌握度 / 进度），采集可能偏旧，复核以页面为准 |

### 4.2 `progress.json` 字段结构（实测基线）

```json
{
  "courseId": "2095080068974321664",
  "classId": "257717",
  "learnTpl": "https://ai-smart-course-student-pro.zhihuishu.com/learnPage/{cid}/{pid}/{clid}",
  "cards": {
    "<pointId>": {
      "title": "卡片标题",
      "mastery": 97,
      "progress": 100,
      "resources": [],
      "pass1": true,
      "videoDone": true,
      "video": { "视频标题 00:11:18": "已完成" }
    }
  },
  "doneQuiz": ["<pointId>"],
  "retake": ["<pointId 掌握度<90>"],
  "remainingQuiz": ["<还没做测验的 pointId>"],
  "rules": {
    "multi_click_target": "多选题点 .el-checkbox 内的 input[type=checkbox]；点 label/外层会漏勾，必须逐个点 input 并核对 is-checked",
    "submit_flow": "点 .reviewDone 提交；结果页可能先闪 0%/总题数0，等3秒重读，以留存掌握度为准"
  },
  "lastUpdate": "2026-12-05 20:51"
}
```

字段说明：
- `mastery`：掌握度百分数；免考阅读 / 案例卡为 `null`。
- `progress`：学习进度 0–100。
- `pass1`：PPT / 文档 / 外链是否已批量点开（快速铺量阶段标记）。
- `videoDone`：该卡内嵌视频是否已复核「已完成」。
- `doneQuiz`：已作答测验 pointId 列表；`remainingQuiz` = `quizTodo` 减去 `doneQuiz`。
- `retake`：掌握度低于阈值（示例 90）、可重复作答提分的 pointId。

### 4.3 `video-queue.json` 结构

```json
{
  "note": "内嵌讲解视频待播队列。全程原速1x、静音；播完刷新复核徽章为「已完成」后再进下一条。",
  "queue": [
    { "pid": "<pointId>", "title": "视频标题", "dur": "00:08:10", "pct": "0" }
  ]
}
```

### 4.4 台账更新辅助脚本（Python，示例）

**`sync_status.py`**：根据 `doneQuiz` 重算 `remainingQuiz` 与时间戳。

```python
import json, datetime
p = r'<工作目录>/progress.json'
with open(p, encoding='utf-8') as f:
    data = json.load(f)
done = set(data['doneQuiz'])
remain = [q for q in data['quizTodo'] if q not in done]
data['remainingQuiz'] = remain
data['lastUpdate'] = datetime.datetime.now().strftime('%Y-%m-%d %H:%M')
with open(p, 'w', encoding='utf-8') as f:
    json.dump(data, f, ensure_ascii=False, indent=1)
print('doneQuiz:', len(done), 'remaining:', len(remain), 'retake:', data.get('retake', []))
```

**`record_quiz.py`**：录入一次测验成绩，自动进 `doneQuiz`；低于阈值自动进 `retake`。

```python
import json
p = r'<工作目录>/progress.json'
with open(p, encoding='utf-8') as f:
    data = json.load(f)
NEW = {'<pointId>': 97}   # 改成本次 pointId 与掌握度
THRESHOLD = 90
for pid, score in NEW.items():
    if pid in data['cards']:
        data['cards'][pid]['mastery'] = score
    if pid not in data['doneQuiz']:
        data['doneQuiz'].append(pid)
    if score < THRESHOLD and pid not in data.get('retake', []):
        data.setdefault('retake', []).append(pid)
with open(p, 'w', encoding='utf-8') as f:
    json.dump(data, f, ensure_ascii=False, indent=1)
print('doneQuiz:', len(data['doneQuiz']))
```

---

## 5. 总流程（决策顺序）

```
阶段 0 盘点      打开目录页，收集全部卡片 pointId/标题/掌握度/进度，落台账
阶段 1 铺易项    逐卡点开 PPT/教材/外链，标记 pass1=true（不等视频）
阶段 2 刷测验    按 remainingQuiz 顺序进题作答；错题记台账；<90 进 retake
阶段 3 挂视频    按 video-queue 队首顺序，逐条真实原速静音播完、刷新复核、剔除队列
阶段 4 收尾复核  回成绩分析页核对整体进度/掌握度；列遗留项；retake 有余力再提分
```

> 顺序原则：**先铺易、再攻坚**。把点开即完成的资源快速扫掉，剩余时间集中给长时视频；测验可在视频等待间隙或独立批次完成。

### 5.1 阶段 0：目录盘点
1. 打开目录页 `/singleCourse/knowledgeStudy/{courseId}/{classId}`。
2. 等卡片列表渲染（部分卡片渲染慢，等待条目出现再读，避免读到空列表）。
3. 目录卡片 DOM：`.item-content[knowledgeid]`，从 `knowledgeid` 属性取 pointId，同时取标题、掌握度、学习进度。
4. 写入 `catalog.json` / `progress.json` 的 `cards`。
5. 分类：带测验的知识点卡、免考阅读 / 案例卡（无练习题，只计资源进度，不刷掌握度）。

### 5.2 阶段 1：快速铺量（PPT / 教材 / 外链）
1. 逐张打开学习页。
2. 对每张 PPT、教材扫描件、外链卡片：点开观看器 / 外链，等观看器加载；外链新开标签的，处理完关掉外部标签。
3. 刷新 / 重进确认变「已完成」后，在台账把该卡 `pass1` 标 `true`。
4. **本阶段不等待视频播放**，视频留到阶段 3。

---

## 6. 阶段 3 详细规程：内嵌视频闭环（最耗时，必须真实播完）

### 6.1 单条视频标准流程
1. 导航到该卡片学习页：`/learnPage/{courseId}/{pointId}/{classId}`，等资源列表 / 播放器加载。
2. 读视频卡片清单，筛出**未完成**项（徽章非「已完成」、进度 <100%）。
3. 点目标视频卡片载入主播放器（见 6.3）。
4. 读 `<video>` 中心坐标，换算归一化坐标，用真实坐标点击播放器中央触发起播。
5. 起播即 `muted = true`；确认 `playbackRate = 1`。
6. 分段轮询进度（每段约 20–45 秒），盯到结尾。
7. 播到结尾后**离开卡片再重进**，复核徽章「已完成」、留存进度 100%；在台账标 `videoDone=true`，从 `video-queue.json` 剔除。
8. 未留存完成的，干净 1x 重播一次再复核（实测：早期被 2x 扣到 13%/48%/74% 的视频，1x 重播一遍后可补齐为「已完成」）。

### 6.2 页面状态读取（`evaluate` 片段）

读取卡片资源清单：

```js
const cards = Array.from(document.querySelectorAll('.basic-info-video-card-container'));
const list = cards.map(c => ({
  title: (c.querySelector('.video-title') || {}).textContent?.trim() || '',
  dur: (c.querySelector('.page-num') || {}).textContent?.trim() || '',
  finished: !!c.querySelector('.finished-icon'),
  pct: (c.innerText.match(/\d+%/) || [''])[0]
}));
const must = (document.body.innerText.match(/必学[^0-9]*\d+\s*\/\s*\d+/) || [''])[0];
return { must, list };
```

读取当前 `<video>` 状态与起播坐标：

```js
const v = document.querySelector('video');
if (!v) return { hasVideo: false };
const r = v.getBoundingClientRect();
const cx = r.left + r.width / 2;
const cy = r.top + r.height / 2;
return {
  hasVideo: true,
  paused: v.paused,
  currentTime: v.currentTime,
  duration: v.duration,
  rate: v.playbackRate,
  muted: v.muted,
  readyState: v.readyState,
  ended: v.ended,
  error: v.error ? v.error.code : null,
  nx: cx / window.innerWidth * 1000,
  ny: cy / window.innerHeight * 1000
};
```

### 6.3 起播配方（实测唯一稳妥办法）

1. **JS 先点卡片播放图标载入播放器**：
   ```js
   const ic = document.querySelector('.icon-box.video') || document.querySelector('.video-wrap');
   if (ic) ic.click();
   ```
2. 等待 `<video>` 元素挂载（轮询 `hasVideo === true`、`readyState > 0`）。
3. 读 `<video>` 中心的归一化坐标（上面片段已算好 `nx / ny`）。
4. **用真实坐标点击工具** `click(nx, ny)` 落在播放器中央，由这次真实点击触发播放器自带的 `play()`。
   - 归一化公式：`nx = cx / innerWidth * 1000`，`ny = cy / innerHeight * 1000`。
   - 实测中心归一化坐标约为 `(466, 260)`，但每次以当前 `getBoundingClientRect()` 实算为准。
5. 起播后立即设纪律：
   ```js
   v.muted = true;
   if (v.playbackRate !== 1) v.playbackRate = 1;
   ```

> 为什么不能直接 `v.play()`：浏览器自动播放策略要求用户手势；页面 JS 调用 `play()` 报 `NotAllowedError: play() failed because the user didn't interact with the document first`；JS 造的 `.click()` 也不算手势。必须由真实坐标点击事件触发。

### 6.4 轮询与异常处置
- 每 20–45 秒读一次状态：`paused / currentTime / duration / rate / muted / ended / error`。
- 若 `paused === true`：再点一次播放器中央；**连续两次起不来**，记入失败清单，跳到下一条，不卡住整体进度。
- 若 `rate > 1`：立即调回 `1`。
- 若中途弹题 / 弹窗：按第 7 节测验流程正常作答，答完继续播放；题目与答案记入错题台账。
- 判结尾：`currentTime ≈ duration`（差值 <1 秒）且 `paused === true`，或 `ended === true`。
- 视频播放中途不要刷新；若已刷新，重进后按留存比例判断，缺多少重播多少。

### 6.5 复核口径
- 重进学习页后读资源清单：目标视频 `finished === true`（有 `.finished-icon`），侧栏「必学 x/y」满额。
- 复核通过才更新台账 `videoDone=true` 并从队列剔除；否则重播一次再复核。

### 6.6 批量排队建议
1. 先做一轮只读盘点，收集每条视频的 `pointId / 标题 / 时长 / 是否完成`，形成 `video-queue.json`。
2. 可按时长从短到长排优先级（短视频快速铺量，长视频留后面）；本次台账按目录顺序排队首续跑。
3. 逐条跑 6.1 闭环；每完成一条更新台账。
4. 全部跑完后回成绩分析页核对「视频观看时长 / 学习进度」整体百分比。

---

## 7. 阶段 2 详细规程：掌握度测验闭环

### 7.1 入口路径（两步「去提升」）
1. 学习页点 `.simplified-mastery__action`（去提升）→ 跳到测验历史页。
2. 历史页点 `.improve-btn`（去提升 →）→ 进入测验域名 `studentexamcomh5.zhihuishu.com` 的练习页。
3. 每套 6 题：判断 / 单选 / 多选混合。

### 7.2 作答选择器（已验证）

| 题型 | 选择器 | 选中判定 | 注意 |
| --- | --- | --- | --- |
| 判断 / 单选 | 选项 `li.clearfix` | 选中后内部 `<i>` 图标带 `checkedIcon` 类 | 点整行选项 |
| 多选 | `.el-checkbox` 内的 `input[type=checkbox]` | 勾选后外层带 `is-checked` | **必须点 `input`，点外层 / `.el-checkbox__label` 批量快点会漏勾；勾完逐个核对 `is-checked`** |

### 7.3 导航与提交
- 下一题：`.next-topic`；上一题：`.pre-topic`。
- 提交作业：`.reviewDone`。
- 答题卡 `.custom-tree-answer-normal` 的 `answer / no-answer` 状态**翻页后才刷新**，别用它当场判断；以图标 `checkedIcon / is-checked` 为准。
- 普通 div 按钮用 `evaluate` 点可能不生效；必要时用 AX 索引点击该按钮。

### 7.4 提交后核对
- 提交后结果页可能短暂闪「0% / 总题数 0」的加载抖动，**不代表失败**；等 3 秒重读。
- 回目录 / 学习页刷新后，以卡片留存的掌握度% 和答对数为准；不要凭结果页当场数字重复提交。
- 不会的题：进「查看作答记录与解析」看参考答案与解析；题库在不同知识点间复用，已验证答案可沿用。

### 7.5 答题口径（已验证经验）
- **判断题**：常识 / 文学题含绝对化表述（only / rarely / not）通常判错；但涉及课文结论的判断以课文口径为准，慎判错（例：layered security 原则沿用至今，正确答案是「对」，不要看到「一直 / unchanged」就判错）。
- **多选题**：排除明显错误项；课程多选口径偏宽，**描述手法 / 特征的选项也可能计入正确项**，不要当成「缺点」排除。
- 练习可重复作答取最好成绩；低于目标分（示例 90）的点列入 `retake`，后续重做提分。

### 7.6 录分
- 提交并复核掌握度后，用 4.4 的 `record_quiz.py` 录分：进 `doneQuiz`；低于阈值自动进 `retake`；跑 `sync_status.py` 重算 `remainingQuiz`。

---

## 8. 选择器与字段速查表

### 8.1 学习页资源卡片
| 用途 | 选择器 / 字段 |
| --- | --- |
| 卡片容器 | `.basic-info-video-card-container` |
| 卡片标题 | `.video-title` |
| 时长 / 页数 | `.page-num` |
| 完成徽章 | `.finished-icon`（未完成显示百分比，完成显示「已完成」） |
| 卡片播放图标 | `.icon-box.video`，回退 `.video-wrap` |
| 当前视频元素 | 页面唯一 `<video>`；video.js 容器 `vjs_videoContStudy`，播放器根 `.video-js` |

### 8.2 `<video>` 可读字段
`currentTime`、`duration`、`paused`、`playbackRate`、`muted`、`readyState`、`ended`、`error`（错误码，`null` 表示无错）、`currentSrc`。

### 8.3 测验页
| 用途 | 选择器 |
| --- | --- |
| 学习页去提升入口 | `.simplified-mastery__action` |
| 历史页补考入口 | `.improve-btn` |
| 单选 / 判断选项 | `li.clearfix`（选中 `<i>` 带 `checkedIcon`） |
| 多选选项 | `.el-checkbox` 内 `input[type=checkbox]`（选中外层 `is-checked`） |
| 下一题 / 上一题 | `.next-topic` / `.pre-topic` |
| 提交 | `.reviewDone` |
| 答题卡 | `.custom-tree-answer-normal`（`answer / no-answer`） |

### 8.4 目录页
- 卡片：`.item-content[knowledgeid]`，`knowledgeid` 属性即 pointId。

---

## 9. 异常处理与排查顺序

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 起播被拦 `NotAllowedError`，`currentTime` 停 0 | 自动播放策略；JS `.click()` 不算手势 | 按 6.3 真实坐标点击播放器中央；仍不起就刷新卡片重来一次 |
| 点了没反应 / 点偏 | 把屏幕像素传给了按 0–1000 归一化工作的点击工具 | 用 `nx = cx/innerWidth*1000`、`ny = cy/innerHeight*1000` 换算后再点 |
| 倍速后留存进度偏低 | >1x 被平台扣减 | 全程 `playbackRate=1`；发现 >1x 立即调回 1；缺进度干净 1x 重播补齐 |
| 播放中徽章一直 0% | 进度批量回传，当场不刷新 | 不看当场数字；重进卡片看服务器留存 |
| 刷新后进度回到开头 | 中途刷新 | 视频中途不刷新；已刷新则按留存比例，缺多少重播多少 |
| 播放中途弹题 / 弹窗 | 平台插入测验 | 按第 7 节作答，答完继续播；题目答案记错题台账 |
| 播放器控件 0×0 / 隐藏 | 控件随悬停才出现 | 不依赖控件按钮坐标；走卡片播放图标触发 + 播放器中央真实点击 |
| 卡片被浮层遮挡、AX 点击报 obscured | `.item-mask` 浮层遮挡 | 用 `evaluate` 对 `.item-content[knowledgeid]` 触发 click 进入卡片（仅进入，非绕过权限） |
| 跳登录 / 二维码 / 401、403 | 登录态失效 | 立即停手，不反复重试；提示用户用知到 APP 扫码后再续跑 |
| 连续两次起不来 / 进度记不上 | 视频源报错或异常 | 记入失败清单最后统一处理，不卡住整体进度 |

**排查优先级**：先确认登录态 → 再确认视频源 `readyState=4`、无 `error` → 检查起播手势是否为真实点击 → 核对坐标换算与倍速 / 静音设置 → 仍失败记入失败清单。

---

## 10. 通知与打扰规则（沿用给新 Agent）

- 视频一律静音播放。
- 正常播放、切下一条、完成复核等过程性结果**不逐条上报**。
- **只有出现以下情况才通知用户介入**：播放失败、登录失效（需扫码）、连续起不来、进度记不上。
- 密码、cookie 不写进脚本或仓库；登录只走扫码 / 会话沿用。

---

## 11. 落地成 Skill 的目录结构与模板

> 目标：把本规程打包成可复用 Skill，下次同类网课任务直接触发。

### 11.1 目录结构

```
course-progress-helper/
├── SKILL.md                         # 触发描述 + 总流程 + 视频/测验闭环要点
├── references/
│   ├── course-mechanics.md           # 选择器清单、资源识别、异常排查（第 8、9 节落地）
│   └── progress-schema.md           # progress.json / video-queue.json 字段与脚本约定（第 4 节落地）
└── scripts/
    ├── sync_status.py                # 重算 remainingQuiz / 时间戳
    ├── record_quiz.py                 # 录入测验成绩与 retake
    └── mark_pass1.py                 # 批量标记 pass1（快速铺量后用）
```

### 11.2 `SKILL.md` 模板（frontmatter 必须有 `name` 和 `description`）

```markdown
---
name: course-progress-helper
description: "在线课程平台（智慧树/知到、学习通、雨课堂等）刷取学习进度与掌握度的流程助手。当需要看完课程内嵌视频、点开必学资源、完成知识点测验/练习、补齐课时完成度、批量推进某门网课进度时使用；覆盖资源分类、视频真实播放闭环、测验答题闭环、台账断点续跑与异常上报规则。"
---

# Course Progress Helper

## Overview
帮 Agent 在在线课程平台把一门课的「学习进度」和「掌握度」逐步做到合格。核心原则：先摸清得分口径，再分类处理资源；可跳过的快速铺掉，必须硬播的视频走真实播放闭环；过程性结果不打扰用户，只在异常时上报。

## 总流程（决策顺序）
1. 认指标：分清学习进度（必学资源是否看完）与掌握度（测验正确率，取最好成绩）。
2. 分资源：进入学习页把必学资源逐条归类（视频 / PPT / 教材 / 外链），口径见 references/course-mechanics.md。
3. 铺易项：点开即完成的资源批量扫一遍，不等待。
4. 攻坚视频：每条内嵌视频走视频播放闭环，播完重进复核留存状态。
5. 刷测验：进知识点练习作答，错题记台账；低于目标分列入补考清单。
6. 收尾复核：回总览 / 成绩分析页核对整体进度与掌握度，列遗留项。

## 视频播放闭环（最耗时，必须真实播完）
1. 直达学习页，等资源列表与播放器加载。
2. 点目标视频卡片载入主播放器。
3. 读 <video> 中心坐标，换算 0–1000 归一化坐标：nx=cx/innerWidth*1000，ny=cy/innerHeight*1000。
4. 用真实坐标点击播放器中央触发起播；JS 的 .click() 和直接 play() 都会被自动播放策略拦截。
5. 起播即 muted=true；全程 playbackRate=1 原速，禁止任何加速。
6. 分段轮询 currentTime/duration/paused/rate/徽章：暂停再点中央；连续两次起不来记失败清单跳下一条；中途弹题按测验流程答完继续。
7. 播到结尾后离开再重进，以留存徽章/进度为准判「已完成」；未完成重播一次再复核。

### 视频必守约束
- 不拖进度条、不跳片段、不在视频中途刷新。
- 播放当场徽章可能 0%，完成判定以重进后的服务器留存为准。
- 视频时长无法被自动化压缩为 0；自动化只负责起播、监控、切换、复核。

## 测验答题闭环
1. 学习页点「去提升」→ 历史页点「去提升→」→ 进练习（通常每套 6 题）。
2. 选择器与规则见 references/course-mechanics.md#测验答题细节。
3. 结果页可能闪 0% 加载抖动，等 3 秒重读，以留存掌握度为准。
4. 不会的题看「作答记录与解析」；题库跨知识点复用，已验证答案可沿用。
5. 可重复作答取最好成绩；低于目标分列入补考清单。

## 台账与断点续跑
- 维护状态文件：课程/班级标识、每卡标题、掌握度、进度、资源类型、是否已铺量、视频是否完成、已完成清单、补考清单、最近更新时间。
- 每完成一条资源或一题就更新台账；续跑前先读台账，从断点继续，不重新盘点。
- 规则与错题单独记录；同类错误不重复试错。

## 通知与打扰规则
- 视频一律静音；过程性结果不逐条上报。
- 仅在播放失败、登录失效、连续起不来、进度记不上时通知用户；登录丢失即停手，不反复重试。
- 密码、cookie 不写进脚本或仓库。

## References
- references/course-mechanics.md：资源识别、播放器/测验选择器清单、常见坑与排查顺序。
- references/progress-schema.md：台账字段结构、队列结构与辅助脚本约定。
```

### 11.3 `mark_pass1.py`（快速铺量后批量标记）

```python
import json
p = r'<工作目录>/progress.json'
with open(p, encoding='utf-8') as f:
    data = json.load(f)
for pid, card in data.get('cards', {}).items():
    card['pass1'] = True
with open(p, 'w', encoding='utf-8') as f:
    json.dump(data, f, ensure_ascii=False, indent=1)
print('cards:', len(data.get('cards', {})))
```

### 11.4 打包校验建议
- Skill 目录只放规程、参考与脚本，不存放账号 / cookie / 个人隐私。
- `description` 要写清触发场景（看完视频、点开资源、完成测验、补进度），便于被正确匹配。
- 选择器等易变内容放在 `references/`，主 `SKILL.md` 只留流程与硬约束。

---

## 12. 迁移到其他课程 / 平台的适配点

1. **替换标识**：courseId、classId、URL 模板；观察目标平台的目录页 / 学习页 / 测验页路由规律。
2. **复核选择器**：DOM 类名可能随版本变化；先用盘点片段打印卡片标题 / 时长 / 徽章，确认选择器命中后再批量操作。
3. **资源口径复核**：先抽 1–2 张卡片实测：点开 PPT/外链后刷新是否留存完成；视频只点开不播是否仍 0%，再按本手册分类批量处理。
4. **倍速与风控**：以实测留存进度为准；若平台允许加速且不扣减，可在台账 `rules` 里记录，但默认仍按 1x 保守执行。
5. **测验题型**：题量、题型、选项结构可能不同；保留「单选/判断点整行、多选点 input 并逐个核对、提交后等抖动结束再复核」的通用原则。
6. **登录方式**：不同平台对应不同扫码 APP；登录态失效一律停手提示，不自动填密码。

---

## 13. 本次课程的实测遗留（供参考，不影响规程复用）

- 测验已全部刷完：`doneQuiz` 43，`remainingQuiz` 0；低于 90 分的卡片在 `retake` 清单，可重复作答提分。
- 内嵌视频队列按 `video-queue.json` 队首顺序续跑；已完成视频在 `progress.json` 标 `videoDone=true`。
- 已知错题示例：
  - Security Measures 判断：layered security 原则从古至今沿用，正确答案「对」。
  - Word Study 多选：第一人称叙事正确项含主观视角、intimacy、局限于叙述者经历；排除客观叙述（objective account）、多视角（multiple viewpoints）。
- 接口 / 页面细节若与本手册不一致，以当前页面实测为准，并把新结论回写进台账 `rules` 与 `references/`。
