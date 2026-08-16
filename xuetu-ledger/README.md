# 学途台账 · PWA 版

个人学习管理系统，现已改造为 **PWA（渐进式网页应用）**，一套代码同时适配电脑和手机，可"安装"到桌面/主屏幕，支持离线使用。

## 文件结构

```
xuetu-ledger/
├── index.html              # 主应用（全部 HTML/CSS/JS）
├── manifest.webmanifest    # PWA 应用清单（名称、图标、主题色）
├── sw.js                   # Service Worker（离线缓存）
├── icons/
│   ├── icon-192.png        # 应用图标 192×192
│   └── icon-512.png        # 应用图标 512×512
└── make_icons.py           # 图标生成脚本（开发用，可删）
```

## 本地运行

PWA 的 Service Worker 要求通过 HTTP(S) 访问，不能直接双击 `index.html`（`file://` 协议下离线缓存和安装功能不可用，应用本身仍可打开）。

任选一种方式启动本地服务：

```bash
# 方式一：Python（推荐，无需安装）
cd xuetu-ledger
python3 -m http.server 8765
# 浏览器打开 http://localhost:8765

# 方式二：Node.js
npx serve .

# 方式三：VS Code 的 Live Server 插件
```

## 部署到互联网（共享给他人）

把整个 `xuetu-ledger` 文件夹上传到任意静态托管服务即可，无需后端：

### 1. GitHub Pages（免费）
- 在 GitHub 新建仓库，上传这 4 个文件（index.html、sw.js、manifest.webmanifest、icons/）
- 仓库 Settings → Pages → Source 选 `main` 分支 → Save
- 等待 1 分钟，访问 `https://<你的用户名>.github.io/<仓库名>/`

### 2. Netlify Drop（最快，30 秒）
- 打开 https://app.netlify.com/drop
- 把整个文件夹拖进去
- 立刻获得一个 `https://xxx.netlify.app` 链接，发给任何人即可使用

### 3. Vercel / Cloudflare Pages
- 导入 Git 仓库或直接上传文件夹，自动获得 HTTPS 链接

### 4. 自己的服务器
- 上传到 Nginx/Apache 的网站目录即可，确保 HTTPS（PWA 安装需要 HTTPS，localhost 除外）

## 安装到设备

部署后用浏览器打开链接：

### 电脑版（Chrome / Edge）
- 地址栏右侧会出现 **安装图标** ，点击即可安装到桌面
- 或在浏览器菜单选"安装学途台账"
- 安装后以独立窗口运行，有自己的桌面图标，无浏览器地址栏

### 手机版
- **Android（Chrome）**：菜单 → "添加到主屏幕" / "安装应用"
- **iPhone（Safari）**：底部分享按钮 → "添加到主屏幕"
- 安装后从桌面图标打开，全屏运行，体验接近原生 App

### 离线使用
- 首次联网打开后，Service Worker 会缓存所有资源
- 之后无网络也能正常打开和使用
- 更新版本后刷新页面会自动更新缓存

## 数据说明

- 所有学习数据存储在 **浏览器本地 localStorage** 中，不会上传到任何服务器
- 不同设备/浏览器之间数据不互通（纯前端应用，无后端同步）
- 可在"设置 → 数据管理"中导出 JSON 备份，换设备时导入即可迁移
- 清除浏览器数据会导致数据丢失，请定期导出备份

## 账号体系

- 第一位注册者自动获得账号 **666666**（主人账号）
- 后续注册者由系统随机分配 6-8 位数字账号
- 注册需手机号 + 短信验证码（本地演示模式，验证码直接显示在页面提示中）
- 支持账号或手机号登录
