# 🎓 Gaokao Helper — Claude Code Skill

高考志愿填报智能助手。输入分数、位次、省份和偏好，参考历年录取数据，综合推荐院校与专业。运用冲/稳/保/垫四层策略，生成交互式 HTML 报告。

## 安装

将 `skill.md` 和 `references/` 目录复制到你的 Claude Code skills 目录：

```
.claude/skills/gaokao-helper/
├── skill.md
└── references/
    └── data-sources.md
```

## 触发方式

对话中提到以下关键词即可自动触发：
- "高考志愿" "报志愿" "填志愿" "高考填报" "选大学" "选专业"
- "志愿推荐" "高考分数" "录取分数线" "gaokao"

## 工作流

```
① 信息采集 → ② 数据获取 → ③ 位次换算 → ④ 冲稳保垫分层 → ⑤ 专业推荐 → ⑥ HTML 报告生成
```

## 依赖

- Python >= 3.10
- Playwright (用于 HTML 报告的浏览器验证)

## 免责声明

本工具基于公开数据和算法分析生成推荐，仅供决策参考。最终志愿填报请结合自身情况并咨询专业人士。
