# Auxio Code Wiki

> **Auxio** — *A simple, rational music player for Android.*  
> 基于 Kotlin + Jetpack 构建的本地音乐播放器，专注于本地音乐播放的核心体验。

---

## 目录

1. [项目概述](#1-项目概述)
2. [技术栈](#2-技术栈)
3. [项目结构](#3-项目结构)
4. [架构设计](#4-架构设计)
5. [主要模块详解](#5-主要模块详解)
   - [5.1 应用入口 (Auxio / AuxioService)](#51-应用入口-auxio--auxioservice)
   - [5.2 音乐数据层 (music)](#52-音乐数据层-music)
   - [5.3 播放引擎 (playback)](#53-播放引擎-playback)
   - [5.4 主页 (home)](#54-主页-home)
   - [5.5 搜索 (search)](#55-搜索-search)
   - [5.6 列表与排序 (list/sort)](#56-列表与排序-listsort)
   - [5.7 详情页 (detail)](#57-详情页-detail)
   - [5.8 设置 (settings)](#58-设置-settings)
   - [5.9 UI 基础组件 (ui)](#59-ui-基础组件-ui)
   - [5.10 工具类 (util)](#510-工具类-util)
   - [5.11 小部件 (widgets)](#511-小部件-widgets)
   - [5.12 排除目录 (exclude)](#512-排除目录-exclude)
6. [依赖关系](#6-依赖关系)
7. [构建与运行](#7-构建与运行)
8. [关键数据流](#8-关键数据流)

---

## 1. 项目概述

Auxio 是一个开源 Android 本地音乐播放器，遵循 **GPL v3** 协议发布。项目由 OxygenCobalt 主导开发，当前版本为 **v4.1.0**。

**核心理念：** 专注于音乐播放的核心功能，避免臃肿的附加功能。特点包括：

- 基于 **Media3 ExoPlayer** 的播放引擎
- 遵循 Material Design 指南的响应式 UI
- 支持碟号、多艺术家、发行类型、精确/原始日期等高级元数据
- 统一的艺术家系统（合并艺术家和专辑艺术家）
- SD 卡感知的文件夹管理
- 可靠的播放列表功能
- 播放状态持久化
- Android Auto 支持
- 自动无缝播放（Gapless Playback）
- 完整的 ReplayGain 支持（MP3, FLAC, OGG, OPUS, MP4）
- 外部均衡器支持
- 搜索功能
- 耳机自动播放
- 自适应尺寸的桌面小部件
- 完全离线且保护隐私

---

## 2. 技术栈

| 类别 | 技术 |
|------|------|
| **语言** | Kotlin 2.3.10 |
| **最低 API** | 24 (Android 7.0) |
| **目标 API** | 36 (Android 15) |
| **UI** | Material Design (Material 1.14.0), ConstraintLayout, ViewPager2, RecyclerView |
| **架构** | MVVM + Repository + Service |
| **依赖注入** | Dagger Hilt 2.59.2 |
| **异步** | Kotlin Coroutines 1.10.2 |
| **持久化** | Room 2.8.4 |
| **导航** | Navigation Component (SafeArgs) 2.9.7 |
| **媒体播放** | 自建 ExoPlayer (vendored Media3) |
| **元数据解析** | 自建 musikr (JNI + TagLib) |
| **图片加载** | Coil 3.4.0 |
| **日志** | Timber 5.0.1 |
| **构建工具** | Gradle + AGP 9.2.1 |
| **自动化构建** | Spotless (代码格式化), NDK + CMake + Ninja |

---

## 3. 项目结构

```
Auxio/
├── app/                          # 主应用模块
│   └── src/main/
│       ├── AndroidManifest.xml   # 应用清单
│       ├── java/org/oxycblt/auxio/
│       │   ├── Auxio.kt                  # Application 入口
│       │   ├── AuxioService.kt           # MediaBrowserService 后台服务
│       │   ├── MainActivity.kt           # 主 Activity
│       │   ├── MainFragment.kt           # 主 Fragment (导航宿主)
│       │   ├── IntegerTable.kt           # 全局整数常量表
│       │   ├── music/                    # 音乐数据层
│       │   ├── playback/                 # 播放引擎
│       │   ├── home/                     # 主页界面
│       │   ├── list/                     # 列表组件
│       │   ├── detail/                   # 详情界面
│       │   ├── search/                   # 搜索功能
│       │   ├── settings/                 # 设置界面
│       │   ├── ui/                       # UI 基础组件
│       │   ├── util/                     # 工具类
│       │   ├── widgets/                  # App Widgets
│       │   ├── image/                    # 封面/图片管理
│       │   ├── exclude/                  # 排除目录管理
│       │   └── tasker/                   # Tasker 集成
│       └── res/                          # Android 资源文件
├── musikr/                       # 元数据解析原生模块 (musikr)
├── media/                        # Vendored ExoPlayer 源码
├── build.gradle                  # 根构建配置
├── settings.gradle               # 项目设置
└── gradle.properties             # Gradle 属性
```

### 完整包结构

```
org.oxycblt.auxio
├── Auxio.kt                          # @HiltAndroidApp Application
├── AuxioService.kt                   # MediaBrowserServiceCompat
├── MainActivity.kt                   # 单 Activity 入口
├── MainFragment.kt                   # 导航宿主 Fragment
├── IntegerTable.kt                   # 全局整型常量
├── music/                            # ─── 音乐数据层 ───
│   ├── MusicModule.kt                #   Dagger DI Module
│   ├── MusicRepository.kt            #   音乐仓库 (接口 + 实现)
│   ├── MusicViewModel.kt             #   音乐 ViewModel
│   ├── MusicType.kt                  #   音乐类型枚举
│   ├── MusicUtil.kt                  #   元数据格式化工具
│   ├── MusicSettings.kt              #   音乐设置
│   ├── decision/                     #   播放列表操作对话框
│   │   ├── AddToPlaylistDialog.kt
│   │   ├── NewPlaylistDialog.kt
│   │   ├── RenamePlaylistDialog.kt
│   │   ├── DeletePlaylistDialog.kt
│   │   ├── ExportPlaylistDialog.kt
│   │   ├── PlaylistChoiceAdapter.kt
│   │   ├── NewPlaylistFooterAdapter.kt
│   │   └── PlaylistPickerViewModel.kt
│   ├── interpret/                    #   元数据解释器
│   │   └── SeparatorsDialog.kt
│   ├── locations/                    #   音乐库位置
│   │   ├── LocationAdapter.kt
│   │   ├── LocationMode.kt
│   │   └── LocationsDialog.kt
│   ├── service/                      #   音乐索引服务
│   │   ├── MusicServiceFragment.kt
│   │   ├── MusicBrowser.kt
│   │   ├── IndexerNotifications.kt
│   │   ├── IndexingHolder.kt
│   │   ├── MediaItemTranslation.kt
│   │   └── TabNode.kt
│   └── shim/                         #   缓存适配
│       ├── MusikrShimModule.kt
│       └── WriteOnlyMutableCache.kt
├── playback/                         # ─── 播放引擎 ───
│   ├── PlaybackViewModel.kt          #   播放 ViewModel
│   ├── PlaybackBarFragment.kt        #   底部播放栏 UI
│   ├── PlaybackPanelFragment.kt      #   展开的播放面板 UI
│   ├── PlaybackBottomSheetBehavior.kt #   播放面板底部弹窗行为
│   ├── PlaybackModule.kt             #   Dagger DI Module
│   ├── PlaybackSettings.kt           #   播放设置
│   ├── PlaybackUtil.kt               #   播放工具
│   ├── PlaySong.kt                   #   正在播放的歌曲
│   ├── ActionMode.kt                 #   播放动作模式
│   ├── state/                        #   播放状态管理
│   │   ├── PlaybackStateManager.kt   #     状态管理器 (核心)
│   │   ├── PlaybackStateHolder.kt    #     状态持有者
│   │   ├── PlaybackStateModule.kt    #     DI Module
│   │   ├── PlaybackCommand.kt        #     播放命令
│   │   ├── RepeatMode.kt             #     重复模式
│   │   └── Progression.kt (内联)     #     播放进度
│   ├── persist/                      #   播放状态持久化
│   │   ├── PersistenceRepository.kt
│   │   ├── PersistenceDatabase.kt
│   │   └── PersistenceModule.kt
│   ├── queue/                        #   播放队列
│   │   ├── QueueFragment.kt
│   │   ├── QueueViewModel.kt
│   │   ├── QueueAdapter.kt
│   │   ├── QueueDragCallback.kt
│   │   └── QueueBottomSheetBehavior.kt
│   ├── service/                      #   播放服务
│   │   ├── PlaybackServiceFragment.kt
│   │   └── MediaButtonReceiver.kt
│   ├── notification/                 #   播放通知
│   │   └── NotificationHandler.kt
│   ├── decision/                     #   播放决策对话框
│   │   ├── PlaybackPickerViewModel.kt
│   │   ├── PlayFromArtistDialog.kt
│   │   ├── PlayFromGenreDialog.kt
│   │   ├── ArtistPlaybackChoiceAdapter.kt
│   │   └── GenrePlaybackChoiceAdapter.kt
│   ├── replaygain/                   #   ReplayGain 处理
│   │   ├── ReplayGainMode.kt
│   │   ├── ReplayGainPreAmp.kt
│   │   ├── ReplayGainAudioProcessor.kt
│   │   ├── ReplayGainUtil.kt
│   │   └── PreAmpCustomizeDialog.kt
│   └── ui/                           #   播放 UI 组件
│       ├── StyledSeekBar.kt
│       └── ForcedLTRFrameLayout.kt
├── home/                             # ─── 主页 ───
│   ├── HomeFragment.kt               #   主页 Fragment
│   ├── HomeViewModel.kt              #   主页 ViewModel
│   ├── HomeSettings.kt               #   主页设置
│   ├── HomeModule.kt                 #   DI Module
│   ├── HomeGenerator.kt              #   主页内容生成器
│   ├── ThemedSpeedDialView.kt        #   浮动操作按钮
│   ├── ErrorDetailsDialog.kt         #   错误详情对话框
│   ├── tabs/                         #   标签页管理
│   │   ├── Tab.kt
│   │   ├── TabAdapter.kt
│   │   ├── TabDragCallback.kt
│   │   ├── TabCustomizeDialog.kt
│   │   └── NamedTabStrategy.kt
│   ├── list/                         #   各类型列表
│   │   ├── SongListFragment.kt
│   │   ├── AlbumListFragment.kt
│   │   ├── ArtistListFragment.kt
│   │   ├── GenreListFragment.kt
│   │   ├── PlaylistListFragment.kt
│   │   ├── ListUtil.kt
│   │   └── CookieImageView.kt
│   └── sort/                         #   排序对话框
│       ├── SongSortDialog.kt
│       ├── AlbumSortDialog.kt
│       ├── ArtistSortDialog.kt
│       ├── GenreSortDialog.kt
│       └── PlaylistSortDialog.kt
├── list/                             # ─── 通用列表组件 ───
│   ├── ListFragment.kt               #   抽象列表 Fragment
│   ├── ListSettings.kt               #   列表设置
│   ├── sort/                         #   排序引擎
│   │   ├── Sort.kt
│   │   ├── SortDialog.kt
│   │   └── SortModeAdapter.kt
│   └── menu/                         #   菜单
│       └── MenuDialogFragment.kt
├── detail/                           # ─── 详情页 ───
│   └── DetailFragment.kt             #   抽象详情 Fragment
├── search/                           # ─── 搜索 ───
│   ├── SearchFragment.kt
│   ├── SearchViewModel.kt
│   ├── SearchEngine.kt
│   ├── SearchAdapter.kt
│   ├── SearchModule.kt
│   └── SearchSettings.kt
├── settings/                         # ─── 设置 ───
│   ├── RootPreferenceFragment.kt
│   └── (更多设置页面)
├── ui/                               # ─── UI 基础组件 ───
│   ├── ViewBindingFragment.kt        #   ViewBinding Fragment 基类
│   ├── BaseBottomSheetBehavior.kt    #   底部弹窗行为基类
│   └── UISettings.kt                 #   UI 设置
├── util/                             # ─── 工具类 ───
│   ├── LangUtil.kt                   #   语言/格式化工具
│   ├── StateUtil.kt                  #   状态流工具
│   ├── ContextUtil.kt                #   Context 扩展
│   ├── FrameworkUtil.kt              #   Framework 工具
│   └── CopyleftNoticeTree.kt         #   版权日志树
├── widgets/                          # ─── 桌面小部件 ───
│   └── WidgetProvider.kt
├── image/                            # ─── 封面管理 ───
│   ├── CoverProvider.kt              #   ContentProvider
│   └── covers/                       #   封面策略
├── exclude/                          # ─── 排除目录 ───
│   └── ExcludeFragment.kt
└── tasker/                           # ─── Tasker 集成 ───
    └── ActivityConfigStartAction.kt
```

---

## 4. 架构设计

### 4.1 整体架构

Auxio 采用 **MVVM (Model-View-ViewModel) + Repository** 架构模式，结合 Android 推荐的最佳实践：

```
┌─────────────────────────────────────────────────────────────┐
│                        UI 层 (View)                          │
│  Fragment (MainFragment / HomeFragment / SearchFragment ...) │
│  + Activity (MainActivity)                                  │
└──────────────────────┬──────────────────────────────────────┘
                       │ observes (StateFlow / Event)
┌──────────────────────▼──────────────────────────────────────┐
│                    ViewModel 层                              │
│  MusicViewModel / PlaybackViewModel / HomeViewModel /       │
│  SearchViewModel / QueueViewModel / PlaylistPickerViewModel │
└──────────────────────┬──────────────────────────────────────┘
                       │ calls
┌──────────────────────▼──────────────────────────────────────┐
│                    Repository 层                             │
│  MusicRepository / PersistenceRepository                     │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                    Service 层 (后台)                          │
│  AuxioService (MediaBrowserServiceCompat)                    │
│  ├── MusicServiceFragment  →  Musikr (元数据解析)            │
│  └── PlaybackServiceFragment → ExoPlayer (播放)              │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 架构关键点

- **单 Activity 架构**：MainActivity 是唯一的 Activity，所有页面通过 Navigation Component 管理
- **Fragment 作为页面单元**：每个主要界面都是一个 Fragment，通过 NavController 导航
- **Hilt 依赖注入**：贯穿整个应用的依赖管理方案
- **Service 后台运行**：AuxioService 继承 MediaBrowserServiceCompat，同时管理音乐索引和播放
- **事件驱动 UI**：使用 StateFlow 暴露状态，Event 包装一次性事件（如导航操作）

### 4.3 包依赖关系

```
Auxio.kt / AuxioService.kt / MainActivity.kt
├── music/        ← core: 音乐数据（其他模块都依赖它）
├── playback/     ← depends on: music, persist
├── home/         ← depends on: music, list, playback
├── list/         ← depends on: music
├── detail/       ← depends on: music, list, playback
├── search/       ← depends on: music, list
├── settings/     ← depends on: ui, playback, music
├── widgets/      ← depends on: playback
├── ui/           ← base: 无业务依赖
├── util/         ← base: 无业务依赖
├── image/        ← depends on: music
├── exclude/      ← depends on: music
└── tasker/       ← depends on: playback
```

---

## 5. 主要模块详解

### 5.1 应用入口 (Auxio / AuxioService)

#### Auxio.kt

- **类型**: `Application` (`@HiltAndroidApp`)
- **职责**: 应用级初始化
- **核心功能**:
  - 初始化 Timber 日志系统（Debug 模式输出到 Logcat；非官方构建输出版权提示）
  - 迁移各模块设置（`imageSettings.migrate()`, `playbackSettings.migrate()`, `uiSettings.migrate()`, `homeSettings.migrate()`）
  - 注册动态快捷方式（"随机播放全部"）

#### AuxioService.kt

- **类型**: `MediaBrowserServiceCompat` (`@AndroidEntryPoint`)
- **职责**: 后台播放服务 + Android Auto / 外部应用媒体浏览
- **核心功能**:
  - 管理两个 Service Fragment：
    - **PlaybackServiceFragment**: 处理媒体会话、前台通知、播放控制
    - **MusicServiceFragment**: 处理媒体浏览（`onGetRoot`, `onLoadChildren`）、元数据查询、搜索
  - `ForegroundListener`: 控制前台服务状态（显示/隐藏通知）
  - `MusicServiceFragment.Invalidator`: 通知音乐库变更（`notifyChildrenChanged`）

#### MainActivity.kt

- **类型**: `AppCompatActivity` (`@AndroidEntryPoint`)
- **职责**: 应用主窗口，处理 Intent
- **核心功能**:
  - `setupTheme()`: 根据 UI 设置应用夜间模式和主题色
  - `setupEdgeToEdge()`: 配置边到边显示
  - `startIntentAction()`: 将外部 Intent（如文件打开、快捷方式）转换为 `DeferredPlayback` 命令
  - 启动 `AuxioService`

#### MainFragment.kt

- **类型**: Fragment（导航宿主）
- **职责**: 主导航框架，承载所有子页面
- **核心功能**:
  - 底部导航栏（Bottom Navigation / Tab 切换）
  - 播放底部弹窗（Bottom Sheet）协调
  - NavHostFragment 管理
  - 协调 `PlaybackBarFragment` 和 `PlaybackPanelFragment` 的显示

---

### 5.2 音乐数据层 (music)

#### MusicType.kt

- **类型**: `enum class MusicType`
- **值**: `SONGS`, `ALBUMS`, `ARTISTS`, `GENRES`, `PLAYLISTS`
- **功能**: 定义音乐类型，提供 `intCode`（用于序列化）和 `nameRes`（用于 UI 显示）

#### MusicModule.kt

- **类型**: Dagger Module (`@Module`)
- **绑定**:
  - `MusicRepositoryImpl` → `MusicRepository` (Singleton)
  - `MusicSettingsImpl` → `MusicSettings`

#### MusicRepository.kt

- **类型**: Interface + Implementation (`MusicRepositoryImpl`)
- **职责**: 音乐数据管理仓库，核心数据层
- **关键接口**:
  ```kotlin
  interface MusicRepository {
    val library: Library?              // 当前音乐库
    val indexingState: IndexingState?  // 加载状态
    fun addUpdateListener(listener)    // 注册更新监听
    fun addIndexingListener(listener)  // 注册加载状态监听
    fun find(uid: Music.UID): Music?   // 通用查找
    suspend fun createPlaylist(name, songs)
    suspend fun renamePlaylist(playlist, name)
    suspend fun deletePlaylist(playlist)
    suspend fun addToPlaylist(songs, playlist)
    suspend fun rewritePlaylist(playlist, songs)
    fun requestIndex(withCache: Boolean)
    suspend fun index(worker, withCache)
  }
  ```
- **核心数据流**:
  1. 调用 `requestIndex()` 触发索引
  2. `MusicRepositoryImpl.index()` 使用 **Musikr** 库扫描文件系统
  3. 构建 `MutableLibrary` 对象（包含 Songs, Albums, Artists, Genres, Playlists）
  4. 通过 `UpdateListener` 分发变更通知
  5. 通过 `IndexingListener` 通知加载进度

- **索引流程** (`indexImpl`):
  1. 解析配置（分隔符、命名策略、缓存版本）
  2. 确定文件系统后端（SAF 或 MediaStore）
  3. 创建 `Storage` + `Interpretation` + `Config`
  4. 调用 `Musikr.new(context, config).run(::emitIndexingProgress)`
  5. 更新缓存版本号
  6. 分发新 Library
  7. 清理旧数据

#### MusicViewModel.kt

- **类型**: `ViewModel` (`@HiltViewModel`)
- **职责**: 对外暴露音乐数据，管理播放列表操作
- **关键属性**:
  - `indexingState: StateFlow<IndexingState?>` — 索引加载状态
  - `statistics: StateFlow<Statistics?>` — 音乐库统计（歌曲数、专辑数、总时长等）
  - `playlistDecision: Event<PlaylistDecision>` — 播放列表操作意图
  - `playlistMessage: Event<PlaylistMessage>` — 播放列表操作结果消息
- **关键方法**:
  - `refresh()` / `rescan()` — 刷新/重新扫描音乐库
  - `createPlaylist()` / `renamePlaylist()` / `deletePlaylist()` / `addToPlaylist()`
  - `importPlaylist()` / `exportPlaylist()`

#### IndexingState

```kotlin
sealed interface IndexingState {
  data class Indexing(val progress: IndexingProgress) : IndexingState
  data class Completed(val error: Exception?) : IndexingState
}
```

---

### 5.3 播放引擎 (playback)

#### PlaybackStateManager.kt

- **类型**: Interface + Implementation (`PlaybackStateManagerImpl`)
- **行数**: ~811 行（项目中最大的核心类）
- **职责**: **播放核心状态机**，管理所有播放逻辑
- **关键接口**:
  ```kotlin
  interface PlaybackStateManager {
    val song: Song?                         // 当前歌曲
    val parent: MusicParent?                // 当前播放上下文（专辑/艺术家等）
    val isPlaying: Boolean                  // 是否播放中
    val queue: List<Song>                   // 播放队列
    // ...更多状态属性

    fun play(song: Song, parent: MusicParent?)
    fun playQueue(songs: List<Song>, start: Song, parent: MusicParent?)
    fun playAll(songs: List<Song>, parent: MusicParent?)
    fun togglePlayPause()
    fun skipToNext()
    fun skipToPrev()
    fun seekTo(positionMs: Long)
    fun setRepeatMode(mode: RepeatMode)
    fun setShuffleMode(mode: Boolean)
    // ...更多方法
  }
  ```
- **实现细节**:
  - 管理 ExoPlayer 实例的生命周期
  - 计算播放队列（当前列表、随机顺序）
  - 处理播放模式（重复、随机）
  - 监听播放器回调更新内部状态
  - 与 `PlaybackStateHolder` 协作管理持久化

#### PlaybackStateHolder.kt

- **职责**: 持有播放状态数据模型
- **关键类型**:
  - `QueueChange` — 队列变更描述
  - `DeferredPlayback` — 延迟播放命令（`RestoreState`, `Open`, `ShuffleAll`）
  - `Progression` — 播放进度（position, duration）

#### PlaybackCommand.kt

- **类型**: Interface + Implementation
- **职责**: 将 UI 操作转换为播放命令，处理实际播放逻辑
- **方法**: `playSong()`, `playQueue()`, `playAll()`, `togglePlayPause()` 等

#### PlaybackViewModel.kt

- **类型**: `ViewModel` (`@HiltViewModel`)
- **职责**: UI 层的播放状态适配器
- **关键 StateFlow**:
  - `song` — 当前歌曲
  - `parent` — 当前播放上下文
  - `isPlaying` — 播放状态
  - `positionDs` — 当前位置（deci-seconds）
  - `durationDs` — 总时长
  - `queue` — 播放队列
  - `repeatMode`, `shuffleMode` — 播放模式
  - `progression` — 进度条状态
- **关键方法**: `playDeferred()`, `playPause()`, `skipToNext()`, `skipToPrev()`, `seekTo()` 等

#### PersistenceRepository.kt

- **类型**: Interface + Implementation
- **职责**: 播放状态持久化
- **功能**:
  - 保存/恢复播放队列
  - 保存/恢复当前播放位置
  - 保存/恢复播放模式设置
  - 使用 Room 数据库存储

#### PersistenceDatabase.kt

- **类型**: Room Database
- **表**: `queue_songs` (队列歌曲), `playback_state` (播放状态)
- **DAO**: `QueueDao`, `PlaybackStateDao`
- **功能**: 存储播放队列和状态的 Room 数据库

#### PlaybackServiceFragment.kt

- **类型**: Service Fragment（非 UI Fragment，绑定到 Service 生命周期）
- **职责**: 管理 ExoPlayer 生命周期，处理音频焦点、音频输出
- **功能**:
  - 初始化 ExoPlayer
  - 管理 `MediaSessionCompat`
  - 处理蓝牙/耳机事件
  - 管理前台通知

#### RepeatMode.kt

```kotlin
enum class RepeatMode {
  OFF,        // 不重复
  ALL,        // 列表循环
  ONE;        // 单曲循环
}
```

#### ReplayGain

ReplayGain 子系统包括：
- `ReplayGainMode.kt` — 定义模式（关闭/轨道/专辑/自动）
- `ReplayGainPreAmp.kt` — 前置增益调整
- `ReplayGainAudioProcessor.kt` — ExoPlayer 音频处理器
- `ReplayGainUtil.kt` — 工具函数

---

### 5.4 主页 (home)

#### HomeFragment.kt

- **类型**: Fragment
- **职责**: 应用首页，展示音乐库概览
- **功能**:
  - 显示 5 个标签页（歌曲/专辑/艺术家/流派/播放列表）
  - 管理标签页的拖拽排序和自定义
  - 显示浮动操作按钮（FAB）：随机播放、刷新、重新扫描
  - 显示加载进度和错误状态
  - 展示音乐库统计信息

#### HomeViewModel.kt

- **职责**: 管理主页 UI 状态
- **功能**:
  - 监听音乐库加载状态
  - 管理标签页配置
  - 提供统计信息

#### HomeGenerator.kt

- **职责**: 生成主页内容（如"新添加的专辑"等推荐内容）
- **功能**: 根据音乐库数据创建推荐列表

#### 标签页系统 (tabs/)

- `Tab.kt` — 标签页数据模型
- `TabAdapter.kt` — 标签页 ViewPager 适配器
- `TabDragCallback.kt` — 标签页拖拽排序
- `TabCustomizeDialog.kt` — 标签页自定义对话框
- `NamedTabStrategy.kt` — 命名标签策略

#### 列表 Fragment (home/list/)

每个类型都有对应的列表 Fragment：
- `SongListFragment` — 歌曲列表
- `AlbumListFragment` — 专辑列表
- `ArtistListFragment` — 艺术家列表
- `GenreListFragment` — 流派列表
- `PlaylistListFragment` — 播放列列表
- `CookieImageView` — 自定义 ImageView（用于专辑封面）

---

### 5.5 搜索 (search)

#### SearchFragment.kt

- **类型**: Fragment
- **职责**: 搜索界面
- **功能**:
  - 实时搜索（输入即搜索）
  - 按类型过滤（歌曲/专辑/艺术家）
  - 搜索结果分组展示

#### SearchEngine.kt

- **职责**: 搜索核心逻辑
- **功能**:
  - 使用 Apache Commons Text 的模糊搜索算法
  - 跨多个音乐类型搜索
  - 结果排序（匹配度）

#### SearchViewModel.kt

- **职责**: 搜索状态管理
- **功能**:
  - 持有搜索查询和结果
  - 管理搜索历史

---

### 5.6 列表与排序 (list/sort)

#### ListFragment.kt

- **类型**: 抽象 Fragment
- **职责**: 可选列表的基类
- **功能**: 定义了可选择列表的行为基础接口

#### Sort.kt

- **类型**: 数据类 + 枚举
- **关键类型**:
  ```kotlin
  enum class SortMode {
    NAME, ARTIST, ALBUM, YEAR, DURATION, DATE_ADDED, TRACK_NUMBER, ...
  }
  enum class SortDirection {
    ASCENDING, DESCENDING
  }
  data class Sort(val mode: SortMode, val direction: SortDirection)
  ```
- **职责**: 音乐列表排序引擎，支持按多种维度排序

#### SortDialog.kt / SortModeAdapter.kt

- **职责**: 排序选择 UI 对话框 + 适配器

---

### 5.7 详情页 (detail)

#### DetailFragment.kt

- **类型**: 抽象 Fragment
- **职责**: 专辑/艺术家/流派详情页的基类
- **功能**:
  - 显示封面图片和元数据信息
  - 歌曲列表 + 播放控制
  - 工具栏操作（播放全部、随机播放、添加到播放列表等）
  - 监听播放状态更新播放按钮

---

### 5.8 设置 (settings)

#### RootPreferenceFragment.kt

- **类型**: Fragment (Preference)
- **职责**: 设置界面的根页面
- **功能**: 导航到各子设置页面

设置项分布在多个 `Settings` 接口中：
- `UISettings` — 主题、颜色、UI 行为
- `PlaybackSettings` — 播放行为、ReplayGain、耳机自动播放
- `MusicSettings` — 音乐库位置、分隔符、智能排序
- `HomeSettings` — 主页标签页配置
- `ListSettings` — 列表排序、显示选项
- `SearchSettings` — 搜索选项
- `ImageSettings` — 图片/封面选项

每个 Settings 接口都有对应的实现（`*Impl`），并通过 Hilt 注入。

---

### 5.9 UI 基础组件 (ui)

#### ViewBindingFragment.kt

- **类型**: 抽象基类
- **职责**: 所有使用 ViewBinding 的 Fragment 的基类
- **功能**:
  - 自动化 ViewBinding 的 inflate 和清理
  - 提供 `binding` 属性访问视图

#### BaseBottomSheetBehavior.kt

- **类型**: 自定义 Behavior
- **职责**: 修复 Android 原生 BottomSheet 的边缘/手势问题

---

### 5.10 工具类 (util)

#### LangUtil.kt

- **职责**: 语言/格式化工具
- **功能**:
  - `concatLocalized()` — 本地化列表拼接
  - `isNight` — 判断当前是否为夜间模式
  - `systemBarInsetsCompat` — 获取系统栏插入值
  - 字符串/日期格式化扩展

#### StateUtil.kt

- **职责**: 状态流和事件处理
- **功能**:
  - `Event` / `MutableEvent` — 一次性事件包装器（用于导航、Snackbar 等一次性操作）
  - `StateFlow` 相关工具

#### ContextUtil.kt

- **职责**: Context 扩展函数

#### FrameworkUtil.kt

- **职责**: Android Framework 层工具

#### CopyleftNoticeTree.kt

- **职责**: 自定义 Timber 日志树，用于非官方构建显示版权提示

---

### 5.11 小部件 (widgets)

#### WidgetProvider.kt

- **类型**: `AppWidgetProvider`
- **职责**: 桌面播放控制小部件
- **功能**:
  - 自动适应各种尺寸
  - 显示当前播放歌曲信息
  - 提供播放/暂停、上一首/下一首控制
  - 响应式布局
  - 支持多种 widget 尺寸配置

---

### 5.12 排除目录 (exclude)

#### ExcludeFragment.kt

- **类型**: Fragment
- **职责**: 管理被排除的音乐目录
- **功能**:
  - 显示已排除目录列表
  - 添加/移除排除目录
  - 与 `MusicSettings` 交互持久化排除配置

---

## 6. 依赖关系

### 6.1 第三方依赖

| 依赖 | 用途 |
|------|------|
| `androidx.core:core-ktx` | AndroidX 核心库 |
| `androidx.appcompat:appcompat` | AppCompat 兼容 |
| `androidx.fragment:fragment-ktx` | Fragment 扩展 |
| `androidx.recyclerview:recyclerview` | 列表/网格视图 |
| `androidx.constraintlayout:constraintlayout` | 约束布局 |
| `androidx.viewpager2:viewpager2` | 标签页滑动 |
| `androidx.lifecycle:*` | ViewModel + LiveData + Lifecycle |
| `androidx.navigation:*` | 导航组件 |
| `androidx.media:media` | 媒体会话支持 |
| `androidx.car.app:app` | Android Auto |
| `androidx.preference:preference-ktx` | 设置界面 |
| `androidx.room:*` | 本地数据库 |
| `com.google.android.material:material` | Material Design 组件 |
| `com.google.dagger:*` + `com.google.dagger:hilt-*` | 依赖注入 |
| `io.coil-kt.coil3:coil-core` | 图片加载 |
| `com.jakewharton.timber:timber` | 日志 |
| `com.leinardi.android:speed-dial` | 浮动速度拨号 |
| `com.joaomgcd:taskerpluginlibrary` | Tasker 集成 |
| `org.apache.commons:commons-text` | 模糊搜索 |

### 6.2 内部模块

| 模块 | 路径 | 用途 |
|------|------|------|
| `:musikr` | `musikr/` | 元数据解析原生库（JNI + TagLib） |
| `:media-lib-exoplayer` | `media/` | 自建 ExoPlayer |
| `:media-lib-decoder-ffmpeg` | `media/` | FFmpeg 解码器扩展 |
| `:app` | `app/` | 主应用模块 |

### 6.3 模块间依赖关系图

```
:app
├── :musikr (元数据解析)
├── :media-lib-exoplayer (播放核心)
└── :media-lib-decoder-ffmpeg (解码器)
```

---

## 7. 构建与运行

### 7.1 环境要求

- **Android Studio** (最新版本推荐)
- **JDK 21**
- **NDK** 版本 28.2.13676358
- **CMake** + **Ninja** (用于原生代码编译)
- **仅支持 Unix 系统** (macOS/Linux)，不支持 Windows

### 7.2 构建步骤

```bash
# 1. 克隆仓库（包含子模块）
git clone --recurse-submodules https://github.com/OxygenCobalt/Auxio.git

# 2. 构建 Debug APK
./gradlew assembleDebug

# 3. 安装到设备
./gradlew installDebug
```

### 7.3 构建类型

| 构建类型 | 配置 |
|---------|------|
| `debug` | applicationId 后缀 `.debug`，versionName 后缀 `-DEBUG` |
| `release` | 启用 ProGuard 混淆和资源压缩 |

### 7.4 项目 Gradle 配置

- **AGP**: 9.2.1
- **Kotlin**: 2.3.10
- **编译 SDK**: 36 (Android 15)
- **最低 SDK**: 24 (Android 7.0)
- **目标 SDK**: 36

---

## 8. 关键数据流

### 8.1 音乐加载流程

```
User Action (下拉刷新 / 启动 app)
        │
        ▼
HomeFragment / MusicViewModel.refresh()
        │
        ▼
MusicRepository.requestIndex(withCache=true)
        │
        ▼
IndexingWorker (MusicServiceFragment)
  → 监听 Storage 事件
  → 检测文件变化
        │
        ▼
MusicRepositoryImpl.indexImpl()
  ├── 读取配置 (Separators, Naming, LocationMode, Revision)
  ├── 创建 Storage (Cache + Covers + StoredPlaylists)
  ├── 创建 Interpretation (Naming + Separators)
  ├── 创建 Config (FS + Storage + Interpretation)
  ├── Musikr.new(context, config).run()
  │     ├── 扫描文件系统 (SAF / MediaStore)
  │     ├── 解析元数据 (TagLib via JNI)
  │     ├── 构建 Library 模型
  │     └── 回调 IndexingProgress
  ├── 更新 Revision
  ├── emitLibrary(newLibrary)
  │     └── 通知所有 UpdateListener
  └── emitIndexingCompletion(null/error)
        └── 通知所有 IndexingListener
```

### 8.2 播放流程

```
User Action (点击歌曲 / 播放按钮)
        │
        ▼
UI Fragment → PlaybackViewModel.playPause() / playQueue() / ...
        │
        ▼
PlaybackCommand 执行
  ├── 计算播放队列
  ├── 应用排序/随机
  └── 调用 PlaybackStateManager
        │
        ▼
PlaybackStateManagerImpl
  ├── 更新 ExoPlayer 播放项
  ├── 更新内部状态 (song, isPlaying, queue...)
  ├── 持久化到 Room (PersistenceRepository)
  ├── 更新 MediaSession (用于 Android Auto/通知)
  └── 通知 Listener → PlaybackViewModel
        │
        ▼
PlaybackViewModel 更新 StateFlow
        │
        ▼
UI Fragment 重组 (collectAsState)
  ├── 歌曲信息 / 封面
  ├── 进度条更新
  ├── 播放/暂停按钮状态
  └── 通知 / Widget 更新
```

### 8.3 依赖注入结构

```
@HiltAndroidApp (Auxio)
    │
    ├── MusicModule
    │   ├── MusicRepository (Singleton)
    │   └── MusicSettings
    │
    ├── PlaybackModule
    │   ├── PlaybackStateManager
    │   └── PlaybackSettings
    │
    ├── PlaybackStateModule
    │   ├── PlaybackCommand.Factory
    │   └── (更多状态管理绑定)
    │
    ├── PersistenceModule
    │   ├── PersistenceDatabase
    │   ├── QueueDao
    │   └── PlaybackStateDao
    │
    ├── MusikrShimModule
    │   └── MutableCache
    │
    ├── HomeModule
    │   └── HomeSettings
    │
    ├── SearchModule
    │   └── SearchEngine
    │
    └── (更多 Module...)
```

---

## 附录

### A. 关键文件索引

| 文件路径 | 行数 | 职责 |
|----------|------|------|
| `AuxioService.kt` | 165 | 后台服务 (MediaBrowserService) |
| `MainActivity.kt` | 155 | 主 Activity |
| `MainFragment.kt` | 799 | 导航宿主 Fragment |
| `MusicRepository.kt` | 494 | 音乐仓库核心 |
| `MusicViewModel.kt` | 491 | 音乐 ViewModel |
| `PlaybackStateManager.kt` | 811 | 播放状态管理器核心 |
| `PlaybackViewModel.kt` | 664 | 播放 ViewModel |
| `HomeFragment.kt` | 493 | 主页 Fragment |
| `SearchFragment.kt` | 418 | 搜索 Fragment |
| `QueueFragment.kt` | 380 | 队列 Fragment |
| `WidgetProvider.kt` | 488 | 桌面小部件 |
| `Sort.kt` | 417 | 排序引擎 |

### B. 关键设计决策

1. **单 Activity 多 Fragment**: 简化生命周期管理，便于导航
2. **Service Fragment 模式**: 将 Service 逻辑拆分为 Fragment，便于测试和维护
3. **自定义 ExoPlayer 构建**: 通过子模块引入 patch，支持更多特性
4. **Musikr 原生库**: JNI + TagLib 解析元数据，性能和兼容性优于 Android MediaMetadataRetriever
5. **Event 包装器**: 用一次性 Event 替代 StateFlow 处理导航/Snackbar 等一次性操作
6. **PlaybackStateManager 作为状态机**: 集中管理所有播放状态，避免状态分散

### C. 待办事项 (来自代码注释)

- 错误页面支持
- 自定义语言支持
- Material 动画迁移
- 单元测试
- UID 命名修复
- 多线程支持改进