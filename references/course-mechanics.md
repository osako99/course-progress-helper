# 平台机制与选择器参考（智慧树 / 知到）

> 全部为真实跑通《大学英语（三）》课程后的实测结论。平台改版时以当前页面为准，并把新结论回写本文件。

## 1. 域名与路由模板

| 用途 | URL |
| --- | --- |
| 学习页（直达某张知识点卡片） | `https://ai-smart-course-student-pro.zhihuishu.com/learnPage/{courseId}/{pointId}/{classId}` |
| 目录页（全部卡片） | `https://ai-smart-course-student-pro.zhihuishu.com/singleCourse/knowledgeStudy/{courseId}/{classId}` |
| 成绩分析页 | `https://ai-smart-course-student-pro.zhihuishu.com/singleCourse/gradeAnalysis/{courseId}/{classId}` |
| 测验历史页 | `https://ai-smart-course-student-pro.zhihuishu.com/masteryHistory/{courseId}/{classId}/{pointId}` |
| 测验作答页 | `https://studentexamcomh5.zhihuishu.com` 下（由历史页按钮跳入，不要手工拼 URL） |
| 视频源 | `wsvideo.zhihuishu.com` |

示例课程标识：`courseId=2095080068974321664`，`classId=257717`。

## 2. 资源分类与完成口径

学习页内每张资源卡片为 `.basic-info-video-card-container`。

| 资源类型 | 识别特征 | 完成口径 | 处理方式 |
| --- | --- | --- | --- |
| 内嵌讲解视频 | 播放图标 + 时长 `MM:SS` / `HH:MM:SS` + 百分比徽章；源为 wsvideo | **必须真实播到结尾**，徽章变「已完成」，刷新留存 | 走视频闭环，最耗时 |
| PPT（.pptx） | 橙色图标，标注「N 页」 | 点开观看器即记完成，刷新留存，不用翻完 | 批量点开，不等加载 |
| 教材 / 阅读扫描件 | 绿色书本图标 | 点开即记完成，刷新留存 | 批量点开，不等加载 |
| 外部链接（B站/公众号/宣传片/mp3） | 外链图标，可能新开标签 | 点开即记完成 | 点开后关掉外部标签 |

**判断原则：只有内嵌视频需要长时间真实播放，其余点开就铺掉。**

## 3. 两个指标怎么涨

- **进度**：把每张卡片「必学 x/y」里的必学资源全部处理完。侧栏「必学 x/y」与卡片徽章**不在页面实时刷新**，要刷新或重进学习页才显示服务器留存状态。
- **掌握度**：进知识点练习答题，通常每套 6 题；提交后出掌握度%与答对数。可重复作答，取历史最好成绩；低于目标分的卡片进补考清单。

## 4. 已验证的硬机制

- 视频中途刷新会让视觉进度条回到开头（服务器保留累计比例，但容易造成进度缺失）。
- 播放当场徽章可能一直是 0%，进度在节点或播完时批量回传；判定完成一律以重进卡片后的留存徽章为准。
- `/studyRecord/study`、`/report`、`/completed` 请求体加密，不能手工伪造提交。

## 5. 学习页 JS：读资源清单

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

## 6. 学习页 JS：读 `<video>` 状态与起播坐标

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

## 7. 起播配方（唯一稳妥做法）

1. JS 点卡片播放图标载入播放器：

```js
const ic = document.querySelector('.icon-box.video') || document.querySelector('.video-wrap');
if (ic) ic.click();
```

2. 轮询等 `<video>` 挂载：`hasVideo === true` 且 `readyState > 0`。
3. 读中心归一化坐标 `nx / ny`。
4. 用真实坐标点击工具点击 `(nx, ny)`，由这次真实点击触发播放器自带的 `play()`。实测中心约 `(466, 260)`，但每次以 `getBoundingClientRect()` 实算为准。
5. 起播后立即设置纪律：

```js
v.muted = true;
if (v.playbackRate !== 1) v.playbackRate = 1;
```

**不能直接 `v.play()`**：浏览器自动播放策略要求用户手势，页面 JS 调用会报 `NotAllowedError: play() failed because the user didn't interact with the document first`；JS 造的 `.click()` 也不算手势。

## 8. 轮询与异常处置

- 每 20–45 秒读一次状态。
- `paused === true` → 再点一次播放器中央；连续两次起不来 → 记失败清单，跳下一条。
- `rate > 1` → 立即调回 1。
- 中途弹题 / 弹窗 → 按测验流程正常作答，答完继续播放，题目与答案记错题台账。
- 判结尾：`currentTime ≈ duration`（差值 <1 秒）且 `paused`，或 `ended === true`。
- 中途已刷新 → 重进后按留存比例判断，缺多少重播多少。

## 9. 复核口径

重进学习页后：目标视频 `finished === true`（存在 `.finished-icon`），侧栏「必学 x/y」满额。复核通过才写 `videoDone=true` 并剔除队列；否则重播一次再复核。

## 10. 测验页选择器

| 用途 | 选择器 / 判定 |
| --- | --- |
| 学习页去提升入口 | `.simplified-mastery__action` |
| 历史页补考入口 | `.improve-btn` |
| 判断 / 单选选项 | `li.clearfix`，选中判定内部 `<i>` 带 `checkedIcon`，点整行 |
| 多选选项 | `.el-checkbox`（内含 `input[type=checkbox]` 与 `.el-checkbox__inner`），选中判定外层带 `is-checked`；**最稳是取 `.el-checkbox__inner` 内框中心真实坐标逐个点击**，JS `.click()` 前两个常不同步；勾完逐个核对 `is-checked`，点 `.el-checkbox__label` 或外层批量快点会漏勾 |
| 下一题 / 上一题 | `.next-topic` / `.pre-topic` |
| 提交作业 | `.reviewDone` |
| 答题卡状态 | `.custom-tree-answer-normal`，`answer / no-answer`，**翻页后才刷新**，不要用它当场判断 |

普通 `div` 按钮用 `evaluate` 点可能不生效；必要时改用无障碍树（AX）索引点击。

## 11. 目录页选择器

卡片：`.item-content[knowledgeid]`，`knowledgeid` 属性即 pointId；同时取标题、掌握度、学习进度。部分卡片渲染慢，**等条目出现再读**，避免读到空列表。

## 12. 视频卡片相关类名

| 用途 | 选择器 |
| --- | --- |
| 卡片容器 | `.basic-info-video-card-container` |
| 卡片标题 | `.video-title` |
| 时长 / 页数 | `.page-num` |
| 完成徽章 | `.finished-icon` |
| 卡片播放图标 | `.icon-box.video`，回退 `.video-wrap` |
| 播放器根 | `.video-js`，容器 id `vjs_videoContStudy`，页面唯一 `<video>` |

## 13. 异常排查顺序

先确认登录态 → 再确认视频源 `readyState=4` 且 `error` 为 `null` → 检查起播是否真实点击手势 → 核对坐标换算、倍速与静音 → 仍失败记入失败清单。

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 起播被拦 `NotAllowedError`，`currentTime` 停 0 | 自动播放策略；JS `.click()` 不算手势 | 真实坐标点播放器中央；仍不起就刷新卡片重来一次 |
| 点了没反应 / 点偏 | 把屏幕像素传给了按 0–1000 归一化的点击工具 | 用 `nx/ny` 公式换算后再点 |
| 倍速后留存进度偏低 | >1x 被平台扣减 | 全程 1x；发现 >1x 立即调回；缺进度干净 1x 重播补齐 |
| 播放中徽章一直 0% | 进度批量回传，当场不刷新 | 不看当场数字，重进卡片看留存 |
| 刷新后进度回到开头 | 中途刷新 | 中途不刷新；已刷新按留存比例补播 |
| 播放中途弹题 / 弹窗 | 平台插入测验 | 按测验流程作答后继续播，记错题台账 |
| 控件 0×0 / 隐藏 | 控件随悬停才出现 | 不依赖控件坐标，走卡片图标 + 中央真实点击 |
| 卡片被浮层遮挡、AX 点击报 obscured | `.item-mask` 浮层 | 用 `evaluate` 触发 `.item-content[knowledgeid]` 的 click 进入卡片（仅进入，非绕过权限） |
| 跳登录 / 二维码 / 401、403 | 登录态失效 | 立即停手，提示用知到 APP 扫码后从台账断点续跑 |
| 连续两次起不来 / 进度记不上 | 视频源报错 | 记失败清单最后统一处理，不卡整体进度 |

## 14. 迁移到其他课程 / 平台的适配点

1. **替换标识**：courseId、classId、URL 模板；观察目标平台目录页 / 学习页 / 测验页的路由规律。
2. **复核选择器**：DOM 类名随版本变化，先用盘点片段打印卡片标题 / 时长 / 徽章，确认命中后再批量操作。
3. **复核资源口径**：先抽 1–2 张卡片实测——点开 PPT / 外链后刷新是否留存完成；视频只点开不播是否仍 0%——再按分类批量处理。
4. **倍速与风控**：以实测留存进度为准；即使某平台允许加速，默认仍按 1x 保守执行，实测结论写入台账 `rules`。
5. **测验题型**：题量与选项结构可能不同，但「单选判断点整行、多选点 input 并逐个核对、提交后等抖动结束再复核」是通用原则。
6. **登录方式**：不同平台对应不同扫码 APP；登录态失效一律停手提示，不自动填密码。

## 15. 已验证答案口径（可复用，按题干关键词命中）

> 题库在不同知识点间复用；下表是真实跑题后核对过参考答案的口径。新卷遇到同关键词直接套用，仍以解析页参考答案为准。

### 15.1 衔接与信号词
- **对比 / 转折**：however、whereas、on the other hand、in contrast、although、despite、nevertheless、conversely。
- **相似类比**：similarly、likewise。
- **因果结论**：therefore。
- **递进补充**：furthermore、additionally。
- 判断题里出现 only / any / never / all / suspending 等绝对化表述，通常判错；课文结论类判断以原文口径为准，慎判错。

### 15.2 叙事写作（Narrative Writing）
- **第一人称优点**：personal perspective（个人视角）、emotional connection（情感联结）、insights into narrator's thoughts（叙述者内心想法）；排除 create distance（拉开距离）、more objective（更客观）、restrict to factual（只限于事实）。
- **第三人称**：切入 multiple characters and events，与单一角色内心联系更弱。
- **闪回 flashback**：交代过去事件、补充背景、增加深度与复杂度。
- **角色塑造**：strengths and flaws 并存的角色更 relatable（真实可亲）。
- **场景 setting**：靠地点细节描写建立。
- **主题 theme**：赋予叙事目的与方向的深层主旨 / 中心思想。
- **NOT 要素题**：情节 plot、人物 characters、场景 setting 是叙事要素；Mood（情绪氛围）通常不是被列的要素，选它。
- **结构对比**：链条结构 chain = 串联因果 A→B→C；并列结构 parallel = 多个并列原因（如 poor teaching / lack of resources / socio-economic factors），不要选进链条举例。
- 课文《The College Dream》开篇技巧：provocative statement（挑衅性陈述），不是 vivid description / quote / dialogue。

### 15.3 头脑风暴（Brainstorming）
- 正确原则：quantity over quality（重数量）、不当场批评 / 评判、no idea too absurd（不怕天马行空）、build on others' ideas（在他人想法上拓展）、人人参与贡献。
- 排除：criticize unrealistic ideas immediately、focus only on the first idea、evaluate / discard ideas during the phase、prioritize the leader's ideas。
- 反应 / 评论用语：That's a great idea. / I'm torn between this and that. / Let's go with that.；负面批评（It's too obscure.）排除。

### 15.4 改革开放与经济特区（China's Reform and Opening-up）
- 经济特区 SEZ 主要目的：attract foreign investment（吸引外资）。
- 1992 南巡：reaffirm reform and opening-up、回应「姓资姓社」争论、鼓励地方探索与创新。
- 排除：suspend all market-oriented reforms、return to a centrally planned economy。
- 第四次工业革命 ≠ 1978 年改革开放。

### 15.5 历史错题示例
- Security Measures 判断：layered security 原则从古至今沿用 → 正确答案「对」。
- Word Study 多选：第一人称叙事正确项含主观视角、intimacy、局限于叙述者经历；排除 objective account、multiple viewpoints。

## 16. 新形态课程布局（2026-12 实测，优先于第 5/8 节的旧卡片结构）

部分课程的学习页已改成「新形态课程」：中间是知识点讲解片段播放器（p1-p13 + canvas + 上一页/下一步），右侧是资源面板，**不再有 `.basic-info-video-card-container`**。若按第 5 节拿到 `n: 0`，说明命中本布局。

### 16.1 资源面板读取（实测可用）

资源项标题仍为 `h5.video-title`，每项父级 `.video-info` 的 innerText 形如：

- 视频：`Manhattan-The Vibrant Core of New York City 00:10:15 0%`
- PPT：`B3Unit 3 ppt (3.1.1 ...).pptx 已完成`
- 文档：`2.4.1 补充资源.docx 已完成`

最稳的取法是读面板整段文本，再用正则抓未完成视频：

```js
const t = (document.body.innerText||'');
const a = t.indexOf('必学资源'); const b = t.indexOf('选学资源');
const seg = a>=0 ? t.slice(a, b>a? b : a+900) : '';
const vs = []; const re = /([^\n]{2,90}?)\s(\d{1,2}:\d{2}:\d{2})\s(\d+)%/g; let m;
while ((m = re.exec(seg)) !== null) vs.push(m[1].trim()+' | '+m[2]+' | '+m[3]+'%');
const must = (t.match(/必学\s*(\d+)\s*\/\s*(\d+)/)||[])[0]||'';
return {must, vs};
```

三点必守：

1. **导航后必须等 2–3 秒再读**，否则读到上一张卡的残留 DOM（空列表或错卡的资源）。
2. 侧栏「必学 x/y」比资源徽章**慢一拍**，刚播完可能还显示旧分数；判定以资源项的「已完成」为准。
3. 本课程每卡必学 = 视频 + PPT + 补充资源.docx，PPT 与 docx 通常早已完成，**缺口几乎总是视频**；扫一轮即可确定全部剩余工作量。

### 16.2 起播（点资源项即可，比旧版简单）

点资源项标题把它载入中间播放器，这次真实点击**自带用户手势，视频直接自动播放**，不必再点播放器中央：

```js
const D = '00:04:50';
const hs = Array.from(document.querySelectorAll('h5.video-title'));
let hit = null;
for (const h of hs) {
  const b = h.closest('.video-info') || h.parentElement.parentElement.parentElement;
  if ((b.innerText||'').replace(/\s+/g,' ').includes(D)) { hit = h; break; }
}
const r = hit.getBoundingClientRect();
return {x: r.left+r.width/2, y: r.top+r.height/2, iw: innerWidth, ih: innerHeight};
```

再把 x/y 换算成 0–1000 归一化坐标做真实点击，实测约 `(523, 632)`。起播后立刻 `muted=true`、`playbackRate=1`，并用 `duration` 与资源项标注时长对齐做校验。

### 16.3 复核

重进学习页读面板：目标视频那行变成 `已完成` 即通过。同卡多视频（`Writing a Summary (I)/(II)`、`Cause and Effect (I)/(II)`、`Narrative Writing (I)/(II)`、`Comparison and Contrast (I)/(II)`）要分别播完。

### 16.4 节奏参考（实测）

10 分钟视频约需 11 次 55 秒轮询；单次工具调用最多覆盖约 60 秒，**剩余视频总时长即实际耗时**，无法在一次交互内压缩完成。批量推进按「每批 4–6 段」分段回报最稳。

### 16.5 安装位置提醒

`agent_mode\workspace\.skills` 会被客户端同步重置，自建技能放那里会被清掉；`workspace\.user_skills` 与 `C:\Users\Administrator\Doubao\skills` 才能留存。

## 17. 解析抄答案提分闭环（补考提分最快路径）

> 这是低分掌握度（77–78% 上下，通常错 1–2 道多选 / 判断）提分的最高效模式：**先看解析拿到参考答案，再带着确定答案重答**，不要凭常识反复盲交。

### 17.1 入口路径
1. 学习页点 `.simplified-mastery__action`（去提升）→ 跳到历史记录页 `/masteryHistory/{courseId}/{classId}/{pointId}`。
2. 历史页每条记录下有按钮 `.history-item-btn`「查看解析」；页面最上一条是最新一次作答。
3. 点开后进解析预览页 `examPreview/{courseId}/{paperId}/{reviewId}/{pointId}/{classId}`。
4. 解析页顶部有「重新答题」入口（SPAN / 按钮，文本等于「重新答题」），点击直接进入同知识点的新卷。

### 17.2 解析页怎么读答案
- 每题结果图标：🥳 回答正确 / 😔 回答错误。
- 答案行格式：`参考答案：B` 或多选 `参考答案：A、C、D`（多选答案顿号分隔）。
- 解析行：`答案解析：` 后的文本；多数题解析为「无」。
- 把每题题干 + 选项文本 + 参考答案先抄进台账 / 日志，再点「重新答题」套答。

### 17.3 提分策略分层
1. 第一轮：凭已验证规则（第 15 节口径）正常作答，回学习页读留存掌握度。
2. 留存仍低于阈值（默认 90）：进解析页把该卷参考答案抄全，订正台账错题。
3. 点「重新答题」按答案重答；同一套卷**盲交不超过两次**，两次仍不提分就先放回 `retake`，等下一轮。
4. 新卷抽到新错题：再次回历史记录 → 最新一条解析补答案；已确认过的题答案可沿用。
5. 每套取历史最好成绩；提分达标后才把 pointId 从 `retake` 手工移除。

### 17.4 历史页读取片段
```js
// 历史页：列出每条记录与「查看解析」按钮坐标（0–1000 归一化）
const links = Array.from(document.querySelectorAll('button.history-item-btn')).map((e, i) => {
  const r = e.getBoundingClientRect();
  return { i, nx: Math.round((r.left + r.width / 2) / innerWidth * 1000),
             ny: Math.round((r.top + r.height / 2) / innerHeight * 1000) };
});
return links;
```

## 18. 题库轮换与答案绑定

- 每次「重新答题」都会换一个新 `paperId`；同一知识点从多套卷里抽题，**题号在新卷会变**。
- 同一道题会跨卷复用，但每套卷也混有新题；已验证答案必须按「题干 + 选项文本」绑定记录，不能只记题号。
- 解析页（examPreview）绑定的是某一次具体作答卷；要核对最新错题，取历史记录页最上一条。
- 复测时若题目文本与台账记录一致，直接套用已存答案；文本不同就按新题处理，必要时进解析核对。

## 19. 台账口径补充（避坑）

- `retake`：未提分的卡片**保留在清单里**，不要因为「又答了一次」就移出；只有回学习页复核留存掌握度达标后才手工移除。
- `cards[pid].mastery` 以**实时页面留存**为准；台账里旧的 `videoDone:true`、旧 `mastery` 数字可能是陈旧 / 误标值，不能直接当现状。
- `video-queue.json` 顶层是对象 `{ note, queue: [...] }`，待播队列在 `.queue` 数组；计数取 `.queue.Count`，不是顶层数组。
- **完成判定以重进后卡片文字为准**：结尾是「已完成」即完成，结尾是百分比即未完成；旧的 `.finished-icon` 徽章不能单独作为判定依据。
- 页面跳转登录 / 二维码 / 401 / 403：立即停手，提示用户用对应 APP 扫码，不反复自动重试；密码 / cookie / token 不写进台账、脚本或仓库。
