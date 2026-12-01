# TENGlish Android 0.1.4（5）

[下载 TENGlish-0.1.4-5-cn.apk](https://github.com/cleantengflight/tenglish-android-downloads/releases/download/v0.1.4-5/TENGlish-0.1.4-5-cn.apk)，约 15.6 MB，支持 Android 8.0 及以上。请下载 APK，不要下载 Source code 压缩包。

## 本版更新

- 修正复习进度：同一天反复答题或提前复习，不再被当成新的间隔记忆；提前答对不推迟原来的复习时间。
- 展开中文后答对会安排较早复习，即使收起中文或页面重建也保留辅助记录。系统时间回拨时保留已有记录，避免复习日期错乱。
- 补齐回忆练习：327 个任务在美式、英式模式中都有理解、回忆、迁移三个环节。优先使用现有授权例句；缺少适合例句时采用课程已有的英文释义及原句片段，不生成或冒充真实语料。
- 组句题支持课程作者明确提供的合法替代顺序，修正线上会议情境中 “I can clearly hear you now.” 的判分，不使用 AI 在线判分。
- 配图清单生成中每隔至少 15 分钟可重新检查，完成后间隔至少 4 小时；在回到前台、新图片请求等入口触发。重启不再锁住当天的旧清单，已有图片仍优先复用。

现有课程、地区、收藏、最新版图标及来源标注保留。本版只读取公开课程和图片，不调用 AI 模型、不创建图片生成任务、不上传学习资料。资源更新取决于服务端已经发布的内容，不代表每天必有新图或无限内容。

已生成配图是带来源标注的 AI 学习插图，并非实拍照片，也不属于下面 16 张授权场景照片。仅显示与当前学习内容匹配的图片，不自动恢复从新清单中撤回的图片；无匹配资源时使用授权场景照片或保留文字，不保证每道题都有独立 AI 配图。

## 随包内容与来源

共享资源版本：`shared-ddc1c1ad1a8e62808cc7`，共 27 个文件、4,993,587 字节。包含 109 个生活场景、327 个任务、687 条来源例句、16 张授权照片及 256 份英文地区导语。

| 内容 | 来源与许可 |
|---|---|
| 场景课程、教学说明和迁移练习 | CleanTENGflight 编排；与第三方例句来源分别标明，不把全部练习说成语料原句 |
| NGSL 1.2 | Charles Browne、Brent Culligan、Joseph Phillips；CC BY-SA 4.0；2,809 个排名词及 52 个补充词 |
| Tatoeba 例句 | 674 条 CC BY 2.0 FR、13 条 CC0 1.0；逐句保留作者、原文链接、许可与哈希；中文翻译与选择元数据单独标明 |
| 16 张场景照片 | 逐图保留 Wikimedia Commons 来源、摄影者、CC BY / CC BY-SA / CC0 许可和改动说明；原照片未改变，显示时可裁切 |
| 256 份地区导语 | Wikipedia contributors；CC BY-SA 4.0；保留原文修订版本、时间和哈希，最多五句导语，并非完整国家文章 |

完整可下载归属记录：[语料许可](https://cleantengflight.com/tenglish/resources/v1/versions/shared-ddc1c1ad1a8e62808cc7/learning/corpus/CORPUS-LICENSES.txt)、[逐句来源与作者](https://cleantengflight.com/tenglish/resources/v1/versions/shared-ddc1c1ad1a8e62808cc7/learning/corpus/tatoeba-v1.json)、[逐图摄影者与许可](https://cleantengflight.com/tenglish/resources/v1/versions/shared-ddc1c1ad1a8e62808cc7/learning/media/CREDITS.txt)、[图片元数据](https://cleantengflight.com/tenglish/resources/v1/versions/shared-ddc1c1ad1a8e62808cc7/learning/media/practice-artwork.json)、[地区导语与修订记录](https://cleantengflight.com/tenglish/resources/v1/versions/shared-ddc1c1ad1a8e62808cc7/learning/regions/introductions-v1.json)。这些来源不代表作者或机构对应用的背书。

## 验证与升级

本轮 37 个不同 JVM 案例分批通过，另有 1 项真实 Android 界面测试验证中文辅助记录在页面重建后仍保留、下一题重新开始计数。Debug/测试包、Release 构建和 Lint 通过；已有弃用警告仍存在，不宣称零警告。原签名、批准图标像素、共享资源字节、权限及 ZIP/ELF 16 KB 对齐校验通过。

在 Android 16 / API 36 模拟器上，从 0.1.3（4）实际覆盖安装到本版，昵称、收藏和学习记录保留；没有卸载或清除数据。本轮没有重新验证所有手机、完整网络下载与图片解码流程，也没有宣称 S26 Ultra、Pixel 9a 或 OPPO 真机已经通过。

APK：15,635,907 字节。SHA-256：

```text
becea461cc198c4633373669741cc65a20190668642283634cd82a0ea8603a2e
```

本版沿用原包名和签名，可直接覆盖安装；不要先卸载。这是 Android 测试版发布，不代表应用商店上架或任何 iOS 构建已可下载。

[安装说明](https://github.com/cleantengflight/tenglish-android-downloads/blob/main/INSTALL.md) · [隐私说明](https://github.com/cleantengflight/tenglish-android-downloads/blob/main/PRIVACY.md)
