# 天气示例

[DeskGlaze](https://github.com/perfree/deskglaze) 插件的模板。

1. 把这个文件夹的内容复制到你自己的仓库，改 `tools/package.mjs` 里的 `ID` 和 `FILES`
2. 改 `plugin.ini`、`main.js`、`LICENSE`，放上 `icon.png`（正方形，128–512）和 `preview.jpg`（2:1，推荐 720×360）
3. 运行 `node tools/package.mjs`，把 `dist/` 里的压缩包解压到 `%APPDATA%\DeskGlaze\plugins\你的插件名\` 试用
4. 改 `version=`，提交，推送同样版本的标签：`git tag v1.0.0 && git push origin v1.0.0`

做主题或图标包也用这个模板：删掉 `main.js` 和 `plugin.ini` 里的 `js=`，`FILES` 里去掉 `main.js`，图标包再加上 `icons.zip`。具体见[主题和图标包](https://github.com/perfree/deskglaze-plugins/blob/main/docs/publish-plugin.md#主题和图标包)。

第一次发布后，按[接入说明](https://github.com/perfree/deskglaze-plugins/blob/main/docs/publish-plugin.md)登记。之后每次更新只要推新标签。
