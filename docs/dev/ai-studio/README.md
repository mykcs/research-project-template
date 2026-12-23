# Google AI Studio 开发兼容

本模板支持采用 Google AI Studio Build 开发的 Web 项目。在具体项目启用此布局时，在 Dev 入口注明「本项目兼容 Google AI Studio Build 开发」，并登记导入根、保留的入口、运行命令与验收状态。

## 应用根目录

直接从 GitHub 导入时，默认用仓库根作为应用根。已使用的启动入口和构建配置保留在应用根，业务实现可放入 `src/`；综合项目可将网站实现放在 `website/`，由根入口调用。若希望把应用根移到子目录，先验证该导入方式能识别新位置。[Google AI Studio Build 文档](https://aistudio.google.com/docs/aistudio-build-mode#github-integration)

以下是 Vite、TypeScript、Bun 和 Node 服务组合的七个根目录文件。其他技术栈按实际启动命令和工具配置登记对应文件。

| 文件 | 用途 |
| --- | --- |
| `metadata.json` | AI Studio 应用元数据及预览权限。 |
| `package.json` | 依赖、开发启动和构建命令。 |
| `bun.lock` | Bun 锁定依赖；使用其他包管理器时保留其实际锁文件。 |
| `index.html` | Vite 的 HTML 入口。 |
| `vite.config.ts` | Vite 构建与开发服务器配置。 |
| `tsconfig.json` | TypeScript 类型检查与文件范围。 |
| `server.ts` | 全栈应用的服务端启动入口，可只导入实际实现。纯前端项目按启动方式登记。 |

跟踪应用源码及预览必需的资源。对话草稿和中间预览可放入忽略的 `.aistudio/artifacts/`。密钥使用获准的环境变量或平台密钥设置。

## 验证与交接

1. 记录用于导入的 Git 提交。在干净检出中按锁文件安装依赖，验证构建、启动和代表性页面或接口。
2. 在 AI Studio 导入同一版本，确认能打开预览、编辑并运行。分别记录本地和云端结果，尚未运行的验证标记为待测。
3. 通过 GitHub 分支和 PR 交接正式改动，合并后从 GitHub 拉回新版本验证预览。

通用要求见 [协作规范第 3.3 节](../RESEARCH_COLLABORATION_STANDARD.md#33-google-ai-studio-build-兼容按需启用)。
