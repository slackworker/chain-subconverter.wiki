# 欢迎使用 chain-subconverter Wiki

## 👋 项目核心价值

`chain-subconverter` 是一个为 [Mihomo (Clash Meta 内核)](https://wiki.metacubex.one/) 用户设计的链式代理订阅转换器。

**它主要解决了以下痛点：**

* 市面上常用的订阅转换服务不支持 Mihomo 内核的 `dialer-proxy`（链式代理）字段配置，并且会将其过滤掉。
* 对于需要使用链式代理功能并希望保持订阅自动更新的用户而言，不得不频繁手动修改 YAML 配置文件，过程繁琐且易出错。

`chain-subconverter` 通过提供一个易于部署的后端服务和直观的前端配置界面，让您能够：

* **轻松部署**：通过 Docker 一键部署服务。
* **便捷配置**：在 Web 前端为您的“落地节点”指定“前置节点/组”。
* **智能识别**：支持自动识别并填充链式代理节点对，简化配置（依赖节点命名规范）。
* **动态应用**：生成新的订阅链接，每次客户端通过此链接更新订阅时，链式配置都将被动态应用到最新的原始订阅内容上。

您可以通过以下链接在线预览和体验本项目：

[➡️ 点击这里进行在线预览](https://chain-subconverter-latest.onrender.com/)

**⚠️ 重要提醒：**
* 以上仅供项目预览，不保证服务的稳定性。
* 本项目完全开源，设计上不记录任何用户敏感信息。
* **信别人不如信自己**，我们强烈建议每个人自行部署服务使用。[《部署指南》](Deployment-Guide.md)

## 🚀 快速导航

以下是本 Wiki 的核心内容，帮助您快速开始和深入了解：

* **[部署指南 (Deployment-Guide)](Deployment-Guide)**：了解如何在您的设备上通过 Docker 部署 `chain-subconverter` 服务。
* **[快速上手与使用教程 (Usage-Guide)](Usage-Guide)**：学习如何使用前端界面配置您的链式代理订阅。
* **[节点命名规范 (自动识别) (Node-Naming-Convention)](Node-Naming-Convention)**：为了提高配置效率，请参考此处的节点命名建议。
* **[常见问题 (FAQ)](FAQ)**：查找常见问题的解答。

---

**其他重要链接：**

* **[GitHub Releases](https://github.com/slackworker/chain-subconverter/releases)**：查看所有版本的发布历史和更新日志。
* **[提交问题或建议](https://github.com/slackworker/chain-subconverter/issues)**：遇到问题或有功能想法？欢迎在此提出。
* **Mihomo `dialer-proxy` 官方文档参考**：[https://wiki.metacubex.one/config/proxies/dialer-proxy/](https://wiki.metacubex.one/config/proxies/dialer-proxy/)