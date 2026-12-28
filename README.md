# wuyongcong.github.io

Coiligo 的静态隐私政策和支持网站。仅使用 HTML/CSS，无需安装依赖或构建。

## 内容

- `index.html`：网站入口。
- `coiligo/index.html`：七语言导航。
- `coiligo/{en,zh-Hans,zh-Hant,ja,ko,es,pt-BR}/privacy.html`：隐私政策。
- 对应语言目录中的 `support.html`：支持、邮件反馈及广告举报。
- `.nojekyll`：直接提供静态文件，不依赖 Jekyll 模板处理。

本地页面已按所有者授权完成内容定稿，隐私政策生效日期为2027-01-01。姓名、所在地、托管及支持邮箱已填写，七语言已同步。当前修改尚未由本轮自动提交或部署；需要所有者自行提交更新。内容定稿不代表广告后台、法律适用地区或App Store审核已通过。

## 自行部署

由所有者自行提交、推送，并在 GitHub 仓库 Settings → Pages 中确认发布来源。如果使用 Deploy from a branch，选择实际提交的分支与 `/ (root)`。没有新增自动发布工作流。

既有部署地址（12月27日旧版已验证可访问，新定稿需再次部署后复核）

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

本次已完成日期/内容核对，可在生成命令中加 `--release`；资料缺失时生成器仍拒绝执行。网站根入口已同步2027-01-01。未来修改仍从源配置/正文生成，不直接手改多语言HTML。若App在2027-01-01前公开发布或开始对应数据处理，应先同步调整生效安排。

本地预览可从游戏工程运行 `node tool/serve_preview.mjs 7379 ../wuyongcong.github.io`，打开 `http://127.0.0.1:7379/`。网页改动不会自动回填 App 正式网址或启用 LIVE，部署后需要另行验证。

## 当前联系邮箱

支持、反馈、广告举报及隐私请求统一使用ycwuhalo@gmail.com，16HTML及72个邮件链接已验证。本地文件已更新，所有者需重新提交并部署；不会自动发送邮件，也不将本地修改当作公网已更新。
