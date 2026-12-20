# Private Agent

**Your personal digital vault and AI assistant.** Store sensitive information such as accounts, passwords, and notes in encrypted form on your computer. Run open source language models locally to reduce reliance on third party AI platforms and avoid cloud model token charges.

Private Agent brings knowledge scattered across documents, conversations, and AI tools into a growing personal knowledge and memory system. Connect a messaging app to search your local documents and recall past memories through chat. Over time, your assistant learns your habits and preferences.

## Highlights

- **Local AI:** Run model inference on your computer with Ollama.
- **Personal knowledge base:** Import PDF, Word, and Markdown documents to find information quickly.
- **Long-term memory:** Retain important information and import memories from other AI tools.
- **Feishu integration:** Use your assistant directly in your everyday work chats.
- **File vault:** Store files in encrypted form and optionally sync them to Tencent Cloud COS.
- **Desktop client:** Configure the local environment and manage the service from a graphical interface.

Private Agent is designed for individuals and teams who want to spend less time searching for scattered information or repeatedly explaining context to AI.

## Downloads

Download installers from [Releases](https://github.com/william8250/private_agent_releases/releases).

| Platform | Installer | Status |
| --- | --- | --- |
| macOS (Apple Silicon) | Private-Agent-macOS.dmg | Pending release |
| Windows | Private-Agent-Windows-Setup.exe | Not yet available |

## macOS Installation and Setup

1. Download and open the DMG, then drag Private Agent into Applications.
2. Open the client and follow the local environment setup prompts for Homebrew and Ollama. Download the chat and embedding models. Initial setup requires an internet connection and sufficient disk space.
3. Create an internal app in the [Feishu Developer Console](https://open.feishu.cn/app). Enable the bot, configure message permissions and long connection events, and complete your organization’s approval and publishing process.
4. In the client’s Feishu settings, enter the App ID, App Secret, and database master password. Keep the master password safe.
5. Open the service console and start the bot. You can then message it directly or mention it in a group chat.

## Documents and Memory

- Use **Document Import** to add documents or folders to the knowledge base, or archive files separately in the file vault.
- Use **Memory Migration** to select a supported export, review the redacted preview, and choose how to handle each memory.
- Use **Cloud Storage** to configure COS for encrypted vault files. This does not back up the knowledge base database.
- Stop the bot before importing documents or memories.

## Data and Runtime

Model inference runs locally through Ollama. Feishu messages travel through the Feishu platform. If COS is enabled, encrypted files can be synced to the configured bucket. macOS local data is stored in `~/Library/Application Support/PrivateAgent/`.

## Feedback

Report issues via [GitHub Issues](https://github.com/william8250/private_agent_releases/issues). Please do not attach credentials, databases, or personal documents.
