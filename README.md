# PokéBonk 随身图鉴 v0.3.3

作者 Jon H · 免费非官方玩家工具 · 交流群 1128219845

在游戏里查缺少的普通异色和经典异色，按地区、地图和楼层查看推荐。只读取游戏已加载的资料，不代替玩家操作。请自行了解游戏规定和使用风险。无需付费或提供密码，谨防倒卖。

## 选择一种安装方式

- **篡改猴**　安装脚本管理器后，打开 [随身图鉴安装链接](https://raw.githubusercontent.com/JonH999999/pokebonk-companion-releases/main/PokeBonk-Pocket.user.js) 并确认安装。后续更新由管理器按你的设置处理。
- **电脑 Chrome / Edge**　[直接下载 ZIP](https://raw.githubusercontent.com/JonH999999/pokebonk-companion-releases/main/PokeBonk-Pocket-Chrome-Edge.zip)，解压到固定文件夹。在扩展管理页启用开发者模式，点「加载已解压的扩展程序」，选中含 `manifest.json` 的文件夹。
- **手机**　推荐在支持篡改猴的浏览器中使用上面的安装链接。支持导入 Chrome 扩展 ZIP 的浏览器，也可下载对应包并从扩展管理中导入。[Firefox / Android 测试包](https://github.com/JonH999999/pokebonk-companion-releases/releases/download/v0.3.3/PokeBonk-Pocket-v0.3.3-Firefox-Android-unsigned.zip) 尚未签名，仅用于开发测试。

只启用一种版本。打开游戏，点右上角红色图鉴，先确认使用再登录，通常无需额外刷新。如果已经登录且仍在等待读取，请回到大厅点「我在大厅，刷新一次」。战斗中按钮禁用，请等本局结束。

## 本次更新

- 「地图覆盖推荐」里的「全部地图」合并显示所选地区和楼层还缺的目标，普通异色按形态去重，经典异色按家族去重。
- 暂停游戏后拖动战斗浮窗右下角即可缩放，文字跟着变。新装或恢复默认时，底框不透明度 60%、数字不透明度 90%、字号 15。已保存的自定义设置会保留。
- 「设置 → 版本更新」可查看历次更新记录、立即检查、直接下载安装包。支持文件夹写入的电脑还可以覆盖更新。

## 更新和核验

**电脑 Chrome / Edge 解压版**　点「一键覆盖安装」。若看到旧版入口提示，从浏览器工具栏点随身图鉴图标，选「覆盖更新」。选择已安装的原文件夹并确认。安装页会先核对版本、SHA-256、包内文件和权限。自动检查不会覆盖文件或刷新游戏。更新完成后回到大厅刷新，若扩展清单或权限有变化，先到扩展管理页点一次「重新加载」。

**手机或不支持直接覆盖的电脑**　点「下载安装包」。手机在支持 ZIP 的扩展管理页重新导入，电脑解压覆盖原文件夹。篡改猴版由脚本管理器处理更新。

可在[发布页](https://github.com/JonH999999/pokebonk-companion-releases/releases/latest)下载同版本 SHA256SUMS.txt 核对文件。上方电脑直达 ZIP 与发布页带版本号的 Chrome-Edge.zip 内容一致。欢迎分享本页原链接，请保留署名，勿转售。
