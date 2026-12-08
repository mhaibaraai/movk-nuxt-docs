# 📋 Changelog

## [3.0.9](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v3.0.8...v3.0.9) (2026-12-08)

### 🐛 Bug Fixes

* **ai-chat:** 修复 @comark/vue 0.10 高亮插件与锁文件 ([2f83ab7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2f83ab7c751bd39ca50f2ce77e9a3ab517339305))

### 🔧 Chores

* **deps:** update ai sdk ([95655dc](https://github.com/mhaibaraai/movk-nuxt-docs/commit/95655dcb8530692f357047efc0ecc4f6269ec90e))
* **deps:** update all non-major dependencies ([111df7c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/111df7c52f168637fea7ed1a74359be6deda089a))
* **deps:** update nuxt ([2e019ec](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2e019ec2fdcc1bec0ff81b8b948888aecbf80c8f))
* 迁移站点与文档域名至 mhaibaraai.me ([fdaf722](https://github.com/mhaibaraai/movk-nuxt-docs/commit/fdaf722181bf6387f1681224647fef1bd1ec1415))

## [3.0.8](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v3.0.7...v3.0.8) (2026-11-27)

### 🐛 Bug Fixes

* **layer:** 修复 site.name 可空导致的类型错误 ([ff54290](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ff54290c150235c231cfd9313d5742edca1fa3ec))
* **layer:** 开启 Nitro 混合 ESM 模块的 CJS 转换 ([9aedf7e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9aedf7e37173992fd6c20785dbdf4cec958c8b34))

### 🔧 Chores

* **deps:** update ai sdk ([1f27ad4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1f27ad4fb30622a15d3cea24d22ed394852d6288))
* **deps:** update all non-major dependencies ([d0ba62e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d0ba62e174a5b7efd853ac0668d119d024bd76b6))
* **deps:** update nuxt ([e6a057c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e6a057c03f05c9b270d02fbfe8038b9856cb6fd8))
* **deps:** update nuxt ([bcd2e13](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bcd2e1355b2bd2b16bde6aa0688abd686f459da5))

## [3.0.7](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v3.0.6...v3.0.7) (2026-11-23)

### 🐛 Bug Fixes

* **component-docs:** 服务端改用 standalone prettier 格式化 ([f362a55](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f362a555883157be8400e2595c1513b842d958bc))

### 📝 Documentation

* 更新 README 的 OG 图片链接并同步 layer 说明 ([698892a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/698892a4847a8a292b9729061f9eecf289b0de39))

## [3.0.6](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v3.0.5...v3.0.6) (2026-11-23)

### 🐛 Bug Fixes

* 修复分享图字体配置时机 ([183a333](https://github.com/mhaibaraai/movk-nuxt-docs/commit/183a333cf25e646c9eb29dac3ee5fc67a6e3d818))

## [3.0.5](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v3.0.4...v3.0.5) (2026-11-20)

### 🐛 Bug Fixes

* 修复中文分享图并完善页面 SEO ([9a34400](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9a3440012d2c3b57b7ff68c6edebcb1b7ea7e301))

## [3.0.4](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v3.0.3...v3.0.4) (2026-11-19)

### 🐛 Bug Fixes

* 修复预渲染文档的字符编码声明 ([bf95056](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bf95056173f7195666ef5de5d6d29ac62664b730))

## [3.0.3](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v3.0.2...v3.0.3) (2026-11-18)

### ⚠ BREAKING CHANGES

* **seo:** 需要 Nuxt ^4.6.1，Node ^22.22.3 || ^24.15.0 || >=26.0.0；运行时 OG 签名需要配置 NUXT_APP_SECRET。

### ✨ Features

* **docs:** 迁移官方文档站到 Cloudflare Workers ([0f68170](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0f68170fc6cf438396d44dc3056fea4eeb38a2a7))
* **seo:** 调整模块升级兼容与环境要求 ([bc89fab](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bc89fab7da82cc8b718bf2730d4e4b5375a60d85))

### 🐛 Bug Fixes

* **ai-chat:** 切换官方站默认模型并修复模型名称显示 ([1947cc4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1947cc4a1391b65c4be58920b6dee7e274cedd75))
* **deps:** 补齐 Nuxt UI 安全更新锁文件 ([efebcc4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/efebcc44c8e1312c457c5f485ad66572c727e323))
* **deps:** 调整 Comark 兼容范围支持新版 ([d95a162](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d95a162ab4bd8c600db220ca63c2320e9daf3ff7))
* **docs:** 补全 Workers 观测与安装配置 ([ed53afb](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ed53afbfec5b98beaa5d34100969373c736fa745))
* **nuxt:** 修复开发准备阶段的模块警告 ([16d3973](https://github.com/mhaibaraai/movk-nuxt-docs/commit/16d3973d95fcb2f7f3ae91629894956713b02680))
* **templates:** 案例图尺寸提示改为 1200x630 ([eb14445](https://github.com/mhaibaraai/movk-nuxt-docs/commit/eb144457540853fb5b926a2ea17246487d7dc852))
* **theme:** 修复消费项目主题选择器类型检查 ([a179e77](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a179e77945f515820a7ce3b672d45bf80bdf6293))

### 📝 Documentation

* 按 v3 视觉重截 README OG 图 ([fd49fe5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/fd49fe5ba2a240510510911aa66e95decfe97d4f))
* 按 v3 视觉重截案例截图 ([f88deea](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f88deeacbc58e46f69704f28154a297548c25610))
* 更新 README OG 图与案例页截图 ([f5a0b4c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f5a0b4c4e7240757526011e8b09b27ce0486819a))
* 更新中英文 README 的 OG 图片链接 ([cc996e3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/cc996e3d6cc7a5ffe3cb7902c69b77a1894744f5))
* 案例展示以 @movk/maplibre 与 @movk/sigma 替换 @movk/mapbox ([d670bb5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d670bb5ae2f3a9d2a11cd5a5c8c4cc6ec29f5bff))

### 📦 Build System

* **docs:** 简化官方站 Cloudflare 部署配置 ([b2e92a1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b2e92a128a3b42a970a70a88b3f5c2c5efa4c346))
* **docs:** 统一官方站的 Cloudflare 构建与部署流程 ([424b69d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/424b69d14e2001f3efb166556cf035ba36113044))

### 👷 CI

* **docs:** 修复预渲染 GitHub API 匿名限流 ([515658f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/515658fcc16cde92214bf12bc75dc23011619876))
* **templates:** 修复模板构建 GitHub API 匿名限流 ([a3a167c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a3a167c2351351b123ad2aa813d01259947095b9))

### 🔧 Chores

* **config:** 恢复主分支工具配置 ([1acd0ad](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1acd0ad9aee5784e28e0506926dd71dc1f21be67))
* **config:** 移除项目级 MCP 服务配置 ([8f504dd](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8f504ddf9a8f682bdf8d3b09d262954e381d78e4))
* **deps:** lock file maintenance ([11a74c8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/11a74c85e7580393c869b31817c8e3a9d53db377))
* **deps:** update ai sdk ([c2ed15c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c2ed15c3d978817d94a54f88897be641472066ac))
* **deps:** update all non-major dependencies ([d3e0ee7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d3e0ee77f552621f2caaaec175341fb5468ac771))
* **deps:** update dependency @nuxt/ui to ^4.12.2 ([204e56e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/204e56e18147606edc5648def5b98a80107b751d))
* **deps:** update devdependency release-it to ^21.1.2 ([1c25adf](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1c25adf29b334b7d0cc90056eb25144d914984ed))
* **deps:** update lint ([e96dfcd](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e96dfcdeb3271c933438ba2e5d36bf7d8e084b55))
* **deps:** update nuxt ([33e7675](https://github.com/mhaibaraai/movk-nuxt-docs/commit/33e7675d00a5816791fce1032d85de95df3ca6fe))
* **deps:** update nuxt ([82a775b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/82a775bb980297bc64ed9a4673d077167ff1286e))
* **deps:** update nuxt ([ea9781c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ea9781c146765d0a534204e54526b6dee0fa195b))
* **deps:** update test ([0fb5834](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0fb583490959218597c6ec19418d706b8e9ea1f9))
* **docs:** 简化官方站 AI Chat 部署配置 ([77c5cb9](https://github.com/mhaibaraai/movk-nuxt-docs/commit/77c5cb9ee7719597d80a20c09be37271869de568))
* **scripts:** 截图脚本支持 slug=url 覆盖站点地址 ([7082002](https://github.com/mhaibaraai/movk-nuxt-docs/commit/708200268c08c619a06244dfbe3006eab35f62ea))
* **scripts:** 新增案例站点与 README OG 图截图脚本 ([4e4032b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4e4032b7e19649dffb455a96d957c68daa5e7843))
* **scripts:** 案例图与 OG 图统一按 1.905:1 截取完整首屏 ([5c8ba94](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5c8ba94bd97a1a0c5accb2234bef21a5b4fb75ec))
* **workers:** 启用文档站 Worker 问题检测 ([2ae6e23](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2ae6e233ab1bb8fb1eba9dd661f8180505f6bf75))

## [3.0.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v3.0.1...v3.0.2) (2026-10-28)

### 🐛 Bug Fixes

* **ui:** 扫描 content 中使用的 Nuxt UI 组件补入 componentDetection ([a89933a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a89933a384877c266b89df5c276129bbbb23b83c))

## [3.0.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v3.0.0...v3.0.1) (2026-10-28)

### 🐛 Bug Fixes

* **ci:** docs 构建步骤启用 pipefail ([7b84a20](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7b84a206715d38f805070a26564e84c4b2e84fdb))
* **component-docs:** 代码注册表跳过导入未安装可选依赖的组件 ([5c349ba](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5c349bab4a75eff8ad7e549464f00717abf22d2e))
* **navigation:** 面包屑中没有首页的目录指向其第一篇页面 ([2fadbce](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2fadbce70d883716d29bf9ae7257df3fb48614ac))

### ✅ Tests

* **e2e:** 更新 mdc 代码块首行缩进的 raw markdown 快照 ([fe6097f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/fe6097f7184997b751ee7b2c64179e95b346b881))

### 🔧 Chores

* **deps:** 升级非 major 依赖并放宽可选 peer 范围 ([5d7b5a5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5d7b5a544f94488167d6487c2b74f9704c70d0ee))

## [3.0.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.4.4...v3.0.0) (2026-10-27)

### ⚠ BREAKING CHANGES

* componentDocs 默认关闭，使用 ComponentProps / ComponentSlots / ComponentEmits / ComponentCode / ComponentExample 需设置 movkNuxtDocs.componentDocs: true；@nuxt/a11y 默认关闭
* **github:** github.per_page 重命名为 github.perPage；不再默认过滤 2025-01-31 之前及构建之后的提交
* layer 不再加载 Alibaba PuHuiTi 字体 CDN，不再默认 Asia/Shanghai 时区与头像
* **deps:** 启用 AI Chat、组件文档、a11y 时需自行安装对应依赖
* 文档必须放在 content/docs（其余语言为 content/{locale}/docs）
* **theme:** 移除 HeroBackground 组件与 heroBackground page meta；默认主色由 green 改为 vermilion，neutral 由 slate 改为 paper；PageHeaderLinks 挂载位置改为导语下方的元信息行

### ✨ Features

* **aside:** 侧栏当前项指示条随路由平滑滑动 ([06fe2a7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/06fe2a7b1783205580b1b596e3dae1d330b0ca22))
* **content:** 包管理器与 TS/JS 代码组全站同步 ([3c1f62b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/3c1f62b5643146ca499ba9098cf1fd5f154ae277))
* **docs:** frontmatter 新增 requires 与 difficulty 页面元信息 ([55c8101](https://github.com/mhaibaraai/movk-nuxt-docs/commit/55c8101228b284adfd3fcc9b9339d9cfcf038ff2))
* **docs:** 文档站引入 Noto Serif SC 并改用文字字标 ([c8ccf14](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c8ccf147a73329e6c9abed3414579ed388f8f0c8))
* **docs:** 新增 A–Z 索引页 ([e2d69b0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e2d69b09084e111aad72a9b9dea343f6a7ec4cdb))
* **docs:** 新增截图脚本并重新生成文档配图 ([75960a2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/75960a271c9726059a1759c88d56a3c1608901a0))
* **docs:** 由 nuxt.schema.ts 自动生成 app.config 配置参考 ([4122e63](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4122e639598cf8d1ba182afdb40862666b415991))
* **docs:** 落地页改为编辑式排版 ([7d50c16](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7d50c16729e06cb1dd91c83bd1117ef8b47e0348))
* **docs:** 落地页配图支持亮暗两张截图 ([b04e0af](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b04e0af124946634c41c1b28ed158ceffc6e0bb8))
* **header:** 文档页页头底线叠加阅读进度 ([4113c6d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4113c6dbaa8983d5bfb6c45444d409457d18ff3b))
* **header:** 语言切换器改用图标与语言代码 ([df41067](https://github.com/mhaibaraai/movk-nuxt-docs/commit/df410677569727e7a4fa24e03be2d15236f2a984))
* **i18n:** 支持站点 i18n/locales 翻译文件 ([529faea](https://github.com/mhaibaraai/movk-nuxt-docs/commit/529faea719d37ef4858100b80db58142bd8d6507))
* **landing:** 落地页组件提升为 layer 内容组件 ([cc61fdb](https://github.com/mhaibaraai/movk-nuxt-docs/commit/cc61fdb4b9b2dbf3a97f118d0590da360371549d))
* **mcp:** 工具与提示词支持 locale 参数 ([43d02c7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/43d02c7494b71c122d5fd9c390598ccb95b738cf))
* **nav:** 页头导航与侧边栏分类改由 app.config 声明 ([72b6132](https://github.com/mhaibaraai/movk-nuxt-docs/commit/72b613218fa63c0cbb1e9d40bd3ec4533fba7f77))
* **og-image:** 默认 OG 图片改为 paper / vermilion 编辑风 ([2159ef8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2159ef897acc9ff856d5a2b60c39339b7e5ab39f))
* **prose:** 代码块复制按钮显示文字反馈 ([103227d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/103227d3fe681d8289ed67c7c248ca5569bbc6d0))
* **search:** ⌘K 面板新增最近访问 ([c344ac2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c344ac2d08a2be81b2ef4062647df14a21520903))
* **templates:** 三套模板改为中性起步内容 ([044d830](https://github.com/mhaibaraai/movk-nuxt-docs/commit/044d83015f82fd2e9d16e0ab7822c6c4dec30e41))
* **templates:** 案例展示页改为编辑式排版 ([71b17d1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/71b17d13ff2dfd70e2b3b000710a693d658709da))
* **theme:** 文档外壳改为编辑风视觉 ([e3b5310](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e3b5310d448a83a0c960d707c04c3568c345e0b8))
* 可选功能改为显式开关并按需加载 ([da0d9f1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/da0d9f106b14d23ab4de7632002a32fb88572566))
* 启用 View Transitions 页面切换 ([3ab1ea7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/3ab1ea7b4358f67a982d566619dbf4df8d1964aa))

### 🐛 Bug Fixes

* **ai-chat:** 代码高亮主题与正文统一为 github-light / github-dark ([825c606](https://github.com/mhaibaraai/movk-nuxt-docs/commit/825c606a04c8989ca92b81a57b651bc67d0ca808))
* **dev:** 修复依赖扫描因 @nuxtjs/i18n 的 [#components](https://github.com/mhaibaraai/movk-nuxt-docs/issues/components) 解析失败而跳过预构建 ([90cf4e1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/90cf4e1918e361fe7e126c37f0980bcc2f625d65))
* **git:** GitHub Actions 的 PR 构建使用源分支生成提交历史链接 ([8dcfb06](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8dcfb065326229f1b3830b66755d6ee45303bbba))
* **i18n:** 页头与主题面板的固定英文文案改为内置翻译 ([d1aeedd](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d1aeedda1ec7a06252a0f15e22917a4d24ca856c))
* **mcp:** examples 资源未 await 导致返回空对象 ([d44c90c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d44c90cdd6cf3a2a5a70c87dd575fd2e0b7e4fba))
* **mcp:** search-composables 匹配嵌套目录下的组合式函数页面 ([7b04054](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7b04054d0961185b704a256e8bd19db3ba3ddaab))
* **mdc:** 纯文本提示块在 raw markdown 中与下一行标题粘连 ([26854be](https://github.com/mhaibaraai/movk-nuxt-docs/commit/26854be1294cc20fc44a82eed12a85c6deb40ac5))
* **navigation:** 未声明分类的页面回退到概览，栏目链接指向首篇 ([a4b9f99](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a4b9f997bf93bd20dc2eadf4bfaf2ae9f26fa46c))
* **prose:** 合并 ProsePre 覆盖并注册为全局组件 ([96f9a40](https://github.com/mhaibaraai/movk-nuxt-docs/commit/96f9a4075bfdd9e6cfe235618c930fec025b27e0))
* **prose:** 表格单元格增加左右内边距 ([26ae53b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/26ae53b5904997f2ebe4c01175e66dbbe1fc8af1))
* **templates:** 移除落地页中已删除的 hero-background ([159f382](https://github.com/mhaibaraai/movk-nuxt-docs/commit/159f3826fbbd91bd8735b2e6ed55f13b5cf5f855))
* **theme:** 接通 theme 配置并以站点配置为重置基准 ([95a8ce2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/95a8ce234d0cb07fb903d60fe69b9382508f99af))
* **theme:** 暗色模式下反色文字改为墨色 ([ee4ec99](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ee4ec990d56625b21bc96636fd8c8945dab02b32))

### ⚡ Performance Improvements

* Markdown 解析缓存改为容量 200 的 LRU ([d9d42b5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d9d42b59d04b793134d221b337e4afadd295198f))

### 📝 Documentation

* **agents:** 精简 AGENTS.md 并修正过时的模块与路由描述 ([9e3df81](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9e3df811f7ad1365176c7c8741d6f31abd5e0f03))
* **agents:** 补充功能开关、可选依赖与类型隔离约定 ([f103e5f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f103e5fb6e31889b82eec2fe9e85ab59eea31e1f))
* **agents:** 补充测试命令、CI 结构与 i18n 注意事项 ([8373922](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8373922afb1da8628f2c6677ebaf671e65980840))
* **ai:** 重写 AI 区并新增代理发现页 ([10e57f5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/10e57f5a695ca4b2dd20865b098da0d4ed2045b6))
* **composables:** 参考页 slug 与函数名保持一致 ([c471054](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c471054fce83918369bca5d8b0c0a9a2a0413d6a))
* **getting-started:** 重写开始区并新增 v2 迁移指南 ([0d9c25f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0d9c25fe5d1f704f972e908b38a197b9b05f78da))
* **guide:** 重写国际化、部署、故障排查并新增 OG 图片与常见问题 ([7f00162](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7f00162aae856b895e3760dbd00a6b6afe26e9d6))
* **guide:** 重写配置总览与定制页并新增主题、导航、功能开关 ([c7346d2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c7346d2208b7499f28ee179a4375e474966ac761))
* **i18n:** 更正 locales 声明 file 的说明以匹配站点翻译 ([814b4b0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/814b4b0a763236edd34a85412c28b18171bcd946))
* **llms:** llms.txt 按文档分区列出页面并改用英文描述 ([2ca0552](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2ca05529a11cffb309ea87d7bc7ae03db2ccb278))
* **migration:** 新增用 AI 迁移的完整提示词 ([05071b8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/05071b83f1240efff067ab0fdabeb5856b04d162))
* README 列全三套模板并注明模板不含 AI 依赖 ([55e642a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/55e642add6b5c482007edac0dae84dfff45fefc1))
* **reference:** 重写组合式函数参考并补全未文档化的函数 ([979e239](https://github.com/mhaibaraai/movk-nuxt-docs/commit/979e239cd1a59de64f83076db79abd16be173951))
* **skills:** 按 v3 约定重写 create-docs 与 review-docs ([da780b3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/da780b3a03f6a6097c8871204c72eb28a6e1aa2f))
* **templates:** 完善案例描述并新增提交站点入口 ([2f8efc0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2f8efc0efd7a47f6c3a943bcb520f630ea5248fa))
* **writing:** 重写写作区与组件区并新增内容组件页 ([a8cdd7d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a8cdd7dfb59a6466a767f9138d72adf40684d30e))
* 以 v3.0.0 版本号重新生成文档截图 ([1911969](https://github.com/mhaibaraai/movk-nuxt-docs/commit/19119699c1490120d1c62177e0ed6e2e478d45d9))
* 新增可覆盖组件契约表并说明 MCP 的 locale 参数 ([9def064](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9def064af8eb4a7b0b5656c08c84a95f907f49cd))
* 覆盖契约表更新 PageHeaderLinks 挂载位置 ([167bc30](https://github.com/mhaibaraai/movk-nuxt-docs/commit/167bc30c907fbb38128321ee079e24f8ea54d4ed))

### ♻️ Code Refactoring

* **component-docs:** ComponentCode 与 raw markdown 共用代码片段生成 ([7192fcc](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7192fcc1478e8b40a144e9f3cdeb55821651d4e3))
* **component-docs:** ComponentExampleExtras 改为最低优先级兜底注册 ([a21bc23](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a21bc2345ea0b3f3bdc68d9bb47efa3b30d98f24))
* **composables:** 文件名与导出的组合式函数保持一致 ([82b5e55](https://github.com/mhaibaraai/movk-nuxt-docs/commit/82b5e551712beb4e35848d805a603a078e9c1d31))
* **docs:** 文档重排为开始、指南、AI、写作、组件、参考六区 ([d7c9342](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d7c9342c90ad0d2677a3640e1a01741dc145431c))
* **github:** 统一 GitHub 配置默认值与 API 访问 ([3c9b9f3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/3c9b9f3b20ad2a10dd1706122157ee7b9a27fc7b))
* **i18n:** 抽取 filterValidLocales 纯函数便于测试 ([7263192](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7263192f28ce17648fc5edbc014e4bf4c0a5ca11))
* **mdc:** 拆分 873 行的 transformMDC ([2dbc7e1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2dbc7e1d4c399a50013d7b3cc83897527029ebb4))
* **types:** 解除核心代码对可选功能的类型依赖 ([7195ca8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7195ca8f5c1338380b2f685d11cb2596850524bf))
* 抽取 useDocsShell 消除 app.vue 与 error.vue 的重复 ([2346be4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2346be4149147090e7e9b6b2eab1d046aaec76a6))
* 文档固定位于 content/docs 与 /docs 前缀 ([64d98d5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/64d98d5b4836d278d5e694d487b22ae960906d0d))
* 文档站与模板改用 app.config 声明导航 ([9d5af19](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9d5af191f49aaa3abbd500198181b528a9294d7f))
* 移除发布包中的作者私有配置 ([51ff5e9](https://github.com/mhaibaraai/movk-nuxt-docs/commit/51ff5e91edb0681dd050c4f47b531ccd57b4c21f))

### ✅ Tests

* **e2e:** raw markdown 快照忽略提交历史链接中的分支 ([9eac4e0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9eac4e0b207368b443983a0faa282acb3202b2eb))
* **e2e:** 覆盖 app.config 导航的本地化与激活状态 ([1f99519](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1f99519b29786918233460be0d50ed97df9d6f18))
* 引入 vitest 单元测试、Playwright 冒烟与模板构建脚本 ([451a2bc](https://github.com/mhaibaraai/movk-nuxt-docs/commit/451a2bc864c56589ee00248bd3a6e2a81dbfd53d))
* 新增全部可选功能关闭的构建夹具并纳入 CI 矩阵 ([acfd550](https://github.com/mhaibaraai/movk-nuxt-docs/commit/acfd5506d2be728932512e67b12a0d77f929fa5a))

### 📦 Build System

* **deps:** 默认关闭功能的依赖改为 optional peer ([2947011](https://github.com/mhaibaraai/movk-nuxt-docs/commit/29470113652be805d7ed5fade275ea4677557daf))
* **layer:** 声明 engines.node >=22.5 ([646062e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/646062ec14f8a17c960d72bdabb41d93b32202a6))
* **release:** 合并 release-it 配置并要求干净工作区 ([3393698](https://github.com/mhaibaraai/movk-nuxt-docs/commit/33936982e0950a30460bb4b38fa9d187cd3025fd))

### 👷 CI

* 拆分 check / docs / templates 三个 job ([9247194](https://github.com/mhaibaraai/movk-nuxt-docs/commit/92471944c2019e11dd1e6b9b96c6071a1ba65b36))

### 🔧 Chores

* **docs:** 新增 nuxtseo-layer-devtools 开发依赖 ([6b76210](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6b76210b5ad76cca52da3d54655f4d693ae58be6))
* 新增上游同步记录、issue 与 PR 模板并收紧依赖更新策略 ([e8f57bf](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e8f57bf67d37a4a204ec0a4e4e29f55323668ccd))
* 移除 CLAUDE.md ([8ff7ea0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8ff7ea0873ec48c51f5c59227a284518217ea576))

## [2.4.4](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.4.3...v2.4.4) (2026-10-21)

### 🐛 Bug Fixes

* **templates:** 修复 i18n 模板构建失败与 module 模板无法安装 ([42bfec3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/42bfec34ea90f6038dc4c48368f2190a492a917c))

### 📝 Documentation

* **i18n:** 移除 locales 示例中会导致构建失败的 file 字段 ([cd18be1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/cd18be1476318097738a01dfb77e6201fb38d6b7))

## [2.4.3](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.4.2...v2.4.3) (2026-10-20)

### 🐛 Bug Fixes

* **component-example:** 移除被自动扫描导致的重复路由注册 ([8d1aeb3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8d1aeb3581ad919ec4f047d3bb4fb6fe48aa6e6a))
* **component-meta:** 移除无效的 monorepo 组件路径 ([5ebb00a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5ebb00a3c3493de42ab9ffa17035be0c2ede016a))
* **deps:** mermaid peer 依赖兼容 12.x ([e1a4dc6](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e1a4dc66012a7200b1ca71dcd0b7e0ccd77cd41f))
* **docs:** 修正 github.since 非法日期 2025-06-31 ([d5d0627](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d5d0627bad6915a5a3742fb34f800ad70dc99f74))
* **search:** 未启用 AI Chat 时全站搜索无法打开 ([a983bb4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a983bb460bbe3789712d2d66341dadc058a44a6d))
* **templates:** 修复 default 模板 /releases 404 与 i18n 模板失效链接 ([155e6f0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/155e6f0f81748fd8b984b7bea1dcebb8ba4ac546))

### 📝 Documentation

* 修正部署环境变量名并修复失效链接 ([170ffd7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/170ffd706667ef3185028ddfc6252a136ffbab53))

## [2.4.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.4.1...v2.4.2) (2026-10-09)

### 🐛 Bug Fixes

* **ai-chat:** 页面上下文随每条用户消息保留以命中提示词缓存 ([de950bb](https://github.com/mhaibaraai/movk-nuxt-docs/commit/de950bb799fa4f391902a602165e2ddc134dbfd9))
* **component-example:** 按 Vite environment 区分客户端构建 ([faac0a5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/faac0a5432a45443685d8b8c98d07a363d88f8d0))
* **mcp:** 明确工具与资源描述 ([2794452](https://github.com/mhaibaraai/movk-nuxt-docs/commit/279445236fb7365e428b0e8ec71bc59a1f01bc0d))
* **prose:** 暗色模式下保留代码块颜色色块 ([680dda8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/680dda8d126330f9d8bf77284418e849c2bf3797))
* **schema:** 为 github.casing 声明字面量联合类型 ([af0bc90](https://github.com/mhaibaraai/movk-nuxt-docs/commit/af0bc90cb83c19d28fb4894fca35e09f6e297cda))

### ⚡ Performance Improvements

* **mcp:** 服务端改用 nitro 专用的组件元数据入口 ([ea7e287](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ea7e287aa6ccbee4d5c196263fb380624b1e1a36))

### 📝 Documentation

* **agents:** 补充上游同步约定 ([651e4a0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/651e4a06420adaa718b9c8c5c250032d00aa431b))
* **mcp:** 同步示例工具说明 ([d486c29](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d486c293d24c3174a4edc138d2c2975cc42a4c8e))
* 示例模型更新为 Claude Sonnet 5.5 ([33f5aca](https://github.com/mhaibaraai/movk-nuxt-docs/commit/33f5aca99a9e071ee91bb8279b37d6ba8dce5adb))

### 📦 Build System

* **docs:** 构建前先生成 layer 类型配置 ([efce3d6](https://github.com/mhaibaraai/movk-nuxt-docs/commit/efce3d69862cb7bdd4149ad71aca0dd0fb41c69d))

### 🔧 Chores

* **deps:** lock file maintenance ([aa5ee48](https://github.com/mhaibaraai/movk-nuxt-docs/commit/aa5ee48de57e566e24f0ba7d2c44dc72ada0f631))
* **deps:** update all non-major dependencies ([2729e73](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2729e732e9b4d07deb00a8822471fca2557d3310))
* **deps:** update dependency minimark to v1 ([b9b3205](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b9b320550c8c17b084337e26b0ee97e856481fba))
* **deps:** update nuxt framework to ^4.6.0 ([5f9da66](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5f9da663ac52bf30fd6e9f996040f43519e554c2))
* **renovate:** 禁用 h3 主版本升级 ([a80db10](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a80db104a17d0d8f36b7212d921a80ae416f6552))

## [2.4.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.4.0...v2.4.1) (2026-09-24)

### 🐛 Bug Fixes

* **changelog:** 转义提交信息中的 MDC 行内组件语法 ([b9eba3d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b9eba3db43dc8660ba7a269420a56fccca9d6d93))
* **templates:** 迁移构建审批配置到 allowBuilds ([45d8d46](https://github.com/mhaibaraai/movk-nuxt-docs/commit/45d8d46c4a080b24d3f9a0baaebb156bcd9ade61))

### 🔧 Chores

* **deps:** update all non-major dependencies ([341ce59](https://github.com/mhaibaraai/movk-nuxt-docs/commit/341ce59a31d3fecd24b81f3e4545ed0c7db2f5c3))
* **deps:** 更新锁文件 ([0fb9bbc](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0fb9bbcfae8cf01bb2edfd6615a7d6ec657436ee))
* **templates:** 精简模板 VSCode 配置 ([be609fb](https://github.com/mhaibaraai/movk-nuxt-docs/commit/be609fb1cb9291826b0e87ac3f31d66f07b102cb))

## [2.4.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.3.0...v2.4.0) (2026-09-20)

### ⚠ BREAKING CHANGES

* **releases:** releases 内容文件移除 releases（API 地址）与 hero 字段，新增 prerelease、include；不再支持在 releases.md 中手写版本说明；/api/github/releases.json 返回结构改为 { tag, title, date, url, prerelease }
* **deps:** 运行环境要求 Node.js 22.5 及以上

### ✨ Features

* **mcp:** 精简组件元数据并支持 X-MCP-Tools 与 keywords ([175796c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/175796c323adf97ed48821a88f98d40c297f2249))
* **releases:** 重做版本发布页为按版本分页的文档式页面 ([54f5889](https://github.com/mhaibaraai/movk-nuxt-docs/commit/54f58898a140cb37aa0ab93ab2109b5910d1cb03))

### 🐛 Bug Fixes

* **ai-chat:** 页面上下文不再拼入系统提示词并规范 cookie 名 ([5647b5e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5647b5e05e86b2361687fd2505b577fd9109195d))
* **layer:** 同步 nuxt/ui 文档组件修复 ([7d077dc](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7d077dcbdb4ee2fe28da2ec1fa89918ea8afcb60))
* **mcp:** 修复提供给 AI 代理的原始 Markdown 输出 ([c36600d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c36600dc12e0b943e5259ce9cf4236118a43eb59)), references [#code](https://github.com/mhaibaraai/movk-nuxt-docs/issues/code)
* **PageHeaderLinks:** 移除无效的 text-neutral 类名 ([c2a53bf](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c2a53bfec6e74cdcceffcd575f9cdec9d794f883))

### 📝 Documentation

* **mcp:** 同步工具命名与 X-MCP-Tools、keywords 说明 ([fb893d8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/fb893d8597acc1ce348c70424ef8a83bd25c84fa))
* **releases:** 同步按版本分页的版本发布页说明 ([aab07fe](https://github.com/mhaibaraai/movk-nuxt-docs/commit/aab07fe8d7084c41523ee63abbf50b318bacfd48))

### 🔧 Chores

* **deps:** update all non-major dependencies ([07d08cb](https://github.com/mhaibaraai/movk-nuxt-docs/commit/07d08cbaeaae78c0df3f709758c37527729292c7))
* **deps:** update dependency mermaid to v12 ([e2bbefc](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e2bbefc9f502cdd7fa52cd37aa6357d1007ba5de))
* **deps:** update pnpm to v12 ([fe9b8d5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/fe9b8d51b5ded6fe9e589e0db45364215f939178))
* **deps:** 升级 layer 与根目录依赖 ([9221232](https://github.com/mhaibaraai/movk-nuxt-docs/commit/92212327d5e56071db87d7123cdb0246ac22db10))
* **deps:** 更新锁文件 ([3066fc7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/3066fc73d86b4d49f08a337248e8ec10c519311a))
* **deps:** 移除 better-sqlite3 依赖 ([cc4105f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/cc4105f72058ad4231730d90aaca44cacc8f3b52))
* **docs:** 更新 AI Chat 可选模型列表 ([83a8eb1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/83a8eb1c60130c802d75f06f87c739616ef44468))
* **lint:** 引入 eslint-plugin-better-tailwindcss 校验类名 ([43f72db](https://github.com/mhaibaraai/movk-nuxt-docs/commit/43f72db4c1adf6f64491ff259a01eec6a9f068bb))

## [2.3.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.2.2...v2.3.0) (2026-09-03)

### ⚠ BREAKING CHANGES

* **layer:** robots 分组改由模块注入，消费方若覆盖过 robots.groups
  需改为 robots.disallow；自定义过 /raw 路由或依赖 useCanonical 导出的
  消费方需同步调整。
* **ai-chat:** 移除 AI_GATEWAY_API_KEY、OPENAI_API_KEY、ANTHROPIC_API_KEY、
  DEEPSEEK_API_KEY、ALIBABA_API_KEY、ZHIPU_API_KEY 及 <PROVIDER>_BASE_URL，
  统一改用 AI_API_KEY 与可选的 AI_BASE_URL。需要接入非 OpenAI 兼容协议的厂商时，
  在消费方 server/plugins/ 中用 modelProviderRegistry.register() 注册。

### ✨ Features

* **ai-chat:** 统一为 OpenAI 兼容单提供商配置 ([e4eb9b7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e4eb9b731ae99900cc74db9103b2bf024b1b47b4))

### 📝 Documentation

* **agents:** 同步代理发现层实现说明 ([4b83dc3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4b83dc3b38e62eb23ed91f9225cb2ce9107a6dc7))
* **ai-chat:** 同步单提供商配置说明 ([da45418](https://github.com/mhaibaraai/movk-nuxt-docs/commit/da45418baaf4f8dea69b8eb8fecfbd3f67618799))

### ♻️ Code Refactoring

* **layer:** 代理发现层迁移至 nuxt-agent-discovery ([6371efa](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6371efaf8cebbcfc8b580724b4ae50fd630a1837))
* **mcp:** MCP 文档工具改用 [#agent](https://github.com/mhaibaraai/movk-nuxt-docs/issues/agent)-discovery 管道 ([ffc40bc](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ffc40bc288ebf31491fabcf12c52b6cf3b2d9c95)), references [#agent-discovery](https://github.com/mhaibaraai/movk-nuxt-docs/issues/agent-discovery)

### 🔧 Chores

* **deps:** lock file maintenance ([3308106](https://github.com/mhaibaraai/movk-nuxt-docs/commit/3308106a2e2839ccb4547a6107a2820da50baf8a))
* **deps:** update all non-major dependencies ([104a7d5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/104a7d5f97bc45a4ffe18550401d3504449f8859))
* **deps:** 升级 AI SDK 依赖并同步文档站模型示例 ([ce06d41](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ce06d4176125a6c4a34e7193db2e95a279140e9e))
* **deps:** 引入 nuxt-agent-discovery 与 @nuxtjs/sitemap ([f87053c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f87053ca5a8685b3d07b9323d9020ae7268b9481))
* **deps:** 更新依赖锁定文件 ([b41a661](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b41a66189c75b7405bf6bee63e30a17fca6e105b))
* **deps:** 移除多余的 AI SDK 提供商依赖 ([e48b95d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e48b95d55be429d7a6b4eb59e12832ebca3308eb))
* **docs:** 文档站切换至百炼直连并统一模型示例 ([3fc5316](https://github.com/mhaibaraai/movk-nuxt-docs/commit/3fc53169e55fd5348eafb03189e1ced480a424e3))

## [2.2.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.2.1...v2.2.2) (2026-08-28)

### 🐛 Bug Fixes

* **layer:** 修复 ComponentEmits 描述与标签不生效 ([1532446](https://github.com/mhaibaraai/movk-nuxt-docs/commit/153244612be6d0b97c69bc5acf4cdf62e27fde89))

### 📝 Documentation

* **agents:** 更新发布流程说明 ([fa73f91](https://github.com/mhaibaraai/movk-nuxt-docs/commit/fa73f91d71ccaaa321ea6d8c20123bccc29fb0bd))

### 👷 CI

* **release:** 通过 npm Trusted Publishing 迁移发包至 GitHub Actions ([bfc572c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bfc572c73933ccd4a92c5b75db03048047879656))

### 🔧 Chores

* **deps:** lock file maintenance ([11932ac](https://github.com/mhaibaraai/movk-nuxt-docs/commit/11932acf0e226d0071db87ef12cd4b75e1bda58c))
* **deps:** lock file maintenance ([6d193d1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6d193d10c0643009bebbe92d2b109adecefc8130))
* **deps:** update all non-major dependencies ([db4d59b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/db4d59b63632b74ab4f034fe9869b8f427f1a9ea))
* **deps:** update all non-major dependencies ([9dc0c0b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9dc0c0bad875b813a7e3f2b9d63ce864ba45e53a))
* **deps:** update all non-major dependencies ([6dd56d4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6dd56d48038cf70d9f3dc15ab919ea05642d463c))

## [2.2.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.2.0...v2.2.1) (2026-08-06)

### 🐛 Bug Fixes

* **css:** 合并消费方样式到唯一 Tailwind 编译根 ([5e638bf](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5e638bffaea9e9223d3b5efcf3f0c9cd67b96690))
* **icon:** 扩大组件图标扫描的文件类型范围 ([8e6a7d9](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8e6a7d915b6283ee175c053847e544dcd963ef0a))

### 🔧 Chores

* **deps:** update nuxt framework to ^4.5.2 ([e1894b6](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e1894b6cf11eef2a272109053ea2fd52b38b5c58))
* **deps:** 升级依赖版本 ([8eb2203](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8eb2203be979311cef39d59230683c33d2a8fe0f))

## [2.2.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.1.0...v2.2.0) (2026-08-05)

### ⚠ BREAKING CHANGES

* **theme:** useTheme() 不再返回 link、font、fonts。
* **ai-chat:** 全局组件 AiComark 重命名为 AiMarkdown，消费方需同步更新模板中的引用。

### 🐛 Bug Fixes

* **templates:** 更新案例预览截图为更紧凑的裁剪版本 ([6a9a38e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6a9a38ec00d1218815985427a55cc3277ca0f9ec))
* **templates:** 案例页面预览图改为完整展示避免裁切失衡 ([ca0a21c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ca0a21c7cccc56290174b2e4e6072a8e8f8cf58e))

### 📝 Documentation

* **skills:** 更新 review-docs 中的 comark 示例 ([9a05328](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9a0532815a3f5f41f835d3e421061be33fe53719))
* 同步字体不再支持运行时切换 ([4b87330](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4b873304b56d7966e028ce607a37e4d474898a61))
* 清理字体运行时切换的残留描述 ([bee7e8c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bee7e8c0d4ae82680743f918d068d8a3f18e1e04))

### ♻️ Code Refactoring

* **ai-chat:** 迁移 Comark 0.6 API 并重命名 AiComark 为 AiMarkdown ([1360fc8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1360fc8856757c5b0c68f8527c35bfc5d5dda8c9))
* **theme:** 删除 layer 自带的字体逻辑 ([bd68c99](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bd68c9946d3c060f35521a96aa8ed142c970e6e4))

### 📦 Build System

* 升级 pnpm 到 11.20.0 ([83785be](https://github.com/mhaibaraai/movk-nuxt-docs/commit/83785beca0a024093a71ede731c31a8b67a09611))

### 🔧 Chores

* **deps:** lock file maintenance ([8c4ba42](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8c4ba42b424d72cfe24670d281d3825def16197f))
* **deps:** 升级依赖 ([c3756aa](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c3756aa3d187f80421ef574bbca0ded10bfe5f4a))
* **deps:** 清理 lockfile 中的重复条目 ([999be3a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/999be3ab1babceac09a78db5ed25d563b0f3e83d))

## [2.1.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.0.6...v2.1.0) (2026-08-03)

### ✨ Features

* **content:** 补齐 ComponentSlots 与 ComponentEmits 的元数据渲染 ([99f9731](https://github.com/mhaibaraai/movk-nuxt-docs/commit/99f9731d91fc6449f3060712c5dfda9a026a518c))

### 🐛 Bug Fixes

* **content:** 恢复嵌套 schema 的数组/对象兜底 ([01a5697](https://github.com/mhaibaraai/movk-nuxt-docs/commit/01a5697e66537a748a5eee3d74df6fda4d838909))
* **content:** 适配 vue-component-meta 3.3.9 的 PropertyMetaSchema 联合类型 ([2efc74f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2efc74f54990c619ee7ed527aa8a8f916f3cdffd))
* **css:** 强制落盘 CSS 模板修复样式 404 ([f31fce9](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f31fce9e9beacdff745f253c0205e87c64e5d2d8))

### ⚡ Performance Improvements

* **build:** 关闭 Nitro source map 并启用 OG 图构建缓存 ([6903c1d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6903c1dcd5f2d2a12b986ab6365df00ecda98a62))

### 📝 Documentation

* **test-api:** 演示组件补充 defineSlots 与类型化 emits ([f6edc23](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f6edc23f4bdba41cad138520faab44490e752d7f))

### ♻️ Code Refactoring

* **ai-chat:** 改用构建期虚拟模块直连 MCP 工具并迁移到 ToolLoopAgent ([206f37e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/206f37efb5b1d2a10c697c9ded66989845acd8c2))

### 🔧 Chores

* **deploy:** 迁移至 Vercel 部署并接入分析组件 ([b3a55ab](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b3a55ab2d70b2fdd56bf34ab769600b846b40d09))
* **deps:** update all non-major dependencies ([ac14b91](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ac14b916df2d9de99436e74212486e5ae1b967b6))
* **deps:** update all non-major dependencies ([e9833a8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e9833a8181847237a854bbc797a76e74130c20d2))
* **deps:** update devdependency @release-it/bumper to v8 ([bdcf289](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bdcf289844382b3a28fb004fadbc88f54d33b15a))
* **deps:** update devdependency @release-it/conventional-changelog to v12 ([a010f7e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a010f7e1482353804ccbf8c2cbb7c27600c62185))
* **deps:** update devdependency release-it to v21 ([6446760](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6446760b203161b114aaf7dab8b8a6b418351092))
* **deps:** update nuxt framework to ^4.5.1 ([138e685](https://github.com/mhaibaraai/movk-nuxt-docs/commit/138e685fdbab4e9d53a308d80dcbc086a1bacd32))
* **deps:** 移除未使用的 @ai-sdk/mcp 依赖 ([2aebc03](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2aebc035884c6a98b9ada058fa37916f860ffd2b))

## [2.0.6](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.0.5...v2.0.6) (2026-07-23)

### 🐛 Bug Fixes

* **types:** 修复 TS 6 下 $prettier 注入类型退化为 unknown ([61b8692](https://github.com/mhaibaraai/movk-nuxt-docs/commit/61b86925ddc6107b571994103c6ddce9bb00fdeb))
* **vite:** 消除 optimizeDeps 无法解析的启动警告（NUXT_B7002） ([6fb90b2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6fb90b20e84f6655c47e9d726c8ba91735cf50e4))

### ♻️ Code Refactoring

* **types:** 使用 @unhead/vue 的 Link 类型收敛 canonical 链接声明 ([0dabd85](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0dabd85296292abe8a5caab2add813f165cf0071))
* **types:** 使用 @unhead/vue 的 Link 类型收敛 hreflang 链接声明 ([108a22b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/108a22b58db46e7420c902649c70aaf1ca56d98c))

### 🔧 Chores

* **deps:** update actions/setup-node action to v7 ([2cd3ca3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2cd3ca3b0fda0d6bc652413ac5e5d80f585f046c))
* **deps:** update dependency nuxt to ^4.5.0 ([c2212b2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c2212b27971941767271cc1a07b343e3c69cd18e))
* **deps:** 升级 nuxt 至 4.5、typescript 至 6.0 及相关依赖 ([45201c3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/45201c3d3a1ba1aa1848d1f8a50b575e04f7c3fc))
* **deps:** 升级依赖版本 ([268d65c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/268d65c3020862cfb460b5dce1a596e5a0f66bcd))

## [2.0.5](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.0.4...v2.0.5) (2026-07-17)

### 🐛 Bug Fixes

* **theme:** 修复图标集覆盖导致 star 图标丢失 ([8d925e3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8d925e3794ba842f2b45831224f12febfa06316b))

## [2.0.4](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.0.3...v2.0.4) (2026-07-17)

### ✨ Features

* **docs:** TOC 高亮采用 circuit 变体 ([6a67b40](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6a67b401b9fd1a6616d5becfed8bfbb338f59ad1))

### 🐛 Bug Fixes

* **ai-chat:** 禁用聊天面板 prose 标题锚点 ([a320e19](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a320e1990d24d832bdf52c35cf652f28d4bec421))

### 🔧 Chores

* **deps:** update all non-major dependencies ([f2781a7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f2781a79d001d655679b1439ced679354efbade2))
* **deps:** 升级 @nuxt/ui 至正式版 4.10.0 并更新 AI SDK ([9c6cef9](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9c6cef93951ae91e623a16ba4a5bb9472b4bf91b))
* **deps:** 升级 AI SDK 等依赖并引入 @nuxt/ui prerelease ([34fa7c7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/34fa7c776c87e7ca69862137c8f321789ffbcf78))
* **deps:** 回退 packageManager 至 pnpm 11.10.0 ([be04d22](https://github.com/mhaibaraai/movk-nuxt-docs/commit/be04d22eb333c9c614fd3cde66bf86e6e11c0f2c))
* **deps:** 回退 vue-tsc 至 3.3.5 ([3bb08fd](https://github.com/mhaibaraai/movk-nuxt-docs/commit/3bb08fd18d03c80b77f8e8017df8cc996f4eb148))

## [2.0.3](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.0.2...v2.0.3) (2026-07-08)

### ✨ Features

* **commit-changelog:** 支持关联多个源码文件 ([31ef830](https://github.com/mhaibaraai/movk-nuxt-docs/commit/31ef830856c32ed4289cc8e0516cdc8f5541b613))

### ♻️ Code Refactoring

* **ai-chat:** 简化关闭按钮点击处理器 ([a38143f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a38143fd33556fc18a1f9d6879d5fd3ae28c23ee))

### 🔧 Chores

* **deps:** 升级图标与图片渲染依赖，新增 vue-tsc 版本覆盖 ([47bda34](https://github.com/mhaibaraai/movk-nuxt-docs/commit/47bda34d44172ccfee59dcb5995b93234bf2f7de))

## [2.0.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.0.1...v2.0.2) (2026-07-08)

### ♻️ Code Refactoring

* **composables:** 数据驱动重构 header 导航并统一 active 判定 ([4b80009](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4b800096d3e88e521097252cda4952b7aa8a663a))
* **shiki:** 用外部包替换本地图标高亮 transformer 并升级依赖 ([a408edf](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a408edf4b55030d2ebc616831e2a89ad882a26df))

### 🔧 Chores

* **deps:** 升级 AI SDK 相关依赖并固定 compatibilityDate ([08bac92](https://github.com/mhaibaraai/movk-nuxt-docs/commit/08bac923dfcf1f158064009e880244567f2651df))
* **deps:** 升级 AI SDK 至 v7 并适配相关 API 变更 ([156ed2f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/156ed2fa1a76eb670c2f779b45059bf92be2d391))

## [2.0.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v2.0.0...v2.0.1) (2026-06-29)

### 🐛 Bug Fixes

* **composables:** 修复消费方启用 i18n 后 typecheck 报错 ([c9a7667](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c9a76676f25f3ccf692b87137fd33a7c40dd2797))
* **i18n:** 修复切换语言后侧边栏导航偶发不渲染 ([07b27a7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/07b27a7daab3f250c63f331adb652353159b133a))
* **navigation:** 修复侧边栏导航跨分节切换后未完全展开 ([a1bf903](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a1bf9031166eff39548cf78e0a90e2625ac1f563))

### 📝 Documentation

* 为文档页面添加版本标记徽章 ([47a3a1f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/47a3a1fa02ba32bb36401264f91556859cbabe61))

## [2.0.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.19.10...v2.0.0) (2026-06-29)

### ✨ Features

* **ai-chat:** 打开面板时自动聚焦输入框 ([783e0a1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/783e0a15edcafb3bd8ee7234a3e3e735bf35e603))
* **i18n:** releases/templates 内容集合支持多语言 ([693acd2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/693acd29152c346180dbe365336b2b2dbeffaaae))
* **i18n:** 新增英文 releases/templates 内容文件 ([4af5b5c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4af5b5c168f5a72d3a162895f80792eab7f8b360))
* **nav:** 支持导航与页头徽标 ([3801865](https://github.com/mhaibaraai/movk-nuxt-docs/commit/3801865d167e9f1865bb164340343d3f4b61382d))
* **templates:** 新增模板展示页能力 ([0a50b30](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0a50b3053b5e10d61112fae56ad644fc0a132f00))
* 添加基于 @nuxtjs/i18n 的 opt-in 多语言支持 ([2c017b9](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2c017b964950ad6f975956df19235ec1b9b37f7d))

### 🐛 Bug Fixes

* **ai-chat:** 修复 watch 侦听源误用 window.open 导致弹出 about:blank 标签页 ([3e69809](https://github.com/mhaibaraai/movk-nuxt-docs/commit/3e69809325cc74a74311a3b89561aae86650cfc5))
* **header:** 移除多余的垂直分隔线 ([7564fec](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7564fec2fda978290a7a9c8ca0fa25ad6f0f37f8))
* **search:** 搜索面板隐藏时不卸载以保留状态 ([61b6709](https://github.com/mhaibaraai/movk-nuxt-docs/commit/61b6709969b7685d6fe4a051d5bc14fb477bcbc4))

### 📝 Documentation

* **agents:** 更新 i18n 内容集合说明 ([ec8a748](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ec8a748e650fb2e06dee04b9f6f8ccce013d5303))
* 添加表情符号以增强文档可视化效果 ([960e8e3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/960e8e3f45befb6d63e9c457acea339331e2ad96))

### ♻️ Code Refactoring

* 改进语言切换器的条件渲染和加载状态 ([06650cf](https://github.com/mhaibaraai/movk-nuxt-docs/commit/06650cf3a5a0a28bd2b6231b74af50b5915ac8a0))

### 🔧 Chores

* **deps:** update actions/cache action to v6 ([f220394](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f22039404a9893a1e7c24cdb665036446f302b04))
* **deps:** update devdependency eslint to ^10.6.0 ([4b5f13e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4b5f13e109cb21b6b417e71a39f2aa62f1b057c0))
* **deps:** 升级依赖并更新 pnpm 至 11.9.0 ([5571575](https://github.com/mhaibaraai/movk-nuxt-docs/commit/557157590863ec3437073490f117b16499d4efe3))
* 更新依赖包版本 ([9f5585d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9f5585d6cc066ac257543dcee82fb421f9d9397f))
* 更新依赖包版本 ([6eae1ed](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6eae1edbd709d0dd5af2e4dd789caf1233e026fb))

## [1.19.10](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.19.9...v1.19.10) (2026-06-22)

### ✨ Features

* **logo:** 替换站点 Logo 为可复制的 SVG 组件并动态生成 favicon ([b9f9a50](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b9f9a500eb3b038e7c1c96c9dab1d085f9457dc4))

### 🐛 Bug Fixes

* **raw:** 移除 raw 与 sitemap 路由中的动态时间戳字段 ([33457ff](https://github.com/mhaibaraai/movk-nuxt-docs/commit/33457ffa48ed9e292b4d2c0d1c7729c2ae464db5))

### 📝 Documentation

* **getting-started:** 在介绍页新增 @movk/mapbox 生态卡片 ([f225952](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f2259522effdb3dd8308dd84d657336504594c4a))

### 🔧 Chores

* **deps:** lock file maintenance ([33abd0f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/33abd0f4aaa7e1e2dc97bef5322106db4367f133))
* **deps:** update actions/checkout action to v7 ([17d35ec](https://github.com/mhaibaraai/movk-nuxt-docs/commit/17d35ec7a71f852000ce01dcc14c4a73ce64ae1d))
* **deps:** 升级依赖版本并更新 pnpm 至 11.8.0 ([238d8fd](https://github.com/mhaibaraai/movk-nuxt-docs/commit/238d8fdb8eceead095e612a53a82d23ffc3ac125))

## [1.19.9](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.19.8...v1.19.9) (2026-06-13)

### ⚠ BREAKING CHANGES

* **layer:** @nuxt/content 改为 peerDependency，消费方需显式安装 @nuxt/content

### 🐛 Bug Fixes

* **css:** 重命名 CSS 模块名称避免命名冲突 ([2f7f9de](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2f7f9de83488f01da1f6181a2bbb9e9fbf6278b4))
* **layer:** 将 @nuxt/content 移至 peerDependencies ([ac928a4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ac928a4dd8c7d828b9dca318771e8e50b5081667))

### 📝 Documentation

* **installation:** Layer 集成补充 @nuxt/content 安装与说明 ([5d55a96](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5d55a965acbf3afc44ae8c158849d7ca0147acc2))

### 🔧 Chores

* **deps:** update all non-major dependencies ([1efa034](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1efa0340a9f5328170585279ba9fee8597c30226))
* **deps:** update nuxt framework to ^4.4.8 ([03d8e08](https://github.com/mhaibaraai/movk-nuxt-docs/commit/03d8e08eecda580662f6fecda7d6be242256140e))
* **deps:** 升级依赖版本 ([a1b4d14](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a1b4d145c87deb930a73314030048ca9e862e49e))
* **deps:** 升级依赖版本并简化区块提取逻辑 ([96a9328](https://github.com/mhaibaraai/movk-nuxt-docs/commit/96a9328f713d4e7a2ca04c06111b55b17095841c))

## [1.19.8](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.19.7...v1.19.8) (2026-06-06)

### ✨ Features

* **ai-chat:** 新增内置模型提供商直连 ([53f84c3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/53f84c394a0bb4cd9715a6f9508324f40adf318d))

### 📝 Documentation

* **ai-chat:** 补充内置提供商与环境变量说明 ([0e1bcfc](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0e1bcfc2ce54434bffc21b84885bfa826df2a9c6))

## [1.20.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.19.7...v1.20.0) (2026-06-06)

### ✨ Features

* **ai-chat:** 新增内置模型提供商直连 ([53f84c3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/53f84c394a0bb4cd9715a6f9508324f40adf318d))

### 📝 Documentation

* **ai-chat:** 补充内置提供商与环境变量说明 ([0e1bcfc](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0e1bcfc2ce54434bffc21b84885bfa826df2a9c6))

## [1.19.7](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.19.6...v1.19.7) (2026-06-05)

### 🐛 Bug Fixes

* **layer:** 移除 layer 注入版本号，改由消费方提供 ([80cfd66](https://github.com/mhaibaraai/movk-nuxt-docs/commit/80cfd665ec9563bda9e673f75a942aefa2bb968e))

## [1.19.6](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.19.4...v1.19.6) (2026-06-03)

### 🐛 Bug Fixes

* **layer:** 修复侧边栏长菜单滚动穿透并提层 Hero 背景 ([d12b49f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d12b49f7c10e9f5ebc338b5e36314caf69538ca8))
* **layer:** 移除 landing 模板的 prose=false 以恢复默认排版 ([6b06671](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6b0667181db841f7a5ce505f6c6064c391b16b9f))

## [1.19.5](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.19.4...v1.19.5) (2026-06-03)

### 🐛 Bug Fixes

* **layer:** 移除 landing 模板的 prose=false 以恢复默认排版 ([6b06671](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6b0667181db841f7a5ce505f6c6064c391b16b9f))

### 🔧 Chores

* **deps:** 关闭最小发布时长策略并更新锁定文件 ([5e6406c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5e6406c72df778a5e51060e608344fb7f4902d0e))
* **deps:** 升级 nuxt、@movk/core、ai-sdk 及 shikijs 等依赖 ([21ee049](https://github.com/mhaibaraai/movk-nuxt-docs/commit/21ee049c40543a5d3f902284e64ca249301be608))

## [1.19.4](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.19.3...v1.19.4) (2026-06-02)

### ✨ Features

* **layer:** 为 ComponentExample 新增 clientOnly 预览选项 ([1c9947a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1c9947ab6075b0baeda9aa9321268f6433064d6d)), closes [#285](https://github.com/mhaibaraai/movk-nuxt-docs/issues/285)
* **layer:** 新增侧边栏导航过滤功能 ([b5a609c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b5a609c8a06afb1e386fe6ae872f58c7baaf0f28)), closes [#top](https://github.com/mhaibaraai/movk-nuxt-docs/issues/top)

### 📝 Documentation

* 补充侧边栏过滤配置与修正 Aside 组件说明 ([a251938](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a251938beb9e2e1a7e0dd467026e5b077dd0ad8e))

### 🔧 Chores

* **deps:** lock file maintenance ([601a8fd](https://github.com/mhaibaraai/movk-nuxt-docs/commit/601a8fddc63e4373a5a28a0c741e0200a44e7794))
* **deps:** update all non-major dependencies ([f634d24](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f634d245fc1ee7547f7572a45e1d54bf31c00ff1))
* **deps:** 升级依赖至最新版本 ([463e20e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/463e20e2190e9423feb2e9fd308ee0ed18101ba0))
* **layer:** 更新 AI Chat 默认模型与服务商图标 ([6547fab](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6547fab6ee8c25b0f36e68dfbdd1ccecc0369cbf))

## [1.19.3](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.19.2...v1.19.3) (2026-05-26)

### 🐛 Bug Fixes

* **skills:** 修复 server routes 类型推断导致消费工程 typecheck 失败 ([f8a3362](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f8a336204fc4a067207f03181c24bb3dbc0eb08e))

## [1.19.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.19.1...v1.19.2) (2026-05-25)

### ✨ Features

* **layer:** 新增 ComponentCode 组件与 component-code MDC 块 ([d321385](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d321385bc6562ad4e2f9120ef3287a83be51d0dd))

### 🐛 Bug Fixes

* **layer:** 将 skills NitroRuntimeConfig 类型增强迁出模块入口 ([1aac952](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1aac952d5d89bb6a8bbbeea5e45c700fe9d21a5e))

## [1.19.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.19.0...v1.19.1) (2026-05-25)

### ✨ Features

* **layer:** 新增 ComponentExampleExtras 扩展槽位 ([d97cfcc](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d97cfcc5db68eb88ecf1bec19e1d55c33e122f4b))

### 📝 Documentation

* **skills:** 补充内置 Skills 说明 ([9e7f10e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9e7f10e3cd71060651ea24575aecb94e5528ff20))

### 🔧 Chores

* **deps:** lock file maintenance ([81694c8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/81694c81eccbbfb6c439b38078cb3c1de8177893))
* **deps:** update all non-major dependencies ([4c09659](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4c09659fde9598239d01fdccfec5d69d60b000ef))

## [1.19.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.18.6...v1.19.0) (2026-05-22)

### 🔧 Chores

* **deps:** lock file maintenance ([f95de71](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f95de715dce78c147ddbbb729facd647f70298de))
* **deps:** 更新依赖并锁定文件维护 ([c99ec03](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c99ec03d9d71d32ff03e753533c131e65d92ba0b))

## [1.18.6](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.18.5...v1.18.6) (2026-05-21)

### 🐛 Bug Fixes

* **theme:** 修复配置标签名称错误 ([b5f9f5b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b5f9f5bc8f51be9e1def292753e277efa022da7d))

### 🔧 Chores

* **deps:** lock file maintenance ([743132c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/743132caef1bfed2b73f7011b0a5602b96a037b8))
* **deps:** update all non-major dependencies ([b39fccf](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b39fccf94e67d59f5fa38022a379e2c2d75d7d6e))
* **deps:** update all non-major dependencies ([294ea6b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/294ea6b3f9e252d55efd6379438d68130327708d))
* **deps:** update nuxt framework to ^4.4.5 ([8519197](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8519197dd006eeb01ecb145ae236d00a02d32609))
* **deps:** update nuxt framework to ^4.4.6 ([bd47765](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bd477658e02ac249f6dc5185ef26ee557a870a46))
* **deps:** update pnpm to v11 ([898dc7f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/898dc7f24f909d5ac2b987d0d713982acf8668b8))
* **deps:** 升级 AI SDK 及 @movk/core 依赖版本 ([a3763e9](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a3763e9b1e2d9c2b268f7f5ec4251adda3201d7c))

## [1.18.5](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.18.4...v1.18.5) (2026-05-08)

### 🐛 Bug Fixes

* **docs:** 修复 Mermaid 图表页 component-props 元数据查找失败的警告 ([5a1c71c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5a1c71cef8b002a5cba81165d6cf4fc6fb65c795))
* **layer:** 关闭 axe-core preload 避免 dev 控制台告警 ([ac7d401](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ac7d401613bea5bb17268e6350b5c579903431fa))
* **layer:** 对齐 error.vue 与 app.vue 的 search handler ([e0afe82](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e0afe8280cf8686c7f13cee886e3fd66245c9f0f))

### ♻️ Code Refactoring

* **layer:** 抽离导航接口并复用 useTheme 头部配置 ([ce2fa7a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ce2fa7a06413bfa3c627a6068085efc50f737315))

### 🔧 Chores

* **deps:** 更新 pnpm-lock.yaml 依赖锁定版本 ([fbcdd3c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/fbcdd3c162cc9b657e0165ce442c49b5c3df3187))

## [1.18.4](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.18.3...v1.18.4) (2026-05-07)

### ✨ Features

* **og:** 自定义 NuxtSeo.takumi 模板并替换内置组件引用 ([abe604d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/abe604d394cb4bcfbbd718d07ca927848ac84c93))
* **og:** 自定义 OG 图模板支持 siteName 并恢复封面图引用 ([7233d4f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7233d4fc9f45cc6979a4b9ec57109204242396bf))

## [1.18.3](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.18.2...v1.18.3) (2026-05-07)

### ✨ Features

* **raw:** 输出页面 SEO 元数据 ([62d4a8e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/62d4a8e255da8579e9c4379eb1f3e5dead43a788))
* **seo:** 集成 nuxt-schema-org 并重构 SEO 元数据 ([ff3f82f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ff3f82f1d6899dba8b28e3c29d69899ed848892a))

### 🐛 Bug Fixes

* **og:** 使用内置 Takumi 图片模板 ([0bec42a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0bec42ab73be639442147bcc6d13b79d96079ebc))
* **theme:** 用 MutationObserver 替代 requestAnimationFrame 等待颜色样式挂载 ([5ffc108](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5ffc108ed4da686d9a2d88cd1dea4c9c9c4527b3))

### 📝 Documentation

* **agents:** 重写架构说明，覆盖 server 目录与 vite:extendConfig 细节 ([a47efe8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a47efe89a133ce9493be7873a2cfd863e1906338))
* **content:** 补齐页面 SEO 元数据 ([c3ac93c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c3ac93ca40348f4a3b1b80a7ff5561329f1ec57a))
* **readme:** 新增英文 README 并补充语言切换徽章 ([1184683](https://github.com/mhaibaraai/movk-nuxt-docs/commit/11846839a5968d1546256732e29feffb52359e7c))
* **skills:** 将 create-docs 与 review-docs 全套文档英化 ([62971f2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/62971f27e81aefe8ee7a03075bf9efd5047aa6ea))

### ♻️ Code Refactoring

* **layer:** 显式类型化模块定义并补充 meta.docs 链接 ([44110a6](https://github.com/mhaibaraai/movk-nuxt-docs/commit/44110a6a8902300256e3d51eb1203c93139f1ee1))

### 🔧 Chores

* **ai-chat:** 更新可选模型列表并替换示例截图 ([19042da](https://github.com/mhaibaraai/movk-nuxt-docs/commit/19042daab773d889e67e5dfb0d7c8a480cc53954))
* **deps:** 升级 pnpm 至 11.0.8 并简化构建依赖与 renovate 配置 ([8335fde](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8335fded68c02035f15fd9a314c794eac580d3b8))

## [1.18.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.18.1...v1.18.2) (2026-04-29)

### 🐛 Bug Fixes

* **theme:** 修正主题字体加载方式 ([1f761e1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1f761e105e0080eee5c10e233d65717cdc028c24))

### ♻️ Code Refactoring

* **theme:** 改用 CSS 变量直接注入主题设置 ([963e858](https://github.com/mhaibaraai/movk-nuxt-docs/commit/963e8584f5243a460696a45d071b33093f2caf12))

### 🔧 Chores

* **deps:** update dependency nuxt-og-image to ^6.4.8 ([c510982](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c51098282ecd1a8ff5822cd8a47f3158c6dd35ee))
* **deps:** update dependency pkg-types to ^2.3.1 ([23d0bdf](https://github.com/mhaibaraai/movk-nuxt-docs/commit/23d0bdf8f77b3d7cdfe207fdfc6ef3188041755e))
* **deps:** update iconify ([e9dd2c7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e9dd2c7e15aca745864a2f7a693a216471267312))
* **deps:** update nuxt ([ea8b1fa](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ea8b1faee0a44119ef4e4a7f9af35f96b6b1ba89))

## [1.18.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.18.0...v1.18.1) (2026-04-25)

### 🐛 Bug Fixes

* **theme:** 调整主题样式注入优先级 ([be3590a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/be3590a9486229a089b16f0a387c1412404779a3))

### 📝 Documentation

* 重设计 AI 问答引导 ([2b2e93e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2b2e93e3fe9d65aed2391c701d46d1bc9c6a4851))

### 🔧 Chores

* **deps:** update dependency @nuxt/ui to ^4.7.0 ([fd097e2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/fd097e2c1a11475a52bd7bee23173895f5eebe56))
* **deps:** update pnpm to v10.33.2 ([eae7f27](https://github.com/mhaibaraai/movk-nuxt-docs/commit/eae7f27951162b5b916d782f8fe13311d2aac087))
* **deps:** 更新依赖锁定版本 ([83cfc00](https://github.com/mhaibaraai/movk-nuxt-docs/commit/83cfc0008eb21e7e8ecb648f81029b66ac1226f4))

## [1.18.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.17.7...v1.18.0) (2026-04-24)

### ✨ Features

* **agent:** 添加 Agent 发现入口 ([b952628](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b952628f29b8e06860e0cfd93674426ccdcab408))
* **ai-chat:** 使用 Comark 渲染流式消息 ([c510bba](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c510bbaa168219cf7b209ac7cd4d385bc631b95f))
* **markdown:** 优化 LLM 可读文档输出 ([4434137](https://github.com/mhaibaraai/movk-nuxt-docs/commit/44341373c874c23673abebb2534bd9220c9b4af3))
* **mcp:** 重构内置文档工具 ([5f85adf](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5f85adf4347e818731c54496791d7b56e3abd916))
* **raw:** 添加首页 Markdown 原文入口 ([7c2e5e8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7c2e5e8eb78e74a7e6553f9a2d16253fe0f87344))

### 🐛 Bug Fixes

* **raw:** 修正文档原文规范链接 ([e7d32b7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e7d32b7fd9862663e6542124967d267e3e31c0a4))
* **theme:** 稳定主题设置注入 ([1c381ff](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1c381ff9d13593b3af2cdfdbe18df96a28eb49c9))

### 🔧 Chores

* **deps:** update all non-major dependencies ([163dd10](https://github.com/mhaibaraai/movk-nuxt-docs/commit/163dd10b15786b13d9fabf2cf2b70c4a85fe8466))
* **deps:** update dependency @iconify-json/lucide to ^1.2.103 ([b7af3a7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b7af3a78ad2d322f554b1dfc2a38609e0a0d0927))
* **deps:** update dependency @nuxtjs/robots to ^6.0.8 ([a095b67](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a095b67e108e8eb9916841fb2484be6cc7433f95))
* **deps:** update dependency nuxt-og-image to ^6.4.7 ([4b30b97](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4b30b97acc4952882d8dccafec2a7b6dd2d3a572))
* **deps:** update dependency tailwindcss to ^4.2.4 ([d91a1d1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d91a1d15faa8042fcb78b5639f3f4c4b7f88d559))
* **deps:** update devdependency release-it to ^20.0.1 ([71786f6](https://github.com/mhaibaraai/movk-nuxt-docs/commit/71786f67be101d8e02120d2f6df775ccec3de9a1))
* **deps:** update iconify ([433523a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/433523a203d817fd99ea17e8706d843346a7e4dc))
* **deps:** update nuxt ([017179b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/017179baf57a775d87c83d435c02978476f62111))
* **deps:** update pnpm/action-setup action to v6 ([7b9d9d2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7b9d9d2451dc264d127da88849225fe39c48701e))
* **deps:** update takumi to v1 ([fc738c2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/fc738c225d7fd29dfffbb2bc1f665120621311a6))
* **deps:** update vue-tsc to ^3.2.7 ([4ec108b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4ec108b3193a05cf75071c8dc7e74e7a1e45be1c))
* **deps:** 更新文档依赖 ([52a5ed4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/52a5ed4e22512681392ef5e76c6710a5121d5971))
* **prettier:** 更新 worker 使用的 CDN 版本 ([4da354a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4da354a68beb25e67c76ab6c78a8c8b6b17d651e))

## [1.17.7](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.17.6...v1.17.7) (2026-04-10)

### 🐛 Bug Fixes

* **module:** 修复 `updateSiteConfig` 的类型报错 ([9ad96f6](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9ad96f686db89fb2cf04c3fb44c997e7a39c1795))

### 🔧 Chores

* **deps:** update ai-sdk ([5ef90bb](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5ef90bbecb083009d63a84beab3ee67ffaca58dd))
* **deps:** update all non-major dependencies ([423bf6d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/423bf6d5469988196c016ce7a5522e511f3254f8))
* **deps:** update dependency nuxt-og-image to ^6.3.6 ([97bf671](https://github.com/mhaibaraai/movk-nuxt-docs/commit/97bf671964e3ded6901dcfb55cd356625631a0be))

## [1.17.6](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.17.5...v1.17.6) (2026-04-08)

### 🐛 Bug Fixes

* 修正 Mermaid 组件路径引用 ([e99118e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e99118ed2ee8ff28e3db8481ba647a203b75e59c))

### ♻️ Code Refactoring

* **fonts:** 简化阿里巴巴普惠体字体配置 ([37d78e0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/37d78e09d49a1a9c3bcfd57ac9a1e8aec3782238))

## [1.17.5](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.17.4...v1.17.5) (2026-04-08)

### 📝 Documentation

* **mcp:** 更新至最新版本支持 ([c609828](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c609828c4300b4b731d102e342bccf5e711b6d80))
* 改进页面提示词用于 AI 工具 ([9186ee3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9186ee3e537d60dceeedffedc8943942f8e459d9))

### 🔧 Chores

* **deps:** update ai-sdk ([a477656](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a477656e67b9809c62b9ac885b97c373fcc67f90))
* **deps:** update dependency nuxt-og-image to ^6.3.3 ([f7c39b5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f7c39b54e20e6d7c16cae7f5e42adb6cdb4f7b28))
* **deps:** 更新依赖锁文件 ([9b1fa5a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9b1fa5a70418a012611882944070570cf905c4cf))

## [1.17.4](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.17.3...v1.17.4) (2026-04-07)

### 🐛 Bug Fixes

* **ai-chat:** 统一本地存储键名为 kebab-case ([efc8c9e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/efc8c9e0839c7ea078c444c2e5ad0992c011dfb5))

### 🔧 Chores

* **deps:** update ai-sdk ([6f1b6fa](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6f1b6fa9db6719ebd40600ba46099f71f2150010))
* **deps:** update dependency @iconify-json/simple-icons to ^1.2.77 ([66d8f28](https://github.com/mhaibaraai/movk-nuxt-docs/commit/66d8f286b74f2d425749f3536c465007d74e01d4))
* **deps:** update dependency @nuxtjs/mcp-toolkit to ^0.13.4 ([a7b35ba](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a7b35ba620b8d000514555391855c4d1e2470548))
* **deps:** update dependency defu to ^6.1.7 ([fa22466](https://github.com/mhaibaraai/movk-nuxt-docs/commit/fa22466c82d2b18b7c08ca6a2cbf5dc9c9dea149))
* **deps:** 更新依赖版本 ([a580fad](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a580fad1d9667e7f978b8e818000bcee2a71dc8f))

## [1.17.3](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.17.2...v1.17.3) (2026-04-06)

### 🐛 Bug Fixes

* **layer:** 统一 localStorage key 前缀为 kebab-case 格式 ([ff08c85](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ff08c85feb4d9462df9b0803f38d7bf15056566d))

## [1.17.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.17.1...v1.17.2) (2026-04-04)

### 🐛 Bug Fixes

* **layer:** 补全 AppConfig 类型声明并修复 defu 类型兼容性 ([36ee1d5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/36ee1d5e90301c8d4022331d9f165808b12bd27b))

## [1.17.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.17.0...v1.17.1) (2026-04-04)

### 🐛 Bug Fixes

* **docs:** 修复预渲染时的两处 404 断链 ([b379280](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b37928005c04c50dffdf21142941db5ac650723f))
* **layer:** 将 providers 目录加入 npm 发布白名单并移除 sitemap 预渲染路由 ([dc036b1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/dc036b155037cd04b226b44e6d5d4bf4a23bff95))

## [1.17.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.16.3...v1.17.0) (2026-04-04)

### ✨ Features

* 优化 AI Chat 布局与交互体验 ([9fe0d9e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9fe0d9e68b6649575212d4943225777c8ad712f9))

### 🐛 Bug Fixes

* **layer:** 修复阿里普惠体字体权重映射过滤 ([ed33392](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ed3339292e1869f12cf842517c76c2b100cbd589))
* 修复 AI Chat 用户消息渲染与布局隐藏问题 ([5820bda](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5820bda67d07e05a0b57cd3696050b5592c0adef))
* 将 ThemePicker 中的相对链接替换为 Nuxt UI 文档绝对链接 ([0f3801b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0f3801b0440feb6561252173a42bbf2687af709f))

### 📝 Documentation

* 全面提升文档质量，修复截断内容并优化 SEO 元数据 ([a2833fb](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a2833fba6dcdd93c33dd9f757a80b28263a1d9f9))
* 同步 docus PR [#1297](https://github.com/mhaibaraai/movk-nuxt-docs/issues/1297) 文档与 skills 说明 ([83e48d0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/83e48d0bcefb75045fd0d4380c82b2342455a097))
* 更新 README.md，添加 AI 助手技能及一键安装说明 ([7ef84d2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7ef84d2cf405afda26e9135fda77d2a2968facb9))

### 🔧 Chores

* **deps:** update dependency @nuxt/ui to ^4.6.1 ([030ff1e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/030ff1e98024850ceaf145e975f9c439f8235125))
* **deps:** update dependency @nuxtjs/mcp-toolkit to ^0.13.1 ([19fec6f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/19fec6f147ac7685e00c5a99ad221a6dbd445392))
* **deps:** update dependency nuxt-og-image to ^6.3.2 ([cf2f9f4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/cf2f9f4611ea0b46840e2d68e24dda092f124a40))
* **deps:** update dependency reka-ui to ^2.9.3 ([b979da5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b979da537f0b7c8d867efef25459146c969ef455))
* **deps:** update devdependency eslint to ^10.2.0 ([c48e852](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c48e852b9c00c8254c1f12ef04fcd33ee34d8191))
* **deps:** update devdependency typescript to v6 ([765d252](https://github.com/mhaibaraai/movk-nuxt-docs/commit/765d252665e1207328d3451196a16480272c16d2))
* **deps:** update nuxt ([ee49718](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ee4971808822a2d868cc52fad28ec1d482ec4408))

## [1.16.3](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.16.2...v1.16.3) (2026-03-30)

### 🐛 Bug Fixes

* 修复 aiChat 配置访问的类型安全问题及 GitHub API 非空断言 ([c737cd4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c737cd4d379f264c2028399c368b66d7200caa61))

## [1.16.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.16.1...v1.16.2) (2026-03-30)

### ♻️ Code Refactoring

* 使用 updateSiteConfig 替代直接赋值并调整模块注册方式 ([f5b5881](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f5b58815286ec910ce3808db6cb67603e9207fbe))
* 合并 config 模块至 module.ts 并添加 robots 配置 ([43cebdd](https://github.com/mhaibaraai/movk-nuxt-docs/commit/43cebddba8f8ad2db8cd7ddc3ae9c5f48219f9e9))

## [1.16.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.16.0...v1.16.1) (2026-03-29)

### 🐛 Bug Fixes

* 升级 nuxt-og-image 至 v6.3.0 并启用 zeroRuntime 模式 ([2773c0d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2773c0de8906b3127d1aa264513956c387dedd47))

### ♻️ Code Refactoring

* 迁移废弃的 MCP 工具响应 helper 并更新工具图标 ([6fc8817](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6fc8817c1d53f1c516d02b3f82b88ffb3cbd5b20))

## [1.16.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.15.0...v1.16.0) (2026-03-28)

### ✨ Features

* 移动 Mermaid 组件 ([89d74ae](https://github.com/mhaibaraai/movk-nuxt-docs/commit/89d74ae3f88cd012830f5ec1a77bbce1aeb5da93))

### 🐛 Bug Fixes

* 修复 OgImage 字体加载并添加静态资产支持 ([891c8e0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/891c8e08327af4cffef759b1826e2ecbf997f228))

### ♻️ Code Refactoring

* 将 mermaid 和 a11y 合并为统一模块并内置 ProsePre ([4207626](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4207626d12e0920b9172ea7df0a8d0afc23fd879))

### 🔧 Chores

* 升级依赖版本并同步 pnpm 版本 ([f8913a8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f8913a852d64630ad700ffc1fdfced8f2431fa5b))
* 同步 pnpm-lock.yaml 依赖版本说明符 ([4a0c67d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4a0c67d12b81747811feec793fef56aefe8ce922))

## [1.15.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.14.2...v1.15.0) (2026-03-24)

### ✨ Features

* 升级 @nuxt/ui 至正式版，默认字体切换为 Public Sans（回退 Noto Sans SC），通过 Bunny Fonts 加载 ([4f0e4a9](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4f0e4a9))
* 升级 nuxt-og-image 至 v6，迁移至自定义 Takumi 风格 OgImage 组件 ([d93878c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d93878c))
* AI Chat 移除 OpenRouter 支持，统一使用 @ai-sdk/gateway ([489c644](https://github.com/mhaibaraai/movk-nuxt-docs/commit/489c644))
* 重构主题系统，新增 `theme.font` 字体配置项 ([80a62cc](https://github.com/mhaibaraai/movk-nuxt-docs/commit/80a62cc))
* 将 @vueuse/nuxt 添加至 layer ([36d15df](https://github.com/mhaibaraai/movk-nuxt-docs/commit/36d15df))

### ♻️ Code Refactoring

* 重构 AI Chat 模块，简化配置并优化组件结构 ([ed4fc24](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ed4fc24))
* 重构 layer 核心模块和组件 ([0330617](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0330617))
* 移除 useAnalytics composable ([c93eb76](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c93eb76))

### 🐛 Bug Fixes

* 修复 GitHub API handler 在无 token 时缓存空结果的问题 ([d15df15](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d15df15))
* 完善 OG Image 标题样式并添加 Twitter Card 元标签 ([8389e1a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8389e1a))

### 🔧 Chores

* 更新所有非主版本依赖 ([70ded15](https://github.com/mhaibaraai/movk-nuxt-docs/commit/70ded15))

## [1.14.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.14.1...v1.14.2) (2026-03-09)

### 🐛 Bug Fixes

* 修复悬浮输入框遮挡左侧菜单点击事件 ([d8ec0bd](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d8ec0bd01c16088e72404fd6ac5eedfbb787ec68))

### 🔧 Chores

* **deps:** lock file maintenance ([14b91e2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/14b91e291da9e5344711a7e2edcc9b4ca63e387b))
* **deps:** update all non-major dependencies ([6d3e4c2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6d3e4c2a9ab9d7a7ea7f578c1fdbe2c44095ca21))
* **deps:** update devdependency @nuxt/devtools to ^3.2.3 ([cb0ea0c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/cb0ea0cf91972210bea693f0af435ba73bff8eea))

## [1.14.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.14.0...v1.14.1) (2026-03-05)

### 🐛 Bug Fixes

* 修复 AI 聊天模型选择器宽度不自适应问题 ([b231613](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b231613ec916c0e3d3b5ccae51de5566d7e31e25))

## [1.14.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.13.1...v1.14.0) (2026-03-05)

### ✨ Features

* 配置 @nuxt/ui 主题色彩并升级 pnpm 版本 ([6fd2589](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6fd25899849aa3f8d8a023ee54739e2aa01227b6))
* 集成 shiki-transformer-color-highlight 并优化图标高亮样式 ([ceebb87](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ceebb87f46dcc7dcb25275b55af7fb7ff0908690))

### 🐛 Bug Fixes

* 使用 Nitro serverAssets 替代运行时文件读取修复 Vercel 部署 404 ([0cb2b89](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0cb2b891ebd668178b23b18784e6fa843403d53f))

### ♻️ Code Refactoring

* 重命名组合式函数并优化 MCP 文档与 GitHub API ([8e207c2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8e207c2d08764a79a4031ea102c16c6393cbe0b0))

### 🔧 Chores

* 升级依赖并修复 llms.contentRawMarkdown 配置位置 ([d0a390a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d0a390ad1e800acd958a8ede06fc4cb2e2fdb3d0))
* 更新 AI SDK 依赖并重构模块加载方式 ([b6bcb1e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b6bcb1e5b16e8cdfa156577876fc68dcc0c1fc5f))
* 移除 minimark 依赖并实现自定义 stringifyMinimark 工具函数 ([cc3eceb](https://github.com/mhaibaraai/movk-nuxt-docs/commit/cc3eceb73a2869be3ba6b03ce8775c803e9504c9))
* 移除 Vercel 部署部分的 Node 版本支持说明 ([f3c972a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f3c972a15ffb7916c44b38a44f358a29b3ed1c61))

## [1.13.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.13.0...v1.13.1) (2026-02-26)

### ✨ Features

* 按 Release 版本分组展示 CommitChangelog 提交历史 ([b7449b9](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b7449b90bce8b48aa5c83fd98b18956f9650a20d))
* 添加 @nuxt/ui 依赖并优化 ESLint 配置 ([68832f0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/68832f0bafd5863e987e58c4f6b904e4c04b77cb))

## [1.13.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.12.4...v1.13.0) (2026-02-26)

### ✨ Features

* 将 Mermaid 改为可选模块，通过配置项按需启用 ([6117328](https://github.com/mhaibaraai/movk-nuxt-docs/commit/611732812d3a05843824cfdbd399aa20af75a60d))

## [1.12.4](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.12.3...v1.12.4) (2026-02-25)

### ♻️ Code Refactoring

* remove custom modules from layer config and add LLMsSection type ([0a12973](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0a129736dd051e34c19ae7382bd249cb5a97755d))
* 提取页面工具函数并重构 landing/releases 路由逻辑 ([1546b56](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1546b563b8461553e6169da91801128e6f772ebc))

### 🔧 Chores

* **deps:** update all non-major dependencies ([729c1e2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/729c1e205c1b8d51b686b0da7244f5015e9963a5))
* **deps:** update dependency minimark to v1 ([43370fd](https://github.com/mhaibaraai/movk-nuxt-docs/commit/43370fdf000b918586dbb10c3d4cf1667df8b173))
* **deps:** update dependency motion-v to v2 ([48b190c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/48b190ca78b3fd86b985453db9604e885a96b3ed))
* **deps:** update pnpm lockfile ([2d8f7e1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2d8f7e1b3408c755d00c264ebf939132e3c5d63c))
* **deps:** 更新 fast-npm-meta 至 1.3.0 ([1ee029a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1ee029afe1f8d7824f27672ed03b2ee0faf0ee64))
* optimize build config and remove unused analytics ([0d636a9](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0d636a92d17632e683cb7781bf1bd6eb4335bd87))
* 移除 Docker 相关配置文件 ([0ef673d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0ef673d2f7195b0278385b5c78d72d8dba789fb3))

## [1.12.3](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.12.2...v1.12.3) (2026-02-10)

### 🔧 Chores

* 添加 @nuxtjs/mdc 和 unist-util-visit 依赖到模板 ([99a5c93](https://github.com/mhaibaraai/movk-nuxt-docs/commit/99a5c93a3f8a79f19d6de6940554e3e78869b55f))
* 添加 defineNuxtConfig 显式导入 ([b9d7000](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b9d7000225a94ed68f1efcc64c3e2fcf96f6a151))

## [1.12.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.12.1...v1.12.2) (2026-02-10)

### 📝 Documentation

* 重构故障排除文档格式并修正 Vercel 部署指南 ([a1d5a84](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a1d5a84bc4e36679091e4d32c4787ba1558d49c5))

### ♻️ Code Refactoring

* 升级 Shiki 至模块化架构 ([cf815d1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/cf815d1f29b923bb827da6d74f0ce76a4ca7a2eb))
* 禁用 WASM 插件配置 ([0da26b8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0da26b828d0c125415551abc9fd77df37a21ac86))
* 重构模块加载方式并优化 LLMs 链接生成 ([553930f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/553930f7adfd4bc0cf7602c665e5a708eba557c0))

### 🔧 Chores

* 禁用 Nuxt telemetry ([e283804](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e2838046b8268e8a2e11aab976cced0fd1e08d5e))
* 移除 '@swc/core' 依赖项 ([a2cb8ed](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a2cb8ed715d756ee6d912d5957379551f3d51efe))

## [1.12.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.12.0...v1.12.1) (2026-02-08)

### 📝 Documentation

* 添加 Layer README 文档 ([e4d1082](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e4d1082d94b1ef46cba1a8079bace6df13585d45))

## [1.12.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.11.1...v1.12.0) (2026-02-08)

### ✨ Features

* 添加 AI Skill 文档并更新 AI 聊天模型配置 ([13eda9c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/13eda9c))
* 支持通过 nuxt.options.site.name 配置站点名称 ([17934c6](https://github.com/mhaibaraai/movk-nuxt-docs/commit/17934c6))

### 🐛 Bug Fixes

* 修复 Vite 7 插件类型不兼容问题并优化 ESLint 配置 ([e1e1603](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e1e1603))

### 📝 Documentation

* 支持多包管理器安装选项 ([1cfa7a3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1cfa7a3))

### 🔧 Chores

* **deps:** update @iconify-json/simple-icons to v1.2.70 ([a1a39a0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a1a39a0))
* **deps:** update all non-major dependencies ([2b5fa1e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2b5fa1e))
* **deps:** update devdependency eslint to v10 ([8b4ec7c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8b4ec7c))
* **deps:** update nuxt framework to ^4.3.1 ([b20e31a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b20e31a))

## [1.11.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.11.0...v1.11.1) (2026-02-02)

### 🐛 Bug Fixes

* 修复 mermaid ESM 兼容性问题 ([8d26f69](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8d26f69a2fed2e24c6b5622529d603b5e67be484))

### 🔧 Chores

* **deps:** lock file maintenance ([69d45ce](https://github.com/mhaibaraai/movk-nuxt-docs/commit/69d45ce35181149a5b7b7213060ee30dc85d8ccc))
* **deps:** update all non-major dependencies ([4cfb1a0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4cfb1a08cae9e24e657426cce23ea8e64dfc776b))

## [1.11.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.10.0...v1.11.0) (2026-01-31)

### ✨ Features

* 添加 Rollup 外部依赖配置以支持 env ([4e3f793](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4e3f793f0d1c45b4618dd6ce40061943a8cdef3a))

### 🐛 Bug Fixes

* 修复 Node 24 环境下 WASM 构建报错及内存溢出 ([8a6380c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8a6380ca27915548e79db93fdebd7147d7809d8a))
* 修复构建内存溢出并优化 Shiki 配置 ([775d37f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/775d37f983fad5c6711bf6391e8cd9ccc0bdf7cd))

### 📝 Documentation

* 优化发布日志文档和模板 ([9840171](https://github.com/mhaibaraai/movk-nuxt-docs/commit/98401716dc867f3f4b8d05eff249448895f6c25f))
* 更新 OG 图片 ([31bd9d8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/31bd9d801862ad730792696498c702895d986727))

### ♻️ Code Refactoring

* 优化 WASM 配置并修复 Shiki transformer 类型问题 ([98545ce](https://github.com/mhaibaraai/movk-nuxt-docs/commit/98545cefb119ffa29412299abd650efd1d676368))
* 更新文档中对 app.config.ts 的引用为 app/app.config.ts ([00093c6](https://github.com/mhaibaraai/movk-nuxt-docs/commit/00093c6255ee6a0cf789f7598a0e17119461405b))

### 🔧 Chores

* **deps:** update all non-major dependencies ([b6f670e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b6f670e494e0974f6840596fad1e71a4653064c8))

## [1.10.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.9.0...v1.10.0) (2026-01-30)

### ♻️ Code Refactoring

* 重构样式系统并清理项目配置 ([9841833](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9841833685d1e8603a7b477bd6dc8b7c84afa602))

### 🔧 Chores

* **deps:** update all non-major dependencies ([e0f4956](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e0f4956eb203b2de7952deeb750c440e5a939187))
* 使用语义化版本范围更新 @nuxtjs/mdc 依赖 ([36e14ca](https://github.com/mhaibaraai/movk-nuxt-docs/commit/36e14caba39c671e8a973b4ef278676c7496534e))

## [1.9.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.8.1...v1.9.0) (2026-01-23)

### ✨ Features

* 新增 MCP 工具以支持组件示例查询 ([dcd7a1a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/dcd7a1af10034e12bffc9bc59d2f7d8d9702456d))

### 📝 Documentation

* 更新和重组 MCP 与组件文档 ([8679828](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8679828ab7a717502f35c598e066b6c35ecbc139))

### ♻️ Code Refactoring

* 优化服务端 API 和路由逻辑 ([5843483](https://github.com/mhaibaraai/movk-nuxt-docs/commit/584348361fa8b7f8d0a8bdaafd5426d4f7b03928))
* 重构核心模块和组件配置 ([0756228](https://github.com/mhaibaraai/movk-nuxt-docs/commit/07562285b82bba04b7fe9a15d63e5381b0641edb))

### 🔧 Chores

* **deps:** update all non-major dependencies ([f334d6f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f334d6f5c2b40c02761bb49b31c5d15ccd2efee5))
* **deps:** update nuxt framework to ^4.3.0 ([f2f05b2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f2f05b28b8da56844daf411f4fa136bfe0065a0a))
* 更新依赖和文档站点配置 ([d5b7c03](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d5b7c036d53c1bdbba0b9c8317640677b0adc03c))

## [1.8.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.8.0...v1.8.1) (2026-01-22)

### ✨ Features

* 添加模型提供商注册系统 ([3a104e4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/3a104e47910d8c8a76503c04885ee67090a476a5)), closes [#ai-chat](https://github.com/mhaibaraai/movk-nuxt-docs/issues/ai-chat)

### 🐛 Bug Fixes

* 优化 Mermaid 图表渲染可见性检测 ([33192cd](https://github.com/mhaibaraai/movk-nuxt-docs/commit/33192cd62dfa26e9fd2a8b67e45edb30b0fd13a3))

### 📝 Documentation

* 优化 AI Chat 文档结构和描述 ([689c08a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/689c08aaef1801f89bc36fbfd10d3393517f793f))

### 🔧 Chores

* **deps:** update all non-major dependencies ([2888522](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2888522d732f0859f6df5bc708fe245567f384bf))
* 更新模型配置和依赖项 ([e8c8afa](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e8c8afab635af3f8e85942063ee47471233c44f6))

## [1.8.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.7.5...v1.8.0) (2026-01-21)

### ✨ Features

* **图表渲染：** 添加 Mermaid 图表支持 ([bc8c35a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bc8c35a), [文档](https://docs.mhaibaraai.cn/docs/typography/mermaid))
  - 支持流程图、时序图、类图、状态图、饼图、甘特图、实体关系图等 8 种图表、以及更多 [Mermaid 支持的图表类型](https://mermaid.js.org/intro/)
  - 自动主题切换（深色/浅色模式）和懒加载优化
  - 支持复制代码、全屏查看功能

#### 流程图：

![Mermaid 流程图示例](https://docs.mhaibaraai.cn/mermaid/mermaid-flowchart.png)

````md
```mermaid
graph TD
A[开始] --> B{是否支持?}
B -->|是| C[渲染图表]
B -->|否| D[显示代码]
C --> E[完成]
D --> E
```
````

#### 时序图：

![Mermaid 时序图示例](https://docs.mhaibaraai.cn/mermaid/mermaid-sequence.png)

````md
```mermaid
sequenceDiagram
用户->>Nuxt: 编写 Markdown
Nuxt->>Mermaid: 解析图表语法
Mermaid->>浏览器: 渲染 SVG
浏览器-->>用户: 显示图表
```
````

### ⚡ Performance Improvements

* 优化 Mermaid 组件依赖和导入方式 ([7eca16c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7eca16ce1e8fc9cd47b00080b5e5d2daae7189f8))

### 📝 Documentation

* 📝 添加 Mermaid 图表功能文档 ([36de010](https://github.com/mhaibaraai/movk-nuxt-docs/commit/36de0102ba13fd79cbbbe084c8be6a721742bb9e))
* 优化 CHANGELOG 格式并移除冗余条目 ([acaea1d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/acaea1de1c3fa4ce60614b5b1193a370479cc896))
* 补充 Mermaid 图表功能说明 ([3214708](https://github.com/mhaibaraai/movk-nuxt-docs/commit/3214708674c1963bdfaa76a120ebc9bb625a8968))

### ♻️ Code Refactoring

* 优化 TypeScript 注释指令 ([a6dda46](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a6dda462b4d923015bf5ad148ceff07006532ef2))

### 📦 Build System

* 添加 mermaid 依赖 ([bc8c35a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bc8c35a8795c405b7653bb820536ebc4c1d267e8))

### 🔧 Chores

* **deps:** update all non-major dependencies ([a864a76](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a864a76b4742a241fc7f1a3ca57db85ac67bebbf))
* **deps:** update dependency @openrouter/ai-sdk-provider to v2 ([e761d9a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e761d9ab9d6bd858d7c51dbfd8a0ba3a3254ca1b))

## [1.7.5](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.7.4...v1.7.5) (2026-01-20)

### ✨ Features

* **ai-chat:** 优化系统提示并调整工具调用限制 ([8d4d627](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8d4d627d00013102ec4648377abcb9180e9dedff))
* 添加 Phosphor 和 Tabler 图标库支持 ([7b87bff](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7b87bffa3e032e5dd6bd6727c2389b1961a1b588))

### 🔧 Chores

* **ai-chat:** 更新日志标签名称为项目名称 ([8f966e0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8f966e07830cd08537fdfa3fe89e1bb0a800c834))
* **config:** 优化 Nuxt 配置项 ([b9a1586](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b9a1586c466bfec2e4a518e8d7c535f3013ebd34))
* **deps:** update all non-major dependencies ([8374288](https://github.com/mhaibaraai/movk-nuxt-docs/commit/83742886338764e88fd6c805e237efd54aab37e5))

## [1.7.4](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.7.3...v1.7.4) (2026-01-15)

### ✨ Features

* 添加 Markdown 原始文件访问支持 ([36b848e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/36b848e335a96f085cbd513ea66c080792e479e7))

### ♻️ Code Refactoring

* **config:** 优化组件元数据配置和条件渲染 ([24173e6](https://github.com/mhaibaraai/movk-nuxt-docs/commit/24173e6e570671e16bc24fb46fdfcbaddce4f648))
* **config:** 优化配置模块加载和路径解析 ([c1ca327](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c1ca32796bf321104918b5db850b392339f36501))

### 🔧 Chores

* **deps:** 升级 Prettier 至 3.7.4 ([e72cedb](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e72cedb24e034270e5ddd4c833e143b82ae4df24))
* 移除测试用示例组件 ([d67dcc1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d67dcc1677c366bda5088d5c1ce4d20b39322d8e))

## [1.7.3](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.7.2...v1.7.3) (2026-01-14)

### ⚡ Performance Improvements

* **config:** 优化构建配置减少内存消耗 ([85a8b88](https://github.com/mhaibaraai/movk-nuxt-docs/commit/85a8b88b04036262b82dfe6faa7d6fe7cf107d61))

## [1.7.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.7.1...v1.7.2) (2026-01-14)

### ✨ Features

* **theme:** 添加主题配置 schema 并改进布局语义化 ([815c303](https://github.com/mhaibaraai/movk-nuxt-docs/commit/815c3039c59fd79294d1fb308d37485b0efc2e1b))

### 🐛 Bug Fixes

* **useTheme:** 修复 localStorage.setItem 类型错误 ([f39ae40](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f39ae40e3d196a6d92f2f9aaf2ee3b0e5b022f3a))

### ♻️ Code Refactoring

* **ai-chat:** 使用原生 form 替代 UForm 组件 ([34b799d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/34b799d740b258017bc67fd2d87c4deafbaeb64e))

### 🔧 Chores

* **deps:** update all non-major dependencies ([8487006](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8487006f18f33ca9b08639d24423825c54767bca))

## [1.7.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.7.0...v1.7.1) (2026-01-12)

### ♻️ Code Refactoring

* 将 StarsBg 组件移动到 layer 目录 ([b22cbb3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b22cbb3ca5b71ba3b18751167054bcf5db8a49be))

## [1.7.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.6.2...v1.7.0) (2026-01-12)

### ⚠ BREAKING CHANGES

* **ai-chat:** 将配置从 runtimeConfig 迁移到 appConfig。原 `runtimeConfig.public.aiChat.enable` 改为通过环境变量自动判断,FAQ 配置从 `useFaq` composable 迁移到 `app.config.ts` 的 `aiChat.faqQuestions`。详见迁移指南:[删除项目中的 composables/useFaq.ts,在 app.config.ts 中添加 aiChat.faqQuestions 配置] ([4f73657](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4f73657))

### ✨ Features

* 添加无障碍支持并改进语义化标签 ([90b8f44](https://github.com/mhaibaraai/movk-nuxt-docs/commit/90b8f44))
* 改进 AI Chat 配置和文档体验 ([83942ea](https://github.com/mhaibaraai/movk-nuxt-docs/commit/83942ea))

### 🐛 Bug Fixes

* **ai-chat:** 优化侧边栏面板标题显示和加载状态位置 ([3d90163](https://github.com/mhaibaraai/movk-nuxt-docs/commit/3d90163))

### ♻️ Code Refactoring

* **ai-chat:** 重构组件架构为侧边栏面板模式 ([0ddd574](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0ddd574))
* **ai-chat:** 精简 FAQ 配置 ([851ae12](https://github.com/mhaibaraai/movk-nuxt-docs/commit/851ae12))
* **config:** 移除不可用的 AI 模型 ([a1eab47](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a1eab47))
* **config:** 移除冗余配置项 ([7010803](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7010803))
* 将路由配置迁移到 routing 模块并统一内容集合 ([dbb25a5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/dbb25a5))

### 💄 Styles

* **ai-chat:** 统一文本样式类名 ([244fbdd](https://github.com/mhaibaraai/movk-nuxt-docs/commit/244fbdd))
* 修复 nuxt.config.ts 代码格式 ([b2f56b3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b2f56b3))

### 🔧 Chores

* **deps:** lock file maintenance ([1791020](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1791020), [b259f0d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b259f0d))
* **deps:** update all non-major dependencies ([f80c398](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f80c398), [041b567](https://github.com/mhaibaraai/movk-nuxt-docs/commit/041b567))

## [1.6.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.6.1...v1.6.2) (2026-01-09)

### ✨ Features

* **ai-chat:** 支持自定义 handler 覆盖 ([e932af2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e932af2c6c508e45053f8222bd81c300a822d383))
* **ai-chat:** 重命名 API 处理器文件以提高语义清晰度 ([280218f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/280218f6f2ec22ac26d38cde44b53aa03d3ca9be))

## [1.6.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.6.0...v1.6.1) (2026-01-09)

### 🐛 Bug Fixes

* **app:** 修正 LLMs 链接图标类名格式 ([ac2f6da](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ac2f6dadc86be20c773623bc9e464dc6ea882b5d))

### 📝 Documentation

* **composables:** 补充 useToolCall 使用文档 ([fb9d8f7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/fb9d8f724f58b7a204c0813f368cf14d89971bc4))

### ♻️ Code Refactoring

* **ai-chat:** 重构 useTools 为 useToolCall 并简化 API ([2c361bb](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2c361bb943dcb601d295fe2fa536b9e2f8211456))

## [1.6.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.5.2...v1.6.0) (2026-01-08)

### ✨ Features

![ AI Chat 功能集成 ](https://docs.mhaibaraai.cn/_vercel/image?url=%2Fai%2FAiChat.png&w=1536&q=100)

* 集成 MCP 服务器和工具包支持 ([5cd707c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5cd707c))
* 新增 AI 聊天功能支持多模型选择 ([8618dde](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8618dde))
* 新增工具函数和 Composables ([42ba073](https://github.com/mhaibaraai/movk-nuxt-docs/commit/42ba073))
* 添加 MCP 安装徽章和 VSCode 支持 ([c94c482](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c94c482))
* 新增文档站点专属 FAQ 配置 ([03bba24](https://github.com/mhaibaraai/movk-nuxt-docs/commit/03bba24))

### 🐛 Bug Fixes

* 修正文件名从 CLAUDE.md 为 AGENTS.md ([88b79e7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/88b79e7))
* 修正图标名称格式 ([bd9fc0b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bd9fc0b))

### 📝 Documentation

* 重构文档目录结构和内容 ([171752a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/171752a))
* 优化 README 布局和 OG 图片 ([efddd5f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/efddd5f))

### ♻️ Code Refactoring

* 重构组件结构并优化代码组织 ([4e45d02](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4e45d02))
* 优化组件使用 Vue 3 组合式 API 最佳实践 ([073a9d7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/073a9d7))
* 移除自定义 llms 模块 ([f908c2d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f908c2d))

### 🔧 Chores

* **deps:** lock file maintenance ([459d809](https://github.com/mhaibaraai/movk-nuxt-docs/commit/459d809))
* **deps:** update all non-major dependencies ([52efe6b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/52efe6b))
* 优化 Vite 和 Nuxt 配置项 ([7ef5355](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7ef5355))
* 清理旧文档和废弃组件 ([7183d49](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7183d49))

## [1.5.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.5.1...v1.5.2) (2025-12-31)

### ✨ Features

* 添加文件命名格式配置支持 ([e61d5a2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e61d5a2d5eab87ab89edc66152da4bf13bdae5ca))

### ♻️ Code Refactoring

* 调整 zod 导入路径以支持 v4 ([4d831ae](https://github.com/mhaibaraai/movk-nuxt-docs/commit/4d831ae8499a41ac97ddffaa9775802ae5416b21))

### 🔧 Chores

* **deps:** update all non-major dependencies ([b2784da](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b2784dadf03bf0121ba679ed7a7b9aaa1af62f48))
* **deps:** 升级到 zod v4 ([f45af34](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f45af34a4c16d03d342f55d7e4ea69559c005e5d))

## [1.5.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.5.0...v1.5.1) (2025-12-29)

### ✨ Features

* 在组件白名单中添加 Motion 组件支持 ([1247306](https://github.com/mhaibaraai/movk-nuxt-docs/commit/12473067dd073b6291e29e28764a12a1156956c3))

### 🐛 Bug Fixes

* 使用函数过滤器替代正则表达式以避免路径长度限制 ([a320218](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a320218773a46bc3bdf7e520661e60c7c1a22963))
* 修复 AppConfig 类型定义缺失导致的 TypeScript 错误 ([d139e83](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d139e83ddb6dea813ffcef90872c9db2523aa390))

### 👷 CI

* 在 CI 工作流中添加类型检查步骤 ([1fcd44b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1fcd44b6f9f2bd0a791d5908eb253c87273ac59a))

## [1.5.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.4.2...v1.5.0) (2025-12-29)

### ⚠ BREAKING CHANGES

* 不再依赖 @nuxt/ui 组件的运行时类型推导,改用静态 schema 定义。这确保了更好的类型安全和编辑器支持

### ✨ Features

* 增强应用配置和实验性功能 ([b40a9ac](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b40a9ac9bffa0a7cb8fd80f1fcef7ebcde8caa6b))
* 新增 Shiki 代码高亮图标转换器 ([ee9801f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ee9801f7f0ad2c66af3dff54420e9b7b4733b8b1))
* 新增 useOverlay 和 useToast composables 文档 ([5e64622](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5e646226ca4d8ba89e309d3c7cd7b20771f03383))

### 🐛 Bug Fixes

* 增强 GitHub API 端点的错误处理和边界条件校验 ([67fad6d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/67fad6dd92469aed013625160537e562f3b1bedc))

### 📝 Documentation

* 为 composables 文档中的提示组件添加导航链接 ([00308c7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/00308c72ceebb5be43a37b3bb4ebc1735f8d8348))
* 优化组合式函数文档内容 ([9ea0a11](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9ea0a11db939c84d8df9b26cfa1007eba5ae655a))
* 修复 composables 文档中的 markdown 语法错误 ([c52b6f3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c52b6f38638d00843b11a7058517aa5520a43f9a))
* 新增组合式函数文档 ([30d9476](https://github.com/mhaibaraai/movk-nuxt-docs/commit/30d947636ec58ffa77b447279cff7d385097bf00))
* 更新 OG 图片路径和资源文件 ([d877d52](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d877d52a56d1e7a82a5fd0d8d49f1dbea027c318))
* 清理过时的 composables 文档 ([0a45f56](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0a45f56bb395bb696868770bd50aaf899ea0ef9b))
* 移除 tip 组件中冗余的链接属性 ([bd3b7e2](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bd3b7e2e2f8a1653c7bbd0cf0db6b8848aa03625))

### ♻️ Code Refactoring

* 优化 Nuxt 配置并移除冗余 alias ([45952e0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/45952e000cb46c52961c3796c1d445f8466d8473))
* 优化类型声明文件结构并启用 Nuxt UI 实验性功能 ([54b3972](https://github.com/mhaibaraai/movk-nuxt-docs/commit/54b3972ff98f50a6ff09d7ec991ba2a622cb0080))
* 移除 Nuxt Content 的 property 继承,改用显式 schema 定义 ([984996c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/984996cae2ac30d542bcdf16766a81b3b4d180c7))
* 迁移类型声明至 app/types 目录并启用 Nuxt 自动发现 ([539736e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/539736ec368362305206ab249df954f3fb54d7a3))

### 👷 CI

* 优化构建流程，将准备步骤移至 postinstall 钩子 ([8e32fa4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8e32fa4b1373fec0ec6de8fca2289f6f01d69c61))
* 新增开发环境准备步骤 ([a137e77](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a137e77a970e4828abbd67f8f00fd5b17b3317dc))

### 🔧 Chores

* **deps:** update all non-major dependencies ([fb98fc3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/fb98fc3d626a84fea7cc3c6a1a66946fa6cc5277))
* 优化发布前钩子配置 ([354316c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/354316c18456a55cde738b01f6bd2b7479faf881))
* 升级 @movk/core 并移除冗余脚本 ([999b45f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/999b45f2cf09eccde9ea4c702c450cce6b22f303))
* 放宽 TypeScript 注释限制以支持必要的类型忽略 ([a513551](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a513551e4060dd8d88da167f9b549f7e69891b93))
* 更新项目配置 ([f1dcf44](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f1dcf44cf808b462f9bde094340d4fd7d7d335b0))
* 移除 @antfu/ni 依赖并使用显式 pnpm 命令 ([f2a7e22](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f2a7e22fedea092ec92074c1c9eeeca3c4e6ad7b))

## [1.4.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.4.1...v1.4.2) (2025-12-18)

### ♻️ Code Refactoring

* 优化 Vercel Analytics 追踪逻辑 ([89b2011](https://github.com/mhaibaraai/movk-nuxt-docs/commit/89b2011ce2c832c02aaf08ea05a13bbecce95a6d))
* 重构 vercelAnalytics 配置结构 ([17fc01f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/17fc01f3781e86c004a158267f056238c73b34ad))

## [1.4.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.4.0...v1.4.1) (2025-12-18)

### ✨ Features

* 内置 Vercel Analytics 和 Speed Insights 集成 ([66e2ede](https://github.com/mhaibaraai/movk-nuxt-docs/commit/66e2edef3df8a5ac2846bb05c6be76bdc9105b2f))

### 📝 Documentation

* 更新 Vercel Analytics 集成文档 ([59f9956](https://github.com/mhaibaraai/movk-nuxt-docs/commit/59f9956668d997d1eb39ed63295873701d17adf5))

### ♻️ Code Refactoring

* 优化页面组件并添加分析追踪 ([ceb4213](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ceb4213bfd271bca82aa43b4784c8a544f2fa26a))

## [1.4.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.3.12...v1.4.0) (2025-12-18)

### ✨ Features

* 增强主题定制系统并优化 UI 组件 ([5a468e3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5a468e33643ba83329131e37a704e1288d428fac))

### 🔧 Chores

* **deps:** update all non-major dependencies ([6868077](https://github.com/mhaibaraai/movk-nuxt-docs/commit/686807733404206b289c82a331b5fa6c071e3dbf))

## [1.3.12](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.3.11...v1.3.12) (2025-12-10)

### 🐛 Bug Fixes

* 修复部署文档重定向路径 ([3c7c13b](https://github.com/mhaibaraai/movk-nuxt-docs/commit/3c7c13b15cead3aa0462b2420a255e2c36a97479))

### 📝 Documentation

* 在首页添加 @movk/nuxt 项目卡片 ([6d67762](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6d67762c39f6b658367da8a99eb0817c9b39e14d))

### 🔧 Chores

* **deps:** 降级 @release-it/conventional-changelog 到 10.0.1 版本 ([efca7c1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/efca7c1b51b53159f9f74111621a6fee13836ccc))

## [1.3.11](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.3.10...v1.3.11) (2025-12-02)

### ✨ Features

* 添加页面最后提交信息展示功能 ([b3c3d27](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b3c3d27ac6343a7f0c808ff5876957fbd80acf6b))

### 📝 Documentation

* 添加 CommitChangelog 组件 author 参数示例 ([53bd400](https://github.com/mhaibaraai/movk-nuxt-docs/commit/53bd400e52632c81d266c10a049ef22b12eb1945))
* 重构配置文档层级结构 ([631594c](https://github.com/mhaibaraai/movk-nuxt-docs/commit/631594caa0dee84286dce9ad102a994f20afd59a))

### ♻️ Code Refactoring

* 优化 PageLastCommit 组件实现 ([c48bb7f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c48bb7f6de3730d56274e0da5624f3194f8c1d94))

### 🔧 Chores

* **deps:** lock file maintenance ([7cde0bd](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7cde0bd34554870c83cf3d14bffdfcfc2742e50c))
* **deps:** update all non-major dependencies ([ad1e2bc](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ad1e2bcb3eeb741d713113543b768a2ce8cb39ac))

## [1.3.10](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.3.9...v1.3.10) (2025-11-28)

### ✨ Features

* 增强 GitHub 提交 API 支持更多过滤和分页参数 ([a87b363](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a87b36391678ee5e4acef264be8757fb1b0bfaf9))

### 🐛 Bug Fixes

* 更新 @release-it/conventional-changelog 依赖版本至 ^10.0.2 ([5ec1399](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5ec139991b352ced1c3e53a6938e0deb0c22df93))
* 添加分支参数以正确获取指定分支的提交记录 ([b7abba5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b7abba5a7923672120833a07462a18c5131c3c82))

### 📝 Documentation

* 更新 GitHub 配置和 CommitChangelog 组件文档 ([9cd4dd4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9cd4dd4c6b6b6687094e3fa0ddd8d3dca96f9bfa))

### 🔧 Chores

* **deps:** update all non-major dependencies ([9126100](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9126100e84101571d40163e35349a3d17e8a9405))

## [1.3.9](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.3.8...v1.3.9) (2025-11-27)

### 🔧 Chores

* 移除 GitHub 提交接口的调试日志 ([2ee66a4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2ee66a4b2b1c6bb4d1aebea7399437d43eba1fe9))

## [1.3.8](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.3.7...v1.3.8) (2025-11-26)

### ✨ Features

* **config:** 扩展 GitHub 配置以支持提交历史功能 ([ace88d5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ace88d5fcf2a0021a27c69e6af65e1c5b8903b6e))
* 新增 CommitChangelog 组件 ([b4084b5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/b4084b5bd16df1a3c076ccc327676225e9ca7e95))
* 新增模块模板和环境配置示例 ([9035d66](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9035d665a035e6044a66e6539ad65aa4e076533c))

### 📝 Documentation

* 完善文档内容并新增模板说明 ([85c53c1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/85c53c1b1831dbcda09614f82aabb631d884baae))

### ♻️ Code Refactoring

* **component:** 调整 ComponentExample 默认配置 ([9cfe622](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9cfe622dfdd7f613be46842da4bd09c495826b26))

### 🔧 Chores

* **config:** 扩展 changelog 配置以显示所有提交类型 ([db2d250](https://github.com/mhaibaraai/movk-nuxt-docs/commit/db2d250c4da0977610c5d920ce3280fbc1934a69))
* **deps:** update all non-major dependencies ([6d73240](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6d732405280d1e72535db117e87a54d99fc0aeb2))
* **deps:** 更新依赖包 ([85edb34](https://github.com/mhaibaraai/movk-nuxt-docs/commit/85edb347a249e115dff061143719a1c608de5c36))

## [1.3.7](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.3.6...v1.3.7) (2025-11-25)

### Features

* 增强组件属性显示功能 ([d68bce6](https://github.com/mhaibaraai/movk-nuxt-docs/commit/d68bce69021966cdb71246c610d09da3c3d146e9))

### Bug Fixes

* 修复内联类型高亮的服务端渲染问题 ([17ea5b7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/17ea5b7fd3db2c035db73e20a42965dfb676e94e))

## [1.3.6](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.3.5...v1.3.6) (2025-11-24)

## [1.3.5](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.3.4...v1.3.5) (2025-11-21)

### Features

* 为内容搜索添加结果数量限制 ([ee06e7d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ee06e7de68dc5a8b958120b51454a471c9f26dfe))
* 添加 “Composables” 文档页面 ([542f2a3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/542f2a383fdbc8c25ed6bb60432aa42feebcc973))

### Documentation

* 修复 code-tree 组件语法格式 ([f20e95d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f20e95db5b4aeef2563f2fda02d70447295098c1))

## [1.3.4](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.3.3...v1.3.4) (2025-11-19)

* **deps:** update all non-major dependencies ([5baccc8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5baccc817405a16547c66eec519dedb53c8758d5))

## [1.3.3](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.3.2...v1.3.3) (2025-11-17)

### 🔧 Chores

* **deps:** lock file maintenance ([573542f](https://github.com/mhaibaraai/movk-nuxt-docs/commit/573542fe238908c4f8246583a51e360a89f2dc27))
* **deps:** update all non-major dependencies ([7eabaf6](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7eabaf6181282511b0a5a78dcbb2a0781159135e))

## [1.3.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.3.1...v1.3.2) (2025-11-11)

### 📚 Documentation

* 优化项目结构文档和模板配置 ([7d8aaf3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7d8aaf3ef5d4bff87e03d94408a743f3891f9309))

### 🔧 Chores

* 优化 nuxt.config.ts 依赖配置 ([bb314d8](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bb314d8c26fa1db8254b739a339d9d21b22af53b))
* 清理项目依赖配置 ([309eead](https://github.com/mhaibaraai/movk-nuxt-docs/commit/309eead78281a2f997f47ce8c05e40a92e85c5cd))
* 重新生成 pnpm-lock.yaml ([a56916e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a56916ea5dafc8adff39e2e32c64c25a05ecc75f))

## [1.3.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.3.0...v1.3.1) (2025-11-11)

### 🐛 Bug Fixes

* 为 MDC 组件添加 ClientOnly 包装解决 SSR 问题 ([a101c2d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a101c2d8e45c645fcbd555d2801ed5074895754c))

### 📚 Documentation

* 更新 CHANGELOG 记录 releases 页面重构 ([ff16a36](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ff16a3688d458566e46beebed9892cbd63315b0a))

### 💄 Styles

* 优化 StarsBg 组件 CSS 代码格式 ([a5b70fd](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a5b70fdfa89c25c8b4da0beaab4ed72f5143cb74))

### 🔧 Chores

* **deps:** update all non-major dependencies ([9073e6d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9073e6dc8a7847234e8f838f226caeabde9b7150))
* 关闭 TypeScript unified-signatures ESLint 规则 ([8fea873](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8fea873ef8d5e618aa6913458dd726ff1a8b4d31))

## [1.3.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.2.1...v1.3.0) (2025-10-31)

### ♻️ refactor

* 重构 releases 页面架构到 docs 目录 ([c03e1d4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/c03e1d4e6a4bb2f914375677ad4e0d62b78d25ed))

### 🐛 Bug Fixes

* 修复 HeaderBottom 组件空值处理 ([bf502c0](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bf502c0e40db2e53886ea79263e3cd2b87fb915a))
* 修复 llms 文档中的外部链接地址 ([6e2b339](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6e2b339dc3403e43be7291fa24919c54f49ebd0e))

### 📚 Documentation

* 更新入门教程关于页面扩展的说明 ([8d84e22](https://github.com/mhaibaraai/movk-nuxt-docs/commit/8d84e224c4eb9dfa58d7206fcffccb3661244d96))

### 💄 Styles

* 调整容器最大宽度 ([2fa88ba](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2fa88babf07c25beb64a0619d0c601fbd2080207))

## [1.2.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.2.0...v1.2.1) (2025-10-30)

### 📚 Documentation

* 清理 CHANGELOG 中与 Vercel 部署相关的条目 ([851103d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/851103d00613e4864753a449e47cb6e50a404296))
* 清理 CHANGELOG 中重复的 lock file maintenance 条目 ([188db9a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/188db9ae09a53c03708098e97b77630c09d6f216))

### 💄 Styles

* 优化首页布局容器样式 ([72dcce7](https://github.com/mhaibaraai/movk-nuxt-docs/commit/72dcce7eaf7534a3d4ed6ad846f82f9a6d0dcb07))
* 修复组件示例中颜色选择器的样式类名 ([6cd2f71](https://github.com/mhaibaraai/movk-nuxt-docs/commit/6cd2f7196e2ac51ca5d04131a98811d0d76a2499))
* 同步首页容器样式到模板文件 ([42cf173](https://github.com/mhaibaraai/movk-nuxt-docs/commit/42cf1732787d5384335f4837371e7614e954b19a))

### 🔧 Chores

* **deps:** update all non-major dependencies ([f635ab9](https://github.com/mhaibaraai/movk-nuxt-docs/commit/f635ab9a370fc3ac42d47bba20853fd0a5a73f62))
* 优化 Vite 依赖预打包配置 ([348ee6d](https://github.com/mhaibaraai/movk-nuxt-docs/commit/348ee6d116e41f35fa839f018a74672b056983c1))

## [1.2.0](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.1.2...v1.2.0) (2025-10-28)

### ✨ Features

* 新增 OgImage 组件 ([e9588b3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e9588b33fc4bb6e424e8b0b3fac5661ae2837257))
* 替换 OgImage 组件为新的 Nuxt 组件 ([7cdfb2e](https://github.com/mhaibaraai/movk-nuxt-docs/commit/7cdfb2ee3085f457ec6dbbf0ba24b57ccbc8e8c4))
* 添加 LLMs 模块并启用预渲染容错配置 ([2307df6](https://github.com/mhaibaraai/movk-nuxt-docs/commit/2307df6dd94f5fe15ca6ce156d0dd28314a63a23))

### 🐛 Bug Fixes

* 修复原始路由处理函数类型定义 ([1194697](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1194697785bf3debe35612543d0360ce4443b4ab))
* 修复文档页面中 Tailwind CSS 类名语法错误 ([292aff5](https://github.com/mhaibaraai/movk-nuxt-docs/commit/292aff58e8ac9cd236cb8080e7463539f29a008c))
* 添加开发环境 LLMs 代理路由并优化文档引用 ([69ffce4](https://github.com/mhaibaraai/movk-nuxt-docs/commit/69ffce4ce521a5853a0832d507c4f0a97705fc2c))

### 📚 Documentation

* 更新 LLMs 文档引用并简化配置结构 ([39d1b10](https://github.com/mhaibaraai/movk-nuxt-docs/commit/39d1b10e647c49d226914f4aa9401debfd1bc746))

### 🔧 Chores

* 优化 VSCode 编辑器自动格式化和代码修复配置 ([853cfa9](https://github.com/mhaibaraai/movk-nuxt-docs/commit/853cfa9f1c22420cac66ad5b8c7e29f47e257ae4))
* 更新 TypeScript 配置使用新的引用结构 ([9b1e099](https://github.com/mhaibaraai/movk-nuxt-docs/commit/9b1e099c4241f99fbca7dc2658e8109e5a154be8))
* 清理未使用的 composables 和更新清理脚本 ([a992455](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a992455090cb3bfb313d2cb0274de1a5dfc18820))
* 移除 CI 工作流中的类型检查步骤 ([788ee65](https://github.com/mhaibaraai/movk-nuxt-docs/commit/788ee6582a7718bdeec1339c0782f6cab985be6f))
* 简化发布流程，移除 typecheck 检查 ([fd1b446](https://github.com/mhaibaraai/movk-nuxt-docs/commit/fd1b4460f8cca22d472bbcebccd77967924aa559))

## [1.1.2](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.1.1...v1.1.2) (2025-10-22)

### ✨ Features

* 为首页添加动画效果 ([bcb520a](https://github.com/mhaibaraai/movk-nuxt-docs/commit/bcb520a562514c2c175351fdf674c7b7dfe4689f))

### 🐛 Bug Fixes

* 修复导航引用和内容配置格式 ([0f9d0aa](https://github.com/mhaibaraai/movk-nuxt-docs/commit/0f9d0aa2d4ac029cd1bcf8b5f90338d2ebd942db))

## [1.1.1](https://github.com/mhaibaraai/movk-nuxt-docs/compare/v1.1.0...v1.1.1) (2025-10-20)

### 🐛 Bug Fixes

* 修正导航栏标签拼写错误 ([1aaaf50](https://github.com/mhaibaraai/movk-nuxt-docs/commit/1aaaf50e06d72b3d4535cc61c2033bfae998bb64))

### 📚 Documentation

* 优化代码块格式并更新项目结构说明 ([5357ac1](https://github.com/mhaibaraai/movk-nuxt-docs/commit/5357ac16bcdd5be3c14385f3763a007620d2a740))
* 修正模板路径错误 ([e851635](https://github.com/mhaibaraai/movk-nuxt-docs/commit/e85163539509a09f12f45e9a53ae68092789a004))

### 💄 Styles

* 修正 accordion 文档格式 ([ac058e3](https://github.com/mhaibaraai/movk-nuxt-docs/commit/ac058e3ce8103dbc2f07d9479abef46d60302538))
* 移除配置文件尾随逗号 ([cc00e29](https://github.com/mhaibaraai/movk-nuxt-docs/commit/cc00e299db412aa575b2223f2fe893912671b0e1))

### 🔧 Chores

* 简化发布脚本配置 ([a44a2bf](https://github.com/mhaibaraai/movk-nuxt-docs/commit/a44a2bf1608f8c5bcc3b54668a539942bdf597f1))
