# shopping-core

中国大陆电商环境下的**商品研究、选型、比价与购买决策** Claude Skill。

它不是「生成商品榜单」，而是把任务当作一次真实的购买决策：结合购物搜索与外部检索能力，核实关键事实，把规格、价格、渠道与风险差异转换成用户场景下的实际取舍，并收敛到一个主推荐。

## 安装

### Claude Code

克隆仓库到 skills 目录：

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/Zephyr333/shopping-core.git ~/.claude/skills/shopping-core
```

在会话中输入 `/shopping-core`（或让 Claude 自动匹配）即可使用。

### Claude Desktop

1. 克隆或下载本仓库；
2. 将整个目录放入应用数据目录的 skills 目录，例如 `~/Library/Application Support/Claude/skills/shopping-core`（macOS）；
3. 重启 Claude Desktop。

### 其他支持 Skill 的 Agent

将 `SKILL.md` 与 `references/` 一起复制到对应平台的 skills 目录，并保持 `shopping-core` 目录名不变（`references` 中的引用路径依赖它）。

## 文件结构

```
shopping-core/
├── SKILL.md                          # 主指令：核心流程与最终检查
└── references/
    ├── decision-framework.md         # 约束、边际价值、总成本与风险判断框架
    └── research-playbook.md          # SKU 对齐、证据核实、跨平台比价、截图分析、来源冲突处理
```

## 说明

- `references` 按需加载：只有遇到对应类型的问题时才读，不要无条件全部加载。
- 平台排序、销量、营销标签和搜索工具自带评分不能直接当作最终推荐依据。
- 购物搜索能力（如淘宝/京东/拼多多/抖音等平台的比价工具）作为可选外部工具接入，本 Skill 本身不包含爬虫或 API。

## 许可

暂未指定许可证，使用前请先联系作者。
