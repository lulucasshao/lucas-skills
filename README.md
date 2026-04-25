# lucas-skills

Lucas Shao 的 Claude Code Skills 集合，包含个人公众号长文写作风格 skill 等内容创作工具。

## 项目简介

这是一个为 [Claude Code](https://claude.ai/code) 设计的技能集合，旨在帮助用户以特定风格进行内容创作。目前主要包含 **lucas-writer**（公众号长文写作）和 **hv-analysis**（横纵分析法深度研究）两大核心技能。

## Skills

### hv-analysis

横纵分析法（Horizontal-Vertical Analysis）深度研究 Skill。由卢卡斯少提出，融合了索绪尔的历时-共时分析、社会科学的纵向-横截面研究设计、商学院案例研究法与竞争战略分析的核心思想。

**触发场景：**
- 横纵分析、深度研究、竞品分析、调研一下
- 帮我分析、做个研究、帮我看看这个东西怎么样
- 丢过来一个产品名、公司名、技术名词说"帮我研究一下"

**不适用场景：**
- 简单的名词解释（"XX是什么"）
- 公众号写作（用 lucas-writer）

### lucas-writer

Lucas Shao 的公众号长文写作 skill。当你需要撰写公众号文章、写稿子、续写文章、根据素材产出长文时使用。

**触发场景：**
- 写文章、写稿子、帮我写、续写、扩写
- 公众号文章、长文、出稿、按我的风格写
- 丢过来 PDF、brief、新闻链接、语音转文字说"帮我写篇文章"

**不适用场景：**
- 短内容（小红书帖子、推特、朋友圈）
- 纯标题摘要生成

#### 安装方法

1. 确保你已安装 [Claude Code](https://claude.ai/code)
2. 将本项目克隆到本地：
   ```bash
   git clone https://github.com/lulucasshao/lucas-skills.git
   ```
3. 在 Claude Code 中使用 `/skill` 命令加载 skill 文件

#### 核心特性

**价值观导向：**
- 永远对世界保持好奇
- 讲人话，像个活人
- 真诚是唯一的捷径
- 有所为有所不为

**五种文章原型：**
1. **调查实验型** - 亲自下场做一件事，然后报道发现
2. **产品体验型** - 拿到产品实际使用，带着读者一起体验
3. **现象解读型** - 观察到一个现象，然后层层深入分析
4. **工具分享型** - 分享实用工具/Prompt，用个人故事包裹
5. **方法论分享型** - 把长期积累的经验系统性地分享出来

**风格内核：**
- 节奏感：像跟朋友聊天，不像写报告
- 私人视角：从真实经历切入
- 文化升维：从具体事件连接更大的文化/哲学参照物
- 亲自下场：不是隔空评论，而是真的去做那件事

#### 四层自检体系

写完文章后会自动进行四层质检：
1. **L1 硬性规则** - 禁用词、禁用标点、套话扫描
2. **L2 风格一致性** - 开头、节奏、口语化检查
3. **L3 内容质量** - 观点支撑、知识输出、文化升维
4. **L4 活人感终审** - 温度感、独特性、姿态、心流

详见 [SKILL.md](lucas-writer/SKILL.md) 完整文档。

## 项目结构

```
lucas-skills/
├── lucas-writer/              # 公众号写作 skill
│   ├── SKILL.md               # 主 skill 文档
│   └── references/            # 参考资料
│       ├── content_methodology.md   # 内容方法论
│       └── style_examples.md        # 风格示例库
├── hv-analysis/               # 横纵分析法深度研究 skill
│   ├── SKILL.md               # 主 skill 文档
│   ├── references/            # 参考资料
│   │   └── schema.json        # 分析框架 schema
│   └── scripts/               # 工具脚本
│       └── md_to_pdf.py       # Markdown 转 PDF
├── LICENSE                    # MIT 许可证
└── README.md                  # 本文件
```

## 参考资料

**lucas-writer**
- [SKILL.md](lucas-writer/SKILL.md) - 完整的写作指南和四层自检体系
- [内容方法论](lucas-writer/references/content_methodology.md) - 选题方法、爆款案例、创意工作法
- [风格示例库](lucas-writer/references/style_examples.md) - 开头范例、转场技巧、幽默写法、AI初稿对比

**hv-analysis**
- [SKILL.md](hv-analysis/SKILL.md) - 横纵分析法完整研究框架、五步执行流程与质检清单

## 关于作者

**卢卡斯少（Lucas Shao）**
- AI 行业内容创作者和技术人
- 深耕 AI 领域三年
- 公众号「卢卡斯少」主理人
- 使命：激发大家对 AI 的好奇

## License

本项目采用 [MIT License](LICENSE) 开源许可证。

Copyright (c) 2026 Lucas Shao
