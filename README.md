# Dify 商业计划书工作流

[下载工作流 DSL](https://raw.githubusercontent.com/HOROE-Intellengence/Dify_Case_BP/main/dify-bp-workflow.yml) · [查看 YAML](./dify-bp-workflow.yml)

这是工作台「完整 BP」在 2026 年 12 月 8 日 11:03（北京时间）发布的版本。导出自 Dify 1.17.0，DSL 版本为 `0.7.0`，包含 393 个节点、448 条连线。导入后应用名为「1118上线前微调」。

| 运行模式 | 主要输出 |
| --- | --- |
| 完整BP | 研究报告、逐页大纲、A/B 两版图片链接与交付清单，可选生成备用页 |
| 研究与头脑风暴 | 研究报告、知识库证据、头脑风暴结果与检查记录 |
| 仅检索 | 针对 `kb_query` 的知识库检索结果 |

## 导入与配置

1. 在 Dify 工作室选择「导入 DSL 文件」，上传 `dify-bp-workflow.yml`。导出时使用的插件为 `langgenius/openai` 1.2.1 和 `bowenliang123/md_exporter` 4.0.0。
2. 在模型供应商中配置 `claude-sonnet-5-5`、`claude-haiku-5-5`、`gemini-4-neon`。这些名称是原环境的模型别名，也可以在对应节点改选可用模型。
3. 将「检索此知识库」「定向检索选定资料」「WeKnora原文检索」绑定到自己的知识库。对接知识库授权与清单服务（`weknora-dify-bridge`）以及素材识别服务（`/probe`），按部署环境调整地址。仓库只包含工作流，运行依赖这些外部服务。
4. 在 Dify 内设置所需密钥，检查联网检索、图片生成与轮询接口。公开文件中的 7 个密钥变量均为空，示例项目名和内部标识已脱敏。

## 首次试跑

三种模式都会先校验知识库授权。建议先把 `research_mode` 设为「仅检索」，传入授权服务签发的 `kb_grant` 和检索问题 `kb_query`，确认能返回 `knowledge_results`。再选择「完整BP」，通过 `bp_file` 上传一份 PDF，按需补充项目简介和发展路线。完整运行会调用模型、检索和生图服务，可能产生费用。
