# 东风 · westfaq.online

东风的个人作品站：一二布布 AI 视频创作，以及每日 AI 资讯。站点口号是「在作品的荒原，野蛮生长」。

线上地址：[https://westfaq.online](https://westfaq.online)

本仓库是该站点的源码。页面为静态 HTML / CSS，视频与封面图放在 `assets/`，由 Cloudflare Workers 静态资源托管。

## 页面与内容

主导航包含四个入口：首页、视频创作、AI 资讯、关于。

| 页面 | 文件 | 内容 |
| --- | --- | --- |
| 首页 | `index.html` | 站点介绍、精选作品取景、视频与资讯入口、「一路走来」时间线 |
| 视频创作 | `videos.html` | 一二布布 AI 真动画与代码动画，点开即可播放 |
| AI 资讯 | `news.html` | 按四板块整理的卡片资讯，支持筛选与关键词过滤 |
| 关于 | `about.html` | 站点定位与个人简介 |
| 工具入口 | `tools.html` | 打开后跳转到 `news.html` |

### 视频作品

`videos.html` 当前收录 5 部作品，媒体文件在 `assets/`：

1. **餐厅大餐** — 14 秒真动画（`dinner.mp4`）
2. **蓝色沙发换装** — 轨道转场（`sofa-orbit.mp4`）
3. **圣诞礼盒跳舞** — 15 秒爆款复刻（`lamb-box.mp4`）
4. **西湖 · 逐处点亮** — 7.7 秒节奏卡点（`xihu-beat.mp4`）
5. **握固 90 秒** — 代码动画（`wogu.mp4`）

形象规范：一二布布全程极简麻薯脸，脸要准，声音不对宁可静音。

### AI 资讯

`news.html` 按四个板块展示卡片：

- 每日资讯
- 额度重置
- X 信号
- Harness 工程

每张卡片说明谁做了什么、意味着什么，并附来源与原文链接。页面提供板块筛选和标题 / 来源 / 关键词搜索。资讯内容随更新写入该 HTML 文件。

关于页写明：这个站只放创作和资讯，工作内容不进来。

## 视觉与技术栈

- **页面**：静态 HTML，共用一份 `style.css`，文件可直接发布
- **视觉**：深色热成像取景风格（样式表注释为 *Thermal Field Viewfinder*）。底色为冷色深底，强调色沿铁弓色谱从紫、品红过渡到橙、金与白热；顶栏有光谱条和 22°C–98°C 温度刻度
- **字体**：中文无衬线（PingFang SC / Noto Sans SC 等）与等宽字体
- **脚本**：资讯页内嵌少量 JavaScript，用于筛选与搜索
- **托管**：`wrangler.jsonc` 将 Worker 命名为 `ldf-personal-site`，`assets.directory` 为仓库根目录 `.`，并包含空的 `"previews": {}` 以启用预览构建

## 仓库结构

```
.
├── index.html          # 首页
├── videos.html         # 视频创作
├── news.html           # 每日 AI 资讯
├── about.html          # 关于
├── tools.html          # 跳转到 news.html
├── style.css           # 全站样式
├── wrangler.jsonc      # Cloudflare Workers 静态资源配置
├── LICENSE             # MIT
└── assets/             # 视频与封面图
    ├── dinner.mp4
    ├── dinner.jpg
    ├── sofa-orbit.mp4
    ├── sofa-orbit.jpg
    ├── lamb-box.mp4
    ├── lamb-box.jpg
    ├── xihu-beat.mp4
    ├── xihu-beat.jpg
    ├── wogu.mp4
    └── wogu.jpg
```

站点以仓库内的静态文件直接发布。

## 本地预览与部署

本地预览：在仓库根目录启动任意静态文件服务，然后打开首页。例如：

```bash
python3 -m http.server 8080
```

浏览器访问 `http://localhost:8080/`。页面使用相对路径引用 `style.css` 与 `assets/`，需通过 HTTP 访问，以便视频正常加载。

部署由 Cloudflare Workers Builds 完成，配置见 `wrangler.jsonc`：

- 针对 Pull Request 的构建会生成预览
- 合并到 `main` 后部署到生产环境 [https://westfaq.online](https://westfaq.online)

## 协作与更新

日常资讯同步与维护由 Muse 直接推送 `main`；较大或外部改动通过 Pull Request 提交，由 Muse 审阅后再合并到 `main`。请在 PR 中说明改动范围（页面、样式、资讯或媒体资源），便于对照预览构建检查。

## 许可证

本仓库使用 [MIT License](LICENSE)。版权所有 © 2026 dfli1012。
