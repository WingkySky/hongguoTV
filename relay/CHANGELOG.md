# 果映伴机（GuoyingRelay）变更记录

固定发布页 [relay-stable](https://github.com/WingkySky/hongguoTV/releases/tag/relay-stable)
每次迭代自动覆盖附件，页面上只有当前一版的两平台制品；本文件记录各版本内容，
发布 job 会把本文件全文渲染进 Release 说明的「变更记录」段。新版本条目加在最上方。

## 1.1.4（2026-11-29）

- 修复 h264/hvc1 档误报「伴机版本过旧」：TV 端 caps 判定与伴机会话校验此前按
  编码标签对 caps 词表（仅登记 bytevc2/bytevc1）做等值匹配，h264/avc*（任何
  ffmpeg 均可解、不进词表）与 hvc1/hev1（词表登记名是 bytevc1）一律被误判。
- 改为 core `RelaySourcePicker` 按解码家族映射：VVC 家族需 bytevc2，HEVC 家族
  （hvc1/hev1/bvc1/hevc/h265）需 bytevc1，AVC 家族免查；老伴机（caps 缺失）仍
  仅支持 bytevc2 管线。TV 与伴机两端共用同一映射，防止词表漂移。
- 伴机会话编码白名单扩到三家族（VVC/HEVC/AVC）。

## 1.1.3（2026-11-28）

- seek 吸附关键帧并重编码音频，根治拖动后音画错位。
- 伴机源倍速对齐；TV 端转码标签显示实际输出几何。
- 说明：首个 1.1.3 制品因发布监视器竞态构建了旧代码，已按同版本号重发修正版；
  鉴别以托盘常显版本号与实跑输出为准。

## 1.1.2（2026-11-28）

- 状态栏与状态窗口常显版本号（坏版本当场可见）。
- 升级后自动重启带重试；安装日志落盘。

## 1.1.1（2026-11-28）

- 输出几何钳制 720×1280 并强制宽度 16 对齐，修复竖屏源花屏。
- 测试版与正式版独立包名并存（TV 端 debug 包 applicationId 后缀）。

## 1.1.0（2026-11-28）

- 自动检查更新：启动 8 秒后 + 每 24 小时 + 托盘菜单手动触发；清单
  `relay-update.json`（version/notes/两平台 fileName/size/sha256）。
- 一键升级：静默下载 + size/sha256 双校验 + 确认弹窗；macOS 脚本替换 .app 并
  自动重启，Windows 走 msiexec 图形向导。
- 整文件缓存模式与 caps 能力上报，接管「单档 1080P 竖屏 bytevc1」等
  非 bytevc2 供给形态。

## 1.0.0（2026-11-05）

- 首个产品化版本（PR #62）：macOS dmg——捆绑 ffmpeg（osxexperts 静态构建，
  sha256 清单校验）+ jpackage 自带 JRE。
- 转码全链：取流解密 + bytevc2 样本表→Annex-B→`-f vvc` 管道 + HLS 分段输出，
  音频回环 demux copy；按 seek 位置重启转码。
- 托盘菜单（复制地址/令牌、开机自启、退出）、LaunchAgent 自启、单实例探测
  （二次双击唤出状态窗口）、mDNS 发现、令牌鉴权（变更接口 X-Relay-Token）。
- Windows msi 实验性（jpackage + WiX，托盘驻留，CI matrix 构建冒烟）。
