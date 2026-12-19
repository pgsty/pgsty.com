# 公开指标报告维护 SOP

## 最近一次数据更新：2026-12-19

本轮使用升级后的 PostgreSQL 19 集群完成回填与报告生成。已核对目标为
`/tmp:5432/data`、用户 `postgres`、数据目录 `/Users/Vonng/db`、PostgreSQL 19.0，
集群可写且不是 standby。没有发现独立的 `beta` 数据库、`beta` schema 或 Beta 连接配置，
因此实际写入目标是该 PG19 集群的 `data.reporting`，不会把它描述成另一个未发现的 Beta 库。

复用 12 月 19 日已在运行的日常采集链，首轮 CDN 有一条 malformed 日志，补跑后成功；
Repoort 日常审计返回 0。没有重复启动写入器、新增定时任务或恢复已停采的 Cloudflare 分钟与
细分画像采集。年度 GA 直接查询成功完成，数据到 12 月 18 日。

最终冻结快照为 `20261219T143144Z-d2244502`，生成于 2026-12-19 22:35:22 UTC+8；
19 份当前报告共用 33 个 JSON 分片，共 37,609,278 bytes。冻结 dashboard 为
41,706,548 bytes，SHA-256 为
`c00c6456cb1151f178bb366b8da6f1d55d32e029f29aee87124646831b861bd9`。

| 来源 | 本轮可用范围 | 口径与限制 |
|---|---|---|
| GitHub | 12 月 19 日采集 | PGSTY 173 个公开仓库、13,016 Stars；Vonng 119 个公开仓库、26,966 Stars；合计 39,982；发行资产累计下载 579,880 |
| Docker Hub | 12 月 19 日采集 | 7 个公开镜像累计 20,832,411 次拉取；Silo=minio+silo 合计 17,739,689，mc 单列 |
| GA 日/月 | 完整日到 12 月 18 日 | 11 月完整月活 298,879；12 月截至 18 日为 171,539，保持部分月，跨站未去重 |
| GA 年度 | 12 月 19 日直接重查，截止 12 月 18 日 | 年内活跃用户 1,008,210，去年同期 91,368；固定 pigsty.cc + vonng.com 站点组 312,285 对 61,457；不累加月活为年活 |
| Cloudflare | UTC 完整核心日到 12 月 18 日 | 19 日部分日；2026 年完整日请求 902,138,795、流量 21,044,439,137,663 bytes；overview 历史缺口保留 |
| CDN | 两区域完整到 12 月 18 日 | 当前日与当前月仍按实际观测标 partial，未确认小时不补零 |
| Nginx | 12 月 19 日采集 | 当前日/月为部分值；既有 16 条解析错误继续排除于流量指标 |
| 行业 | 12 月 19 日重新检查 | 63 家公司、14 已核实、164 历史、109 候选事件；4 个来源失败及 LibreChat 日期冲突继续显示 |

GitHub 的 `pgsty/pigsty` 当前 Star 计数比 12 月 17 日的 Star 历史快照多 1。`pgsty/silo`
的历史快照也截至 12 月 17 日，当前仓库计数已继续变化，因此实时仓库计数与历史快照不要求
相等。历史快照继续保留，GitHub 来源保持 partial，不伪装成完整历史。当前月和覆盖不足的
区间继续用虚线、空心点和实际观测日期标识；完整月摘要与环比不把 12 月部分值当作完整月份。
Star 总览仍位于
“开源社区 → GitHub 仓库与 Stars”，个人 Vonng、PGSTY 组织和合计走势共用同一页面。

独立制品与官网均使用同一冻结输入。年度 HTML 为
`~/.local/share/repoort/verification/refresh-20261219/PGSTY-2026-年度汇报-截至20261219.html`，
2022—2026 五年 HTML 为同目录 `PGSTY-2022-2026-五年指标汇报-截至20261219.html`，
二者都是自包含离线文件，保留整数刻度、加高的个人/组织 Star 堆叠图和部分月份说明。

固定数据归档为
<https://github.com/pgsty/pgsty.com/releases/tag/report-20261219T143144Z-d2244502>，
manifest SHA-256 为 `9ee2a26153ae1f19e702fe44825ae3f475e468ec32125f803dec90f7d4eeacaa`。
本轮发布工作树随后快进到远端已有的 OINK 1.9.1 主线，未在本轮修改主题升级；报告发布指针
只对应本次冻结数据。

## 最近一次数据更新：2026-12-11

本轮接续当天原 GA、Cloudflare、CDN/Nginx 和 Repoort 例行采集，确认全部成功收尾后，
单独重新请求行业来源及年度 GA。没有重复启动原数据写入器、新建定时任务或启用停采画像。
固定快照 `20261211T130254Z-4888b38b`，生成于 2026-12-11 21:06:51 UTC+8；
19 份当前报告、独立年度 HTML 和 2022—2026 五年趋势 HTML 共用同一冻结输入。
公开包为 33 个聚合分片，共 36,307,654 bytes；历史兼容报告保留自己的原始窗口。

| 来源 | 本轮可用范围 | 口径与限制 |
|---|---|---|
| GitHub | 12 月 11 日采集 | PGSTY 172 仓库、12,902 Stars；Vonng 119 仓库、26,940 Stars；合计 39,842；发行资产累计下载 522,040 |
| Docker Hub | 12 月 11 日采集 | 7 镜像累计 18,154,420 次拉取；Silo=minio+silo 合计 15,390,720，mc 单列 |
| GA 日/月 | 完整日到 12 月 10 日 | 11 月完整月活 298,879；12 月截至 10 日为 70,839，保持部分月，跨站未去重 |
| GA 年度 | 12 月 11 日直接重查，截止 12 月 10 日 | 年内 908,591，去年同期 77,366；固定站点组 302,001 对 50,589；不累加月活为年活 |
| Cloudflare | UTC 完整核心日到 12 月 10 日 | 11 日部分日；只读账号 core/overview，历史缺口独立保留 |
| CDN | 两区域完整到 12 月 9 日 | 10 日各有 00—20 时共 21 小时日志；11 月已补齐为完整月，12 月保持部分覆盖 |
| Nginx | 12 月 11 日采集 | 当前日/月为部分值；原有 16 条解析错误保留并排除于汇总 |
| 行业 | 12 月 11 日重新检查 | 63 公司、14 已核实、164 历史、108 候选；4 个来源失败及公告日期冲突继续显示 |

年度 GA 首次在第 15 个绑定遇到 Google HTTP 502，旧缓存保留。将 502/504 纳入现有
最多四次的只读暂时性错误重试后，重新查询全部 26 个绑定及去年同期成功，才替换年度缓存。
原日/月数据表、权限、定时任务和查询窗口保持原流程。

完整月摘要和环比继续使用 11 月。12 月按来源显示实际截至日、虚线/空心点和部分月份标签，
不作为完整月同比/环比。Star 总览仍在“开源社区 → GitHub 仓库与 Stars”；独立 HTML
采用整数刻度和加高的个人/组织堆叠图，五年版将 Cloudflare 当前部分月单列。
GA 与 Cloudflare 早期历史缺口留空，不补零。

固定数据归档：<https://github.com/pgsty/pgsty.com/releases/tag/report-20261211T130254Z-4888b38b>。
manifest SHA-256：`aadf2e32200df3875bbec0c039ebe663f32f4064ca5887a3ca5020c5c2e0cd81`。
本轮本地构建使用生产固定主题 OINK 1.7.0、Hugo 0.172.0、Go 1.27.5，未带入原工作区
尚未发布的主题提交。来源核对、测试、构建、部署及实际公网验收分别记录在
`~/.local/share/repoort/verification/refresh-20261211/` 和 Repoort `docs/ACCEPTANCE.md`。

## 2026-12-01 数据更新记录

本轮执行 `./report update all` 重新拉取七类来源，并以 `./report update ga-yearly`
重新查询全部 26 个公开绑定的年度与去年同期数据。固定公开快照为
`20261201T093018Z-9c19ee4d`，生成于 2026-12-01 17:36:08 UTC+8；19 份当前报告
共用 34 个公开聚合分片，共 40,104,896 bytes。官网与独立年度 HTML 使用同一冻结输入。

| 来源 | 本轮可用范围 | 口径与限制 |
|---|---|---|
| GitHub | 12 月 1 日重新采集 | PGSTY 168 仓库、12,711 Stars；Vonng 119 仓库、26,909 Stars；合计 39,620；发行资产累计下载 464,252 |
| Docker Hub | 12 月 1 日重新采集 | 7 镜像累计 14,468,526 次拉取；Silo=minio+silo 合计 12,195,050，mc 单列 |
| GA 日/月 | 完整日到 11 月 30 日 | 11 月完整月活合计 298,879，10 月为 202,741；环比 +47.4%；跨站未去重。12 月暂无完整日数据，不补零 |
| GA 年度 | 12 月 1 日直接重查，截止 11 月 30 日 | 年内活跃用户合计 838,882，去年同期 72,420；固定站点组为 288,670 对 48,021；不累加月 UV |
| Cloudflare | UTC 完整核心日到 11 月 30 日 | 12 月 1 日为部分日；只查询账号 core/overview，历史 overview 缺口保留 |
| CDN | 两区域完整到 11 月 29 日 | 11 月 30 日各区域仅有 00—17 时共 18 小时日志；11 月仍标部分覆盖，实际观测末日为 30 日 |
| Nginx | 12 月 1 日重新拉取增量 | 当前日和当前月为部分值；原有 16 条解析错误保留并排除于流量汇总 |
| 行业 | 12 月 1 日重新检查 | 63 公司；14 已核实、164 历史、108 候选事件；4 个来源获取失败及公告日期冲突继续显示 |

跨月后按来源分别判定完整性：GA 摘要切换到完整的 11 月，CDN 11 月仍不作完整月比较；
12 月有观测值的图表保留虚线、空心点及实际截止日期。GitHub Star 总览仍位于
“开源社区 → GitHub 仓库与 Stars”，显示个人、组织和合计，不新增独立个人导航。
相较 11 月 28 日，PGSTY 新纳入 `ext.pgsty.com`（0 Stars），同批仓库增加 62 Stars。

年度查询前两次遇到读取超时，保留旧缓存；将只读请求超时设为 90 秒并增加有限次数的
暂时性错误重试后，第三轮全部完成，才替换年度缓存。没有新增采集任务或修改 GA 源表。
独立年度汇报由 Repoort 的 `python3 -m repoort.annual` 生成，包含内嵌 CSS、SVG 和
摘要数据，可离线阅读和打印；明确为 2026 年内阶段汇报，累计 Stars/下载不称为全年新增。

固定公开归档：
<https://github.com/pgsty/pgsty.com/releases/tag/report-20261201T093018Z-9c19ee4d>。
manifest SHA-256：`79a99fdc6b565ce6408ec4f9ba4038fc7a91e6f2ed89e72a39842e7fff706dff`。
公网浏览器检查发现深色模式的 Star 合计线和说明文字对比度不足，随后将个人/组织
总览中的组织与合计配色、说明文字接入现有主题变量；未改变已归档的数据或 partial 语义。
本地使用 OINK 1.7.0、Hugo 0.170.1、Go 1.27.4；120 项 Python 测试、92 项来源检查、
13 项账本与范围对账及官网固定主题检查通过。发布与公网验证结果以外置
`~/.local/share/repoort/verification/refresh-20261201/` 最终收据和 Repoort
`docs/ACCEPTANCE.md` 为准。

## 2026-11-28 数据更新记录

本轮实际执行 `./report update all` 重新拉取七类来源，再以
`./report update ga-yearly` 直接重查年度 GA 和去年同期。固定公开快照为
`20261128T140851Z-c40667b1`，生成于 2026-11-28 22:10:09 UTC+8；
19 份当前报告共用 33 个公开聚合分片，共 36,550,758 bytes。导出与发布读取冻结文件。

| 来源 | 本轮可用范围 | 口径与限制 |
|---|---|---|
| GitHub | 11 月 28 日重新采集 | PGSTY 167 个公开仓库、12,649 Stars；Vonng 119 个公开仓库、26,900 Stars；合计 39,549；发行资产累计下载 452,271 |
| Docker Hub | 11 月 28 日重新采集 | 7 镜像累计 13,821,950 次拉取；Silo=minio+silo，合计 11,638,912；mc 独立 |
| GA 日/月 | 完整日到 11 月 27 日 | 26 公开绑定；10 月完整月活合计 202,741；11 月截至 27 日合计 280,569，标记部分月，跨站未去重 |
| GA 年度 | 11 月 28 日直接重查，截止 11 月 27 日 | 年内活跃用户合计 820,884；去年同一截止日期窗口为 70,772；不累加月 UV 作为年 UV |
| Cloudflare | UTC 完整核心日到 11 月 27 日 | 28 日为部分日；两次账号级 core/overview 查询，保留各自覆盖与历史缺口 |
| CDN | 两区域完整到 11 月 26 日 | 27 日每区域观测到 23 小时日志，保持部分日；当前月同时保留实际观测起止与未确认覆盖 |
| Nginx | 11 月 28 日重新拉取增量 | 当前日为部分日；原有 16 条解析错误仍保留并排除于流量汇总，来源状态为 partial |
| 行业 | 11 月 28 日重新检查 | 63 公司；14 已核实、164 历史、108 候选事件；4 个来源抓取失败及公告日期冲突继续保留 |

相较 11 月 22 日发布，PGSTY 新纳入 91 个公开仓库，它们当前 Stars 均为 0；同一批仓库
净增 107 Stars。范围扩张与同仓库净变化分别对账。个人、组织和合计三条走势仍位于
“开源社区 → GitHub 仓库与 Stars”内的 GitHub Star 总览，共同历史起点为 2018-01。

11 月未结束，图表继续使用虚线、空心点和实际截止日期；整月摘要与环比采用最近完整的
10 月，年度同比对齐去年相同截止窗口。没有新增采集任务或启用停采的 Cloudflare 明细。

固定公开归档：
<https://github.com/pgsty/pgsty.com/releases/tag/report-20261128T140851Z-c40667b1>。
manifest SHA-256：`1a143f379ee957b213877f2b5f426f150fa9fc74caa9a876f5e4d10dfcb3bf73`。
发布工作树先快进到官网已合入的 OINK 1.7.0；本地验收使用 Hugo 0.170.1、Go 1.27.4。
90 项来源/口径核对、113 项 Python 测试及前端完整性检查通过。构建、部署及公网验收
结果以 `~/.local/share/repoort/verification/refresh-20261128/` 最终收据与 Repoort
`docs/ACCEPTANCE.md` 为准。

## 2026-11-22 数据更新记录

本次公开快照为 `20261122T134404Z-1b7f450b`，生成于 2026-11-22 21:45 UTC+8；
19 份当前报告共用 33 个公开聚合分片，共 34,563,994 bytes。数据包在导出前冻结，
后续例行采集不会改变本次待发布内容。

| 来源 | 本轮可用范围 | 口径与限制 |
|---|---|---|
| GitHub | 11 月 22 日采集 | PGSTY 76 个公开仓库、12,542 Stars；Vonng 119 个公开仓库、26,880 Stars；合计 39,422 |
| Docker Hub | 11 月 22 日采集 | 7 镜像累计 12,156,914 次拉取；Silo=minio+silo，合计 10,221,860；mc 独立 |
| GA 日/月 | 完整日到 11 月 21 日 | 26 公开绑定；10 月完整月活合计 202,741；11 月截至 21 日为 245,862，明确标记部分月，跨站未去重 |
| GA 年度 | 11 月 22 日直接重查，截止 11 月 21 日 | 年内活跃用户合计 787,327；去年同一截止窗口为 67,121；使用直接年度查询，替换此前截至 11 月 6 日的缓存 |
| Cloudflare | UTC 完整核心日到 11 月 21 日 | 22 日为部分日；core/overview 分别保留覆盖范围和历史缺口 |
| CDN | 两区域完整到 11 月 20 日 | 21 日各区域观测到 21 个小时，保留部分日；11 月保留实际观测起止与未确认覆盖 |
| Nginx | 11 月 22 日采集 | 当前日为部分日；原采集器保留的 16 条解析错误不进入流量指标，来源状态保持 partial |
| 行业 | 11 月 22 日重新检查 | 63 公司；14 已核实、164 历史、108 候选事件；4 个来源抓取失败及公告日期冲突仍可见 |

本轮使用当日例行采集已完成的 GitHub、Docker 和访问来源，另外刷新年度 GA 与行业来源。
没有新增定时任务，Cloudflare 分钟与细分画像保持停采。

所有当前未满月图表继续用虚线、空心点和 partial 说明展示；整月摘要与环比选择最近完整的
10 月。年度同比对齐去年相同截止日期。GitHub Star 总览保留在“开源社区 → GitHub 仓库与
Stars”页面内，显示个人、组织和合计三条走势，从双方共同历史的 2018-01 开始；
2026-11 三条末段均为部分月份。

固定公开归档：
<https://github.com/pgsty/pgsty.com/releases/tag/report-20261122T134404Z-1b7f450b>。
manifest SHA-256：`2617eff06849da8d6652b35536d10f754b619bf9aa6ca373e168feff640259a8`。
使用 OINK 1.5.1、Hugo Extended 0.168.0、Go 1.27.3 验收；来源对账、构建、发布与公网
复核收据保存在 `~/.local/share/repoort/verification/refresh-20261122/`，实际部署结果以
该目录的最终收据及 Repoort `docs/ACCEPTANCE.md` 为准。

## 2026-10-26 全量清点记录

公开快照 `20261026T061354Z-94730a1e`，19 份当前报告共用 7 类来源。
本轮调用各来源原有采集器并入库，没有新增定时任务或重新启用已停采的 Cloudflare 画像。

| 来源 | 本轮可用范围 | 口径与限制 |
|---|---|---|
| GitHub | 10 月 26 日采集时刻 | 62 个公开仓库、Star 历史、版本/资产下载及同行比较；组织 11,830 Stars |
| Docker Hub | 10 月 26 日采集时刻 | 7 镜像累计 5,743,210；Silo=minio+silo，共 4,798,842；mc 独立 |
| GA | 完整日到 10 月 25 日 | 26 公开绑定；直接日/月/年与去年同期查询；年内活跃访客合计465,408，跨站未去重 |
| Cloudflare | UTC 完整核心日到 10 月 25 日 | 26 日部分值；core/overview独立；58天历史overview缺口保留 |
| CDN | 两区域完整到 10 月 24 日 | 25日每区域15个小时对象已入库，26日对象尚未产出；保留部分日 |
| Nginx | 10 月 26 日采集时刻 | 原日志字节增量，当前日部分值，解析错误0 |
| 行业 | 10 月 26 日检查 | 63公司；14已核实、164历史、106候选；官方站点403及公告日期冲突保留 |

逐来源指标族、表、覆盖范围、报告依赖与完整对账证据在本机
`~/.local/share/repoort/verification/refresh-20261026/`。历史档案保留原观察日期，不能称为今日数据。
下一次更新仍按下方完整流程重新采集、归档、构建、推送和公网验收，不复用本表的静态数字。

英文 `/report/`，中文 `/zh/report/`；通过公司菜单进入。两页共用一份公开静态快照，
语言入口保留报告和筛选。采集、指标口径与报告代码由 `~/pgsty/repoort` 维护。

用户要求修改时先完成本地构建、导出、双语预览和验收；只有明确要求“正式发布”时，
才创建新的固定公开数据归档、更新 `data/report_publication.json`、推送并部署。
正式发布必须更新 PGSTY 报告源码与数据包，不能只更新本地 HTML 或只推前端沿用旧快照。

GA 默认“全部”，相加全部公开站点 / Property 的同日 / 同月指标；整月活跃用户只相加
各站直接整月查询值，注明跨站未去重。保留单站下钻；平均会话时长按会话数加权，缺口不补零。

年度受众使用直接 GA year 查询，不相加月活；完整年同比比较全年，当前年同比另取去年
同一截至日期窗口。发布前执行 `./report update ga-yearly` 刷新年度数据及独立采集日期。
导航入口为“关于公司 → 数据报告”，英文为“Company → Data Reports”。

增长摘要与来源数据同包发布。Silo 项目拉取合计 `pgsty/minio + pgsty/silo`，保留成员值，
`mc` 单列；项目合计不能再次与成员仓库相加。首屏、项目筛选、镜像明细和 CSV 使用同一口径。
固定站点组同比采用相同绑定与相同截止日期；季度分发只比较三个完整月。

来源更新保留真实覆盖：Cloudflare 当前 UTC 日、CDN 尚未到齐的小时和 GA 当前月标记为
partial；历史保留期缺口不补零。行业抓取失败与公告日期冲突单独保留，不因页面发布清除。

完整更新、归档、部署、验收与回退步骤保存在
[Repoort 官网发布 SOP](/Users/vonng/pgsty/repoort/docs/PUBLISH_PGSTY.md)。

## 本仓库维护范围

- 双语正文：`content/report.md`、`content/report.zh.md`，同一 `translationKey: report`。
- 页面：`layouts/_default/report.html`；沿用官网 head-meta、导航、搜索、主题与页脚。
- 数据发布：`layouts/_partials/report/manifest.html`，按 `data/report_publication.json`
  下载固定公开 Release，校验 SHA-256 后发布到同源 `/report/manifest.json` 与 `/report/data/`。
- 前端源码副本：`assets/report/`，通过 Repoort 的 `./report export` 更新。
  dashboard.css 导出时限定在 `.repoort-app`，避免影响公司网站其他页面。
- 菜单：`hugo.yaml` 两种语言 `company-report`。原 `/impact/` 页面继续保留自身内容。
- 生成数据：`static/report/` 已忽略，禁止提交；生产指针发布的 JSON 分片也不进入 Git。

## 一次更新

```sh
cd ~/pgsty/repoort
./report daily
./report update ga-yearly
./report check
python3 -m unittest discover -s tests -v
./report export --site ~/pgsty/pgsty.com
cd ~/pgsty/pgsty.com
HUGO_REPOORT_USE_LOCAL=1 GOWORK=off make c
HUGO_REPOORT_USE_LOCAL=1 GOWORK=off make s PORT=1317
```

在发布工作区执行 `./report export --site "$SITE_RELEASE"`、
`./report release --site "$SITE_RELEASE" --repo pgsty/pgsty.com`，然后普通
`GOWORK=off make c` 会从远程归档重新校验数据。明确审查和提交报告相关源文件与指针，
正常推送 main，等待既有 Cloudflare Pages / GitHub Pages 构建成功，再验收两个公网入口。

只构建用 `./report build all`；不因发布重新创建 GA/CDN 定时采集。日常本地更新不会自动
改变公网快照。每个来源日期与 partial / stale 独立展示，页面生成日期不能代替来源日期。

回退以新提交恢复上一发布指针，正常部署和验收，保留所有固定数据归档。
公司网站有其他未发布修改时，用独立 codex 分支和 Git worktree 隔离本次交付，
不得 reset、stash 或整树覆盖原工作区。

本机若使用现有 HTTPS_PROXY，远程归档构建需加 `HUGO_SECURITY_HTTP_PROXYFROMENVIRONMENT=true`，
例如 `HUGO_SECURITY_HTTP_PROXYFROMENVIRONMENT=true GOWORK=off make c`。这是本机出网设置，
不加入官网生产配置；Cloudflare/GitHub 构建直接访问固定公开附件。
代理较慢、下载分片出现 `Client.Timeout` 时，可在同一条本地构建命令中加 `HUGO_TIMEOUT=5m`。构建仍按发布清单逐个核对分片的 SHA-256。

## 2026-10-27 数据更新

本次快照为 `20261027T130149Z-0fa1d5a5`，生成于 2026-10-27 21:03 UTC+8。
七类来源已重新获取、入库，并重新直接查询年度 GA 和去年同期；未新增定时任务。
GitHub 11,887 Stars、300,574 次资产下载；Docker Hub 6,011,812 次拉取，
其中 Silo=minio 2,774,772+silo 2,251,095，共 5,025,867，mc 单列。
GA 年内活跃用户合计 473,193、去年同期 54,544，均截至 10 月 26 日，跨站未去重。
GA/Cloudflare 完整日截至 10 月 26 日；CDN 完整至 25 日，26 日两区域各 21 个小时对象，
保持部分覆盖；Cloudflare/Nginx 的 27 日与当前月也保持 partial。58 个历史 overview 缺口、
行业 HTTP 403 和公告日期冲突继续保留。
数据归档：<https://github.com/pgsty/pgsty.com/releases/tag/report-20261027T130149Z-0fa1d5a5>。
来源与数据库 137 项对账、103 项 Python 测试、前端完整性测试和 38 个双语构建视图已通过。
更新、归档、部署和公网验收收据位于 `~/.local/share/repoort/verification/refresh-20261027/`。

## 2026-10-28 数据更新

本次快照为 `20261028T044440Z-2915e70f`，生成于 2026-10-28 12:45 UTC+8。
七类来源已重新获取并入库，年度 GA 重新直接查询到 10 月 27 日；未新增定时任务。
GitHub 11,912 Stars、307,040 次资产下载；Docker Hub 6,156,883 次拉取，
其中 Silo=minio 2,840,892+silo 2,307,263，共 5,148,155，mc 单列 932,376。
GA 年内活跃用户合计 480,369、去年同期 54,957，均截至 10 月 27 日，跨站未去重。
Cloudflare 完整日截至 10 月 27 日，28 日为 partial；CDN 完整至 26 日，27 日两区域各 13 个小时对象，
保持部分覆盖；Nginx 更新至 28 日 partial，解析错误为 0。58 个历史 overview 缺口、行业 HTTP 403
和公告日期冲突继续保留。
数据归档：<https://github.com/pgsty/pgsty.com/releases/tag/report-20261028T044440Z-2915e70f>。
来源与数据库 170 项对账、103 项 Python 测试和 38 个双语构建视图已通过。
更新、归档、部署和公网验收收据位于 `~/.local/share/repoort/verification/refresh-20261028/`。

## 2026-11-07 数据更新

本次公开快照为 `20261107T123740Z-fb622cfc`，生成于 2026-11-07 20:38 UTC+8；19 份当前报告共用同一公开包。
七类来源按当天实际观测刷新；复用 20:00 GA 与 20:30 CDNStat 原有结果，
年度 GA 另行直接查询到 11 月 6 日，并与 2025 年 11 月 6 日做同期比较。

- GitHub：75 个公开仓库、12,215 Stars、353,124 次版本资产下载，完整 Star 历史与比较样本对账通过。
- Docker Hub：7 个公开镜像累计 8,462,187 次拉取；Silo=minio+silo，为 7,072,472，mc 独立。
- GA：10 月整月活跃用户合计 202,741；2026 年内合计 648,119，去年同期 60,137，跨站未去重。
- Cloudflare：完整 UTC 日到 11 月 6 日，7 日为 partial；只更新账号日 core/overview，历史 overview 缺口保留。
- CDN：两区域完整到 11 月 5 日；6 日每区域已到 21 个小时对象，保持 partial。
- Nginx：更新至 11 月 7 日，当前日 partial，原采集器解析错误为 0。
- 行业：63 公司、14 已核实事件、164 历史事件、106 候选；Couchbase 官网获取失败与 LibreChat 公告日期冲突继续显示。

修复 GA 跨月时丢失空查询完成证据的问题：同一公开绑定保存历史成功窗口，
9 月 60,363 UV 与 10 月 202,741 UV 均保持完整月，10 月环比恢复；11 月仍为 partial。
没有修改任何原始观测值，绑定变更不继承旧证明，新增三个语义回归测试。

112 项 Python 测试、前端完整性测试、136 项来源/数据库核对及 38 个双语构建视图通过。
构建使用生产基线 OINK 1.3.0、Hugo Extended 0.166.0、Go 1.27.0；未发布本机尚未合入的主题升级。
本次未预先保存 CDN/Nginx 逐小时/字节增量账本，未声称完成这些增量逐行检查；
已核对账本总量、日/月汇总、源表、快照 hash 和 Nginx 解析错误。

公开数据归档：<https://github.com/pgsty/pgsty.com/releases/tag/report-20261107T123740Z-fb622cfc>。
更新、归档、部署和公网验收分别存于 `~/.local/share/repoort/verification/refresh-20261107/`。

## 2026-11-13 数据更新

本次公开快照为 `20261113T141439Z-2fb879ed`，生成于 2026-11-13 22:15 UTC+8；19 份当前报告共用同一公开包。
GitHub、Docker Hub 与行业来源按 11 月 13 日重新采集；GA、Cloudflare、CDN 与 Nginx 使用截至当天已成功写入的最新来源数据，未新增定时任务。

- GitHub：76 个公开仓库、12,374 Stars、941 Forks、382,126 次版本资产下载。
- Docker Hub：7 个公开镜像累计 9,968,333 次拉取；Silo=`minio+silo`，共 8,338,854，`mc` 单列。
- GA：26 个公开绑定；10 月整月活跃用户 202,741，11 月截至 11 月 12 日的当前值为 149,530，但仍是未完成月；2026 年累计 648,119、去年同期 60,137，年度缓存截至 11 月 6 日。
- Cloudflare：完整 UTC 日到 11 月 12 日，13 日为 partial；只保留账号日 core/overview，历史 overview 缺口继续保留。
- CDN：两区域完整到 11 月 11 日；12 日仍是每区域 21 个小时对象，11 月月度记录保留 `observed_end` 和 partial。
- Nginx：完整到 11 月 12 日，13 日为 partial，原采集器解析错误为 0。
- 行业：63 公司、14 已核实事件、164 历史事件、108 候选；原有官方站点获取失败与公告日期冲突继续显示。

年度 GA 直接查询在本轮遇到 Analytics Data API 读取超时，旧年度缓存安全保留并在页面带有独立的 `as_of` / `captured_at`，没有把旧年度值伪装成 11 月 13 日新数据。月度 GA 仍按直接整月查询值相加，跨站不去重。

未完成月份的图表现在对涉及 partial 行的连线使用橙色虚线，并使用空心点；完整区间的面积填充不延伸进 partial 区间。图例、悬停提示、表格标记和 `observed_end` 同时说明覆盖状态；摘要指标优先显示最近完整月，避免把 11 月尚未结束的活跃用户误读为整月下跌。11 月及其他未完整月份不参与完整月同比/环比比较。

66 项来源/数据库核对、112 项 Python 测试、前端完整性测试和生产基线构建通过后再执行公网验收。数据归档为 <https://github.com/pgsty/pgsty.com/releases/tag/report-20261113T141439Z-2fb879ed>；更新、归档、部署和验收证据位于 `~/.local/share/repoort/verification/refresh-20261113/`。

## 2026-11-14：增加 Vonng 个人 GitHub Stars 报告

本轮在同一份公开数据包中增加独立报告 `github-vonng`，入口为
`/report/#report=github-vonng` 和 `/zh/report/#report=github-vonng`。数据来自 GitHub
公开 API，范围是用户 Vonng 名下的 119 个公开仓库，包含 fork 并在仓库表中标记；不发布
Star 用户身份、权限、私有仓库或个人资料字段。采集快照截至 2026-11-14：26,838 Stars、
5,222 Forks，其中 49 个仓库当前有 Star；保留的 Star 月度历史从 2015-05 到 2026-11。

2026-11 月尚未结束，个人报告中的当前月使用橙色虚线和空心点，并在图例、说明和当前月
标记中明确为 partial；月度总量是当前仍保留仓库的 Star 累计，不跨仓库去重，也不解释为
历史日期的实时净计数。报告共 20 份、32 个数据分片，固定公开归档为
<https://github.com/pgsty/pgsty.com/releases/tag/report-20261114T012654Z-ba45a6df>，manifest
SHA-256 为 `23fce6a9462fa058ccc276575dc60d6d066ea5ed0432c7d3360e7fa2cd356ef4`。

本地 `./report check`、113 项 Python 测试、前端完整性测试以及 OINK 1.5.1 / Hugo Extended
0.168.0 / Go 1.27.3 生产基线构建通过。官网提交 `c67387b` 已推送 `main`；GitHub Actions
run `43542494391` 的 build/deploy 与 Cloudflare Pages check-run `35b4d61f-d6c6-4cff-8fcd-58a8169d0ef5`
均为 success。普通 HTTPS 已核对中英文页面、manifest、32 个分片、SRI 和数据重建；实际生产
客户端 40 个双语视图通过，个人报告的当前数值、partial 图例、虚线和空心点均已检查。证据目录
为 `~/.local/share/repoort/verification/refresh-github-vonng-20261114/`。

## 2026-11-14：将个人 Stars 合并到 GitHub Star 总览

上一版单独的 Vonng 个人报告不符合页面组织方式，本次以新快照替换为 GitHub 页面内的
`GitHub Star 总览`。左侧只保留“开源社区 → GitHub 仓库与 Stars”；该页面向下展示个人仓库、
PGSTY 组织和两者合计三条月度走势，并在图例和当前值中分别标明三者。

公开数据目录恢复为 19 份当前报告，固定归档为
<https://github.com/pgsty/pgsty.com/releases/tag/report-20261114T032639Z-45dceb15>；32 个分片
共 33,331,884 bytes，manifest SHA-256 为
`8b491fa738b0c7d60ae999832272aaa6dce27a18baedefb21745b928db20eb75`。三条线从两边都有历史的
2018-01 开始，2026-11 当前值分别为 26,838、12,378 和 39,216；当前月仍为 partial，三条
连线均使用橙色虚线和空心点。图表不把组织早期没有观测的月份补成 0。
