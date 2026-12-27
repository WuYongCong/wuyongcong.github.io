# wuyongcong.github.io

Coiligo 的静态隐私政策和支持网站。仅使用 HTML/CSS，无需安装依赖或构建。

## 内容

- `index.html`：网站入口。
- `coiligo/index.html`：七语言导航。
- `coiligo/{en,zh-Hans,zh-Hant,ja,ko,es,pt-BR}/privacy.html`：隐私政策。
- 对应语言目录中的 `support.html`：支持、邮件反馈及广告举报。
- `.nojekyll`：直接提供静态文件，不依赖 Jekyll 模板处理。

当前为待发布草稿。姓名、所在地、GitHub Pages 托管资料和支持邮箱已填写；生效日期及最终政策/译文审查未完成，不能作为已完成正式审核的政策提交商店。

## 自行部署

由所有者自行提交、推送，并在 GitHub 仓库 Settings → Pages 中确认发布来源。如果使用 Deploy from a branch，选择实际提交的分支与 `/ (root)`。没有新增自动发布工作流。

部署完成后的预期地址（目前未验证公网可访问）

- 网站入口 `https://wuyongcong.github.io/`
- 语言导航 `https://wuyongcong.github.io/coiligo/`
- 英文政策 `https://wuyongcong.github.io/coiligo/en/privacy.html`
- 英文支持 `https://wuyongcong.github.io/coiligo/en/support.html`
- 简中政策 `https://wuyongcong.github.io/coiligo/zh-Hans/privacy.html`
- 简中支持 `https://wuyongcong.github.io/coiligo/zh-Hans/support.html`

本次没有恢复或修改原来已删除的 `CNAME`，沿用所有者指定的 github.io 域名。

## 后续更新

页面源数据在相邻游戏工程 `coilbreak_v2/legal/content.json` 和 `legal/site-config.json`。在该工程目录运行

```sh
python3 tool/generate_legal_site.py
python3 tool/generate_legal_site.py --output ../wuyongcong.github.io/coiligo
```

确认生效日期并完成实际内容审查后才能使用 `--release` 生成正式页面；不要直接删除 HTML 中的草稿标记。本仓库根入口的草稿提示也需随最终状态同步更新。

本地预览可从游戏工程运行 `node tool/serve_preview.mjs 7379 ../wuyongcong.github.io`，打开 `http://127.0.0.1:7379/`。网页改动不会自动回填 App 正式网址或启用 LIVE，部署后需要另行验证。
