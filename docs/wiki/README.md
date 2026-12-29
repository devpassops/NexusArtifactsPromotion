# Nexus Artifacts Promotion 插件 Code Wiki

本目录是仓库的结构化代码 Wiki，基于源码（pom.xml `2.1.0`，Nexus 3.45.0+ 兼容）分析生成。

## 文档目录

| 文档 | 内容 |
|------|------|
| [01-项目总览](01-项目总览.md) | 项目定位、功能清单、技术栈、目录结构 |
| [02-架构设计](02-架构设计.md) | 分层架构、请求链路、核心业务流程 |
| [03-REST-API接口](03-REST-API接口.md) | 全部 REST 端点、数据模型、异常映射 |
| [04-服务层与关键类](04-服务层与关键类.md) | service/security/config/task 包关键类与函数说明 |
| [05-前端UI插件](05-前端UI插件.md) | Rapture/ExtJS 前端插件结构与 i18n |
| [06-依赖关系](06-依赖关系.md) | Maven 依赖、模块间依赖与调用关系 |
| [07-构建运行与CI](07-构建运行与CI.md) | 构建、部署、运行方式、CI/CD、测试 |

## 快速结论

- **项目类型**：Sonatype Nexus Repository Manager 3 的 OSGi 插件（Maven bundle 打包），提供「制品晋级 Promotion」与「Proxy 仓库远程同步 Sync」两大能力，含通用 Maven/npm 等格式与 Docker 镜像专用两条链路。
- **后端**：Java 8 + JAX-RS + Guice/Sisu，依赖全部 `provided`，最终 JAR 仅含本插件代码。
- **前端**：ExtJS（Nexus Rapture UI 框架），源码单文件 `PluginConfig.js`，构建时生成 `prod.js`/`debug.js`。
- **运行方式**：`./build.sh package` 打出 JAR → 放入 `${NEXUS_HOME}/system/com/nexus/artifacts/nexus-artifacts-promotion-plugin/<版本>/` → 重启 Nexus。
- **入口**：`NexusArtifactsPromotionPlugin`（插件描述）+ `META-INF/sisu/javax.inject.Named`（Sisu 组件注册表）。
