## 你好喵，谢谢你点开我的个人资料喵

信息管理与信息系统（2027 届）。做 Python 后端、RAG 检索链路、本地大模型推理与排障。

求职ing…… 接受线上 / 线下 offer，境内外都可以。

---

## 开源

- **[dev-sidecar](https://github.com/docmirror/dev-sidecar)** — 主要维护者之一，累计 324 次提交。基于 Electron + mitmproxy 的开发者网络代理工具，25,000+ Star
- **[config-convert](https://github.com/cute-omega/config-convert)** — 把 Sheas Cealer 配置转换成 dev-sidecar 远程配置，GitHub Actions 每 8 小时自动更新
- **[markitdown-tk-gui](https://github.com/cute-omega/markitdown-tk-gui)** — 批量文件转 Markdown 的桌面工具，800MB PDF 不卡界面、不爆内存，PDF 引擎比 pdfminer 快 57 倍

## 在做的事

**RAG 检索，不依赖向量库**

跑在 RK3566（四核 A55）上的群问答机器人：753 个知识块、512 维嵌入、纯 numpy 手写 BGE 前向，无 PyTorch 依赖，连续运行四个月无故障。选这条路的理由很笨：那台板子装不下 PyTorch。

**本地大模型推理**

8GB 显存上跑 llama.cpp 与多模型路由，按 32k / 64k 上下文档位调整专家层卸载数与 KV cache 量化，在显存、速度、可用上下文之间实测取优；engram 表跨机卸载，把权重拆成定长行文件放到局域网另一台机器。

## 联系

shenshuoself@outlook.com
