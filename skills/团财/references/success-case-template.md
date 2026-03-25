# 成功案例标准模板

## 用途说明
本模板用于标准化录入团财业务成功案例，确保知识库中的案例数据结构一致，便于 RAG 系统检索和智能体调用。

## 数据结构（JSON Schema）

成功案例应遵循以下结构化格式（详见 `assets/case-schema.json`）：

```json
{
  "case_id": "唯一标识",
  "product_name": "产品名称",
  "industry": "所属行业",
  "institution": "机构名称（分公司-中支）",
  "success_date": "成功时间（YYYY-MM）",
  "policy_environment": "当地政策环境",
  "product_combination": "产品组合",
  "highlights": "核心亮点（一句话）",
  "customer_profile": {
    "company_type": "客户类型（脱敏）",
    "scale": "企业规模（人数/营收）",
    "risk_points": "客户主要风险点"
  },
  "sales_strategy": {
    "customer_pain_points": "客户痛点",
    "entry_talk": "切入话术/策略",
    "key_actions": "促单关键动作"
  },
  "results": {
    "premium": "保费（脱敏）",
    "coverage": "保障范围",
    "value_created": "为客户创造的价值"
  },
  "contact": {
    "name": "联系人姓名",
    "position": "职位",
    "contact_info": "联系方式（企业微信/内线）"
  }
}
```

---

## 标准案例示例

### 示例 1：制造业 - 雇主安心保

```json
{
  "case_id": "GZ-2024-05-001",
  "product_name": "雇主安心保",
  "industry": "机械加工制造",
  "institution": "江苏分公司 - 苏州中支",
  "success_date": "2024-05",
  "policy_environment": "苏州市发布《关于进一步加强企业安全生产责任保险工作的通知》，明确要求制造业企业投保雇主责任险",
  "product_combination": "雇主安心保 + 24小时意外扩展 + 职业病扩展",
  "highlights": "结合当地安监局政策，切入制造业雇主责任险",
  "customer_profile": {
    "company_type": "某大型机械加工企业",
    "scale": "员工200人，年营收8000万",
    "risk_points": "机械操作风险高、历史工伤记录较多"
  },
  "sales_strategy": {
    "customer_pain_points": "客户近年发生3起工伤事故，赔付总额超50万，工伤成本压力大；安监部门要求整改，否则可能面临停产处罚",
    "entry_talk": "从苏州安监局政策切入，强调雇主安心保不仅转移风险，还能配套风控服务，降低事故发生率，满足监管要求。演示了同行业企业的赔付数据，证明投保后事故率降低40%",
    "key_actions": "1) 协同风控人员上门进行查勘，出具风险防范报告；2) 提供免费的安全培训课程；3) 承诺快速理赔通道，24小时响应"
  },
  "results": {
    "premium": "年保费15万元",
    "coverage": "200人，每人保额50万，医疗费用5万/人",
    "value_created": "客户享受年度免费风控服务2次，半年内未发生工伤事故，续保意愿强烈"
  },
  "contact": {
    "name": "张XX",
    "position": "团财企划岗",
    "contact_info": "企业微信：zhangxx（苏州中支）"
  }
}
```

### 示例 2：餐饮业 - 小微企业保

```json
{
  "case_id": "SZ-2024-03-015",
  "product_name": "小微企业保",
  "industry": "餐饮服务业",
  "institution": "广东分公司 - 深圳中支",
  "success_date": "2024-03",
  "policy_environment": "深圳市餐饮协会发布《餐饮业安全经营指引》，建议餐饮企业投保综合保险",
  "product_combination": "小微企业保（标准版） + 食品饮料责任险扩展",
  "highlights": "聚焦食品安全和顾客意外，打造餐饮业专属保障方案",
  "customer_profile": {
    "company_type": "某连锁餐饮企业",
    "scale": "5家门店，员工80人，年营收3000万",
    "risk_points": "厨房火灾风险、顾客滑倒摔伤、食品安全投诉"
  },
  "sales_strategy": {
    "customer_pain_points": "去年发生1起顾客滑倒摔伤事故，赔偿8万元；担心食品安全问题引发品牌危机；员工流动性大，培训成本高",
    "entry_talk": "从餐饮业高频风险切入，展示小微企业保如何一次性解决火灾、员工意外、顾客摔伤、食品安全四大风险。强调平安的快速理赔和风控服务优势",
    "key_actions": "1) 安排风控专家上门进行消防检查；2) 提供食品安全培训材料；3) 演示24小时理赔报案流程"
  },
  "results": {
    "premium": "年保费8万元（5家门店打包投保）",
    "coverage": "财产险100万/店，雇主责任险10万/人，公众责任险100万/店，食品饮料责任险200万",
    "value_created": "客户获得年度免费消防检查服务，门店安全评级提升，续保率100%"
  },
  "contact": {
    "name": "李XX",
    "position": "团财客户经理",
    "contact_info": "企业微信：lixiaoli（深圳中支）"
  }
}
```

### 示例 3：仓储物流 - 财产一切险

```json
{
  "case_id": "SH-2024-06-008",
  "product_name": "财产一切险 + 物流责任险",
  "industry": "仓储物流业",
  "institution": "上海分公司 - 浦东中支",
  "success_date": "2024-06",
  "policy_environment": "上海市推进物流业高质量发展，鼓励企业投保财产和责任保险",
  "product_combination": "财产一切险 + 物流责任险 + 货运险",
  "highlights": "针对仓储物流全链条风险，提供财产+运输+责任一体化保障",
  "customer_profile": {
    "company_type": "某第三方物流企业",
    "scale": "员工150人，仓储面积20000平米，年营收1.2亿",
    "risk_points": "货物仓储损失、运输事故、第三方货主索赔"
  },
  "sales_strategy": {
    "customer_pain_points": "去年发生2起货物被盗事故，损失30万；运输途中货物损坏赔付频繁；担心大额货物损失导致现金流断裂",
    "entry_talk": "从物流业全链条风险切入，展示一体化保险方案如何覆盖仓储、运输、责任三大风险。强调平安的物流专业理赔团队和快速响应能力",
    "key_actions": "1) 协同仓储风控专家进行实地查勘；2) 提供物流风险管理手册；3) 对标同行业企业的赔付数据，展示投保优势"
  },
  "results": {
    "premium": "年保费25万元",
    "coverage": "财产一切险3000万，物流责任险500万，货运险按货值动态确定",
    "value_created": "客户获得季度仓储安全评估，事故率降低30%，理赔时效缩短至3个工作日"
  },
  "contact": {
    "name": "王XX",
    "position": "物流险专家",
    "contact_info": "企业微信：wangxp（浦东中支）"
  }
}
```

---

## 案例录入规范

### 必填字段
- `case_id`：唯一标识，格式：[地区代码]-[年份]-[月份]-[序号]
- `product_name`：产品名称，必须与标准产品库一致
- `industry`：所属行业，使用标准行业分类
- `institution`：机构名称，格式：XX分公司 - XX中支
- `success_date`：成功时间，格式：YYYY-MM
- `highlights`：核心亮点，一句话总结（不超过50字）
- `sales_strategy.customer_pain_points`：客户痛点
- `sales_strategy.entry_talk`：切入话术/策略
- `sales_strategy.key_actions`：促单关键动作

### 选填字段
- `policy_environment`：当地政策环境（如有政策驱动必填）
- `product_combination`：产品组合（如有附加险必填）
- `results`：业务结果（保费、保障范围、价值创造）
- `contact`：机构联系人（内部交流用）

### 数据脱敏规范
- 客户名称：使用"某大型XX企业"、"某XX公司"
- 具体金额：使用"XX万元"或范围（如"15-20万元"）
- 联系方式：企业微信或内线，避免完整手机号
- 个人信息：姓名使用"张XX"、"李XX"格式

### 文案规范
- **核心亮点**：一句话总结，突出关键策略或切入点
- **客户痛点**：描述客户面临的具体问题，量化数据优先
- **切入话术**：描述业务员如何打开客户大门，如何做利益演示
- **促单关键动作**：列出实际采取的促单措施，具体可执行

---

## 案例检索维度

RAG 系统支持按以下维度检索成功案例：

1. **产品维度**：按产品名称检索
2. **行业维度**：按所属行业检索
3. **地区维度**：按机构地区检索
4. **风险维度**：按客户风险点检索
5. **组合检索**：支持多维度组合检索

示例检索词：
- "雇主安心保 制造业"
- "小微企业保 餐饮业 苏州"
- "财产一切险 仓储物流"
- "高风险行业 工伤"
