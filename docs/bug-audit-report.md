# DyLike 代码审计与 Bug 报告

- **审计仓库**：`jimiha1/DyLike`
- **基线分支 / 提交**：`main` @ `74b783b`（版本 `0.3.1`，`minSdk = 24`，`targetSdk = 28`，`compileSdk = 36`）
- **审计日期**：`2026-12-28`
- **审计方式**：全仓库静态代码审计（覆盖 `dy-player`、`lib-base`、`lib-common/comm-archive`、`lib-dm/dm-view`、`lib-player/*`、`lib-compose`；本地离线环境未执行 Gradle 编译或真机跑测）

## 概览与统计

| 级别 | 编号范围 | 数量 | 主要涉及模块 |
| --- | --- | ---: | --- |
| 严重（Critical）：崩溃与死锁 | `C01`–`C16` | 16 | `lib-base`、`dy-player`、`player-exo`、`player-ui`、`dm-view`、`dkplayer-java` |
| 高危（High）：核心功能失效与数据损坏 / 丢失 | `H01`–`H17` | 17 | `dy-player`、`lib-base`、`player-exo`、`player-mpv`、`player-ui`、`dm-view`、`dkplayer-java` |
| 中危（Medium）：并发竞态、状态错乱与资源泄漏 | `M01`–`M12` | 12 | `dy-player`、`player-mpv`、`player-exo`、`player-ui`、`dkplayer-java`、`comm-archive`、`lib-base`、`lib-compose` |
| 安全隐患（Security） | `S01`–`S03` | 3 | `dy-player`、`lib-base` |
| 未接入代码的潜在缺陷（Latent） | `L01`–`L05` | 5 | `dkplayer-java`、`player-exo`、`player-ui`、`lib-base`、`dm-view` |
| **合计** | — | **53** | — |

### 与已有文档已知问题的区分

[`developer-guide.md`](./developer-guide.md) 中已明确记录的以下 3 个已知问题，本报告**不作为新发现重复计入**：

1. `DatabaseManager` 单例初始化双检锁竞态。
2. `MpvMediaPlayer` 缓冲百分比计算中秒（`demuxer-cache-time`）与毫秒（`duration`）混用导致偏差 1000 倍。
3. MPV 章节监听器（`chapterChangeListener`）在 native 线程回调。

---

## 一、严重：崩溃与死锁（Critical）

### C01. 全角 / Unicode 数字文件名导致自然排序必然崩溃

- **涉及位置**：[FileOperator.kt](../lib-base/src/main/java/me/lingci/lib/base/util/FileOperator.kt#L281-L294)（`fileNameComparator`）
- **复现步骤**：
  1. 在本地视频目录中放入名称包含全角数字（如 `１集.mp4`、`０２.mkv`）或其他 Unicode 数字的视频文件。
  2. 打开文件选择器、添加媒体库或进入触发 `FileOperator.fileNameComparator()` 的列表排序页面。
  3. 排序执行时应用抛出 `NumberFormatException` 崩溃。
- **根因分析**：分段正则 `(\\d+)|([^\\d]+)` 在 Java 默认模式下 `\d` 仅匹配 ASCII `'0'..'9'`，因此 `１集.mp4` 会整段归入 `[^\d]+` 分支。随后第 286 行使用 Kotlin/Java Unicode 语义的 `segment[0].isDigit()` 判为 `true`，直接执行 `BigInteger("１集.mp4")` 导致 `NumberFormatException`。
- **修改建议**：
  - 将数字判定改为严格 ASCII 判定 `segment[0] in '0'..'9'`，或在构造 `BigInteger` 前做 `toBigIntegerOrNull()` 兜底（失败时退化为文本比较）。
  - 为 `FileOperatorFileNameComparatorTest` 补充全角数字与混合文字的用例。

### C02. `LibraryCompat.compareSegments` 短路求值违背 TimSort 契约导致崩溃

- **涉及位置**：[LibraryCompat.kt](../dy-player/src/main/java/me/lingci/dy/player/util/LibraryCompat.kt#L609-L627)（`sortByParentPath` / `compareSegments`）
- **复现步骤**：
  1. 准备包含 ≥32 个视频的目录或播放列表，其中包含互为前缀且恰好多 1 个分段的文件名（例如 `"ep1"` 与 `"ep1_sp"`）。
  2. 执行媒体库入库或打开播放列表触发 `LibraryCompat.sortByParentPath()`。
  3. JDK `TimSort` 检测到比较结果不对称，抛出 `IllegalArgumentException: Comparison method violates its general contract!`。
- **根因分析**：`while (matcher1.find() && matcher2.find())` 存在短路求值。比较 `("ep1_sp", "ep1")` 时，第二轮 `matcher1.find()` 匹配 `"_sp"` 后返回 `true`，但 `matcher2.find()` 返回 `false` 退出循环；第 626 行再次调用 `matcher1.find()` 时分段已被消费完并返回 `false`，得出 `compare("ep1_sp", "ep1") == 0`。反向调用 `compare("ep1", "ep1_sp")` 时 `matcher1.find()` 先为 `false` 短路，`matcher2` 尚未消费，第 626 行返回 `-1`。
- **修改建议**：
  - 先用布尔变量保存每轮匹配结果（`val has1 = matcher1.find(); val has2 = matcher2.find()`），循环结束后直接返回 `has1.compareTo(has2)`；或改为提前提取分段列表按索引比较。

### C03. Exo 画面增强渲染器 GLThread 自死锁、后台恢复黑屏与截图失效

- **涉及位置**：
  - [GlRenderView.kt](../lib-player/player-exo/src/main/java/me/lingci/lib/player/exo/render/GlRenderView.kt#L69-L80)
  - [GlRenderView.kt](../lib-player/player-exo/src/main/java/me/lingci/lib/player/exo/render/GlRenderView.kt#L159-L166)
  - [SharpenVideoRenderer.kt](../lib-player/player-exo/src/main/java/me/lingci/lib/player/exo/render/SharpenVideoRenderer.kt#L85-L92)
  - [SharpenVideoRenderer.kt](../lib-player/player-exo/src/main/java/me/lingci/lib/player/exo/render/SharpenVideoRenderer.kt#L200-L245)
- **复现步骤**：
  1. 在设置中开启 Exo 内核及画面增强（锐化/超分），播放任意视频。
  2. 退出播放页触发 `GlRenderView.release()`，GL 线程进入永久自死锁，引发页面卡死或 ANR。
  3. 播放时切后台再回到前台（触发复用或 EGL Context 重建），画面变为永久黑屏。
  4. 点击截图按钮，返回为空，无法保存截图。
- **根因分析**：
  - `GlRenderView.release()` 在 `queueEvent { ... }`（即 GL 线程自身）中调用 `GLSurfaceView.onPause()`；AOSP 实现中 `onPause()` 会阻塞等待 `GLThread` 置位 `mPaused = true`，形成自死锁。
  - `attachToPlayer()` 在 `isRendererSet == true` 时仅调用 `requestRender()`，未将 `videoRenderer?.getSurfaceTexture()` 重新绑定到 `mediaPlayer?.setSurface(...)`；且第 79 行创建的 `Surface(surfaceTexture)` 未保存引用也未 `release()`。
  - `SharpenVideoRenderer.onSurfaceCreated()` 在 EGL Context 重建后因旧 `fboId != 0` 跳过重新创建 FBO；`releaseGlResources()` 漏调 `glDeleteTextures` 释放 `textureId`；`readFramebuffer()` 直接 `return null`。
- **修改建议**：
  - 将 `onPause()` 移出 `queueEvent` 到主线程调用，先执行 GL 资源释放任务再暂停或使用同步栅栏确保不互等。
  - 缓存并复用 `Surface` 引用，在 `attachToPlayer()` 复用分支重新绑定 `setSurface(...)`，并在 `release()` 中释放该 `Surface`。
  - 在 `onSurfaceCreated()` 无条件重置并重建 `fboId` / `textureId` / 着色器句柄，在 `releaseGlResources()` 中删除 `textureId`。
  - 使用 `glReadPixels` 实现 `readFramebuffer()` 以支持画质增强开启时的截图。

### C04. 字幕绘制区域过矮时 `coerceIn` 抛出空区间异常崩溃

- **涉及位置**：
  - [SubtitlePainter.kt](../lib-player/player-ui/src/main/java/me/lingci/lib/player/view/SubtitlePainter.kt#L501)
  - [SubtitlePainter.kt](../lib-player/player-ui/src/main/java/me/lingci/lib/player/view/SubtitlePainter.kt#L574-L577)
  - [SubtitleView.kt](../lib-player/player-ui/src/main/java/me/lingci/lib/player/view/SubtitleView.kt#L642)
  - [SubtitleView.kt](../lib-player/player-ui/src/main/java/me/lingci/lib/player/view/SubtitleView.kt#L869)
- **复现步骤**：
  1. 在短视频竖屏 UI 下播放横屏或方形视频（停靠底部栏高度最小仅 28dp–56dp），或调大字幕字号播放多行字幕。
  2. 当测量出的字幕高度 `measuredHeight` 满足 `parentHeight < measuredHeight <= parentHeight * 10` 时触发绘制。
  3. UI 线程抛出 `IllegalArgumentException: Cannot coerce value to an empty range`。
- **根因分析**：
  - `SubtitlePainter.kt` 第 501 行只拦截了 `measuredHeight > parentHeight * 10`，未能拦截 `measuredHeight > parentHeight` 的情况；随后第 574–577 行执行 `coerceIn(cueBoxTop, cueBoxBottom - measuredHeight)`，此时上限小于下限导致崩毁。
  - 关联缺陷：`SubtitleView.repositionCueForTopOffset()`（第 869 行）在 `FRACTIONAL` 字号模式下直接用归一化比例 `defaultTextSize`（如 `0.0533`）作除数，被 `max(1f, ...)` 钳为 `1f`，导致像素偏移被直接当作行数上移飞出屏幕；`computeCueRetentionScore()`（第 642 行）缺少 `abs(...)`，深色文字配白色描边会算出负对比度得分。
- **修改建议**：
  - 将 `coerceIn` 改为 `val maxTop = maxOf(cueBoxTop, cueBoxBottom - measuredHeight)` 后再钳位（或按 `parentHeight` 截断/缩小字号）。
  - `repositionCueForTopOffset()` 接收解析后的像素字号 `resolvedDefaultTextSize` 作为除数。
  - `computeCueRetentionScore()` 对亮度差包上 `kotlin.math.abs(...)`。

### C05. 超宽或超长视频进入画中画（PiP）宽高比越界崩溃

- **涉及位置**：[LongVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/LongVideoActivity.kt#L2109-L2131)（`calculateVideoAspectRatio`）
- **复现步骤**：
  1. 播放分辨率为 `1920x800`（宽高比 `2.40:1`）的宽银幕电影或极窄竖屏视频（宽高比 `< 0.418`）。
  2. 点击画中画按钮或按 Home 键触发自动进入 PiP。
  3. 系统抛出 `IllegalArgumentException: enterPictureInPictureMode: Aspect ratio must be between 0.418410 and 2.390000`。
- **根因分析**：`calculateVideoAspectRatio()` 直接将原始视频宽高的 `Rational(width, height)` 传递给 `PictureInPictureParams.Builder.setAspectRatio()`，未按 Android 系统强制区间 `[0.418410, 2.390000]` 钳位。
- **修改建议**：
  - 对 `ratio = width.toFloat() / height.toFloat()` 钳位到 `[0.42f, 2.39f]`（例如 `Rational(42, 100)` 与 `Rational(239, 100)`），或超界时使用近似整数比例并补充单元测试。

### C06. 弹幕正则 / 关键词过滤器：非法正则崩溃与跨线程竞态崩溃

- **涉及位置**：
  - [RegexFilter.java](../lib-dm/dm-view/src/main/java/me/lingci/lib/dm/view/controller/RegexFilter.java#L20-L35)
  - [KeywordFilter.java](../lib-dm/dm-view/src/main/java/me/lingci/lib/dm/view/controller/KeywordFilter.java#L18-L33)
- **复现步骤**：
  1. 在弹幕屏蔽设置中添加语法错误的正则表达式（如 `[abc`、`*foo`），打开含弹幕的视频播放即抛 `PatternSyntaxException` 崩溃。
  2. 播放高密度弹幕期间在主线程频繁增删过滤规则，绘制线程并发遍历 `ArrayList` 抛出 `IndexOutOfBoundsException` 或数组并发异常。
  3. 若遇到 `danmaku.text == null` 的特殊弹幕对象，`toString()` 直接抛出 `NullPointerException`。
- **根因分析**：`RegexFilter` 在绘制线程对每条弹幕动态执行 `Pattern.compile(regex)` 且无异常捕获；两个过滤器均使用非线程安全 `ArrayList` 被绘制线程与主线程共享读写，且未判空 `danmaku` / `danmaku.text`。
- **修改建议**：
  - 将底层列表替换为 `CopyOnWriteArrayList`；`RegexFilter` 在 `addRegex` 时预编译 `Pattern` 并用 `try/catch (PatternSyntaxException)` 忽略非法正则。
  - 在 `filter()` 入口判空 `if (danmaku == null || danmaku.text == null) return false;`。

### C07. 全局单例 `Comparators.defaultSorter` 多线程并发损坏与内存泄漏

- **涉及位置**：[Comparators.kt](../lib-base/src/main/java/me/lingci/lib/base/util/Comparators.kt#L18-L88)
- **复现步骤**：
  1. 在浏览大量目录、打开弹幕绑定页或同时执行媒体扫描与列表排序时，多个 UI / IO 线程并发调用 `Comparators.stringComparator()` / `fileEntityNameComparator()`。
  2. 长期使用后堆内存持续上涨（缓存永不淘汰），并发读写下可能发生 `HashMap` 死循环/损坏或 `Collator` 状态错乱导致的 TimSort 违约崩溃。
- **根因分析**：全局单例 `defaultSorter`（`FastNaturalSorter`）持有无同步保护且无容量上限的 `HashMap`（`cache`），以及非线程安全的 `java.text.Collator` 实例。
- **修改建议**：
  - 将 `cache` 改为有界 LRU 缓存（如 `LruCache` 或加锁的 `LinkedHashMap`）或 `ConcurrentHashMap`（配合容量上限），将 `Collator` 放入 `ThreadLocal`。

### C08. `OkUtil.Call.await()` 读取响应体未捕获 `IOException`

- **涉及位置**：[OkUtil.kt](../lib-base/src/main/java/me/lingci/lib/base/okhttp/OkUtil.kt#L73-L81)
- **复现步骤**：
  1. 发起 `httpGet(...).execute()` 或 `httpPost(...).execute()`（底层走 `Call.await()`）。
  2. 在收到 HTTP 响应头之后、读取响应体完成之前断网、服务端 reset 连接或协程被取消。
  3. OkHttp 调度线程抛出未捕获的 `IOException` 崩溃整个进程，同时挂起协程永远不会 resume。
- **根因分析**：`onResponse()` 回调中直接调用 `it.body?.string()` 未包裹 `try/catch`，也不使用 `.use { ... }` 关闭响应。
- **修改建议**：
  - 使用 `response.use { ... }` 包裹在 `try/catch (e: IOException)` 中，异常时通过 `if (continuation.isActive) continuation.resumeWithException(e)` 回传错误，并注册 `continuation.invokeOnCancellation { cancel() }`。

### C09. 启动版本检查 `onSuccess` 内解密与反序列化异常未捕获

- **涉及位置**：
  - [AppUpdateOnLaunch.kt](../dy-player/src/main/java/me/lingci/dy/player/util/AppUpdateOnLaunch.kt#L21-L26)
  - [JsonUtil.kt](../lib-base/src/main/java/me/lingci/lib/base/util/JsonUtil.kt#L37-L39)
- **复现步骤**：
  1. 首页冷启动触发 `checkAppUpdateOnLaunch()`。
  2. 当远端返回 404 HTML、网络劫持页、空内容或损坏密文（但 HTTP 状态正常完成回调）时。
  3. `Result.onSuccess` 内部执行 `JsonUtil.toEntityCbc<VersionData>(response)` 抛出的异常未被捕获，直接在 `lifecycleScope` 中炸毁首页。
- **根因分析**：Kotlin 标准库 `Result.onSuccess` 不会捕获其 lambda 内抛出的异常，而 `JsonUtil.toEntityCbc()` 内部 `AesUtil.aesDecrypt()` 与 `json.decodeFromString()` 均未做容错捕获。
- **修改建议**：
  - 将 `JsonUtil.toEntityCbc` 放进 `runCatching { ... }` 或 `try/catch` 内，解析失败时记录日志并写入当日已检查标记（与 `onFailure` 一致），避免闪退。

### C10. 损坏字体文件导致播放页启动崩溃

- **涉及位置**：
  - [LongDanmakuController.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/LongDanmakuController.kt#L202-L204)
  - [LongDanmakuController.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/LongDanmakuController.kt#L517)
  - [DmConfControlView.kt](../lib-player/player-ui/src/main/java/me/lingci/lib/player/widget/component/DmConfControlView.kt#L419)
  - [SubtitleControlView.kt](../lib-player/player-ui/src/main/java/me/lingci/lib/player/widget/component/SubtitleControlView.kt#L124)
- **复现步骤**：
  1. 将任意损坏文件或重命名为 `.ttf` 的非字体文件导入为自定义弹幕字体或字幕字体。
  2. 选择该字体或再次进入 `LongVideoActivity`。
  3. `Typeface.createFromFile(...)` 抛出 `RuntimeException: Font asset cannot be made`，每次进入播放页都会崩溃。
- **根因分析**：上述 4 处加载本地字体文件的调用均未包 `try/catch`；此外 `LongDanmakuController.onFontChange()`（第 202–204 行）在 `Dispatchers.IO` 线程直接调用 `danmakuView.setTypeface(...)` 更新 UI/绘制状态。
- **修改建议**：
  - 统一封装安全字体加载函数（`runCatching { Typeface.createFromFile(file) }.getOrNull()`），失败时回退默认字体并提示用户；`onFontChange` 在 IO 线程创建 `Typeface` 后切回 `Dispatchers.Main` 再调用 `danmakuView.setTypeface(...)`。

### C11. Exo `SimpleCache` 并发双实例初始化崩溃

- **涉及位置**：[ExoMediaSourceHelper.java](../lib-player/player-exo/src/main/java/xyz/doikki/videoplayer/exo/ExoMediaSourceHelper.java#L213-L249)
- **复现步骤**：
  1. 使用 Exo 内核并启用播放缓存。
  2. 在短视频预加载或快速切集等场景下，两个播放器实例并发首次调用获取缓存方法。
  3. Media3 检测到同一目录存在两个 `SimpleCache` 实例，抛出 `IllegalStateException: Another SimpleCache instance uses the folder`。
- **根因分析**：`mCache` 懒初始化未加同步锁（非线程安全）；且 `getExternalCacheDir()` 在存储未就绪时可能返回 `null`，直接拼接缓存路径会抛出 `NullPointerException`。
- **修改建议**：
  - 使用 `synchronized` 或全局应用级单例初始化 `SimpleCache`，并对缓存根目录使用 `externalCacheDir ?: cacheDir` 兜底。

### C12. `LongVideoActivity` 错误回调在 IO 线程访问 `ExoPlayer` 引发线程校验崩溃

- **涉及位置**：[LongVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/LongVideoActivity.kt#L842-L857)
- **复现步骤**：
  1. 使用 Exo 内核播放视频并触发 `STATE_ERROR`（例如网络中断或无效 URL）。
  2. 刚进入 `STATE_ERROR` 的协程切至 `Dispatchers.IO` 时，并发触发重试或切换下一集使播放状态脱离 `STATE_ERROR`。
  3. IO 线程读取 `videoView.currentPosition` 触发 Media3 `IllegalStateException: Player is accessed on the wrong thread`。
- **根因分析**：`STATE_ERROR` 分支在 `Dispatchers.IO` 协程里直接访问依赖主线程的 `videoView.currentPosition`，而非提前在主线程捕获快照值。
- **修改建议**：
  - 在切到 `Dispatchers.IO` 之前于主线程读取 `val currentPos = videoView.currentPosition` 并传入协程使用。

### C13. `ShortVideoActivity` 异步回调越界、`!!` 空指针与不安全类型强转

- **涉及位置**：
  - [ShortVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/short_video/ShortVideoActivity.kt#L788-L789)
  - [ShortVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/short_video/ShortVideoActivity.kt#L903)
  - [ShortVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/short_video/ShortVideoActivity.kt#L2157-L2164)
- **复现步骤**：
  1. 短视频起播瞬间快速删除当前视频或清空列表，`onPlayStart()` 内 `mBinding.root.post` 回调执行时 `position` 超出 `mVideoList` 范围，抛出 `IndexOutOfBoundsException`。
  2. 当 SP 中短标题相关字符串键为 `null` 时进入短视频页，第 788–789 行触发 `NullPointerException`。
  3. `RecyclerView` 对应位置尚未完成绑定或视图被回收时，第 903 行 `as ShortVideoAdapter.ViewHolder` 触发 `ClassCastException` 或空指针。
- **根因分析**：`post` 延迟任务未二次校验 `position in mVideoList.indices`；SP 可空属性使用了非空断言 `!!`；`findViewHolderForAdapterPosition` 结果未使用安全转换 `as?`。
- **修改建议**：
  - 在 `post` 块开头增加 `if (position !in mVideoList.indices) return@post`；替换 `!!` 为 `.orEmpty()`；使用 `as? ShortVideoAdapter.ViewHolder ?: return`。

### C14. 播放器控制器 `onWindowFocusChanged` 与手势 `onScroll` 空指针

- **涉及位置**：
  - [BaseVideoController.java](../lib-player/dkplayer-java/src/main/java/xyz/doikki/videoplayer/controller/BaseVideoController.java#L455-L458)
  - [GestureVideoController.java](../lib-player/dkplayer-java/src/main/java/xyz/doikki/videoplayer/controller/GestureVideoController.java#L229-L231)
- **复现步骤**：
  1. 控制器尚未完成 `attach()`（`mControlWrapper == null`）时窗口焦点变化，触发 `NullPointerException`；若快速切出页面，800ms 后延迟执行 `mOrientationHelper.enable()` 仍可能生效。
  2. 在多指触摸或手势被父容器拦截后的边缘场景触发 `GestureVideoController.onScroll(e1, e2, ...)` 且 `e1 == null`，直接抛出 `NullPointerException`。
- **根因分析**：`BaseVideoController.onWindowFocusChanged()` 未判空 `mControlWrapper`，且 `postDelayed` 的任务未在 `onDetachedFromWindow` 或失焦时移除；`GestureVideoController.onScroll()` 未检查可空的 `e1`。
- **修改建议**：
  - 为 `mControlWrapper` 增加空检查，并将 `mOrientationHelper.enable()` 提取为成员变量 `Runnable`，在失焦/detach 时 `removeCallbacks`。
  - 在 `onScroll()` 开头增加 `if (e1 == null || mControlWrapper == null) return false;`。

### C15. 电量广播 `scale == 0` 除零崩溃与提示文本定时器冲突

- **涉及位置**：
  - [LongVideoControlView.java](../dy-player/src/main/java/me/lingci/dy/player/view/LongVideoControlView.java#L297-L313)
  - [LongVideoControlView.java](../dy-player/src/main/java/me/lingci/dy/player/view/LongVideoControlView.java#L464-L466)
- **复现步骤**：
  1. 在模拟或异常 ROM 发出不含 `scale` 字段（或 `scale = 0`）的 `ACTION_BATTERY_CHANGED` 广播时进入长视频页，`BatteryReceiver.onReceive` 执行 `current * 100 / total` 触发 `ArithmeticException: divide by zero`。
  2. 2 秒内连续触发两次 `showTips()`（或 `showSubTips()`），第一条的 `postDelayed` 会提前把第二条新提示隐藏。
- **根因分析**：`extras.getInt("scale")` 默认返回 `0`，未判 `total > 0`；提示隐藏任务未在每次展示前取消上一次延迟任务。
- **修改建议**：
  - `int total = extras.getInt("scale", 100); if (total <= 0) return;`。
  - 将隐藏任务抽成成员 `Runnable`，每次 `showTips` / `showSubTips` 先 `removeCallbacks` 再重新 `postDelayed`。

### C16. 弹幕绑定页后台线程读写主线程可变集合导致并发崩溃

- **涉及位置**：
  - [DanmakuBindingViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/danmaku_binding/DanmakuBindingViewModel.kt#L521-L571)
  - [DanmakuBindingViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/danmaku_binding/DanmakuBindingViewModel.kt#L788-L816)
- **复现步骤**：
  1. 进入弹幕绑定页并加载较多剧集和弹幕文件。
  2. 点击“自动匹配”或“保存”，在后台协程尚未完成期间立刻点击列表项进行绑定、移除、清空或重置操作。
  3. 后台线程（`Dispatchers.Default` / `Dispatchers.IO`）与主线程同时读写 `mediaItems`、`workingTracks`、`danmakuFiles`，触发 `ConcurrentModificationException` 或状态写坏。
- **根因分析**：`autoMatch()` 与 `save()` 未在切后台前拍摄不可变快照，也未加执行互斥锁/忙碌态门禁，而是直接跨线程遍历并修改主线程状态集合。
- **修改建议**：
  - 增加 `busy` / `isSaving` 状态禁用并发编辑动作；切后台前在主线程对 `mediaItems` / `workingTracks` / `danmakuFiles` 创建深拷贝快照，后台只读快照并回主线程提交结果。

---

## 二、高危：核心功能失效与数据损坏 / 丢失（High）

### H01. 重复添加同一媒体库反而覆盖并清空原库全部元数据

- **涉及位置**：[LibraryCompat.kt](../dy-player/src/main/java/me/lingci/dy/player/util/LibraryCompat.kt#L247-L264)（`insertMedia`）
- **复现步骤**：
  1. 添加一个本地目录作为媒体库，并设置自定义封面、置顶、OP/ED 跳过时间、播放模式，且观看几集产生 `playLast` 与 `lastPlayedAt`。
  2. 再次通过“添加媒体库”选择同一本地目录保存。
  3. 原媒体库的置顶、`playLast`、上次播放时间、OP/ED、封面与播放模式全部被覆写清零，且未弹出“已存在”提示。
- **根因分析**：第 254 行先算出稳定 `media.id`，第 256–258 行判重却写成 `it.id != media.id && sameMedia(it, media, sources)`。由于库内已有记录与新对象 `id` 完全相同，被 `it.id != media.id` 排除，`duplicate` 为 `null`，随后 `writeMedia(media, items)` 直接执行 `upsert(media)` 覆盖整行并返回 `Inserted`。
- **修改建议**：
  - 在 `insertMedia()` 中去掉 `it.id != media.id` 条件（或先 `if (mediaDao.getById(media.id) != null) return MediaSaveResult.Duplicate`），保证同源同 ID 记录直接返回 `Duplicate`。

### H02. 在线媒体库编辑态“清空全部分集”静默无效

- **涉及位置**：
  - [LibraryCompat.kt](../dy-player/src/main/java/me/lingci/dy/player/util/LibraryCompat.kt#L318-L344)（`writeMedia`）
  - [MediaLinkAddViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/media_add/MediaLinkAddViewModel.kt#L38-L39)
- **复现步骤**：
  1. 编辑一个已有多个分集的在线媒体库。
  2. 点击“清空全部分集”并点击保存（`canSave` 在编辑态允许空列表保存）。
  3. 重新进入该媒体库详情页，所有旧分集依然完整存在。
- **根因分析**：`writeMedia()` 在 `normalized.isEmpty()` 时直接将 `staleIds` 设为空列表，导致“未传分集（不动旧分集）”与“明确要求清空分集”语义混淆，旧分集不会被删除。
- **修改建议**：
  - 为 `updateMedia()` / `writeMedia()` 增加显式布尔参数 `replaceItems: Boolean = false`（在线媒体编辑传 `true`，普通媒体编辑传 `false`），当 `replaceItems == true` 时即便 `items` 为空也删除该媒体下的全部 `video_data`。

### H03. `MediaHelper` 仅查询前 200 条记录且存在多处数据问题

- **涉及位置**：[MediaHelper.kt](../dy-player/src/main/java/me/lingci/dy/player/data/media/MediaHelper.kt#L70-L87)、[MediaHelper.kt](../dy-player/src/main/java/me/lingci/dy/player/data/media/MediaHelper.kt#L101-L158)
- **复现步骤**：
  1. 媒体库数量超过 200 个时，进入排序在第 201 名及之后的媒体库详情页，修改片头/片尾跳过时间（OP/ED）。
  2. 退出后重新进入，OP/ED 未保存（静默失败）。
  3. 使用在线文本格式导入带多个 `#HEAD` 项或重复修改某集请求头时，所有分集共享同一个可变 `headers` Map 实例；若触发 `saveMediaVideos()` 重建，旧分集被整表 `deleteByMedia` 会级联误删对应的收藏、播放历史和播放列表项。
- **根因分析**：
  - `addMedia()`（第 101 行）和 `updateMedia()`（第 123 行）使用 `observeLibraryPage(200, 0).first()` 代替全库查询 `listLibrary()`。
  - `saveMediaVideos()`（第 155 行）执行全删再插，触发 `FK CASCADE` 连带清空子表用户数据。
  - `createMediaFromString()` 第 85 行让每个 `VideoData` 指向同一个 `mutableMapOf`；第 72–77 行 `#HEAD` 解析在冒号位置判断上对值内含冒号（如 `Referer: https://...`）以外的边界（如以 `:` 开头 HTTP/2 伪头）处理脆弱。
- **修改建议**：
  - 将 `observeLibraryPage(200, 0).first()` 改为 `DatabaseManager.mediaDataDao.listLibrary()`（或 `getById`）。
  - `saveMediaVideos()` 复用 `LibraryCompat.writeMedia()` 的差量删除逻辑，避免误级联删收藏/历史。
  - `it.headers = headers.toMutableMap()` 为每集创建独立副本。

### H04. WebDAV 中文 / 非 ASCII 路径操作失败及多项协议缺陷

- **涉及位置**：
  - [WebDavStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/WebDavStorage.kt#L123)
  - [WebDavStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/WebDavStorage.kt#L157-L159)
  - [WebDavStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/WebDavStorage.kt#L225-L244)
  - [WebDavStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/WebDavStorage.kt#L275-L355)
  - [WebDavStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/WebDavStorage.kt#L390-L423)
  - [WebDavStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/WebDavStorage.kt#L514)
  - [WebDavStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/WebDavStorage.kt#L605)
  - [WebDavStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/WebDavStorage.kt#L676-L683)
  - [WebDavStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/WebDavStorage.kt#L778-L782)
  - [CoverHelper.kt](../dy-player/src/main/java/me/lingci/dy/player/util/CoverHelper.kt#L117)
  - [CoverHelper.kt](../dy-player/src/main/java/me/lingci/dy/player/util/CoverHelper.kt#L138)
- **复现步骤**：
  1. 连接 WebDAV，对含中文/空格/特殊字符（`#`、`?`、`%`）的文件执行重命名、移动或复制。
  2. 操作 100% 失败并抛出 `IllegalArgumentException: Unexpected char ... in Destination value`。
  3. 请求包含 `#` 或 `?` 的文件路径（如 `测试#1.mp4`），URL 在 `#`/`?` 处被截断导致 404；根目录 `getFileInfo("/")` 始终返回 `null`；封面图 `cover.jpg` 遇到中文目录或空密码账号时加载失败。
- **根因分析**：
  - `hrefToStoragePath()` 将 URL 解码为原始 UTF-8，而 `getWebDavUrl()` 与 `CoverHelper.resolveWebDavCoverPath()` 直接拼接未百分号编码的路径；OkHttp 要求请求头 `Destination` 必须为纯 ASCII 字符。
  - `getFileInfo("/")` 因 `filePath != normalizedParent` 条件在根路径恒为假而返回 `null`，影响上传到根目录（`MKCOL` 返回 405）时的判断。
  - `propfind()` 第 514 行 `.header("Host", url.substringAfter("://").substringAfter(":/").substringBefore('/'))` 在路径含 `:/` 或跨主机重定向时会生成错误 `Host` 头。
  - 第 123 / 605 行共享实例级 `SimpleDateFormat`，并发扫描非线程安全。
  - `download()` 第 390–423 行在响应体为 `null` 或读写异常时未关闭 `Response` 导致连接泄漏；`searchFiles()` 未递归子目录。
  - `CoverHelper.kt` 第 117 行在 `password.isBlank()` 时直接不加 Basic Auth 请求头，影响允许空密码的账号。
- **修改建议**：
  - 统一对路径按 `/` 分段使用 RFC 3986 百分号编码（`HttpUrl.Builder.addPathSegment()`），`Destination` 头和 `CoverHelper` 均输出编码后的完整 URL。
  - 修正 `getFileInfo("/")` 直接返回根目录 `FileEntity`；移除手工拼装的 `Host` 头交由 OkHttp 自动生成。
  - 使用 `ThreadLocal<SimpleDateFormat>` 或 `java.time` 解析日期；`download()` 使用 `response.use { ... }`；`searchFiles()` 补充带深度和环检测的递归。

### H05. SMB `stripSharePrefix` 重复剥离致同名子目录不可访问及误删根目录风险

- **涉及位置**：
  - [SmbStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/SmbStorage.kt#L60-L61)
  - [SmbStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/SmbStorage.kt#L344-L378)
  - [SmbStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/SmbStorage.kt#L483-L532)
- **复现步骤**：
  1. 添加一个共享名为 `video` 的 SMB 源，并在该共享根目录下创建同名子目录 `/video`。
  2. 在浏览页点击进入 `/video`，界面会无限循环回到根目录 `/`；若对 `/video` 调用 `delete("/video")`，剥离后路径变为 `""` 直接指向共享根目录。
  3. 使用 IPv6 地址（如 `[::1]`）配置 SMB 源时地址被错误截断；上传/下载 0 字节文件时进度出现 `NaN`。
- **根因分析**：
  - `getRelativePathFromSmbUrl()` 已经调用过一次 `stripSharePrefix()`，而 `normalizeRelativePath()` 在收到相对路径时**再次**调用 `stripSharePrefix()`，把用户真实目录名误当成共享名剥离。
  - 第 60–61 行用 `substringBefore(':')` 解析主机名，破坏 IPv6 字面量；第 483 / 510 / 532 行计算进度未判断 `totalSize > 0`；多处 `SmbFile` 句柄未关闭。
- **修改建议**：
  - 仅在解析完整 `smb://host/share/...` URL 时执行一次 `stripSharePrefix()`，对相对路径规范化函数不再剥离共享名。
  - IPv6 地址解析识别 `[host]:port` 格式；进度计算增加 `if (total <= 0) 0 else ...` 守卫；使用 `use` 管理 `SmbFile` 资源。

### H06. 多 WebDAV / SMB 源环境下命中错误服务器并跨站泄露认证凭据

- **涉及位置**：
  - [VideoDataBinder.kt](../dy-player/src/main/java/me/lingci/dy/player/util/VideoDataBinder.kt#L58-L73)
  - [ShortVideoFileActions.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/short_video/ShortVideoFileActions.kt#L513-L523)
- **复现步骤**：
  1. 配置 2 个 WebDAV 源（源 A 和源 B，不同域名与账号密码）。
  2. 收藏或观看源 B 的单个视频，从“我的喜欢”“历史记录”或“播放列表”（无 `mediaData` 或无 `storageId`）点击播放或重命名/删除/分享。
  3. 系统命中数据库排在最前面的源 A，把源 A 的 `Authorization` 头发送给源 B，导致 401 失败且泄露源 A 凭据。
- **根因分析**：两处 `resolveSource()` / `resolveStorage()` 在 `storageId == null` 时均退化为 `sourceList.find { it.type == videoData.type }`，未校验 `videoData.videoUrl` 与源 `siteUrl` 是否匹配。
- **修改建议**：
  - 抽取统一的源匹配函数：无 `storageId` 时按 `videoData.videoUrl` 协议 + 主机 + 端口 + `siteUrl` 前缀（或 SMB 共享名）精确匹配来源，匹配不到时返回 `null` 而非盲选第一个同类型源。

### H07. 删除资源库时按 `LIKE "${source.siteUrl}%"` 误删无关播放历史

- **涉及位置**：
  - [SourcesViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/sources/SourcesViewModel.kt#L176-L184)
  - [PlayHistoryDao.kt](../dy-player/src/main/java/me/lingci/dy/player/room/dao/PlayHistoryDao.kt#L175-L176)
- **复现步骤**：
  1. 同时添加 `http://192.168.1.10` 和 `http://192.168.1.100` 两个 WebDAV 源并分别产生播放历史。
  2. 删除 `http://192.168.1.10` 源。
  3. `http://192.168.1.100` 的播放历史被一并误删；若删除的是 SMB 源（`siteUrl` 无 `smb://` 前缀），则其播放历史完全不会被删；若某源 `siteUrl` 为空，模式 `%` 会清空整张 `play_history` 表。
- **根因分析**：拼接 SQL `LIKE` 模式 `` `${source.siteUrl}%` `` 时未校验非空、未补全尾斜杠 `/` 或协议前缀，且未转义 URL 中可能出现的 `%` / `_` 通配符。
- **修改建议**：
  - 校验 `siteUrl` 非空后再清理；WebDAV 规范化补齐尾斜杠，SMB 拼成完整 `smb://host[:port]/share/` 前缀；SQL 中增加 `ESCAPE '\'` 并对模式转义 `%`、`_`、`\`。

### H08. 短视频分享、改名、删除与数据库同步多项失效

- **涉及位置**：
  - [ShortVideoFileActions.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/short_video/ShortVideoFileActions.kt#L92)
  - [ShortVideoFileActions.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/short_video/ShortVideoFileActions.kt#L141-L181)
  - [ShortVideoFileActions.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/short_video/ShortVideoFileActions.kt#L212-L282)
  - [file_paths.xml](../dy-player/src/main/res/xml/file_paths.xml)
  - [LibraryCompat.kt](../dy-player/src/main/java/me/lingci/dy/player/util/LibraryCompat.kt#L552)
  - [BrowserVideoOps.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/browser/BrowserVideoOps.kt#L256-L371)
- **复现步骤**：
  1. **WebDAV 分享**：在短视频页对 WebDAV 视频点分享，100% 提示“下载失败，无法分享”。
  2. **`file://` 条目操作**：对 `file:///...` 视频执行分享/改名/删除，分享和改名必失败，删除提示成功但文件仍在；播放列表刷新时有效的 `file://` 条目被当成不存在并自动移除。
  3. **外置 SD 卡/U 盘分享**：分享外置存储视频时 `FileProvider.getUriForFile` 抛 `IllegalArgumentException` 失败。
  4. **无后缀文件改名**：对 URL 含 `.` 但文件名无扩展名的视频点重命名，弹窗把 `com/dav/xxx` 当作扩展名拼进新文件名。
  5. **改名后状态失步**：短视频改名成功后直接点赞/删/加播放列表仍使用旧 `id`；改名或移动文件后，原本绑定的弹幕、评论和进度全部丢失。
- **根因分析**：
  - `shareVideo()` 第 158 行直接把完整 URL `videoData.videoUrl` 传入 `storage.download()` 而未调用 `storage.toRelativePath(...)`，导致 `WebDavStorage` 拼出双重 URL；缓存文件名 `share/${videoData.name}` 也会导致不同目录同名视频串档及潜在路径穿越。
  - `shareVideo`（第 142 行）、`renameVideo`（第 212 行）、`deleteVideo`（第 281 行）和 `LibraryCompat.syncPlaylistVideos()`（第 552 行）直接执行 `File("file:///...")`；且 `deleteVideo` 对 `!file.exists()` 返回 `true`。
  - `file_paths.xml` 缺少 `<root-path>`，无法生成外置 SD 卡 / USB OTG 的 `content://` URI。
  - `buildRenameRequest()` 第 92 行对整条 `videoUrl` 做 `substringAfterLast(".")` 而非只取 `videoData.name`。
  - `renameVideo()` 第 251–253 行更新了 `videoData.videoUrl` 却漏更新 `videoData.id = newPath.md5()`；`BrowserVideoOps.syncPathChanged()` / `syncDeleted()` 只迁移/删除缩略图，未同步迁移/清理 `info/{oldId}.json`。
- **修改建议**：
  - `shareVideo()` 调用 `storage.toRelativePath(videoData.videoUrl)`，缓存文件名改用 `videoData.md5()` + 安全扩展名。
  - 统一抽取 `toLocalFile(url)` 辅助函数解析 `/` 与 `file://` 路径（`Uri.parse(url).path`）；`file_paths.xml` 按需增加 `<root-path>` 或按 `DocumentFile` 兼容。
  - `buildRenameRequest()` 仅从 `videoData.name` 提取扩展名；`renameVideo()` 同步刷新 `videoData.id`；`BrowserVideoOps` 同步重命名/删除 `info/{id}.json`。

### H09. MPV 切集跳到上一集进度与 Surface 模式比例切换失效

- **涉及位置**：
  - [BaseVideoView.java](../lib-player/dkplayer-java/src/main/java/xyz/doikki/videoplayer/player/BaseVideoView.java#L246-L265)
  - [BaseVideoView.java](../lib-player/dkplayer-java/src/main/java/xyz/doikki/videoplayer/player/BaseVideoView.java#L771)
  - [LongVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/LongVideoActivity.kt#L1073-L1091)
  - [MpvSurfaceRenderView.kt](../lib-player/player-mpv/src/main/java/me/lingci/lib/player/mpv/render/MpvSurfaceRenderView.kt#L68-L71)
- **复现步骤**：
  1. 使用 MPV 内核播放第 1 集至 `10:00`，切换到从未观看过（无 `PlayInfo`）的第 2 集。
  2. 第 2 集起播后会直接跳转到 `10:00` 而非从 `00:00` 开始。
  3. 在默认的 MPV Surface 渲染模式下打开画面比例菜单，切换 16:9 / 4:3 / 铺满 / 裁剪，画面无任何变化。
- **根因分析**：
  - MPV 复用实例切集调用 `startOrReplace()`，该方法及 `setUrl()` 均未重置 `mCurrentPosition = 0L`；第 2 集无历史进度时，`onPrepared()`（第 771 行）沿用第 1 集残留的 `mCurrentPosition` 执行 `seekTo`。
  - `MpvSurfaceRenderView.setScaleType()` 为空实现（仅 `MpvTextureRenderView` 实现了缩放模式）。
- **修改建议**：
  - 在 `BaseVideoView.startOrReplace()` 中显式重置 `mCurrentPosition = 0` 并同步清除旧的 seek 状态。
  - 在 `MpvSurfaceRenderView.setScaleType()` 中映射并下发 MPV 属性（`video-aspect-override` / `panscan` / `keepaspect`）或通过 `MeasureHelper` 调整布局尺寸。

### H10. 外部 `VIEW` Intent 协议链接被 `File()` 破坏且 `singleTop` 二次唤起失效

- **涉及位置**：
  - [LongVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/LongVideoActivity.kt#L503-L506)
  - [LongVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/LongVideoActivity.kt#L547)
  - [ShortVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/short_video/ShortVideoActivity.kt#L722-L724)
  - [ShortVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/short_video/ShortVideoActivity.kt#L764)
  - [VideoData.kt](../dy-player/src/main/java/me/lingci/dy/player/entity/VideoData.kt#L149-L159)
- **复现步骤**：
  1. 从第三方应用通过 `Intent.ACTION_VIEW` 打开 `rtsp://...`、`rtmp://...` 或 `content://...` 视频链接。
  2. 传入的 URL 变为单斜杠 `rtsp:/...` / `content:/...`，无法播放。
  3. 在播放页已在前台时再次从外部唤起另一视频（`singleTop` 触发 `onNewIntent`），界面不会切换为新视频。
- **根因分析**：
  - 两处均使用 `VideoData(File(filepath))`，Java `File` 构造函数会把协议里的 `//` 规范化折叠为 `/` 且强制标为 `StorageType.LOCAL_STORAGE`。
  - `LongVideoActivity.onNewIntent()` 未调用 `setIntent(intent)` 且忽略了 `KEY_BUNDLE`；`ShortVideoActivity.onNewIntent()` 为空方法。
  - `VideoData.isNetworkPlayback()`（第 149–159 行）漏判了 `scheme == "rtsp"`。
- **修改建议**：
  - 区分本地路径与 URI scheme（`http`/`https`/`rtsp`/`rtmp`/`content`/`smb`），仅在纯本地路径时使用 `File(filepath)`，协议 URL 保留原字符串并正确设置 `StorageType`。
  - 两个播放页完善 `onNewIntent()`：`setIntent(intent)` 后重新解析 `Intent` 并切换播放源；`isNetworkPlayback()` 补充 `scheme == "rtsp"`。

### H11. Exo HLS 兜底永不触发 `onPrepared` 与缓存分支请求头残留

- **涉及位置**：
  - [CustomExoMediaPlayer.kt](../lib-player/player-exo/src/main/java/me/lingci/lib/player/exo/CustomExoMediaPlayer.kt#L237-L241)
  - [CustomExoMediaPlayer.kt](../lib-player/player-exo/src/main/java/me/lingci/lib/player/exo/CustomExoMediaPlayer.kt#L741-L784)
- **复现步骤**：
  1. 播放无 `.m3u8` 后缀但实际为 HLS 内容的链接，触发 `tryHlsFallback()` 重试。
  2. 重建 HLS `MediaSource` 后视频准备完成，但控制层一直停在准备/加载态，永不触发 `onPrepared()` 回调。
  3. 开启 Exo 缓存，先播放需要认证头 A 的视频 1，再切换到无需认证头或使用头 B 的视频 2 并加载外挂字幕/音轨，外部轨道会错误携带视频 1 的请求头；若视频 1 曾报错，错误码 `mLastHttpErrorCode` 也会残留。
- **根因分析**：
  - `mIsPreparing` 在父类 `ExoMediaPlayer.java` 中为 `private`，`tryHlsFallback()` 无法将其重置为 `true`。
  - `isCacheEnabled == true` 分支跳过了 `super.setDataSource()`，未重置 `mCurrentRequestHeaders` 与 `mLastHttpErrorCode`；同时 `setDataSource()` 漏清 `pendingSelectSubtitle`，`reset()` 漏清 `chapters`/`currentChapter`，`release()` 未取消 `scope`（`CoroutineScope`）。
- **修改建议**：
  - 将 `mIsPreparing` 改为 `protected` 并在 `tryHlsFallback()` 中置为 `true`；抽取 `protected updateRequestContext(headers)` 在缓存分支同步更新并清理状态。
  - 在 `setDataSource()` / `reset()` / `release()` 中补全对应字段清理与 `scope.cancel()`。

### H12. B 站弹幕解析遇不支持类型直接截断丢弃后续全部弹幕

- **涉及位置**：[BiliDanmakuParser.kt](../lib-dm/dm-view/src/main/java/me/lingci/lib/dm/view/parser/BiliDanmakuParser.kt#L142-L143)
- **复现步骤**：
  1. 加载一份中部包含代码弹幕（如 B 站 type `8` / `9`）的 XML 弹幕文件。
  2. 播放到该条弹幕之后的时间段，所有后续弹幕完全消失。
  3. 加载 GBK、UTF-16 或带 BOM 的 XML 弹幕文件，解析乱码或失败；包含 XML 实体导致 `XmlPullParser` 分片上报 `TEXT` 事件时，仅保留最后一段文本。
- **根因分析**：`createDanmaku(type, mContext)` 对不支持的弹幕类型返回 `null`，紧接 `danmaku.time = time` 抛出 NPE 并跳出整个 `while` 循环；`TEXT` 分支直接赋值覆盖而非 `StringBuilder.append`；且跳过 `DanmakuXmlSanitizer.decode(...)`（`parseSpecialDanmaku` 对异常数组也缺少判空与越界保护）。
- **修改建议**：
  - 在 `createDanmaku` 返回 `null` 时 `continue` 跳过当前条；使用 `StringBuilder` 累加 `TEXT`/`CDSECT` 事件；输入流先经 `DanmakuXmlSanitizer.decode` 解码并给特殊弹幕解析加上完整边界检查。

### H13. 弹幕控制与轨道面板集群缺陷

- **涉及位置**：
  - [DanmakuControlView.kt](../lib-player/player-ui/src/main/java/me/lingci/lib/player/widget/component/DanmakuControlView.kt#L219-L221)
  - [DmTrackControlView.kt](../lib-player/player-ui/src/main/java/me/lingci/lib/player/widget/component/DmTrackControlView.kt#L148-L154)
  - [LongDanmakuController.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/LongDanmakuController.kt#L531-L602)
  - [XmlMerger.kt](../lib-dm/dm-view/src/main/java/me/lingci/lib/dm/view/util/XmlMerger.kt#L284-L286)
  - [DmConfControlView.kt](../lib-player/player-ui/src/main/java/me/lingci/lib/player/widget/component/DmConfControlView.kt#L100-L166)
  - [TrackPanelControlView.kt](../lib-player/player-ui/src/main/java/me/lingci/lib/player/widget/component/TrackPanelControlView.kt#L339-L344)
  - [DmSelectControlView.kt](../lib-player/player-ui/src/main/java/me/lingci/lib/player/widget/component/DmSelectControlView.kt#L80-L85)
  - [DmSelectControlView.kt](../lib-player/player-ui/src/main/java/me/lingci/lib/player/widget/component/DmSelectControlView.kt#L251-L253)
- **复现步骤**：
  1. **快进后弹幕不同步**：播放本地视频并加载弹幕，拖动进度条跳进几十秒（不触发缓冲事件），弹幕停留在原时间轴继续滚。
  2. **合并导出轨道错误**：在弹幕轨道面板切换到多选合并模式，勾选轨道 A 与 B 后直接点“导出”，导出的实际是先前单选高亮的轨道 C。
  3. **合并锁死**：给含畸形 `p` 属性的弹幕轨设置非零时间偏移后执行合并，`XmlMerger` 抛 `NumberFormatException`，此后每次点合并永远提示“正在合并，清稍等”。
  4. **不限行数重启变 1 行**：将弹幕最大行数拖到最右（`-1` 不限）保存，重开播放页后行数被强制改成 `1`。
  5. **首次打开选择面板路径错误 / 大写扩展名失效**：首次点“上次目录”尝试访问路径 `"null"`；点击 `.ZIP` / `.7Z` / `.RAR` 大写后缀压缩包无法展开条目。
- **根因分析**：
  - `DanmakuControlView.setProgress()` 为空实现（区别于 `DanMuView` 的 `syncTimeIfNeeded`）。
  - `DmTrackControlView` 点击 `actionOutput` 时漏调 `dmTrackAdapter.checkSelect()`，使 `listSelectedTrack()` 返回旧选中项。
  - `LongDanmakuController.merge()` 未用 `try ... finally` 重置 `setMergeState(false)`；`XmlMerger.kt` 在 `offset != 0` 时未捕获 `toDouble()` 异常且允许写出负时间戳。
  - `DmConfControlView` 先绑定无 `fromUser` 检查的 `OnSeekBarChangeListener` 再回填配置，`-1` 被 `SeekBar(min=1)` 钳成 `1` 并回调写回 SP；老配置缺键时 `getInt` 默认返回 `0`，会把顶部/底部弹幕限制成 0 行。
  - `getCurrentFolder()` 对可空 `currentFolder` 执行 `.toString()` 返回字面量 `"null"`；`DmSelectControlView` 扩展名判断未 `lowercase()`。
- **修改建议**：
  - 在 `DanmakuControlView.setProgress()` 中按阈值防抖调用 `syncTimeIfNeeded()`；`actionOutput` 按 `checked` 取轨道。
  - `merge()` 使用 `try { ... } finally { withContext(Dispatchers.Main) { setMergeState(false) } }`，`XmlMerger` 增加 `toDoubleOrNull()` 与 `coerceAtLeast(0.0)` 保护。
  - `DmConfControlView.onProgressChanged()` 开头检查 `if (!fromUser) return`，并给缺省行数使用默认值（`-1` 或合理正数）。
  - `getCurrentFolder()` 改用 `.orEmpty()`；压缩包扩展名统一转小写判断。

### H14. Android 7–9（API 24–28）视频截图 100% 保存失败与线程/内存问题

- **涉及位置**：
  - [ImageConverter.kt](../lib-base/src/main/java/me/lingci/lib/base/util/ImageConverter.kt#L149)
  - [ImageConverter.kt](../lib-base/src/main/java/me/lingci/lib/base/util/ImageConverter.kt#L178-L216)
  - [PlayHelper.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/PlayHelper.kt#L334-L366)
- **复现步骤**：
  1. 在 Android 7.0–9.0（`minSdk = 24`、`targetSdk = 28`）设备上播放视频并点击截图。
  2. 系统 `resolver.insert()` 抛出 `SQLiteException: no column named relative_path`（被捕获后返回 `null`），截图保存失败。
- **根因分析**：
  - `saveImageToMediaStore()` 无条件向 `ContentValues` 写入 API 29 才引入的 `MediaStore.MediaColumns.RELATIVE_PATH` 列，未按 `Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q` 分支处理（API 24–28 需写入 `Pictures/<folder>` 文件路径 + `MediaScannerConnection.scanFile`）。
  - 关联问题：`ImageConverter.saveImage()` 第 149 行条件 `width < 0 && height < 0` 应为 `<= 0 || <= 0`；`PlayHelper.kt` 在 IO 线程调用了要求主线程的 `TextureView.getBitmap()` 且成功/失败均未 `bitmap.recycle()`。
- **修改建议**：
  - 按 `Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q` 区分 MediaStore `RELATIVE_PATH` 与传统目录写入+媒体扫描；主线程获取 `TextureView.getBitmap()` 后再切 IO 压缩落盘，并在 `finally` 中 `recycle()`。

### H15. 媒体扫描无视“不扫描隐藏目录”开关

- **涉及位置**：
  - [MediaScanEngine.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/scan/MediaScanEngine.kt#L116)
  - [MediaScanEngine.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/scan/MediaScanEngine.kt#L122)
  - [MediaScanViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/scan/MediaScanViewModel.kt#L133-L137)
  - [MediaScanViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/scan/MediaScanViewModel.kt#L153-L187)
- **复现步骤**：
  1. 在手机存储根目录存在 `.cache` / `.thumbnails` / `.trash` 等含视频的隐藏目录。
  2. 在扫描页开启“扫描 `.nomedia` 目录”，保持“扫描隐藏目录”关闭并执行扫描。
  3. 结果列表中依然扫出了所有隐藏目录。
- **根因分析**：`MediaScanViewModel.scan()` 在任一开关开启时都会进入 `scanWithFileTree()`，而该函数第 116 行硬编码了 `includeHidden = true` 未接收 `snapshot.scanHide` 参数；此外遍历未做符号链接环检测，第 122 行直接跳过根目录导致根目录散落视频不可见，`saveSelected()` 缺少防重入。
- **修改建议**：
  - 为 `scanWithFileTree()` 增加 `includeHidden: Boolean` 参数并透传 `snapshot.scanHide`；维护 `canonicalPath` 的 `visited` 集合防环；为 `saveSelected()` 增加保存中状态锁。

### H16. 自动播放播放列表永不续播与切换桌面图标有入口消失风险

- **涉及位置**：
  - [AutoPlayOnLaunch.kt](../dy-player/src/main/java/me/lingci/dy/player/util/AutoPlayOnLaunch.kt#L160-L190)
  - [AutoPlayOnLaunch.kt](../dy-player/src/main/java/me/lingci/dy/player/util/AutoPlayOnLaunch.kt#L244-L263)
  - [IconSettingsViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/icon/IconSettingsViewModel.kt#L88-L104)
- **复现步骤**：
  1. 将某个播放列表设为“启动自动播放”，观看至第 3 项后退出，重启应用触发自动播放，每次都从第 1 项开始。
  2. 远程媒体库触发自动播放时，`loadRemoteVideos()` 创建的 `IStorage` 未释放。
  3. 在部分激进杀进程的 ROM 上切换桌面图标时，进程在禁用两个别名之后、启用新别名之前被杀掉，导致桌面找不到应用入口。
- **根因分析**：
  - `triggerPlaylist()` 构造内存 `MediaData` 时 `playLast` 恒为空串，从未从 `playHistoryDao.lastPlayedVideoId()` 还原上次播放视频；`loadRemoteVideos()` 缺少 `try ... finally { storage.release() }`。
  - `IconSettingsViewModel.applyAlias()` 先循环禁用**全部** `activity-alias`（含目标别名），再启用目标别名。
- **修改建议**：
  - `triggerPlaylist()` 通过 `playHistoryDao.lastPlayedVideoId(PlaySource.playlistKey(pid))` 定位上次播放下标；`loadRemoteVideos()` 在 `finally` 中释放 `storage`。
  - `applyAlias()` 改为**先启用目标别名，再禁用其他别名**。

### H17. 音频淡出期间 seek/重播永久静音、本地路径误判流量与 `LocalStorage` 缺陷

- **涉及位置**：
  - [AudioFadeHelper.kt](../lib-player/dkplayer-java/src/main/java/xyz/doikki/videoplayer/player/AudioFadeHelper.kt#L79-L82)
  - [AudioFadeHelper.kt](../lib-player/dkplayer-java/src/main/java/xyz/doikki/videoplayer/player/AudioFadeHelper.kt#L218-L223)
  - [BaseVideoView.java](../lib-player/dkplayer-java/src/main/java/xyz/doikki/videoplayer/player/BaseVideoView.java#L315-L324)
  - [LocalStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/LocalStorage.kt#L124-L141)
  - [LocalStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/LocalStorage.kt#L185)
  - [LocalStorage.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/impl/LocalStorage.kt#L251)
- **复现步骤**：
  1. 开启片尾音频淡出，在淡出开始（音量下降到 0.3）或播放结束后拖动进度条回到视频中段，声音永久保持静音（`0f`）。
  2. 在纯移动数据网络下播放 `/storage/emulated/0/...` 或 `content://...` 本地视频（开启移动网络提醒时），误弹“正在使用移动网络播放”。
  3. 调用 `LocalStorage.searchFiles("/storage/emulated/0/Movies", ...)` 永远返回空；调用 `download()`/`upload()` 什么也不做却返回 `true`；删除无权限目录时 `listFiles() == null` 误返 `true`。
- **根因分析**：
  - `AudioFadeHelper.onSeekTo()` 先调用 `cancelFadeOut()` 把 `fadeOutAnimator` 置为 `null`，再调用 `getCurrentFadeVolume()` 恒返回 `1f`，导致恢复音量的 `if (currentVolume < 1f)` 变成死代码（`startFadeOut()` 第 79–82 行同理）。
  - `BaseVideoView.isLocalDataSource()` 未识别以 `/` 开头的裸路径和 `content://` URI。
  - `LocalStorage.searchFiles()` 用 `File(rootFile, rootPath)` 拼出双倍路径 `/storage/emulated/0/storage/emulated/0/...`；`searchDirectory()` 无深度/符号链接环检测；`download`/`upload` 为占位空实现；`deleteDirectory()` 对 `listFiles() == null` 返回 `true`。
- **修改建议**：
  - 在 `AudioFadeHelper` 取消动画**之前**读取当前音量快照并重置/恢复播放器音量。
  - `isLocalDataSource()` 补充 `url.startsWith("/") || url.startsWith("content://")`。
  - 修复 `LocalStorage` 路径拼接（绝对路径直接 `File(rootPath)`）、实现文件拷贝、`listFiles() == null` 返回 `false` 并增加符号链接防环与深度限制。

---

## 三、中危：并发竞态、状态错乱与资源泄漏（Medium）

### M01. 开启后台播放时关闭画中画（PiP）无法进入后台音频播放

- **涉及位置**：
  - [LongVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/LongVideoActivity.kt#L2142-L2164)
  - [LongVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/LongVideoActivity.kt#L2209-L2223)
- **复现步骤**：
  1. 开启“长视频后台播放”和“画中画”。
  2. 播放中进入 PiP 模式，点击 PiP 窗口关闭按钮（`×`）。
  3. 播放直接停止，不会转入后台音频播放通知栏。
- **根因分析**：退出 PiP 时先调用 `exitPipUiState()` 将播放器置为暂停（`STATE_PAUSED`），紧随其后的 `onStop()` 检查 `isActivePlayback` 时读到 `false`，因此状态机跳过交接给 `PlaybackService`。
- **修改建议**：
  - 在 `exitPipUiState()` 中仅在 `!spUtil.longVideoBackgroundPlay` 时暂停，开启后台播放时交由 `onStop()` 统一决策（与 `BackgroundPlayStateMachine.onPipExit` 的 `DEFER_TO_ON_STOP` 对齐）。

### M02. `PlaybackService` 通知栏状态卡死、音频焦点泄漏与进度卡顿

- **涉及位置**：
  - [PlaybackService.kt](../dy-player/src/main/java/me/lingci/dy/player/service/PlaybackService.kt#L94)
  - [PlaybackService.kt](../dy-player/src/main/java/me/lingci/dy/player/service/PlaybackService.kt#L174-L191)
  - [PlaybackService.kt](../dy-player/src/main/java/me/lingci/dy/player/service/PlaybackService.kt#L339-L346)
  - [PlaybackService.kt](../dy-player/src/main/java/me/lingci/dy/player/service/PlaybackService.kt#L408-L417)
  - [PlaybackService.kt](../dy-player/src/main/java/me/lingci/dy/player/service/PlaybackService.kt#L461-L497)
- **复现步骤**：
  1. 后台播放时从蓝牙耳机/车机/系统媒体卡片点击暂停或被来电抢占音频焦点，锁屏与蓝牙设备仍显示“播放中”。
  2. 多次点击播放/暂停，前一次创建的 `AudioFocusRequest` 从未释放。
  3. 后台在播期间再次调用 `onStartCommand()`，通知标题被重置为“正在后台播放”。
  4. 大 GOP 视频 seek 后关键帧偏差 >1000ms，`displayPosition` 永远停在 `pendingSeekPosition`。
- **根因分析**：`MediaSession.onPause()` / `onStop()` 及 `AUDIOFOCUS_LOSS` 未调用 `updateMediaSession(..., isPlaying = false)` 且 `updateMediaSession` 硬编码倍速 `1.0f`；`requestAudioFocus()` 未先调用 `abandonAudioFocus()`；`onStartCommand()` 无条件覆盖通知；`pendingSeekPosition` 无超时回退机制。
- **修改建议**：
  - 暂停/停止/失焦时显式同步 `MediaSession` 的 `PlaybackStateCompat.STATE_PAUSED` 及真实倍速；`requestAudioFocus()` 前释放旧请求；仅在 `metadata == null` 时展示占位通知；为 `pendingSeekPosition` 增加过期时间戳（例如 2s）并在 `ACTION_SEEK` 同步写入。

### M03. 跳过片尾整秒精确相等漏跳 / 连跳与封面加载裸线程竞态

- **涉及位置**：
  - [LongVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/LongVideoActivity.kt#L1831-L1860)
  - [LongVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/LongVideoActivity.kt#L2005-L2010)
- **复现步骤**：
  1. 设置片尾跳过 `edOffset = 90` 秒，使用 2x/3x 倍速播放，进度回调跨越 90s 整秒未触发跳过；或在正常倍速下触发后异步 `startPlay()` 期间再次命中条件，连续跳过两集。
  2. 快速连续切集，前几集的通知封面加载线程晚于当前集返回，通知栏封面被旧剧集覆盖。
- **根因分析**：第 2005–2010 行使用 `(duration - position) / 1000 == it.edOffset` 精确整秒判等且无单集已触发标志；`loadCoverBitmap()` 使用裸 `Thread` + `Glide.with(activity)` 且未校验返回时当前播放条目是否已切换。
- **修改建议**：
  - 改为区间判断 `(duration - position) / 1000 <= it.edOffset` 配合按当前集 ID/序号的 `edSkippedForEpisode` 幂等标志；封面加载改为协程并核对请求世代号，使用 `applicationContext` 或生命周期安全检查。

### M04. MPV 引擎切源竞态、跨线程 `TextPaint` 并发、无 aspect 阻塞与资源泄漏

- **涉及位置**：
  - [MpvMediaPlayer.kt](../lib-player/player-mpv/src/main/java/me/lingci/lib/player/mpv/MpvMediaPlayer.kt#L790-L889)
  - [MpvMediaPlayer.kt](../lib-player/player-mpv/src/main/java/me/lingci/lib/player/mpv/MpvMediaPlayer.kt#L1148-L1152)
  - [MpvMediaPlayer.kt](../lib-player/player-mpv/src/main/java/me/lingci/lib/player/mpv/MpvMediaPlayer.kt#L1331-L1370)
  - [MpvMediaPlayer.kt](../lib-player/player-mpv/src/main/java/me/lingci/lib/player/mpv/MpvMediaPlayer.kt#L1524-L1658)
  - [MpvMediaPlayer.kt](../lib-player/player-mpv/src/main/java/me/lingci/lib/player/mpv/MpvMediaPlayer.kt#L1708-L1739)
  - [MpvTextureRenderView.kt](../lib-player/player-mpv/src/main/java/me/lingci/lib/player/mpv/render/MpvTextureRenderView.kt#L172)
  - [MpvScreenshotCapturer.kt](../lib-player/player-mpv/src/main/java/me/lingci/lib/player/mpv/render/MpvScreenshotCapturer.kt#L156-L189)
- **复现步骤**：
  1. MPV 快速连续切集，主线程刚写 `pendingPath` 后，上一集的 `MPV_EVENT_END_FILE` 在事件线程抢先消费并起播新文件，紧接着被主线程 `safeStop()` 打断导致黑屏或停止。
  2. 竖屏短视频带字幕频繁变化宽高时，主线程 `applySubtitleLayout` 与 MPV JNI 回调线程并发读写共享 `subtitleShrinkPaint` / `activeSubtitleLayout`。
  3. 播放缺少 `video-params/aspect` 元数据的视频，尺寸回调永久被阻塞；旋转角为 `-90°` 的视频宽高未互换。
  4. 播放器尚未完成 `isMpvInitialized` 时调用 `setLooping`/`setVolume`/`setSpeed`/`setPreferredLanguages` 被静默丢弃；释放播放器后 `bufferingWatchdog`、`MpvTextureRenderView.mSurface` 泄漏。
  5. MPV 截图在主线程回退路径下永不删除缓存 PNG；后台轮询一旦检测到 `length() > 0` 即读并删除，可能拿到未写完的半截图片。
- **根因分析**：跨线程状态（`pendingPath`、`subtitleShrinkPaint`、`activeSubtitleLayout`）缺乏锁或线程切换；`isDisplaySizeReadyForFirstFrame()` 过度依赖 `aspect > 0.0` 且 `videoRotation % 180 == 90` 漏处理负余数 `-90`；初始化前属性未暂存重放；`release()` / `onSurfaceTextureDestroyed()` 遗漏清理；截图轮询缺少原子落盘完成判据。
- **修改建议**：
  - 将 `pendingPath` 与 `safeStop()` 放入同一锁或改为 `loadfile replace` 序列；字幕测量锁保护或统一投递主线程执行。
  - `aspect <= 0.0` 时允许回退至 raw 宽高比并使用 `abs(videoRotation % 180) == 90`。
  - 暂存初始化前的音量/倍速/循环/偏好语言并在初始化完成后统一应用；在 `release()` 移掉 `bufferingWatchdog`、在 `onSurfaceTextureDestroyed()` 释放 `mSurface`；截图采用完成后重命名或检查文件大小稳定/PNG `IEND` 结尾并统一清理临时文件。

### M05. 详情页快速滑块被打断导致 `jumpingToIndex` 永久卡死

- **涉及位置**：
  - [DetailViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/detail/DetailViewModel.kt#L379)
  - [DetailViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/detail/DetailViewModel.kt#L418)
  - [DetailViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/detail/DetailViewModel.kt#L455)
  - [DetailViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/detail/DetailViewModel.kt#L645)
  - [DetailViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/detail/DetailViewModel.kt#L976-L986)
- **复现步骤**：
  1. 在视频数量较多的详情页拖动右侧快速滚动条松手，触发 `jumpingToIndex = true`。
  2. 补页完成前立即输入搜索词、切换排序或触发页面 `refresh()` 取消 `jumpJob`。
  3. 后续底部续页 `loadMore()` 和“回到上次播放”按钮永久无响应，顶部细进度条持续显示。
  4. 远端剧集根库切到“按修改时间排序”时，时间全部按 `0` 排且默认顺序未排序。
- **根因分析**：`refresh()`（第 379 行）和 `refresh(query)`（第 645 行）取消 `jumpJob` 后只复位了 `jumpingToLastPlayed = false`，漏复位 `jumpingToIndex = false`；`loadRemoteSeasonGroups()`（第 976–986 行）构造 `VideoData` 时漏填 `lastModified` / `fileSize` 且未做自然排序。
- **修改建议**：
  - 在两处 `refresh` 状态更新中补上 `jumpingToIndex = false`；在 `loadRemoteSeasonGroups()` 中回填 `lastModified`、`fileSize` 并按 `fileNameComparator` 排序。

### M06. “我的喜欢”并发重排错位与历史页“已删除”项拉起空 URL

- **涉及位置**：
  - [LikesViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/likes/LikesViewModel.kt#L104-L135)
  - [HistoryViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/history/HistoryViewModel.kt#L170-L177)
  - [HistoryViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/history/HistoryViewModel.kt#L242)
- **复现步骤**：
  1. 在“我的喜欢”页快速连续切换排序字段/升降序，或排序同时取消点赞触发数据库 Flow 发射，多个 `rebuild()` 并发执行，可能使界面显示卡片顺序 `_state.value.items` 与起播数组 `videos` 错位（点 A 播 B）。
  2. 在历史页点击已被外部删掉 `video_data` 记录的单文件历史项，仍会发送 `videoUrl = ""` 的 `PlaySingle` 事件拉起报错的播放页。
- **根因分析**：`LikesViewModel.rebuild()` 未取消前一个排序任务且缺少序号校验；`HistoryViewModel.playSingle()` 对 `getById` 返回 `null` 时兜底构造空 `videoUrl` 对象而非提示不可用。
- **修改建议**：
  - `LikesViewModel` 用 `rebuildJob?.cancel()` 或将 `sortSpec` 与 `observeFavoriteVideos()` `combine + mapLatest` 合并；`HistoryViewModel.playSingle()` 在查无记录时发出提示事件而不跳播放页。

### M07. 表单、目录与弹幕异步加载缺少取消 / 版本校验

- **涉及位置**：
  - [MediaManagerViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/media_add/MediaManagerViewModel.kt#L72-L91)
  - [MediaLinkAddViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/media_add/MediaLinkAddViewModel.kt#L73-L132)
  - [DanmakuBindingViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/danmaku_binding/DanmakuBindingViewModel.kt#L356-L425)
  - [LongDanmakuController.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/LongDanmakuController.kt#L379-L596)
- **复现步骤**：
  1. 快速打开编辑媒体库 A → 关闭 → 打开新增/编辑 B，若 A 的读库协程较慢，会覆盖 B 的表单初值。
  2. 在弹幕绑定页快速从慢速 WebDAV 目录切换到本地目录，旧的 `scanStorageFiles` 返回后覆盖新列表。
  3. 在长视频播放页加载压缩包/XML 弹幕或合并过程中立刻切换下一集，上一集的解析结果返回后覆盖新剧集弹幕与密度曲线。
- **根因分析**：上述异步加载任务均未保存并取消上一个 `Job`，也未校验返回时的 `requestId` / `folderVersion` / `currentVideoData()`。
- **修改建议**：
  - 统一引入 `Job` 取消或单调递增 `version` / `videoId` 校验，在 `withContext(Dispatchers.Main)` 提交结果前丢弃过期响应。

### M08. 备份恢复主线程阻塞、关库冲突、目录异常与设置页缓存过期

- **涉及位置**：
  - [BackupsViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/backup/BackupsViewModel.kt#L127-L214)
  - [SettingsViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/settings/SettingsViewModel.kt#L43-L56)
- **复现步骤**：
  1. 若 `info/` 目录内存在子目录，执行备份在 `file.readText()` 抛异常失败。
  2. 恢复大体积备份文件时主线程短暂卡死/掉帧（在切 IO 前已同步读取并解析整个 JSON）。
  3. 恢复旧版本（v2）备份时，在主线程执行 `DatabaseManager.closeAndReset()` 和 `deleteDatabase()`，仍在订阅 Room Flow 的页面可能抛出 `Database is closed`。
  4. 恢复备份写回 SP 后返回设置页，各二级设置页仍展示恢复前的旧配置，需重启应用才更新。
- **根因分析**：`performBackup()` 未校验 `file.isFile`；`performRestore()` 在主线程读取全量备份文本；旧备份恢复路径在主线程关库；Activity 级 `SettingsViewModel` 仅在初始化时读一次 SP，恢复后无重载通知。
- **修改建议**：
  - 备份时增加 `if (file.isFile)` 过滤；将 `FileOperator.readText(filePath)` 与 `JSONObject(...)` 移入 `Dispatchers.IO`；恢复完成后通知 `SettingsViewModel` 重读 SP（或提示并引导重启进程）。

### M09. 封面提取覆盖自定义封面与播放列表并发重复添加

- **涉及位置**：
  - [CoverProcessor.kt](../dy-player/src/main/java/me/lingci/dy/player/util/CoverProcessor.kt#L63-L70)
  - [LibraryCompat.kt](../dy-player/src/main/java/me/lingci/dy/player/util/LibraryCompat.kt#L509-L529)
  - [Playlist.kt](../dy-player/src/main/java/me/lingci/dy/player/room/entity/Playlist.kt#L52)
  - [DetailScreen.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/detail/DetailScreen.kt#L487)
- **复现步骤**：
  1. 首页后台自动抽帧提取某媒体封面期间，用户手动编辑该媒体并选择 `CoverType.CUSTOM` 自定义封面。
  2. 自动抽帧任务随后完成并回写数据库，用户的自定义封面被覆盖为 `CoverType.AUTO`。
  3. 并发两次向同一播放列表添加同一视频，`playlist_item` 写入重复行；进入播放列表详情页时 `DetailScreen` 以 `entry.card.id` 为 `Lazy` key 触发 `Key "..." was already used` 崩溃。
- **根因分析**：`CoverProcessor.kt` 回写前未重新检查 `media.coverType == CoverType.CUSTOM`；`LibraryCompat.addToPlaylist()` 在 `inTransaction` 外读取 `existingIds` 且 `playlist_item` 表缺少 `(playlist_id, video_id)` 唯一索引。
- **修改建议**：
  - `CoverProcessor` 回写前增加 `if (media.coverType == CoverType.CUSTOM) return@forEach`。
  - 将 `existingIds` 与 `order` 读取移入事务内，并在数据库迁移中为 `playlist_item` 增加 `(playlist_id, video_id)` 唯一索引。

### M10. 定时关闭选中项被清零且切后台加时 & 短视频控制栏状态异常

- **涉及位置**：
  - [TimerCloseController.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/short_video/TimerCloseController.kt#L30-L85)
  - [ShortVideoControlView.java](../dy-player/src/main/java/me/lingci/dy/player/view/ShortVideoControlView.java#L70)
  - [ShortVideoControlView.java](../dy-player/src/main/java/me/lingci/dy/player/view/ShortVideoControlView.java#L294-L318)
  - [ShortVideoControlView.java](../dy-player/src/main/java/me/lingci/dy/player/view/ShortVideoControlView.java#L818-L837)
  - [ShortVideoControlView.java](../dy-player/src/main/java/me/lingci/dy/player/view/ShortVideoControlView.java#L930-L954)
- **复现步骤**：
  1. 短视频开启定时关闭 15 分钟后再次打开定时面板，当前选中项仍显示“关闭”；剩 10 秒时切后台再回前台，倒计时被重置为 1 分钟。
  2. 短视频进入沉浸模式退出后再次打开 `ShortVideoActivity`，所有控制按钮保持隐藏。
  3. 长按屏幕中间打开设置弹窗，松手时触发误复位/锁定倍速；提示文案 `tvMessage` 上倍速状态与定时倒计时互相覆盖。
  4. 视频双指放大后再次双指缩放，画面基准点跳变。
- **根因分析**：
  - `TimerCloseController.select()` 设置 `selectedMinutesValue` 后立即调用 `start()`，`start()` 开头调用的 `cancel()` 将 `selectedMinutesValue` 清回 `0`；`onResume()` 将剩余毫秒整除分钟并 `coerceAtLeast(1)` 重建。
  - `ShortVideoControlView.globalImmersiveMode` 为静态变量且从未在页面退出/进入时重置；长按中间弹设置时误设 `mIsLongPressing = true`；`onScaleBegin()` 未按已有缩放倍率折算平移/轴心。
- **修改建议**：
  - `start()` 内不要清空 `selectedMinutesValue`，`onResume()` 直接按保存的 `remainingMillis` 重建 `CountDownTimer`。
  - 移除静态 `globalImmersiveMode`（改由 Activity/View 实例持有）；长按弹出设置时不置 `mIsLongPressing`；分离倍速与定时倒计时显示视图；修正 `onScaleBegin()` 的 pivot 计算。

### M11. 手势控制器倍速卡死/锁屏漏洞与短视频前后台生命周期异常

- **涉及位置**：
  - [GestureVideoController.java](../lib-player/dkplayer-java/src/main/java/xyz/doikki/videoplayer/controller/GestureVideoController.java#L171)
  - [GestureVideoController.java](../lib-player/dkplayer-java/src/main/java/xyz/doikki/videoplayer/controller/GestureVideoController.java#L214)
  - [GestureVideoController.java](../lib-player/dkplayer-java/src/main/java/xyz/doikki/videoplayer/controller/GestureVideoController.java#L332-L346)
  - [GestureVideoController.java](../lib-player/dkplayer-java/src/main/java/xyz/doikki/videoplayer/controller/GestureVideoController.java#L385)
  - [ShortVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/short_video/ShortVideoActivity.kt#L2306-L2370)
- **复现步骤**：
  1. 长按倍速播放期间来电弹窗或系统手势触发 `ACTION_CANCEL`，松手后视频卡死在 2x/3x 倍速。
  2. 点击锁屏按钮锁定控制器后，仍可通过长按屏幕触发倍速、双击触发暂停/播放。
  3. 在短视频页手动暂停视频，按 Home 回桌面再切回前台，视频被强制自动恢复播放；`holder == null` 时持续每 50ms 无限重试。
- **根因分析**：
  - `GestureVideoController.onTouchEvent()` 在 `ACTION_CANCEL` 分支遗漏 `mLongPressAccelerator.disable()`；`onLongPress()` 缺少 `isLocked()` / `isUiInteractionLocked()` / `isInPlaybackState()` 校验；`onDoubleTap()` 缺少 `isUiInteractionLocked()` 校验；`ACTION_UP`/`ACTION_CANCEL` 在 `onTouch` 与 `onTouchEvent` 中重复调用了两次 `mGestureDetector.onTouchEvent(event)`。
  - `ShortVideoActivity` 在 `onStart`/`onResume` 无条件恢复播放，未记录用户是否主动暂停；`onStop()` 调用 `playRequests.invalidate()` 使回到前台时请求状态为空；`startPlay` 的 `holder == null` 分支缺少最大重试次数；`captureBlurSource` 丢弃位图时未 `recycle()`。
- **修改建议**：
  - 在 `ACTION_CANCEL` 调用 `disable()`，为手势回调补齐锁定/播放状态门禁，消除重复的 `mGestureDetector` 分发。
  - 短视频页引入 `wasPlayingBeforeStop` 标记决定回前台是否续播，并为 `holder == null` 增加重试上限与页面退出取消。

### M12. 播放器、数据源、压缩包、缓存与选择器其余状态及资源缺陷

- **涉及位置**：
  - [ExoMediaPlayer.java](../lib-player/player-exo/src/main/java/xyz/doikki/videoplayer/exo/ExoMediaPlayer.java#L66)、[ExoMediaPlayer.java](../lib-player/player-exo/src/main/java/xyz/doikki/videoplayer/exo/ExoMediaPlayer.java#L225)
  - [RetryDataSource.java](../lib-player/player-exo/src/main/java/me/lingci/lib/player/exo/datasource/RetryDataSource.java#L160-L167)
  - [SmbDataSource.kt](../lib-player/player-exo/src/main/java/me/lingci/lib/player/exo/smb/SmbDataSource.kt#L74-L93)
  - [RemoteMediaSource.kt](../dy-player/src/main/java/me/lingci/dy/player/util/thumb/RemoteMediaSource.kt#L112-L119)、[RemoteMediaSource.kt](../dy-player/src/main/java/me/lingci/dy/player/util/thumb/RemoteMediaSource.kt#L179-L182)
  - [ZArchiveFile.kt](../lib-common/comm-archive/src/main/java/me/lingci/lib/archive/ZArchiveFile.kt#L91-L101)
  - [RarFile.kt](../lib-common/comm-archive/src/main/java/me/lingci/lib/archive/RarFile.kt#L64-L66)
  - [RemoteDmCache.kt](../dy-player/src/main/java/me/lingci/dy/player/util/RemoteDmCache.kt#L58-L68)
  - [StorageCacheManager.kt](../lib-base/src/main/java/me/lingci/lib/base/storage/StorageCacheManager.kt#L46-L51)
  - [FilePickerViewModel.kt](../lib-compose/src/main/java/me/lingci/lib/compose/fileselect/FilePickerViewModel.kt#L146-L155)
  - [PlayHelper.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/PlayHelper.kt#L461-L487)
  - [ShortCommentController.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/short_video/ShortCommentController.kt#L93-L99)
  - [DmTrackAdapter.kt](../lib-player/player-ui/src/main/java/me/lingci/lib/player/adapter/DmTrackAdapter.kt#L85)
- **复现步骤与根因分析**：
  - `ExoMediaPlayer.java` 第 66 行将 Activity `context` 传给 `FfmpegRenderersFactory`（后台播放期间泄漏 Activity）；第 225 行 `getDuration()` 在直播/未知时长流上直接返回 `C.TIME_UNSET`（巨大负数），应返回 `0`。
  - `RetryDataSource.reopen()` 在服务端忽略 `Range` 返回 HTTP 200（从第 0 字节开始）时直接继续读并拼接到当前位置，损坏解码流；`Thread.sleep()` 被中断后仍继续下一轮重试。
  - `SmbDataSource.kt`（第 74–93 行）与 `SmbMediaDataSource`（第 179–182 行）在 `seek()`/`length()` 抛异常时泄漏 `SmbRandomAccessFile`；`SmbDataSource` 当 `position > fileLength` 时会算出负数 `bytesRemaining`。
  - `ZArchiveFile.kt` 与 `RarFile.kt` 在 `SevenZip.openInArchive` 抛异常时泄漏 `RandomAccessFile`；密码校验只检测第一个非目录条目，对部分加密包判断失准；0 字节文件提取被误判为 `Error`。
  - `RemoteDmCache.isXmlFile()` 固定用 UTF-8 读取文件头 4KB 判定 XML 特征，UTF-16 编码的远端弹幕下载后会被误判无效并删除。
  - `StorageCacheManager.kt` 第 46–51 行双写缓存 JSON；`path.replace("/", "_")` 易撞名且深层路径可能超 Linux 255 字节文件名上限；目录失效时未同步失效父目录，根目录 `""` 与 `"/"` 键不一致。
  - `FilePickerViewModel.buildCrumbs()` 对外置 SD 卡路径向上追溯时未识别卷根，面包屑错拼出 `/storage/emulated/0 > / > storage > ...`。
  - `PlayHelper.syncProgress()` 未确认 `videoData.id` 非空且父行已落库（可能触发外键违约），第 476–487 行同步文件 IO 跑在主线程，第 317 行会拒收无 `<?xml` 声明的合法 XML；`ShortCommentController.save()` 直接 `writeText` 无原子临时文件替换（异常会写空 JSON）；`DmTrackAdapter.kt` 第 85 行点击展开时直接使用绑定时的旧 `position` 而非 `holder.bindingAdapterPosition`。
  - 此外 `DmSelectControlView`（第 119–332 行）和 `TrackPanelControlView`（第 381 行）在主线程同步执行压缩包校验和目录遍历，大目录/大包易卡顿或 ANR。
- **修改建议**：逐项补全 `applicationContext`、异常时 `close()`/`finally`、UTF-16 BOM/编码探测、缓存键改用 `md5(path)`、原子文件写入、`bindingAdapterPosition` 以及 IO 线程异步化。

---

## 四、安全隐患与未接入代码的潜在缺陷

### 安全隐患（Security）

#### S01. 硬编码 `OkUtil.unsafeClient` 绕过 TLS 证书与主机名校验

- **涉及位置**：
  - [RemoteMediaSource.kt](../dy-player/src/main/java/me/lingci/dy/player/util/thumb/RemoteMediaSource.kt#L85-L99)
  - [RedirectResolver.kt](../lib-base/src/main/java/me/lingci/lib/base/okhttp/RedirectResolver.kt)
- **复现步骤**：
  1. 在设置中保持“跳过 TLS 证书校验”为关闭状态。
  2. 对使用自签名或中间人伪造证书的 HTTPS WebDAV 源触发远程缩略图抽帧、文件信息读取或重定向解析。
  3. 请求依然无条件放行并携带用户 `Authorization` 凭据。
- **根因分析**：上述两处硬编码使用跳过全部证书与主机名验证的 `OkUtil.unsafeClient`，未读取用户的 `skipTlsVerify` 设置。
- **修改建议**：
  - 仅在用户显式开启 `skipTlsVerify` 且限定对应源时才使用宽松客户端；默认统一使用正常校验 TLS 证书的标准 `OkHttpClient`。

#### S02. 备份恢复与分享缓存的路径穿越风险

- **涉及位置**：
  - [BackupsViewModel.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/compose/backup/BackupsViewModel.kt#L209-L214)
  - [ShortVideoFileActions.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/short_video/ShortVideoFileActions.kt#L144)
- **复现步骤**：
  1. 构造恶意备份 JSON，在 `playInfoList` 中包含键名 `"../../shared_prefs/xxx.xml"`，执行恢复操作。
  2. 或在远端源中提供文件名含 `../` 的视频并执行分享，写入路径逃逸出预期缓存目录。
- **根因分析**：`restorePlayInfo()` 直接执行 `File(infoDir, name)` 写入，`shareVideo()` 直接拼接 `File(externalCacheDir, "share/${videoData.name}")`，均未做文件名白名单校验或 `canonicalPath` 前缀检查。
- **修改建议**：
  - 校验 `target.canonicalPath.startsWith(baseDir.canonicalPath + File.separator)`；备份键名拒绝包含 `/`、`\`、`..`，分享缓存文件名统一使用 `videoData.md5()`。

#### S03. 内部动态广播接收器以 `RECEIVER_EXPORTED` 对外暴露

- **涉及位置**：
  - [LongVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/long_video/LongVideoActivity.kt#L2450)
  - [ShortVideoActivity.kt](../dy-player/src/main/java/me/lingci/dy/player/ui/short_video/ShortVideoActivity.kt#L338)
- **复现步骤**：
  1. 在播放页开启状态下，任意第三方应用或 ADB shell 发送对应 action 的显式/隐式广播。
  2. 接收器会响应外部广播并修改播放页内部状态或配置。
- **根因分析**：`superResolutionReceiver` 仅用于应用内部通信，但注册时使用了 `Context.RECEIVER_EXPORTED`。
- **修改建议**：
  - 改为 `ContextCompat.RECEIVER_NOT_EXPORTED`（或使用进程内 `SharedFlow` / `ViewModel` 替代广播）。

### 未接入代码的潜在缺陷（Latent）

> 以下问题位于当前仓库中**尚无生产调用方**或仅在调试入口出现的类/方法内，一旦后续业务接入或启用即会触发。

#### L01. 章节解析器全文件读入内存引发 OOM 与解析偏移错误

- **涉及位置**：
  - [MkChapterParser.kt](../lib-player/dkplayer-java/src/main/java/me/lingci/lib/player/chapter/MkChapterParser.kt#L59)、[MkChapterParser.kt](../lib-player/dkplayer-java/src/main/java/me/lingci/lib/player/chapter/MkChapterParser.kt#L93)
  - [Mp4ChapterParser.kt](../lib-player/dkplayer-java/src/main/java/me/lingci/lib/player/chapter/Mp4ChapterParser.kt#L77)、[Mp4ChapterParser.kt](../lib-player/dkplayer-java/src/main/java/me/lingci/lib/player/chapter/Mp4ChapterParser.kt#L87)、[Mp4ChapterParser.kt](../lib-player/dkplayer-java/src/main/java/me/lingci/lib/player/chapter/Mp4ChapterParser.kt#L189-L195)
  - [CustomExoMediaPlayer.kt](../lib-player/player-exo/src/main/java/me/lingci/lib/player/exo/CustomExoMediaPlayer.kt#L642)
- **复现步骤**：目前 `CustomExoMediaPlayer.extractChapters()` 尚无业务调用方；若后续接入并在大体积（如 >200MB）本地 MKV/MP4 文件上调用，将立即触发 `OutOfMemoryError`。
- **根因分析**：两解析器均直接执行 `stream.readBytes()` 把整个视频文件加载进 JVM 堆；`MkChapterParser` 第 93 行对未知长度 EBML Segment（`0x01FFFFFFFFFFFFFFL`）转换会 `Int` 溢出；`Mp4ChapterParser` 未处理 64 位扩展长度 atom（`size == 1`）与 `size == 0` 情况，且 `chpl` 头解析偏移错 1 字节。
- **修改建议**：改用 `RandomAccessFile` / `FileChannel` 按 EBML Element / MP4 Box 头跳过非章节数据段，仅读取 `Chapters` / `moov` 区块，并修正 `size == 1` 与 `chpl` 头部偏移。

#### L02. `RequestImpl.executeStream()` 返回已关闭的 `InputStream`

- **涉及位置**：[RequestImpl.kt](../lib-base/src/main/java/me/lingci/lib/base/okhttp/RequestImpl.kt#L70-L78)
- **复现步骤**：后续调用 `httpGet(url).executeStream()` 并尝试读取返回的 `InputStream`，将立即抛出流已关闭异常。
- **根因分析**：第 74–77 行在 `getClient().newCall(request).execute().use { response -> ... }` 块内返回 `response.body?.byteStream()`，返回前 `use` 块已经关闭了 `Response`。
- **修改建议**：改为接受消费回调 `suspend fun <T> withStream(block: suspend (InputStream) -> T)` 在 `use` 块内完成读取，或直接返回实现了 `Closeable` 的包装对象交由调用方关闭。

#### L03. `RedirectResolver.getFinalUrl()` 默认仅允许重定向 1 次

- **涉及位置**：[RedirectResolver.kt](../lib-base/src/main/java/me/lingci/lib/base/okhttp/RedirectResolver.kt#L12-L23)
- **复现步骤**：调用 `RedirectResolver.getFinalUrl(url)`（不显式传 `count`）解析包含 2 跳及以上 302/301 或返回相对路径 `Location` 的链接（当前生产 `VideoData.playUrl()` 调用的是同类的 `getRedirectUrl`），将在第 1 跳后中止或拼错 URL。
- **根因分析**：默认参数错写成 `count: Int = 9`（上限 10），且未基于当前请求 URL 解析相对 `Location`，同时使用的 `OkUtil.unsafeClient` 默认自动跟随重定向。
- **修改建议**：将默认值改为 `count: Int = 0`，使用 `followRedirects(false)` 的客户端并用 `response.request.url.resolve(location)` 解析相对地址。

#### L04. `FileSorter` 自反性违约与 `setCloudBlockData` 空白项屏蔽全弹幕

- **涉及位置**：
  - [FileSorter.kt](../lib-base/src/main/java/me/lingci/lib/base/util/FileSorter.kt#L79-L105)
  - [DanmakuControlView.kt](../lib-player/player-ui/src/main/java/me/lingci/lib/player/widget/component/DanmakuControlView.kt#L702-L713)
- **复现步骤**：
  - 若后续调用 `sortWithDateAndNumbers` / `sortFilesParallel` / `sortFilesInDirectory` 排序 ≥32 个含相等键的文件，将抛 TimSort 契约异常。
  - 若后续启用云屏蔽并传入含空串或纯空白元素的列表，所有弹幕会被 100% 屏蔽。
- **根因分析**：`FileSorter` 比较器对相等元素返回 `-1` 而非 `0`；`setCloudBlockData()` 的 `else` 分支将 `entity.isBlank()` 的空串加入了 `mKeywordFilter`，而任意字符串都 `contains("")`。
- **修改建议**：修正 `FileSorter` 在相等时返回 `0`；`setCloudBlockData()` 直接跳过空白项（`if (entity.isNotBlank()) ...`）。

#### L05. 弹幕转 ASS 颜色 / 轨道错误与正则/格式小缺陷

- **涉及位置**：
  - [DanmakuConverter.kt](../lib-dm/dm-view/src/main/java/me/lingci/lib/dm/view/converter/DanmakuConverter.kt#L56-L60)、[DanmakuConverter.kt](../lib-dm/dm-view/src/main/java/me/lingci/lib/dm/view/converter/DanmakuConverter.kt#L197-L201)
  - [OptimizedDanmakuConverter.kt](../lib-dm/dm-view/src/main/java/me/lingci/lib/dm/view/converter/OptimizedDanmakuConverter.kt#L116-L119)
  - [CodeUtil.kt](../lib-base/src/main/java/me/lingci/lib/base/util/CodeUtil.kt#L105)
  - [NicoConverter.kt](../lib-dm/dm-view/src/main/java/me/lingci/lib/dm/view/util/NicoConverter.kt#L108)
- **复现步骤与根因分析**：
  - `DanmakuConverter` / `OptimizedDanmakuConverter` 转换负数或超过 `0xFFFFFF` 的颜色整数时未做 `& 0xFFFFFF` 掩码导致输出异常 ASS 颜色字符串；`DanmakuConverter` 缺乏 `pAttrs` 长度检查，且顶部与底部固定弹幕共用了 `topArray` 导致纵向排布互相挤压。
  - `CodeUtil.isURL()` 正则 `[a-zA-z]+://...` 误写大写 `A` 到小写 `z`（多包含 `[ \ ] ^ _ \`` 字符），应为 `[a-zA-Z]+`。
  - `NicoConverter.kt` 第 108 行拼接的 B 站 `p` 属性仅输出 7 个字段（缺 `userHash`），与标准 8 字段格式不一致。
- **修改建议**：补齐颜色 `and 0xFFFFFF` 掩码、独立维护 `bottomArray` 与字段长度校验；修正 `CodeUtil.isURL()` 字符集；补全 `NicoConverter` 输出的 `p` 字段占位。

---

## 五、建议修复优先级路线图

| 阶段 | 范围 | 目标 |
| --- | --- | --- |
| **P0（立即修复）** | `C01`–`C10`、`H01`、`H04`、`H05`、`H06`、`H07`、`H08`、`S01`–`S03` | 消除必现崩溃、死锁、数据覆写/误删与高风险安全漏洞（含全角数字排序、`insertMedia` 覆写、WebDAV 中文失败、SMB 误删风险、多源凭据泄露、TLS 绕过与路径穿越）。 |
| **P1（核心体验修复）** | `C11`–`C16`、`H02`、`H03`、`H09`–`H17` | 修复核心播放/弹幕/字幕/截图/扫描/自动播放等主流程失效与兼容性问题（尤其 API 24–28 截图、MPV 切集进度、HLS 兜底、弹幕截断与行数重置）。 |
| **P2（稳定性与清理）** | `M01`–`M12`、`L01`–`L05` | 修复后台/PiP/通知栏状态错乱、异步竞态、资源泄漏，并清理或加固未接入的工具 API（如章节流式解析、`executeStream`、`FileSorter`）。 |
