# 大肥鱼插件（dsh-bili-whale 1.1.0）离线安装说明 —— Windows

离线包里的内容就是 GitHub 上 `Alterssss/dsh-bili-whale` 仓库 v1.1.0 的源码（316 个文件，约 14 MB），没改过一行代码，也没夹带其它东西。解压后可以直接装进你自己的 DeepSeek Harness（DSH）桌面版。

## 一、装 DSH 桌面版

1. 打开 https://www.dshdesktop.com/ ，下载 Windows 安装包，双击安装
2. 首次启动按向导配模型：设置 → 模型 → 填你的 API Key（DeepSeek 官方或任何 OpenAI 兼容接口都行），可以先发条消息确认能回复
3. 模型能正常回复，再继续下一步

## 二、解压插件

把 `dsh-bili-whale-1.1.0.zip` 解压到一个固定位置，例如：

```
C:\dsh\dsh-bili-whale
```

解压后这个文件夹里应该直接能看到 `package.json`、`README.md`、`lib`、`tools` 等，**不要**再多套一层 `dsh-bili-whale\dsh-bili-whale\`。

## 三、把插件挂到 DSH 的 desktop 配置上

**方式 A（推荐，在 DSH 里说一句话）**

在 DSH 对话框里发：

```
帮我安装这个本地插件：C:\dsh\dsh-bili-whale
```

**方式 B（PowerShell 手动挂）**

```powershell
dsh plugin --profile desktop add "link:C:/dsh/dsh-bili-whale"
```

- 注意路径用正斜杠 `C:/...`，外面要带引号
- 如果提示 `dsh` 不是内部或外部命令：说明 DSH 的命令行没进 PATH。可以改用方式 A；或找到 DSH 安装目录里的 `dsh.cmd` 用完整路径执行；或者 `npm i -g @deepseek-ai/dsh` 装一份命令行版
- 不需要 `npm ci`：这个插件 `package.json` 里没有外部依赖，源码自带 vendor 目录，离线可用

## 四、重启 DSH 并进入「养鱼」设置

**完全退出 DSH 再重新打开**（插件是启动时装配的，不重启等于没装）。

重启后：左侧 **设置 → 养鱼**（设置页地址 `/dsh-bili/`）。如果找不到入口，退出重开一次。

## 五、第一次配置（在「设置 → 养鱼」里点选填写）

| 顺序 | 填什么 | 说明 |
|---|---|---|
| 1 | 扫码登录 B 站 | 「角色与账号」→ 扫码，用手机 B 站 App 扫，二维码约 3 分钟有效。**强烈建议用小号**，别用主号 |
| 2 | 填主人 | 填你的 B 站 UID 和昵称，插件只认这个号是「你」 |
| 3 | 填口味 | 想看的词，比如 `AI`、`科普`、`纪录片`；再填不想看的词 |
| 4 | 定作息 | 一个或多个时间窗（如 `12:00–13:00`），每窗醒几次 —— 决定它什么时候自己刷 B 站 |
| 5 | 选分享出口 | **先选「私信」**；「公开评论 @ 你」会真的用你的 B 站账号在别人视频下发评论，容易打扰人、也容易被平台判违规，建议先别开 |
| 6 | 开监听（可选） | 评论回复、你的私信。不熟之前关着 |
| 7 | 保存 | 然后到插件目录体检（见下） |

## 六、体检（可选，但建议做一次）

需要电脑上有 Node.js 22 及以上。在 PowerShell 里：

```powershell
cd C:\dsh\dsh-bili-whale
node tools\bili.mjs deps       # 检查 cookie / ffmpeg / Node / 数据目录
node tools\bili.mjs selftest   # 检查配置、登录态、调度器、日记状态
node tools\bili.mjs night plan # 看今晚会不会醒、几点醒
```

- ffmpeg 可以不装：不装就只能读字幕、弹幕、热评，不能抽视频画面帧；装了才能真正「看懂画面」
- 体检里 cookie 报错 = 还没扫码登录；生物钟报错 = 设置里的配置没保存成功

## 七、首次跑通的标志

在 DSH 里问它 / 看日志，出现类似 `[bili-whale] 自主生物钟定时器已注册`、`设置页已挂载` 就说明插件活了。之后它会按你设的时间窗自己醒来刷 B 站，在 `~/.bili-ai/`（Windows 是 `C:\Users\你的用户名\.bili-ai\`）下写日记、存记忆，值得看的会按你选的出口发给你。

## 八、数据和清理

- 配置：`%USERPROFILE%\.dsh\bili-whale.config.json`
- B 站登录态：`%USERPROFILE%\.bili-ai\credentials.json`（只在本机，不上传）
- 记忆 / 日记：`%USERPROFILE%\.bili-ai\`
- 不想用了：DSH 设置里关掉自主作息；要彻底移除，在 PowerShell 里运行 `dsh plugin --profile desktop remove dsh-bili-whale` 再删掉那个文件夹

## 九、注意事项

- 这个插件是社区维护的开源项目，和 B 站、DeepSeek 官方都没关系，出了问题作者和官方都不会兜底
- 它用的是你填的 B 站账号去做真实操作（浏览、点赞收藏、评论、私信），**有被平台风控/限流的风险**，用主号前想清楚；建议先用小号、先只开私信出口、别开公开评论
- 它调用模型会消耗你的 API token；想停就在设置里关掉作息
- 别把它填进任何需要账号密码的地方，它只认 cookie / 扫码
