# Wiki Schema

## Domain
小学数学四年级下册知识体系。覆盖人教版/北师大版等主流教材的核心知识点，包括四则运算、运算定律、小数、三角形、统计等。面向教师备课、家长辅导、学生复习。

## Conventions
- 文件名：小写拼音或中文关键词，连字符分隔（如 `xiao-shu-yi-yi.md` 或 `小数意义.md`）
- 每个知识页面以 YAML frontmatter 开头（见下方格式）
- 使用 `[[wikilinks]]` 链接页面之间（每页至少 2 个出站链接）
- 更新页面时务必更新 `updated` 日期
- 新增页面必须加入 `index.md` 对应分类下
- 每个操作追加到 `log.md`
- **来源标注：** 综合 3+ 来源的页面，在段落末尾用 `^[raw/articles/source-file.md]` 标注来源

## Frontmatter
```yaml
---
title: 页面标题
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | query | summary
tags: [来自下方分类法]
sources: [raw/articles/source-name.md]
# 可选质量信号：
confidence: high | medium | low
contested: true
contradictions: [other-page-slug]
---
```

### raw/ Frontmatter
```yaml
---
source_url: https://example.com
ingested: YYYY-MM-DD
sha256: <hex digest>
---
```

## Tag Taxonomy
- 运算：`四则运算`, `运算定律`, `交换律`, `结合律`, `分配律`
- 小数：`小数意义`, `小数性质`, `小数比较`, `小数加减法`, `单位换算`
- 几何：`三角形`, `三角形分类`, `三角形特性`, `图形运动`, `轴对称`, `平移`
- 统计：`平均数`, `条形统计图`, `复式统计图`, `数据分析`
- 应用题：`鸡兔同笼`, `行程问题`, `植树问题`, `最优化`
- 教学：`教学目标`, `易错点`, `练习题`, `教学方法`
- 元标签：`比较`, `时间线`, `争议`, `预测`, `综合`

规则：页面上每个标签必须出现在分类法中。新增标签先加到这里再使用。

## Page Thresholds
- **创建页面**：知识点在 2+ 来源中出现，或是某一来源的核心内容
- **更新现有页面**：来源提及已有内容时追加
- **不创建页面**：边缘提及、次要细节、超出领域的内容
- **拆分页面**：超过 ~200 行时拆分为子主题并交叉链接
- **归档页面**：内容完全被替代时移入 `_archive/`，从 index 移除

## Entity Pages（概念/知识点页面）
每个核心知识点一页，包括：
- 定义 / 是什么
- 核心公式和规则
- 典型例题
- 易错点
- 与相关知识的链接（[[wikilinks]]）
- 来源引用

## Concept Pages（方法/策略页面）
每个解题方法或教学策略一页，包括：
- 方法说明
- 适用场景
- 步骤拆解
- 相关概念（[[wikilinks]]）

## Comparison Pages
对比分析，包括：
- 对比对象和原因
- 对比维度（表格形式）
- 总结
- 来源

## 教学单元结构
按教材章节组织：
1. **四则运算** — 混合运算顺序
2. **运算定律** — 交换律、结合律、分配律
3. **小数的意义和性质** — 小数读写、数位、性质
4. **小数的加法和减法** — 小数点对齐
5. **三角形** — 特性、分类、内角和
6. **图形的运动（二）** — 轴对称、平移
7. **平均数与条形统计图** — 复式条形统计图
8. **数学广角** — 鸡兔同笼问题

## Update Policy
当新信息与已有内容冲突时：
1. 检查日期 — 较新来源通常覆盖旧来源
2. 真正矛盾时，标注两种观点并注明日期和来源
3. 在 frontmatter 标记：`contradictions: [page-name]`
4. 在 lint 报告中标记供用户审查
