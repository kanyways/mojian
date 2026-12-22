# 墨笺 (Mojian)

> 轻量、离线优先的跨平台 Markdown 编辑器与个人知识库。

## 软件背景

市面上不少 Markdown 编辑器在打开约 1.3MB 的大文档时容易卡顿、长时间无响应，甚至根本打不开。墨笺（Mojian）为此而生：使用 C++17 编写，基于 SDL3 与 Skia，不依赖 Qt、浏览器或 Node.js，并针对大文档的加载、解析与渲染做了专门优化——1.34MB 文档源码滚动稳定在毫秒级，10MB 文档也能流畅打开与编辑。所有内容均在本地处理，无需联网或外部渲染运行时。

## 软件参考

- [Typora](https://typora.io/)：极简、所见即所得的 Markdown 写作体验
- [思源笔记（SiYuan）](https://github.com/siyuan-note/siyuan)：本地知识库、大纲、双链与块级引用理念
- 以及其它优秀的本地 Markdown 编辑器与知识管理工具

墨笺仅借鉴上述产品的设计理念，与它们没有关联或代码复用。

## 软件截图

| 亮色主题（紫韵） | 暗色主题（墨夜） |
| --- | --- |
| ![亮色主界面](screenshots/main-light.png) | ![暗色主界面](screenshots/main-dark.png) |

![分屏编辑与实时预览](screenshots/split-light.png)

![工作区侧栏与文件树](screenshots/sidebar-unpinned.png)
