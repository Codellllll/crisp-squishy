# 脆皮捏捏

在浏览器里戳一戳就会裂开、碎掉的蜡壳捏捏——单文件 WebGL 小玩具，电脑、手机、微信内置浏览器都能直接打开。

## 在线试玩（微信里直接点开）

**<https://cdn.jsdelivr.net/gh/Codellllll/crisp-squishy@main/index.xhtml>**

> jsDelivr 以 `application/xhtml+xml` 返回 `.xhtml`，浏览器会当页面渲染并执行脚本；iOS 微信直接点本地 `.html` 文件是系统快速预览、不执行脚本，所以给链接才能玩。
> GitHub Pages 版（建设中）：`index.html` 也在仓库里。

## 玩法

- 单指按住蜡壳往里戳，按得越久陷得越深：蜡壳先沿「大板」裂开，按到足够深再碎成小片，露出里面粉色的软黏土
- 在空白处拖动旋转视角；双指捏合或滚轮缩放
- 右上「重置」恢复一只全新的；喇叭图标切换音效（WebAudio 实时合成）
- 底部进度条是「蜡壳完好度」

## 文件

- `index.xhtml` — 良构 XHTML 版（在线试玩用，jsDelivr 直出）
- `index.html` — 同一份内容的 HTML 版（本地双击、静态托管用）
- 两者都是自包含单文件：three.js r149 已内联，不依赖 CDN、不需要联网

## 说明

- 实现参考 MIT 开源的 [online-squishy-model](https://github.com/yangtianxu920-arch/online-squishy-model)：粒子软体（形状匹配 + 体积守恒 + 塑性形变）与预先切好的 Voronoi 蜡壳（两级碎裂）；只保留「脆皮捏捏」这一只，另外自己写了离线打包、轨道视角控制与音效
- 上游许可见 `LICENSE-UPSTREAM`（MIT），本项目同样以 MIT 发布
