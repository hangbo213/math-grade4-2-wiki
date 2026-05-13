# Wiki Log

> 知识库操作日志。仅追加，不修改。
> 格式：`## [YYYY-MM-DD] action | subject`
> Actions: ingest, update, query, lint, create, archive, delete
> 当超过 500 条时轮替：重命名为 log-YYYY.md，开始新日志。

## [2026-05-13] create | Wiki initialized
- Domain: 北师大版小学数学四年级下册
- Structure created with SCHEMA.md, index.md, log.md

## [2026-05-13] ingest | 义务教育教科书·数学四年级下册.pdf
- Source: 本地PDF（北师大版，117页，扫描版）
- Saved to: raw/papers/beishida-ban-si-nianji-xia-ce.pdf
- Created 16 concept pages covering all 8 teaching units:
  - 小数意义、读写、比较、性质、加减法（5 pages）
  - 三角形特性、分类、内角和、四边形分类（4 pages）
  - 小数乘法、整理与复习、观察物体、方程、数学好玩、数据统计、总复习（7 pages）
- Updated SCHEMA.md with actual textbook structure
- Updated index.md with all 16 pages
