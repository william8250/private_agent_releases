# Private Agent

本地 AI 助手，支持飞书机器人、本地知识库与长期记忆。

## 下载

前往 [Releases](https://github.com/william8250/private_agent_releases/releases) 下载安装包。

| 平台 | 文件 | 状态 |
| --- | --- | --- |
| macOS（Apple Silicon） | Private-Agent-macOS.dmg | 待发布 |
| Windows | Private-Agent-Windows-Setup.exe | 暂未提供 |

## macOS 安装与使用

1. 下载 DMG，打开后将 Private Agent 拖到“应用程序”。
2. 打开客户端。按本地环境页面提示准备 Homebrew 和 Ollama，下载聊天模型与向量模型。首次准备需要联网和足够的磁盘空间。
3. 在[飞书开放平台](https://open.feishu.cn/app)创建企业自建应用，启用机器人，配置消息权限和长连接事件，完成企业审批与发布。
4. 在客户端“飞书接入”填写 App ID、App Secret 和数据库主密码。请妥善保管主密码。
5. 打开“运行控制台”，启动机器人。在飞书私聊机器人或在群里 @机器人。

## 资料与记忆

- 在“资料导入”选择文档或文件夹加入知识库，也可将文件单独归档到文件保险箱。
- 在“记忆迁移”选择支持的导出文件，查看脱敏预览并确认每条记忆的处理方式。
- 在“云端存储”配置 COS，可同步文件保险箱中的密文；不会备份知识库数据库。
- 导入资料或记忆前，请先停止机器人。

## 数据与运行环境

模型推理在本机 Ollama 执行。飞书消息经飞书平台传输；启用 COS 后，文件密文可同步到配置的存储桶。macOS 本地数据位于 `~/Library/Application Support/PrivateAgent/`。

## 反馈

请通过 [Issues](https://github.com/william8250/private_agent_releases/issues) 反馈问题，请勿附带凭证、数据库或个人文档。
