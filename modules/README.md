# 未来扩展模块目录（modules/）

本目录预留用于后续横向拓展医院公共卫生科与医防融合相关监测速查工具，每个子模块建议保持独立静态 HTML（零外部依赖、支持离线保存）：

## 规划目录结构

```text
modules/
├── food/index.html     # 食源性疾病监测速查
├── death/index.html    # 死因监测与死因链填写指南
├── ncd/index.html      # 慢病 / 肿瘤 / 心脑血管事件报卡标准
└── imm/index.html      # 预防接种与母婴阻断流程
```

## 新增子模块步骤

1. 在 `modules/` 下新建对应英文目录及 `index.html`（例如 `modules/food/index.html`）。
2. 页面内公共资源使用相对路径 `../../assets/favicon.svg`、`../../assets/avatar.jpg`，返回首页链接使用 `../../index.html`。
3. 在根目录 [index.html](../index.html) 和 [about.html](../about.html) 的导航或工具矩阵卡片中添加入口链接。
4. 提交并推送至 GitHub 仓库，即可通过 `https://slcz.app/modules/food/` 等地址自动上线访问。
