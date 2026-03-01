---
name: feasibility-report
description: Generate and review product feasibility analysis reports for SEO tool sites. Use when PM submits a feasibility report for review, when starting a new product opportunity analysis, or when asked to evaluate whether a product idea is worth building. Triggers on "可行性分析", "feasibility report", "feasibility analysis", "产品评审", "opportunity assessment".
---

# Feasibility Report Skill

Generate, review, and score product feasibility analysis reports following the team's 15-chapter standard.

## When to Use

- PM submits a feasibility report → use `references/review-checklist.md` to score it
- Starting a new product analysis → use `references/template.md` as the structure
- Need a scoring rubric → use `references/scoring.md`
- Need an example of a good report → use `references/cdh-example.md`

## Report Structure (15 chapters)

1. **产品定位** — 30字一句话
2. **目标用户** — 带原话+画像
3. **真实用户声音** — ≥8条+原始链接
4. **替代方案分析** — 为什么不用现有工具
5. **竞品格局 + SERP分析** — 付费验证+DA+SERP前10
6. **产品方案** — 我们要做什么（核心功能+使用场景+草图）
7. **关键可行性验证** — 按产品特性（法律/合规/AI依赖等）
8. **AI的角色** — 是否必须+正交乘积测试
9. **经济可行性** — 成本/收入模型/盈亏平衡/哥飞公式
10. **技术可行性** — 技术栈/复用度/开发天数/依赖清单
11. **变现方案** — 免费边界+付费定价+MRR目标
12. **GTM策略** — SEO矩阵+冷启动+外链+转化漏斗
13. **风险评估 + Kill标准** — Top风险+7/14/30天退出指标
14. **总体评估** — X/100评分+立项建议
15. **经验教训** — v2+必填

## Workflow

### For PM (writing a report)
1. Read `references/template.md` — follow every chapter
2. Before submitting: self-check against `references/review-checklist.md` — all items must pass
3. Submit to Partner (COO) for review

### For Partner/COO (reviewing a report)
1. Read `references/review-checklist.md`
2. Score each chapter per `references/scoring.md`
3. Total ≥ 70/100 → pass to 江哥; < 70 → return to PM with specific items to fix
4. Record review result at bottom of report

## Key Rules

- **No imagined user quotes** — every quote needs a source URL
- **No unverified keyword data** — must come from Semrush/Ahrefs with screenshots or API proof
- **Economic feasibility is mandatory** — "trust me it'll make money" is not acceptable
- **GTM is mandatory** — "build it and they will come" is not a strategy
- **Kill standards are mandatory** — every report must define when to abandon
