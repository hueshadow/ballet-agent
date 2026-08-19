# 芭蕾管家 · 开发进度

> 整理日期：2026-08-19  
> 对照基线：`PRD.md` v0.2（MVP · 访谈确认版）+ 8 个 OpenSpec change  
> 代码 HEAD：`39a01a0`（`main`）

---

## 1. 一句话结论

**MVP 九个 P0 模块的代码已全部落地，并额外做了首页热力图、每日术语、Art Deco 视觉升级。**  
当前卡点不在功能清单，而在：**真机体验版验收未跑、部分环境依赖未接通、OpenSpec 未归档、PRD 验收清单仍全空。**

按代码完成度看，项目处于「功能开发完成 → 待真机验收与体验版发布」阶段。最后一次功能提交是 2026-04-30，距本次整理约四个月。

---

## 2. 总览

| 维度 | 状态 |
|---|---|
| 产品阶段 | V0.1 MVP，目标仅体验版、不上架 |
| 代码仓库 | `hueshadow/ballet-agent`，仅 `main`，无 Issue / PR |
| 提交历史 | 12 个 commit（2026-04-16 → 2026-04-30） |
| OpenSpec change | 8 个，`tasks.md` 全部勾完；**尚未 archive，`openspec/specs/` 为空** |
| 页面 | 20 个页面 + 自定义 TabBar |
| 云函数 | 8 个业务函数 + `db-init` + `ping`（共 10 个） |
| 自动化测试 | 无（与 `openspec/project.md` 约定一致：以真机体验版为主） |
| GitHub | 0 issue、0 PR |

### 时间线

| 日期 | 里程碑 |
|---|---|
| 2026-04-16 | 初始化仓库：PRD + 8 个 OpenSpec proposal |
| 2026-04-20 | Bootstrap → M1/M6 → M2/M8 |
| 2026-04-21 | M3 → M7 → M4 → M5 → M9；修云函数公共模块部署路径 |
| 2026-04-27 | 课时默认时长改为 90 分钟，支持 60/90/120 选择 |
| 2026-04-30 | 首页习惯热力图 + 每日术语卡片 + Art Deco 设计系统 |

---

## 3. 模块完成度（对照 PRD M1–M9）

图例：✅ 代码已实现 · ⚠️ 有缺口或需环境配置 · ❌ 未做

| 模块 | OpenSpec change | 代码 | 说明 |
|---|---|---|---|
| 基建 | `add-bootstrap` | ✅ | 五 Tab、云开发 init、鉴权、`_openid` 隔离、统一 `{ code, data, message }`、样式 token |
| M1 用户档案 | `add-user-profile-and-studio-mgmt` | ✅ | 首次进入引导填写；头像用 `chooseAvatar`；周目标默认 3 |
| M6 机构/老师/课型 | 同上 | ✅ | CRUD、机构联动老师、8 个预置课型 + 自定义 |
| M2 上课记录 | `add-lesson-record-and-csv-import` | ⚠️ | CRUD / 筛选 / 详情 / 模板复制 / 日签入口齐全；**语音转文字未接通识别插件** |
| M8 CSV 导入 | 同上 | ✅ | 模板下载、预览、校验、去重标黄、自动建机构老师、分批写入（≤1000） |
| M3 统计看板 | `add-stats-dashboard` | ✅ | 首页指标、周进度、12 月折线、机构/课型饼图、老师 Top10、里程碑 |
| M7 课表与提醒 | `add-schedule-and-reminder` | ⚠️ | 月/周日历、重复规则、一键生成记录已做；**订阅消息未真正下发**（仅写日志） |
| M4 动作打卡 | `add-move-checkin` | ⚠️ | 10 个预置动作、时间线、并排对比、视频上传已做；**示范图 fileID 为空，仓库无图片资源** |
| M5 AI 日签 | `add-ai-daily-sign` | ⚠️ | Gemini 代理 + Canvas 兜底 + 文案库 + 保存相册已做；**依赖云函数环境变量** |
| M9 JSON 导出 | `add-json-export` | ⚠️ | 云函数打包并上传云存储；**前端未把文件存到用户磁盘，只提示已保存到云存储** |

V2/V3（积分钱包、机构入驻、支付核销、社区、AI 评分）按 PRD **明确不做**，代码里仅预留字段意识，未开工。

---

## 4. 超出 PRD 的已做工作

这些不在原 9 个 P0 模块里，是 2026-04-30 那次迭代加上的：

| 项 | 位置 | 备注 |
|---|---|---|
| 近 12 周上课热力图 + 连续天数 | 首页 / `lesson.getStats` | 习惯追踪，超出原看板卡片范围 |
| 每日芭蕾术语卡片 | 首页 / `miniprogram/utils/terms.js` | 约 40 条，按日期轮换，可标记「今日已学」 |
| Art Deco 视觉 | `app.wxss`、自定义 TabBar、各页 | 象牙米白 × 墨夜蓝 × 香槟金；**已偏离 PRD「极简黑白」** |
| 课时默认 90 分钟 | 上课表单 / 课表表单 | PRD 原文默认 60；CSV 模板仍写 60 |

---

## 5. 代码盘点

### 5.1 小程序页面（20）

| 分组 | 页面 |
|---|---|
| Tab | 首页 `home`、记录 `lessons`、打卡占位 `checkin`、动作库 `moves`、我的 `profile` |
| 档案与主数据 | `profile-edit`、`studios` / `studio-form`、`teachers` / `teacher-form`、`course-types` |
| 课时 | `lesson-add`、`lesson-detail`、`csv-import`、`stats` |
| 课表 | `schedule`、`schedule-form` |
| 动作 / 日签 | `move-detail`、`move-checkin`、`sign-preview` |

中间 Tab 在 `app.json` 指向 `pages/checkin/checkin`（文案「打卡表单开发中」）。自定义 TabBar 点击中间按钮会 **直接 `navigateTo` `/pages/lesson-add/lesson-add`**，占位页本身是死代码。

### 5.2 云函数（10）

| 函数 | 职责 |
|---|---|
| `ping` | 基建探活 |
| `db-init` | 创建 10 个集合 |
| `user` | 档案 + 课型词典 |
| `studio` | 机构 / 老师 |
| `lesson` | 课时 CRUD + 统计 / 热力图 |
| `schedule` | 课表 CRUD + 重复规则 |
| `reminder` | 定时触发（每 10 分钟），课前 / 课后补录 |
| `move` | 预置动作、打卡、时间线 |
| `sign` | Gemini 生图 + 日签落库 |
| `data` | CSV 导入 + JSON 导出 |

鉴权约定：openid 只从 `cloud.getWXContext()` 取；查询带 `_openid`。

`db-init` 创建的集合：`users`、`studios`、`teachers`、`courseTypes`、`lessons`、`moveCheckins`、`moveAssets`、`dailySigns`、`schedules`、`reminderLogs`。  
JSON 导出只遍历其中 8 个，**缺 `moveAssets`、`reminderLogs`**。

### 5.3 文档

| 文件 | 用途 | 注意 |
|---|---|---|
| `PRD.md` | 需求与验收清单 | 第 7 章勾选仍全空 |
| `openspec/project.md` | 技术约定 | 与实现基本一致 |
| `docs/env-setup.md` | 环境开通步骤 | 仍写 `YOUR_APPID` / `YOUR_CLOUD_ENV_ID`；`miniprogram/app.js` 已写入环境 ID `cloud1-d1gy6yowcd4578df1`，`project.config.json` 已有 AppID |
| `docs/db-indexes.md` | 索引需在控制台手建 | 无法从仓库判断是否已建 |

---

## 6. 对照 PRD 第 7 章验收清单

下列是 **代码是否具备能力**，不是真机已通过。体验版手工验收尚未留下记录。

| 验收项 | 代码侧判断 |
|---|---|
| 首次填写档案，周目标 3–4 | ✅ 默认 3，可改 |
| 手录 10 条，评分/标签/愉悦度可存取 | ✅ 字段齐全 |
| CSV 导入 50 条，预览/去重/自动建档 | ✅ 逻辑在；需真机选文件验证 |
| 首页数字与手算一致、周进度正确 | ✅ 有统计接口；需真数据核对 |
| 统计页四图 + 里程碑 | ✅ |
| 上传 plié 视频、封面、可播 | ⚠️ 上传/播放有；封面缩略依赖 `wx.chooseVideo` 返回的 thumb，未单独做抽帧 |
| 两次打卡并排独立播放 | ✅ |
| 日签：Gemini 60s / Canvas 5s / 存相册 | ⚠️ 流程在；Gemini 取决于代理与 Key |
| 课表新建后课前 30 分钟收到订阅消息 | ❌ 模板 ID 未接，函数只打日志；小程序端未调用 `wx.requestSubscribeMessage` |
| 课后 2 小时无记录则补录提醒 | ❌ 同上 |
| 一键导出 JSON，含当前用户全部集合 | ⚠️ 会导出并上传云存储；用户拿不到本地文件；缺 `moveAssets`、`reminderLogs` |
| 卸载重开数据仍在 | ✅ 数据在云端（需真机确认环境绑定） |
| 云函数按 `_openid` 过滤 | ✅ 代码审计通过 |
| 弱网上传有 loading / 失败重试 | ⚠️ 有 loading；重试策略不完整 |
| 空态有统一插画/文案 | ⚠️ 有空态文案；无独立插画资源 |

---

## 7. 明确未完成 / 技术债

按对 MVP 体验的影响排序。

### P0 · 不配环境就跑不起来或提醒失效

1. **订阅消息未接通**  
   `cloudfunctions/reminder/index.js` 写明目前仅记录日志、不实际发送。小程序端也没有 `wx.requestSubscribeMessage`。PRD 场景「课前提醒 / 课后补录提醒」在真机上不会收到微信通知。需要：申请模板 ID → 写入云函数 → 课表页拉起订阅授权。

2. **Gemini 日签依赖云函数环境变量**  
   `GEMINI_PROXY_URL`、`GEMINI_API_KEY` 未进仓库（正确），但也不知道控制台是否已配。未配时走 Canvas 兜底，日签仍能出图。

3. **数据库集合 / 索引**  
   需在开发者工具部署 `db-init` 并按 `docs/db-indexes.md` 建索引。仓库无法证明体验环境已执行。

### P1 · 与 PRD 不完全一致

4. **语音笔记**  
   只接了 `wx.getRecorderManager`，结束时 toast「语音识别需配置插件」，文字不会进笔记。

5. **JSON 导出交付方式**  
   文件在云存储，个人页只弹窗展示条数，没有保存到手机磁盘或复制临时链接。

6. **动作示范图**  
   `move.initMoves` 写入的示范图 fileID 为空；仓库无图片目录。卡片示范图不会显示。

7. **设计系统偏离 PRD**  
   PRD 要求极简黑白、禁止大面积装饰色；实现已是 Art Deco。需要一次设计决策：改 PRD 或改回黑白。

8. **OpenSpec 未归档**  
   8 个 change 的 tasks 已勾完，但 `openspec/specs/` 仍空。按流程应 `openspec archive`，把能力写入 specs。

### P2 · 卫生与一致性

9. `pages/checkin/checkin` 占位页未删。  
10. CSV 模板默认时长 60，表单默认 90。  
11. `docs/env-setup.md` 与仓库里已填的 AppID / 环境 ID 不同步。  
12. 无 README；新克隆者只能靠 PRD + `docs/env-setup.md`。  
13. 日签云函数内置文案约 20 句，小程序 `miniprogram/utils/quotes.js` 有 60 句，两端文案库未对齐。

---

## 8. 建议的下一步（不估日历）

只列顺序，方便接着干：

1. **真机体验版走完 PRD 第 7 章**，把通过/失败记回本文件或勾选 PRD。  
2. **补环境**：云函数部署、`db-init`、索引、Gemini 环境变量、订阅消息模板。  
3. **修 P1 缺口**（语音插件、导出落盘、动作示范图、导出集合列表）。  
4. **设计决策**：把 Art Deco 写进 PRD，或回退黑白。  
5. **`openspec archive` 8 个已完成 change**，让 `openspec/specs/` 成为当前真相。  
6. 再考虑 V1.1：完整导入恢复、年度报告、动作清单可扩展、日签模板升级。

---

## 9. 仓库结构（速查）

```
PRD.md
openspec/changes/          # 8 个已完成、未归档的 change
miniprogram/               # 原生小程序
  pages/                   # 20 个页面
  custom-tab-bar/
  utils/                   # cloud.js / quotes.js / terms.js
cloudfunctions/            # ping / db-init / user / studio / lesson /
                           # schedule / reminder / move / sign / data
docs/
  env-setup.md
  db-indexes.md
  progress.md              # 本文件
```
