# 张逸飞 ❤️ 王雅格 · 婚礼邀请函（纯静态站点）

一个可直接部署到 GitHub Pages 的纯静态婚礼邀请函页面。页面渲染逻辑来自原 H5 邀请函（Vue 2 + webpack 打包产物），
所有图片、字体、音乐、脚本均已下载到本地，页面运行时不请求任何外部网络资源（接口由本地 mock 拦截）。
无需构建、无需后端、无第三方依赖。

## 本地预览

任选一种静态服务器（不要直接双击 `index.html`，`file://` 下浏览器会因跨域限制无法加载资源）：

```bash
# 方式一（Node，需要 npm）
npx serve .

# 方式二（Python 3）
python -m http.server 8000
```

然后访问：

- 桌面预览：<http://localhost:3000/>（或 8000）—— 居中 375px 手机框，内部用 iframe 加载
- 手机/窄屏访问根路径会自动跳转到 `app.html`
- 直接看应用页：`http://localhost:3000/app.html#/A1602d1e4d133`

## 部署到 GitHub Pages

1. 新建一个 **public** 仓库，把本目录下所有文件（含 `.nojekyll`）提交到仓库根目录。
2. 打开仓库 **Settings → Pages**。
3. **Build and deployment → Source** 选择 **Deploy from a branch**。
4. **Branch** 选择 `main`，目录选择 **/(root)**，点击 **Save**。
5. 等待 1～2 分钟后访问 `https://<你的用户名>.github.io/<仓库名>/`。

`.nojekyll` 必须保留，否则 GitHub Pages 的 Jekyll 处理可能忽略部分以点开头的目录/文件。
本项目全部为相对路径，部署在仓库子路径（`/repo/`）下也能正常工作。
`.trae/` 是协作配置目录，已被 `.gitignore` 排除，不需要提交。

## 目录结构

```
.
├── index.html                     # 桌面入口：375px 手机框 + iframe；移动端 UA/窄屏自动跳转
├── app.html                       # 应用入口：加载本地 CSS/JS + mock-api.js
├── mock-api.js                    # 拦截 XHR，返回本地加密数据，阻断所有外部接口请求
├── .nojekyll                      # 关闭 GitHub Pages 的 Jekyll 处理
├── .gitignore                     # 排除 .trae/ 等协作配置与临时文件
├── data/
│   ├── scene.json                 # 场景数据（AES-128-ECB 加密的 global 配置）
│   └── pages.json                 # 页面元素数据（AES-128-ECB 加密）
├── assets/
│   ├── img/                       # 邀请函内容图片（原图 / quality=100 裁剪图）、分享封面、默认头像
│   └── audio/                     # 背景音乐 mp3
└── preview/static/                # 原站静态资源镜像目录（路径结构必须保留）
    ├── css/                       # app.<hash>.css（已改为本地相对路径）、animate.min.css
    ├── js/                        # manifest / app / 47 个 chunk（已打补丁）、jquery.min.js
    ├── fonts/                     # iconfont 与页面自定义字体
    └── img/                       # CSS / JS 引用的 UI 图片
```

> `preview/static/` 目录名与层级不能改：打过补丁的 webpack `publicPath` 为 `./`，
> chunk 与 UI 图片按 `./preview/static/...` 加载。

## 实现说明

- **数据本地化**：`scene.json` / `pages.json` 是原接口返回的加密 JSON（AES-128-ECB + PKCS7，hex 编码），
  `mock-api.js` 在 `XMLHttpRequest` 层拦截 `getScene1`、`getLoading` 等接口并返回这些数据，页面解密逻辑原样保留。
- **资源本地化**：图片、字体、音乐、CSS、JS 全部落盘；带 `imageMogr2` 裁剪参数的图片保留裁剪区域、画质提升到 `quality/100`。
- **补丁内容**：路由改为 hash 模式；关闭 PC 判定；关闭反篡改校验；图片元素不再追加缩略图 / webp 参数；
  关闭官网统计、微信 JS-SDK、平台礼物/弹幕/礼金等模块。
- **内容裁剪**：删除了「宾客回执」表单（3 个输入框 + 提交按钮 + 标题）、反盗版守卫元素，并将下方元素整体上移 234px。

## 已知限制

- **无宾客回执提交**：表单已删除，页面不提供信息收集/提交功能。
- **无微信授权、支付、礼物、礼金、弹幕**：相关入口与接口均已关闭或返回空数据。
- **地图按钮**：地图元素由高德 JS-SDK 渲染，本离线站点不加载外部地图脚本，因此地图区域为空白框，
  页面提示文字仍保留，点击不会弹出真实导航。
- **音乐自动播放**：受浏览器自动播放策略限制，部分浏览器需要用户点击一次页面后才会播放。
- **自动滚动**：原模板带有自动缓慢滚动的展示效果，属于原始设计行为。
- **背景音乐与图片版权**：仅用于个人婚礼邀请场景。

## 体积

站点总大小约 23 MB，其中背景音乐约 3.4 MB、内容图片约 18 MB。
