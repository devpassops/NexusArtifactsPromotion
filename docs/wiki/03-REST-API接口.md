# 03 REST API 接口

全部端点由 JAX-RS 资源类实现（`resource/` 包），挂载在 Nexus 内置 REST 容器下，认证走 Nexus 会话 Cookie + CSRF。源码证据见各类 `@Path` 注解。

## PromotionResource — `/v1/promotion`

[PromotionResource.java](../../src/main/java/com/nexus/artifacts/promotion/resource/PromotionResource.java#L38-L46)

| 方法 | 路径 | 入参 | 返回/行为 | 调用 |
|------|------|------|-----------|------|
| GET | `/permission?repository=&format=` | 仓库名、格式 | 当前用户是否可对该仓库晋级 | `PermissionChecker` |
| GET | `/targets?sourceRepository=&format=` | 源仓库、格式 | `TargetRepositoryList`：同格式、非 proxy、有 edit+delete 权限的仓库 | `PromotionService.listTargetRepositories` |
| POST | `/preview` | `PromotionRequest` + Nexus base URL | `FilePreviewResponse`：待晋级文件清单 | `PromotionService.previewPromotion` |
| POST | `/execute` | `PromotionRequest` | `{taskId}`，任务异步执行 | `PromotionService.promote` |
| GET | `/task/{taskId}` | 任务 ID | `PromotionTaskResult`：任务状态+逐文件成功/失败 | `PromotionService.getTaskResult` |

## SyncResource — `/v1/sync`

[SyncResource.java](../../src/main/java/com/nexus/artifacts/promotion/resource/SyncResource.java#L32-L40)

| 方法 | 路径 | 入参 | 返回/行为 | 调用 |
|------|------|------|-----------|------|
| GET | `/permission?repository=&format=` | 仓库名、格式 | 是否有同步权限（proxy + edit） | `PermissionChecker.hasSyncPermission` |
| POST | `/execute` | `SyncRequest` | `{taskId}`，异步执行；Docker 格式自动转 DockerService | `SyncService.sync` |
| GET | `/task/{taskId}` | 任务 ID | `SyncTaskInfo`：状态+文件明细 | `SyncService.getTaskInfo` |
| GET | `/proxy-repositories` | — | Proxy 仓库列表及各仓库 delete 权限标记 | `RepositoryManager` + `PermissionChecker` |

## SyncQueueResource — `/v1/sync/queue`

统一任务队列页面数据源（登录即可访问，无需管理员权限）。[SyncQueueResource.java](../../src/main/java/com/nexus/artifacts/promotion/resource/SyncQueueResource.java#L38-L47)

| 方法 | 路径 | 行为 | 调用 |
|------|------|------|------|
| GET | `/` | 全部任务列表（promotion+sync 合并），支持分页/筛选参数 | `SyncService.getAllSyncTasks` + `PromotionService.getAllPromotionTasksAsSyncTaskInfo` + `DockerService.getAll*` |
| GET | `/active` | 活跃任务列表 | `getActiveSyncTasks` 等 |
| GET | `/task/{taskId}` | 单任务详情 | `getTaskInfo`/`getTaskResult` |
| POST | `/terminate/{taskId}` | 终止任务 | `cancelTask`（`TaskExecutorService` 统一入口） |
| GET | `/user` | 当前登录用户名 | `PermissionChecker.getCurrentUsername` |

## DockerResource — `/v1/docker`

Docker 镜像专用 API。[DockerResource.java](../../src/main/java/com/nexus/artifacts/promotion/resource/DockerResource.java#L36-L52)

| 方法 | 路径 | 入参 | 行为 | 调用 |
|------|------|------|------|------|
| GET | `/images?repository=` | 仓库名 | `DockerImageListResponse`：镜像+Tag 清单 | `DockerService.listDockerImages` |
| GET | `/tags?repository=&image=` | 仓库、镜像 | 该镜像的 Tag 列表 | `DockerService.listDockerTags` |
| POST | `/promote` | `DockerImageRequest` | 提交 Docker 晋级任务（同步等待/返回 taskId） | `DockerService.promoteDockerImage` |
| POST | `/sync` | `DockerImageRequest` | 提交 Docker Proxy 同步任务，返回 taskId | `DockerService.syncDockerImage` |
| GET | `/promote/task/{taskId}` | 任务 ID | Docker 晋级任务状态 | `DockerService.getPromotionTaskResult` |
| GET | `/sync/task/{taskId}` | 任务 ID | Docker 同步任务状态 | `DockerService.getSyncTaskInfo` |

`DockerImageRequest` 三种模式（[DockerImageRequest.java](../../src/main/java/com/nexus/artifacts/promotion/model/DockerImageRequest.java#L42-L96)）：全量 Tag（`tags: []`）、指定 Tag（`tags: [...]`）、目录前缀（`imagePrefix`）；校验含 path traversal 防护。

## SystemConfigResource — `/v1/config`

[SystemConfigResource.java](../../src/main/java/com/nexus/artifacts/promotion/resource/SystemConfigResource.java#L24-L32)

| 方法 | 路径 | 行为 | 调用 |
|------|------|------|------|
| GET | `/settings` | 读取线程池/队列/缓存配置 | `TaskExecutorService` 各 getter |
| PUT | `/promotion/poolSize?size=` | 更新晋级线程池大小 | `updatePromotionPoolSize` |
| PUT | `/sync/poolSize?size=` | 更新同步线程池大小 | `updateSyncPoolSize` |
| PUT | `/sync/maxQueueSize?size=` | 更新同步队列容量 | `updateMaxSyncQueueSize` |

其余配置（重试延迟、TTL、超时、Docker release 仓库）经 Nexus Capability UI（见 [04-服务层与关键类](04-服务层与关键类.md)）。

## 数据模型（`model/`）

| 类 | 用途 |
|----|------|
| `PromotionRequest` | 晋级请求：源/目标仓库、路径、文件/目录 |
| `PromotionTaskResult` | 晋级结果：任务状态 + 逐文件路径/成功/失败/错误信息 |
| `SyncRequest` | 同步请求：仓库、路径（空=全库）、增量标记 |
| `SyncTaskInfo` | 同步任务状态：taskId、状态、进度、文件明细（内部类 `SyncFileDetail`） |
| `TaskStatus` | 任务状态枚举/值（PENDING/RUNNING/COMPLETED/FAILED/CANCELLED 等） |
| `FilePreviewResponse` | 预览响应：待晋级文件列表 |
| `TargetRepositoryList` | 目标仓库列表响应 |
| `DockerImageRequest` | Docker 请求：source/target 仓库、format、image/imagePrefix、tags；含校验逻辑 |
| `DockerImageInfo` | 镜像名 + Tag 列表 |
| `DockerImageListResponse` | 镜像列表响应 |

## 异常与错误响应（`exception/`）

| 类 | 说明 |
|----|------|
| `GlobalExceptionMapper` | 全局 `ExceptionMapper`，把未捕获异常规范化为 JSON 错误响应 |
| `PromotionExceptionMapper` | 业务异常 → HTTP 状态码映射（[toResponse](../../src/main/java/com/nexus/artifacts/promotion/resource/PromotionExceptionMapper.java#L34)） |
| `PermissionDeniedException` | 权限不足 → 403 |
| `QueueFullException` | 任务队列已满 → 429/503 语义，前端提示稍后重试 |
| `TaskTimeoutException` | 任务超时（Watchdog 触发） |
| `TaskExecutionException` | 任务执行失败包装 |

错误消息统一经 `ServiceUtils.sanitizeErrorMessage` 脱敏（password/token/secret → `***`）。
