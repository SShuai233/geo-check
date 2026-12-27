# 树爱 GEO · AI品牌推荐度诊断助手

**Shuai GEO V1.0** 免费使用。用一句话检查你的品牌在当前 AI 环境里能否被找到、哪些同行更常出现、信息来自哪里，以及明天能先改什么。

> 帮我做一次 GEO 诊断。我在北京大兴开了一家东北烤肉店，名字叫 XX 烤肉。

## 快速体验

- **普通聊天** · 下载[通用提示词](通用提示词.txt)，复制全文到新对话，末尾加上你的问题，一次发送。怕遗漏信息就只写店名、地区和主营业务。
- **支持自定义 Skill 的助手** · 下载 [geo-check.zip](https://github.com/SShuai233/geo-check/releases/latest/download/geo-check.zip)。有技能导入入口时按客户端提示上传压缩包或选择解压后的 geo-check 文件夹。安装后直接提出诊断请求。
- **Codex** · 将解压后的 geo-check 整个目录放到项目的 `.agents/skills/` 下。确认路径为 `.agents/skills/geo-check/SKILL.md`。在该项目发起新对话，输入上面的请求。也可输入 `$geo-check` 指定技能。若列表未更新，重启 Codex。已有同名技能时先备份。

[完整体验包](https://github.com/SShuai233/geo-check/releases/latest/download/shuai-geo-v1.0.0.zip) 包含两种版本、说明和演示报告。无需 API Key、服务器或开发环境。

## 演示效果

[查看思源笔记报告](examples/思源笔记.md) · [下载独立 HTML](https://github.com/SShuai233/geo-check/releases/latest/download/demo.html)

五道消费者问题，每题取两篇相关页面。思源笔记在其中四道的样本中出现。**4/5 是公开检索覆盖**。打开 HTML 就能看对比图、核对原始链接、展开每道题，或打印保存为 PDF。录屏时将浏览器窗口调成 9:16。

## 如何读懂结果

默认生成 5 个问题，也可以指定数量或直接给出原题。自动生成的题目避开品牌名，定向查询另列。报告会注明数据来自哪里。

| 当前环境 | 可以看到什么 |
| --- | --- |
| 能逐题隔离上下文 | 独立问答样本推荐率。明确推荐的有效回答数 ÷ 有效回答总数 |
| 只能联网搜索 | 公开检索覆盖。品牌出现的有效题数 ÷ 有效检索题数 |
| 你提供了回答或截图 | 实际提及和明确推荐的条数，按来源分组 |
| 只能离线聊天 | 问题清单、资料缺口及核实步骤 |

同一回答内重复提及只算一次。只有明确推荐才计入推荐数。没有有效样本时显示“暂无有效检测数据”。样本受环境和时间影响，引用来源只说明信息出处。

## 支持范围

[Agent Skills 规范](https://agentskills.io/specification)规定了技能文件格式。[Codex](https://learn.chatgpt.com/docs/build-skills) 支持目录安装。[豆包开放平台](https://open.doubao.com/document/plugin-docs-center/01-skills) 介绍插件中的 Skill，[千问办公](https://docs.open.qwenwork.cn/zh/capabilities/skill-development/introduction-to-skills) 介绍技能包，[DeepSeek Harness](https://www.deepseek.com/zh/harness/) 展示了插件内技能。实际入口取决于客户端和账号权限。找不到独立导入入口时可直接用通用提示词。

两种版本共用诊断正文。能写文件时会尝试附上 HTML，标准版带内置模板，提示词版由助手现场生成。任何环境都可以先读 Markdown 报告。

## 验证记录

- 通过 Skill 格式校验。Codex 环境完成公开检索示例和隔离任务的导入分析测试。
- 在 Edge 验证了本地 HTML、移动端布局、竖屏、证据折叠和 PDF 导出。用构造样本核对了去重、提及与推荐、无有效数据及危险链接处理。
- 独立消费者问答采样、豆包、千问办公和 DeepSeek 客户端安装及运行仍待实测。
