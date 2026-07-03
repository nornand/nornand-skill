# 🧠 Nornand Skill

GenericAgent 技能集合 — 文档审核 SOP

## 📂 技能清单

| 文件名 | 说明 |
|--------|------|
| `doc_review_sop.md` | 通用文档审核SOP，用于部门负责人日常审核各类文档（总结材料、项目方案、业务需求、政策审核报告等） |

## 🚀 使用方式

1. 将对应的 `.md` 文件放入 GenericAgent 的 `memory/` 目录下
2. 重启 GenericAgent 后即可在对话中引用对应 SOP
3. 或直接在对话中让 GA 读取该文件内容

## 📝 添加新技能

```bash
# 克隆仓库
git clone https://github.com/nornand/nornand-skill.git

# 添加新技能文件
cp new_skill.md nornand-skill/
cd nornand-skill
git add .
git commit -m "add: 新技能名称"
git push
```

## 📖 License

MIT
