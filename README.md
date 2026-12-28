<p align="center">
  <img src="./assets/peterhelper.svg" width="100%" alt="PeterHelper · 实时中文字幕与俄语问答">
</p>

<p align="center">
  <strong>macOS 14.2 及以上</strong>　·　Apple 芯片（M 系列）　·　简体中文
</p>

<p align="center">
  <a href="https://github.com/xiangxiang3451/PeterHelper-Releases/releases/download/v1.1.0/PeterHelper-v1.1.0-macOS-arm64.zip"><strong>↓ 下载 v1.1.0（ZIP）</strong></a>　·
  <a href="#手机双语字幕">手机双语字幕</a>　·
  <a href="#首次打开">首次打开</a>　·
  <a href="#配置服务">配置服务</a>　·
  <a href="https://github.com/xiangxiang3451/PeterHelper-Releases/releases">所有版本</a>　·
  <a href="https://github.com/xiangxiang3451/PeterHelper-Releases/issues">反馈问题</a>
</p>

PeterHelper 把俄语课堂和会议中的发言实时翻译成中文。看课件时，用 **悬浮字幕** 跟上讲解。练习口语时，切换到 **AI 答题**，对照俄语原文、中文翻译和双语参考回答，还可以用中文追问。

> [!TIP]
> **v1.1.0 新增 · 手机双语字幕**
>
> Mac 上全屏看课件，手机上逐句对照俄语和中文。[扫码连接手机](#手机双语字幕)，无需安装手机应用。

## 安装

1. 下载上方的 ZIP，或在 [v1.1.0 的 Assets](https://github.com/xiangxiang3451/PeterHelper-Releases/releases/tag/v1.1.0) 中选择 `PeterHelper-v1.1.0-macOS-arm64.zip`。
2. 双击 ZIP 解压，将 **PeterHelper.app** 拖入「应用程序」，再从那里打开。

<details>
<summary><strong>如何用 SHA-256 校验下载的安装包？</strong></summary>

`.sha256` 是可选的校验文件。GitHub 自动生成的 `Source code` 压缩包只包含下载仓库的文件。安装应用只需要上面的 ZIP。

如果 ZIP 保存在默认的「下载」文件夹，在「终端」中运行以下命令。

```sh
shasum -a 256 ~/Downloads/PeterHelper-v1.1.0-macOS-arm64.zip
```

v1.1.0 的校验值应与下方完全一致。若有差异，请停止安装并重新下载。校验值一致只能确认文件内容匹配，无法替代 Apple 公证。

```text
f54679f6325b827c6a69f6f51d13bbac27dd85e46f7a314f3e846a7c5d2fa42c
```

</details>

## 首次打开

> [!IMPORTANT]
> **看到「Apple 无法验证 PeterHelper.app」？**
>
> v1.1.0 仅使用本地临时签名，尚无 Developer ID 签名，也未经过 Apple 公证。请先确认安装包来自本仓库，且校验值与上方一致，再按以下步骤操作。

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
| AI 答题 | Yandex SpeechKit 的 Secret key 和 DeepSeek API Key | [Yandex Cloud](https://yandex.cloud/en/docs/iam/operations/authentication/manage-api-keys) · [DeepSeek](https://platform.deepseek.com/api_keys) |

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

## 手机双语字幕

线上会议和线下课堂都能使用。手机浏览器默认显示中文，点页面顶部即可切换模式。切换时不必中断翻译或重新扫码。

| 中文 | 俄语原文 | 双语对照 |
| :--- | :--- | :--- |
| 我们来看一个例子。 | Рассмотрим пример. | Рассмотрим пример.<br>**我们来看一个例子。** |

1. **连接**　Mac 和手机连到同一可信 Wi-Fi。在 Mac 上打开 **课堂实时翻译 → 手机字幕**，按提示允许访问本地网络。
2. **扫码**　在两分钟内用手机相机扫码，打开浏览器。Mac 显示「手机已连接」后点 **完成**。若课堂尚未开始，点 **开始翻译**。
3. **听课**　可最小化 Mac 窗口。手机上能调字号、回看最近 16 句，点 **回到最新** 继续跟读。两种文本可能先后到达，双语模式会将原文补到对应译文上方。
4. **断开**　在 Mac 上点 **手机已连接 → 停止分享**，课堂翻译会继续。下课时点 **结束并保存**，配对自动失效。

Mac 从千问的同一次实时翻译中获取原文和译文，通过局域网发送给手机。手机无需另填密钥。切换显示模式不会发起新的模型请求。Mac 主窗口、悬浮字幕、课堂记录和 TXT 导出仍为中文。

> [!IMPORTANT]
> 每次只配对一台手机。配对后，手机会收到本次分享期间的俄语原文和中文译文，不会收到音频、密钥、历史记录或 AI 答案。局域网传输使用未加密的 HTTP 和 WebSocket，请仅在可信网络中使用，并妥善保管二维码。

<details>
<summary><strong>扫码后连接不上怎么办？</strong></summary>

确认手机浏览器有本地网络权限，并在 Mac 配对窗口选择与手机同网段的地址。若校园网或访客网络限制设备互访，可改用个人热点重新扫码。短暂断线时，保留页面即可自动重连。

</details>

## 数据与费用

课堂和答题记录保存在本机，可在应用内查看和删除。使用时，音频和相关文本会按功能发送给对应的云服务，费用由服务商按你的账户计收。请在开始采集前征得参与者同意。

---

[反馈问题](https://github.com/xiangxiang3451/PeterHelper-Releases/issues/new) 时请附上应用版本、macOS 版本、课堂模式和复现步骤。请遮挡密钥和私人课堂内容。
