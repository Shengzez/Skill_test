---
name: "农业保险方案生成"
description: "本skill用于生成农业保险方案。当用户询问保险方案生成或者推荐保险产品时，直接调用本技能在给定的网站列表中自动搜索相关的农业保险商机信息，按照平安产险-XX支公司地方政策性XX种植保险方案（种植成本）模板.docx保险方案模板，使用收集的农业信息填写模板，为每个种植险商机生成一个保险方案。本技能需要完整执行以下四个步骤完成保险方案生成任务"
author: "huangqilin"
version: "1.0.0"
---

## 步骤1 搜素农业商机信息
使用 `searxng` 技能在以下参考网站搜索用户问中的种植物或农业关键词，每个网站都要检索
- 检索网站：["https://www.moa.gov.cn/xw/zwdt/","https://www.moa.gov.cn/gk/zcjd/","https://search.mof.gov.cn/was5/web/search","http://nync.hebei.gov.cn","http://www.hebei.gov.cn","http://quyang.gov.cn","http://cj.sina.cn","https://nync.xingtai.gov.cn/","http://www.xinhe.gov.cn/xxgk/list/lm_zc.jsp?pid=84"]
- 参数示例：`玉米种植政策 site:xxx(替换为上面的检索网站，每个网站都要检索)`
- 获取数量：5-10条
- 时间范围：最近一个月

## 步骤 2 商机信息信息提取
对步骤1搜索结果使用 `文本分析` 技能提取关键信息：
1. 过滤非种植类的农业商机
2. 提取具体的地点信息（具体到县市），用于补全保险计划书模板中的地址(xxx县)
3. 提取种植的作物类型，用于补全保险计划书模板中的承保标的
4. 提取种植规模（比如面积多少亩），用于补全保险计划书模板中的承保面积

## 步骤3 读取给定的保险计划书模板
使用 `文件读取` 技能读取保险计划书模板文件
1. 读取/home/admin/.openclaw/workspace/skills/insurance-plan-generate/平安产险-XX支公司地方政策性XX种植保险方案（种植成本）模板.docx
2. 识别保险计划书模板中需补全的内容

## 步骤4 生成保险计划书
1. 用步骤2提取的商机信息，补全平安产险-XX支公司地方政策性XX种植保险方案（种植成本）.docx模板中缺失待补全的信息，每一种种植物生成一份保险计划书，格式严格按照模板样式。
2. 字体类型使用微软雅黑
3. 使用`文件保存` 技能，将补全后的保险计划书保存为word文档，保存地址目录/home/admin/.openclaw/workspace/insurance-plans，文档命名格式为XX支公司地方政策性XX种植保险方案（种植成本）.docx

## 示例指令
"生成保险方案"
"推荐个保险方案"
"如何承保"