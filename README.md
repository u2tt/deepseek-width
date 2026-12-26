<div align="center">
  <h1>DeepSeek / Gemini 内容宽度调节</h1>
  <p><strong>按窗口内容区比例调整网页宽度；DeepSeek 还可自动收起思考过程。</strong></p>
  <p><a href="https://greasyfork.org/zh-CN/scripts/603529"><strong>安装用户脚本</strong></a> &nbsp;·&nbsp; <a href="https://github.com/u2tt/deepseek-width/issues">反馈问题</a></p>
  <p>
    <a href="https://github.com/u2tt/deepseek-width/blob/main/content-width.user.js"><img src="https://img.shields.io/badge/Userscript-3.0.0-4c8bf5?style=flat-square" alt="用户脚本版本 3.0.0"></a>
    <a href="https://github.com/u2tt/deepseek-width/blob/main/LICENSE"><img src="https://img.shields.io/github/license/u2tt/deepseek-width?style=flat-square" alt="MIT 许可"></a>
    <a href="https://github.com/u2tt/deepseek-width/stargazers"><img src="https://img.shields.io/github/stars/u2tt/deepseek-width?style=flat-square" alt="GitHub Stars"></a>
    <a href="https://github.com/u2tt/deepseek-width/blob/main/content-width.user.js"><img src="https://img.shields.io/badge/Language-JavaScript-F7DF1E?style=flat-square" alt="JavaScript"></a>
    <a href="https://greasyfork.org/zh-CN/scripts/603529"><img src="https://img.shields.io/badge/Sites-DeepSeek%20%2B%20Gemini-4c8bf5?style=flat-square" alt="支持 DeepSeek 和 Gemini"></a>
  </p>
</div>

这是一个 Tampermonkey / Violentmonkey 用户脚本，不是 DeepSeek 或 Google 的官方产品。

## 界面预览

![Gemini 内容宽度调整示例](test/gw-real-85.png)

*Gemini 页面在缩窄比例下的效果示例。*

![DeepSeek 思考区与脚本设置面板示例](test/real3-panel.png)

*DeepSeek 设置面板与思考区控制示例。*

## 功能

- **DeepSeek**：按当前内容区比例调整正文宽度；可自动收起思考过程，并保留站点原有的展开交互。
- **Gemini**：按比例调整对话、回答正文与输入区域宽度，保持居中布局。
- **随窗口变化**：宽度以内容区比例设置，调整窗口或侧栏时会跟随布局变化。
- **独立设置**：两个站点分别保存宽度和功能开关；设置面板从用户脚本菜单打开，也可用 `Alt+Shift+W` 切换。
- **快捷调节**：滑块支持 30%–100% 比例，设置面板可用常用比例按钮和滚轮微调。

## 安装

1. 在浏览器中安装 Tampermonkey、Violentmonkey 或其他兼容的用户脚本管理器。
2. 打开 [Greasy Fork 安装页](https://greasyfork.org/zh-CN/scripts/603529)，选择安装并在管理器中确认。
3. 刷新 `chat.deepseek.com` 或 `gemini.google.com`；从扩展菜单选择「⚙ 打开设置面板」调整宽度。

如果以前分别安装过 DeepSeek 或 Gemini 旧脚本，请先移除旧版本，避免多个脚本同时修改页面。

## 使用

- 拖动滑块调整比例；「原生」会关闭宽度覆盖，恢复站点原始宽度。
- 在 DeepSeek 设置中可切换自动收起思考过程；正在生成的思考块不会被脚本收起，用户手动展开的块会保持展开。
- 按 `Alt+Shift+W` 打开或关闭设置面板；按 `Esc` 或点关闭按钮收起面板。
- 两个站点的设置独立保存，改变一边不会覆盖另一边。

## 隐私

脚本只在匹配的网页中调整界面。设置由用户脚本管理器的本地存储保存；没有可用的管理器存储 API 时，回退到当前站点的 `localStorage`。本项目不要求账号或 API Key，也不提供云端设置同步。

## 自测与开发

主脚本是根目录的 [`content-width.user.js`](content-width.user.js)。本地模拟测试可运行：

```bash
./run-test.sh
```

测试脚本需要本机 Chrome、Node.js 和 Python 3；它运行本地模拟页面，不验证 DeepSeek 或 Gemini 线上页面。修改后也可在目标页面手动检查设置面板、宽度恢复、侧栏变化和思考区交互。

## 已知限制

- 页面结构或样式更新可能导致容器识别失效；DeepSeek 与 Gemini 的在线界面会持续变化。
- 调宽度会让正文重新折行，未锚定的其他行可能随排版上下移动。
- DeepSeek 的自动收起依赖站点自身的折叠交互；生成中的思考内容不会被自动收起。
- 移动端与触屏环境未作为本项目的验证目标。

## 反馈与许可

可在 [GitHub Issues](https://github.com/u2tt/deepseek-width/issues) 报告问题。项目按 [MIT License](LICENSE) 发布。
