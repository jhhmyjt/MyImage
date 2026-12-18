# MyImage

个人发帖与博客轻度图床仓库（GitHub + jsDelivr + PicList）。

## CDN 访问格式

- **jsDelivr（默认，全球/日本直连快）**：
  `https://cdn.jsdelivr.net/gh/<你的GitHub用户名>/MyImage@main/img/<文件名>`
- **jsDelivr Fastly 节点（面向国内访问备选）**：
  `https://fastly.jsdelivr.net/gh/<你的GitHub用户名>/MyImage@main/img/<文件名>`
- **Statically（备用 CDN）**：
  `https://cdn.statically.io/gh/<你的GitHub用户名>/MyImage/main/img/<文件名>`

## 目录结构

- `img/`：PicList / PicGo 自动上传的图片目录

## 使用注意事项

- 单张图片建议不超过 5 MB（jsDelivr 单文件加速上限为 20 MB，且公开仓库建议控制在 1 GB 以内）。
- 仓库为 **Public**，请勿上传包含隐私或敏感信息的截图。
