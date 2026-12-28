# PVZ Link 游戏目录维护

自 V0.6.6 起，启动器读取这个私有仓库 main 分支的 [catalog/mods.json](https://github.com/LambLab-yang/PVZ-Link-Releases/blob/main/catalog/mods.json)。编辑后直接提交即可，无须打标签、创建 Release 或上传启动器。

## 改一个下载入口

1. 登录有写权限的 GitHub 账号，打开[编辑页面](https://github.com/LambLab-yang/PVZ-Link-Releases/edit/main/catalog/mods.json)。用查找定位游戏的 ID 或名称。
2. 原发布页放在 URL。只换下载地址时保留 URL，在同一个对象里增加或修改 DownloadURL。没有单独下载地址就省略 DownloadURL。玩家从外部下载时会看见目标网址和域名。
3. 预览改动，提交到 main。如果仓库要求审查，合并后生效。在下载中心点「同步目录」，搜索这款改版，检查名称、介绍和链接。

## 新增改版

复制下面的对象并替换示例内容，放进数组。对象之间用英文逗号隔开，最后一项后面不加逗号。建议每项一行，方便查找和回退。

```json
{"ID":"sample-garden","Name":"示例改版","By":"作者名","Group":"中文社区","Intro":"一句话介绍玩法。","URL":"https://example.com/project","DownloadURL":"https://example.com/download"}
```

| 字段 | 填写方式 |
|---|---|
| ID | 必填。以小写英文字母开头，只用小写字母、数字和短横线，最多 40 个字符。每款游戏一个固定编号，换名或换链接仍沿用原编号。 |
| Name、By、Group、Intro | 必填。游戏名、发布者、分类、简介，最多分别为 180、140、60、1000 个字符。新分类会自动出现在筛选菜单。 |
| URL | 必填。原始发布页的完整 HTTPS 地址。 |
| DownloadURL | 可选。作者公开的下载页或网盘分享地址。只在玩家点击后打开浏览器。不会自动执行文件。 |
| Image | 可选。来自原页的网络图片网址，使用启动器已支持的图片源。没有合适图片就省略。 |
| ImageSource、ImageBy | 可选。使用哔哩哔哩演示视频封面时一起填写视频页和发布者，参照 fusion 条目。 |
| InfoOnly | 可选。设为 true 时仅展示资料和原页，须移除 DownloadURL。 |

## 来源和限制

- GameBanana 使用 gb- 后接数字作品编号，URL 必须完全匹配 https://gamebanana.com/mods/编号 。应用按编号实时查询压缩包、点赞和下载量。DownloadURL 可额外提供浏览器入口，不能替换站内压缩包的校验流程。不同作品不要复用编号。
- itch.io 使用 https://作者.itch.io/作品名 形式的项目页，评分从公开页面读取。其他站点可以收录，默认走浏览器，仅支持公开 HTTPS 域名。新站点的站内下载、统计解析、配图域名或联机适配需要单独开发。
- 配图只保存链接。GameBanana 支持 images.gamebanana.com/img/ss/mods/ 下的截图，itch.io 使用 img.itch.zone。哔哩哔哩支持 i0、i1、i2.hdslb.com 的发布页配图或演示封面。不要填账号信息、访问令牌、本机文件路径、临时签名链接或未获许可的私人分享。
- 保留 original、pvz95、local- 前缀和系统设备名。不要在目录里写脚本、启动参数、程序路径或统计数字。只收录可信的公开来源。移除条目时，玩家原有文件和关联记录会保留。
- 文件采用 UTF-8 JSON 数组，最多 5 MiB、10000 个条目，至少保留一项。格式错误、重复编号、未知字段或非法链接会使本次同步失败。先修正错误，或在 GitHub 文件历史中恢复上一个正常版本，再同步。

## 玩家同步

在「下载中心 → 同步目录」使用此仓库的 Contents 只读权限，和启动器更新共用本次会话。令牌仅留在进程内，退出后需重新提供，也可以使用已有的 PVZ_LINK_GITHUB_TOKEN 环境变量。不要把令牌发给他人。浏览器登录不能代替启动器授权。

已有权限时，启动时自动检查，在下载中心停留时约每 15 分钟检查一次。随时可以手动同步。断网、没有权限或校验失败时保留上次有效的本机目录。安装后首次离线使用随程序提供的目录。游戏文件、存档、安装路径、好友配对和凭据都不会上传。
