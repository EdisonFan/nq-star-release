# 科创板年报结构化转换 (Release 链路)

单一职责：从巨潮资讯网下载科创板上市公司年报 PDF，GNN 结构化转 Markdown，清洗后打包发 GitHub Release。产物不进 git 历史，网盘上传由沙箱侧低并发从 Release 拉取完成。

## 范围
- 板块：科创板 688/689，共 625 家（巨潮在市全量）
- 年份：2020–2025 六个年份并行，每年份 625 个 `code_year`
- 数据源：巨潮资讯网 `hisAnnouncement/query` + `static.cninfo.com.cn`

## 链路（6 年份并行）
每年份一套独立队列 + 独立 workflow + 独立 `concurrency.group`，可同时运行、互不阻塞：

`queues/<year>.txt` → pick(每轮≤200) → convert matrix(并发5) → collect 打包 → `gh release create r<N>` → 推进 `queues/<year>.txt` → push 触发该年份下一轮

- 并行年份：`convert_2020.yml` ~ `convert_2025.yml`（合计最多 30 并发 job）
- 每年份状态独立：`queues/state_<year>.json`、`queues/failed_<year>.txt`

## 队列格式
每行 `code_year`，如 `300001_2023`。

## 网盘目录
`2026网络资料/上市公司年报/科创板年报/<年份>年报(<次年>年披露)/{md,pdf}`
年份 fid 登记在沙箱侧 `release_to_drive_chinext.py` 的 `YEAR_FIDS`。
