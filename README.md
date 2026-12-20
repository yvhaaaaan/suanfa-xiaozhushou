# 算法小助手

在 Windows 上用快捷键截取编程题，交给自己配置的 MiMo 或 Claude 服务生成代码。长题可以分多次截图，生成的代码会复制到剪贴板。

**[下载 Windows 版 ZIP](https://github.com/yvhaaaaan/suanfa-xiaozhushou/releases/download/v1.0.0/suanfa-xiaozhushou-windows.zip)** · [查看版本和校验值](https://github.com/yvhaaaaan/suanfa-xiaozhushou/releases/latest)

请从上面的链接下载程序。GitHub 的 **Code → Download ZIP** 只包含仓库里的文档和配置示例。程序已打包成 EXE，无需另装 Python。

## 第一次使用

1. 右键点击下载的 ZIP，选择“全部解压”。把 `算法小助手.exe` 和 `config.json` 放在同一个可写目录。
2. 用记事本打开 `config.json`，按下表填写自己使用的服务。保留英文双引号和逗号，密钥前面不加 `Bearer`。
3. 保存配置并关闭记事本，再双击 `算法小助手.exe`。程序在后台运行，蓝色图标可能在任务栏右侧的隐藏图标中。
4. 默认使用 MiMo 和 C++。如果用 Claude，首次启动后按 `Ctrl + F7` 切换。程序会记住上次选择的服务和语言。

| 服务 | 在哪填 | 填写内容 |
| --- | --- | --- |
| MiMo | `"api"` 下的第一处 `"api_key"` | 使用预设的 MiMo Token Plan 入口时只需填写对应的密钥。若使用其他入口，请同时核对 `base_url` 和 `model`。 |
| Claude | `"claude"` 下的第二处 `"api_key"` | 填写密钥与可信服务的 `base_url`，并确认 `model` 支持图片。程序会自动拼接 `/v1/messages`，地址中不要再重复填写。 |

只填要用的服务即可。示例为 `"api_key": "在这里粘贴自己的密钥"`。更新配置前按 `Ctrl + Shift + F12` 退出，保存后重新启动。

## 快捷键

| 操作 | 快捷键 |
| --- | --- |
| 将当前整个桌面加入待发送列表，可重复截图 | `Ctrl + F11` |
| 发送列表中的截图。若列表为空，直接截取当前桌面并发送 | `Ctrl + Shift + F11` |
| 复制原代码并让报错可见后，发送剪贴板代码和报错截图请求修复 | `Ctrl + F8` |
| 在当前输入框逐字输入剪贴板内容，再按暂停或继续 | `Ctrl + F9` |
| 在 C++、C、Python、Java 间循环切换 | `Ctrl + F10` |
| 切换 MiMo 和 Claude | `Ctrl + F7` |
| 退出程序 | `Ctrl + Shift + F12` |

提交成功后按 `Ctrl + V` 粘贴生成的代码。默认关闭弹窗，遇到问题可查看程序同目录下的 `mimo_hotkey.log`。

## 隐私与使用范围

- 截图包含所有显示器上的可见内容。请先关闭密钥、聊天记录等敏感窗口。提交时，截图会发送到选定的服务，可能产生 API 费用。
- 默认在 `screenshots` 目录保存截图。将 `save_screenshots` 改为 `false` 可以关闭本地截图保存。程序还可能保存日志和最近的接口响应。
- 下载包中的两处密钥均为空，程序只从配置文件读取密钥。填写后，密钥以明文保存在本机。请分享原始下载链接，勿上传自己的配置、截图或日志。
- 请仅在允许使用 AI 辅助的练习和工作场景中使用，并自行检查生成的代码。
