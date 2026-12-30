# Doc Weave Kit

[English](https://github.com/Doc-Weave-Kit/.github/blob/main/profile/README.md) · [官方网站](https://doc-weave-kit.github.io/)

**让文档处理更简单、更可靠。**

Doc Weave Kit 是一组面向真实工程场景的开源文档与数据处理工具，覆盖大规模数据读取、电子表格与 PDF 生成，以及浏览器端文档预览。各项目可独立使用，也可组合构建完整的文档处理流程。

## 核心项目

| 项目 | 用途 | 技术 |
| --- | --- | --- |
| [RowBind](https://github.com/Doc-Weave-Kit/RowBind) | 统一读取 CSV、XLSX、XLSB，支持对象映射、流式批处理及可选 SQL Server Bulk Copy 集成。 | Java 8+ |
| [SheetWeave](https://github.com/Doc-Weave-Kit/SheetWeave) | 通过可组合的 Java API 流式生成 XLSX 和 XLSB 报表，支持可复用样式与列配置。 | Java 8+ |
| [PdfWeave](https://github.com/Doc-Weave-Kit/PDFWeave) | 使用可复用 Java 组件生成 PDF 1.7 文档，支持灵活布局、表格、分页与矢量绘制。 | Java 8+ |
| [DocMonocle](https://github.com/Doc-Weave-Kit/DocMonocle) | 浏览器端只读文档预览，覆盖电子表格、文本、Markdown、PDF、Word 与 PowerPoint。 | React / TypeScript |

[体验 DocMonocle 在线演示](https://doc-weave-kit.github.io/DocMonocle/)

## 工程设计原则

- **专注与可组合**：提供清晰、实用的 API，使用 Java 组件定义布局与样式。
- **流式优先**：在适用场景采用流式处理、有界内存与按需渲染。
- **精简依赖**：RowBind 核心、SheetWeave 和 PdfWeave 仅依赖 JDK；其他集成按需引入依赖。
- **准确性与可维护性**：重视格式正确性、清晰的架构、测试及明确的功能边界。
- **开放透明**：公开源代码、文档、示例与开发路线。各项目的许可协议及兼容性以对应仓库为准。

## 相关项目

通用开发工具与日常实用工具现由 [Everyday Kit](https://github.com/Everyday-Kit) 维护。

欢迎提交问题、改进建议与代码贡献。

---

[官方网站](https://doc-weave-kit.github.io/) · [全部仓库](https://github.com/orgs/Doc-Weave-Kit/repositories)
