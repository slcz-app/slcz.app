# 顺理成章 · 医防融合工作台（`slcz.app`）

面向各级医疗机构临床医师、公共卫生科 / 院感管理及传染病网络直报人员的公益速查平台，当前已上线**传染病报告标准速查工具（50 张病种卡）**与**关于 / 联系页面**。

> **作者**：顺理成章  
> **联系 / 纠错邮箱**：`41250668@qq.com`  
> **域名**：`https://slcz.app`

---

## 仓库目录结构

```text
slcz.app/
├── CNAME               # GitHub Pages 自定义域名配置（slcz.app）
├── .nojekyll           # 禁用 Jekyll 构建，按纯静态文件直接发布
├── robots.txt          # 搜索引擎抓取规则
├── index.html          # 首页：传染病报告标准速查工具（50 张病种卡）
├── about.html          # 关于页面：个人 IP、头像、邮箱与合规免责声明
├── 404.html            # 自定义 404 引导页
├── assets/
│   ├── avatar.jpg      # 个人形象头像（顺理成章 / 顺李承张）
│   └── favicon.svg     # 站点标签页矢量图标
├── modules/
│   └── README.md       # 未来公卫监测扩展模块说明（food / death / ncd / imm）
└── README.md           # 本文件：项目介绍与部署指南
```

---

## 方案 A：GitHub Pages 公开上线步骤

### 1. 创建仓库并上传文件
1. 登录 GitHub，点击右上角 `+` → `New repository`。
2. 仓库名填 `slcz.app`（或其他好记的名字），选择 **Public**，先不勾选初始化 README，点击 `Create repository`。
3. 点击 `uploading an existing file`，将本目录下的**全部文件和文件夹**（包含隐藏文件 `.nojekyll`、`CNAME`、`assets/`、`modules/`）拖入提交即可。
   - 如使用 Git 命令行推送：
     ```bash
     git init
     git add .
     git commit -m "init: slcz.app v1.0"
     git branch -M main
     git remote add origin https://github.com/<你的用户名>/slcz.app.git
     git push -u origin main
     ```

### 2. 开启 GitHub Pages
1. 进入仓库 `Settings → Pages`。
2. `Source` 选 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`，点击 `Save`。
3. 在 `Custom domain` 中确认已自动填入 `slcz.app`；等待 DNS 生效后勾选 **Enforce HTTPS**（`.app` 域名强制 HTTPS）。

### 3. 配置 `slcz.app` 域名 DNS 解析
前往你购买 `slcz.app` 的域名注册商 DNS 控制台，添加以下记录：

| 类型 | 主机记录 | 记录值 |
| :--- | :--- | :--- |
| `A` | `@` | `185.199.108.153` |
| `A` | `@` | `185.199.109.153` |
| `A` | `@` | `185.199.110.153` |
| `A` | `@` | `185.199.111.153` |
| `CNAME` | `www` | `<你的用户名>.github.io` |

> 一般 5~30 分钟生效（最长 24 小时），生效后访问 `https://slcz.app` 即可打开。

---

## 方案 B：Cloudflare Pages（国内访问更稳备选）

如果 GitHub Pages 在部分地区/医院网络打开偏慢，可直接用同一个 GitHub 仓库绑定 **Cloudflare Pages**（免费）：
1. 登录 Cloudflare → `Workers & Pages` → `Create` → `Pages` → `Connect to Git` → 选择你的 GitHub 仓库。
2. 构建框架选 `None`，输出目录留空（或填 `.`），点击部署。
3. 在 `Custom domains` 中添加 `slcz.app`，按提示将 DNS 指向 Cloudflare 即可自动开启全球 CDN 与 HTTPS。

---

## 隐私与合规声明

- 本项目为纯静态网页，**不采集、不存储、不传输任何患者身份或诊疗隐私数据**。
- 仅作医疗机构日常学习与辅助速查参考，不替代执业医师临床诊断与国家正式法规文件。正式报卡请以最新版《传染病防治法》、WS 系列诊断标准及属地疾控中心审核口径为准。
