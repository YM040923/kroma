# KROMA · 媒体服务器分支说明 · 项目演变与接手指南

网页播放器、媒体库体验与 Windows 原生服务不在同一条开发线上。维护前先看下面的分支选择。

**接手分支**：[`main`](https://github.com/YM040923/kroma/tree/main) · [核对时的文件树 `e8455c05`](https://github.com/YM040923/kroma/tree/e8455c05dbf57b66f799d06dcaed2ca1744d579a) · 可对照的发行标签：[windows-v0.1.43](https://github.com/YM040923/kroma/releases/tag/windows-v0.1.43)

上游：[kromatv/kroma](https://github.com/kromatv/kroma)。以下区分继承能力和本分支的维护记录，原许可及署名见仓库。

## 为什么这样做

同一套服务曾同时探索媒体库、内容获取和本机安装。后来这些职责分开。旧页面或截图出现过某功能，不能据此推断当前 Windows 版本仍包含它。

## 关键变化

日期按 Git 记录的 UTC 提交日排列；分支并行时，以对应提交和文件树为准。

### 2026-11-19

- **完善剧季信息** · [`6135768`](https://github.com/YM040923/kroma/commit/6135768f3da1726b0108e5dab8a9149b7010b917)  
  兼容接口补足季详情和图片，不再只返回可导航的基本条目。
- **播放兼容** · [`a54c977`](https://github.com/YM040923/kroma/commit/a54c977dec8ccee80745248a5cc805f68a89b9e6)  
  调整默认音轨选择，区分有音轨和客户端能播放的音轨。
- **让收起的侧栏能找回** · [`e8455c0`](https://github.com/YM040923/kroma/commit/e8455c05dbf57b66f799d06dcaed2ca1744d579a)  
  隐藏侧栏后仍保留用户可发现的恢复方式。

### 2026-11-22

- **资料库分支的整季场景** · [`cc31db2`](https://github.com/YM040923/kroma/commit/cc31db2536cd837de0c67693b3e8f75523186328)  
  记录按整季处理的实验；它属于功能演进的一条支线。

### 2026-11-23

- **收窄 Windows 路线的职责** · [`135f9d8`](https://github.com/YM040923/kroma/commit/135f9d8046f9c31d6f582e601184d5f23b118ceb)  
  将获取、订阅、请求与下载功能从该路线移除，不能把这个结论外推到所有分支。

### 2026-11-24

- **原生 Windows 适配** · [`73c6319`](https://github.com/YM040923/kroma/commit/73c631967c7ca52ffea224348ffe7563d684a3d4)  
  进程管理和模块通信改为适应 Windows 的实现。

### 2026-11-27

- **固定 Windows 0.1.43** · [`c456ee0`](https://github.com/YM040923/kroma/commit/c456ee0279432ec448446bd9ac16d25847d87d47)  
  保存服务端和安装器构建配方，版本资产需与该分支核对。

## 按需求选分支

| 需求 | 入口 | 需要先确认 |
|---|---|---|
| 网页、播放和媒体库交互 | [main](https://github.com/YM040923/kroma/tree/main) | 先找对应客户端，再定位返回字段。 |
| 追溯旧版订阅与获取 | [feat/library-details](https://github.com/YM040923/kroma/tree/feat/library-details) | 这是历史功能线，不能拿来覆盖当前运行目录。 |
| 对照功能拆分 | [strip-acq-remote](https://github.com/YM040923/kroma/tree/strip-acq-remote) | 比较拆分前后的依赖与界面。 |
| Windows 原生服务与安装器 | [feat/windows-native](https://github.com/YM040923/kroma/tree/feat/windows-native) | 发行标签 `windows-v0.1.43`，区别于主线和预发布。 |

## 从哪里读起

以下链接固定到核对时的版本。开始修改前请比较接手分支的后续变化。

- [`server`](https://github.com/YM040923/kroma/tree/e8455c05dbf57b66f799d06dcaed2ca1744d579a/server)
- [`apps`](https://github.com/YM040923/kroma/tree/e8455c05dbf57b66f799d06dcaed2ca1744d579a/apps)
- [`clients`](https://github.com/YM040923/kroma/tree/e8455c05dbf57b66f799d06dcaed2ca1744d579a/clients)
- [`modules`](https://github.com/YM040923/kroma/tree/e8455c05dbf57b66f799d06dcaed2ca1744d579a/modules)
- [`ARCHITECTURE.md`](https://github.com/YM040923/kroma/blob/e8455c05dbf57b66f799d06dcaed2ca1744d579a/ARCHITECTURE.md)
- [`CHANGELOG.md`](https://github.com/YM040923/kroma/blob/e8455c05dbf57b66f799d06dcaed2ca1744d579a/CHANGELOG.md)

## 下一次怎样验证

先注明测试的是哪条分支。用一个本地单集样本和一个多季样本，真实打开详情、切换音轨、从冷启动播放到首帧、退出再续播。Windows 再验证重启后服务与模块的恢复，不把页面能打开当作能播放。

记录整理于 2026-12-14。本页描述版本证据和建议验证方法，不代表重新构建、部署或验收。
