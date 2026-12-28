<p align="center">
  <img src="./assets/peterhelper.svg" width="100%" alt="PeterHelper · 实时中文字幕与俄语问答">
</p>

<p align="center">
  <strong>macOS 14.2 及以上</strong>　·　Apple 芯片（M 系列）　·　简体中文
</p>

<p align="center">
  <a href="https://github.com/xiangxiang3451/PeterHelper-Releases/releases/download/v1.2.0/PeterHelper-v1.2.0-macOS-arm64.zip"><strong>↓ 下载 v1.2.0（ZIP）</strong></a>　·
  <a href="#课堂-ai-答题与精准选句"><strong>课堂 AI 答题</strong></a>　·
  <a href="#手机双语字幕">手机双语字幕</a>　·
  <a href="#首次打开">首次打开</a>　·
  <a href="#配置服务">配置服务</a>　·
  <a href="https://github.com/xiangxiang3451/PeterHelper-Releases/releases">所有版本</a>　·
  <a href="https://github.com/xiangxiang3451/PeterHelper-Releases/issues">反馈问题</a>
</p>

PeterHelper 把俄语课堂和会议中的发言实时翻译成中文。你可以在 Mac 上看悬浮字幕，用手机对照俄语原文，也可以随时选中课堂里的一个问题，查看俄中双语参考回答。

> [!TIP]
> **v1.2.0 新增 · 课堂 AI 答题与精准选句**
>
> 一段字幕有好几句话？点中你关心的那一句，再点 **生成回答**。Mac 和手机同步显示回答，课堂翻译继续进行。[查看选句示例](#课堂-ai-答题与精准选句)

## 安装

1. 下载上方的 ZIP，或在 [v1.2.0 的 Assets](https://github.com/xiangxiang3451/PeterHelper-Releases/releases/tag/v1.2.0) 中选择 `PeterHelper-v1.2.0-macOS-arm64.zip`。
2. 如果正在使用旧版，先保存课堂并退出 PeterHelper。双击 ZIP 解压，将 **PeterHelper.app** 拖入「应用程序」，按提示替换旧版后打开。

<details>
<summary><strong>如何用 SHA-256 校验下载的安装包？</strong></summary>

`.sha256` 是可选的校验文件。GitHub 自动生成的 `Source code` 压缩包只包含下载仓库的文件。安装应用只需要上面的 ZIP。

如果 ZIP 保存在默认的「下载」文件夹，在「终端」中运行以下命令。

```sh
shasum -a 256 ~/Downloads/PeterHelper-v1.2.0-macOS-arm64.zip
```

v1.2.0 的校验值应与下方完全一致。若有差异，请停止安装并重新下载。校验值一致只能确认文件内容匹配，无法替代 Apple 公证。

```text
beebe7194f834da4a97032666839bfffeecbe1c4afc181afd3f2ebebb37fa861
```

</details>

## 首次打开

> [!IMPORTANT]
> **看到「Apple 无法验证 PeterHelper.app」？**
>
> v1.2.0 仅使用本地临时签名，尚无 Developer ID 签名，也未经过 Apple 公证。请先确认安装包来自本仓库，且校验值与上方一致，再按以下步骤操作。

1. 在提示框中点 **「完成」**，保留应用。
2. 打开 **苹果菜单 → 系统设置 → 隐私与安全性**，向下滚动到「安全性」。
3. 找到提及 **PeterHelper** 的提示，点 **「仍要打开」**。
4. 按提示验证身份，再点 **「打开」**。以后通常可以直接双击启动。

「仍要打开」在尝试启动后的[一小时内可用](https://support.apple.com/zh-cn/guide/mac-help/mh40616/mac)。若已超时，重新双击应用后再回到设置查看。若系统提示应用**已损坏**或**将损坏你的电脑**，请停止安装并查看 [Apple 安全说明](https://support.apple.com/zh-cn/102445)。

## 配置服务

点击左下角的 **设置**（`⌘ ,`），按需填写密钥，然后点击 **保存设置**。如果只用课堂翻译和手机字幕，配置千问即可。

| 功能 | 需要填写 | 获取方式 |
| --- | --- | --- |
| 课堂实时翻译与手机字幕 | 千问 API Key、地域、业务空间 ID | [阿里云百炼](https://help.aliyun.com/zh/model-studio/get-api-key) · [查找业务空间 ID](https://help.aliyun.com/zh/model-studio/obtain-the-app-id-and-workspace-id) |
| 课堂 AI 答题 | 在千问配置基础上补充 DeepSeek API Key | [DeepSeek](https://platform.deepseek.com/api_keys) |
| 独立 AI 答题 | Yandex SpeechKit 的 Secret key 和 DeepSeek API Key | [Yandex Cloud](https://yandex.cloud/en/docs/iam/operations/authentication/manage-api-keys) · [DeepSeek](https://platform.deepseek.com/api_keys) |

千问支持北京和新加坡。请选择创建密钥时的地域，并填写同一业务空间的 ID。密钥保存在本机的 macOS 钥匙串中，可随时在设置中更新或移除。

## 开始听课

| 场景 | 选择模式 | 采集范围 |
| --- | --- | --- |
| 教室、面对面交流 | **线下课堂** | 麦克风收到的声音 |
| 浏览器会议、会议客户端、课程视频 | **线上课堂** | Mac 上所有应用的播放声音，无需额外驱动或浏览器扩展 |

在「课堂实时翻译」或「AI 答题」中选好模式，再点 **开始翻译** 或 **开始监听**。首次使用时，按 macOS 提示允许麦克风或系统录音。

> [!TIP]
> 边看课件边听讲时，点 **悬浮字幕 → 仅看字幕**。下课后回到主窗口，点 **结束并保存**。只关闭字幕小窗，翻译会在主窗口继续。

<details>
<summary><strong>线上课堂会录到我说话的声音吗？</strong></summary>

线上模式不会主动打开本机麦克风。若会议软件把你的声音回放到耳机或扬声器，回放也会被采集。通知、音乐和其他标签页同样可能进入字幕，建议提前暂停无关播放。

</details>

<details>
<summary><strong>怎样继续上一堂课或导出字幕？</strong></summary>

在课堂记录中选中相应课程，点「继续翻译」接着记录，或点「导出 TXT」保存中文全文。另开一堂课时点「新建课堂」。答题页同样支持「继续监听」和「新建会话」。

</details>

## 课堂 AI 答题与精准选句

在 **课堂实时翻译** 中开始或继续翻译，打开课堂页的 **AI 答题** 开关。线上和线下课堂都能使用。用手机提问时，先[扫码配对](#手机双语字幕)。

**例如，老师在同一段里说了三句话。**

> 我们先回顾上节课的内容。**分类和聚类有什么区别？** 请结合一个例子说明。

点中间的问题，选区只覆盖加粗的这一句。想让回答也包含例子，可以手动把最后一句一起选上。

| 设备 | 选一句 | 调整范围 |
| :--- | :--- | :--- |
| Mac | 单击中文字幕中的目标句 | 用鼠标拖选文字，可跨句 |
| 手机浏览器 | 轻点目标句，双语模式下可单独选中文或俄语 | 长按后拖动选择手柄，在同一段原文或译文中选取 |

核对高亮文字和底部预览，再点 **生成回答**。俄语回答和对应的中文翻译会在两端逐步显示。点 **收起** 可以继续看字幕，点 **查看回答** 可以再展开。

> [!NOTE]
> 课堂答题默认关闭。开启后，只有点击 **生成回答** 才会把所选文字发给 DeepSeek 并按账号计费。无需开启 Yandex 监听。若字幕修订导致选区失效，请重新选择。

一次处理一个问题，只显示最新一条临时问答。关闭开关或结束课堂后清除问答，课堂记录和 TXT 导出只保留中文字幕。需要连续练习、中文追问或查看问答历史时，请使用左侧独立的 **AI 答题**。

## 手机双语字幕

线上会议和线下课堂都能使用。手机浏览器默认显示中文，点页面顶部即可切换模式。切换时不必中断翻译或重新扫码。

| 中文 | 俄语原文 | 双语对照 |
| :--- | :--- | :--- |
| 我们来看一个例子。 | Рассмотрим пример. | Рассмотрим пример.<br>**我们来看一个例子。** |

1. **连接**　Mac 和手机连到同一可信 Wi-Fi。在 Mac 上打开 **课堂实时翻译 → 手机字幕**，按提示允许访问本地网络。
2. **扫码**　在两分钟内用手机相机扫码，打开浏览器。Mac 显示「手机已连接」后点 **完成**。若课堂尚未开始，点 **开始翻译**。
3. **听课**　可最小化 Mac 窗口。手机上能调字号、回看最近 16 句，点 **回到最新** 继续跟读。两种文本可能先后到达，双语模式会将原文补到对应译文上方。
4. **断开**　在 Mac 上点 **手机已连接 → 停止分享**，课堂翻译会继续。下课时点 **结束并保存**，配对自动失效。

Mac 从千问的同一次实时翻译中获取原文和译文，通过局域网发送给手机。手机无需另填密钥。切换显示模式不会发起新的模型请求。Mac 的字幕区和悬浮字幕仍显示中文。

> [!IMPORTANT]
> 一次只配对一台手机。手机接收本次分享的原文和译文。开启课堂 AI 答题后，配对手机也能发起付费提问，查看配对后的新问答。手机不会接收音频、密钥或独立答题历史。局域网传输使用未加密的 HTTP 和 WebSocket，请仅在可信网络中使用，并妥善保管二维码。

<details>
<summary><strong>扫码后连接不上怎么办？</strong></summary>

确认手机浏览器有本地网络权限，并在 Mac 配对窗口选择与手机同网段的地址。若校园网或访客网络限制设备互访，可改用个人热点重新扫码。短暂断线时，保留页面即可自动重连。

</details>

## 数据与费用

课堂和答题记录保存在本机，可在应用内查看和删除。使用时，音频和相关文本会按功能发送给对应的云服务，费用由服务商按你的账户计收。请在开始采集前征得参与者同意。

---

[反馈问题](https://github.com/xiangxiang3451/PeterHelper-Releases/issues/new) 时请附上应用版本、macOS 版本、课堂模式和复现步骤。请遮挡密钥和私人课堂内容。
