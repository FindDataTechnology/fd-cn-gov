# Changelog

All notable changes to `fd-cn-gov` are documented here.

## 0.1.4 — 2026-12-01

Patch release catching PyPI up with the code since `v0.1.3` (2026-08-04).

### Added
- gov.cn 政策文件库采集器：用权威整理源替代逐部委抓通知公告。
- 增量公文详情抓取与落盘（不改既有 11 源）。
- `Dockerfile` + `image.yml`：可在集群跑全量/增量采集。
- `catalog`：taxonomy 分类概念。
- datasource-provider-contract：`provider run()` 真派发，`CATALOG` 由 `MANIFEST` 派生。

### Fixed
- 公文详情：PDF/二进制正文拒收，不再把二进制当正文写入。
- `issuer_raw` 透传（归一前的原始机关名留档）。
- `gov_cn_library` 自包含 `looks_binary`/`LocalSink`（不依赖在途改动）。
- `Dockerfile`：装 `git`（`pip` 走 `git+https` 装 `fd-text-core` 需要）；`pip` 合并为单条 `RUN`。
- `scrapling` 钉 `>=0.4,<0.5`（0.5 移除 `AsyncDynamicSession`）。

### CI / chores
- image test 装 `fd-text-core`；push 自动出片。
- `.gitignore` 加固；README 指向 `FindDataTechnology/fd-cn-gov`；补线横幅。
