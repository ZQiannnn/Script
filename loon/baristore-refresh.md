# BariStore 自动续签

免费 Apple ID 签名 7 天过期。这个快捷指令在距上次续签满 6 天时执行 `baristore refresh`，挂在「连接充电器」自动化上，平时不弹任何东西。

导入：<https://www.icloud.com/shortcuts/0cf89ca3587a4260af32db3dd9c4d2f6>

## 动作

1. 获取 `Shortcuts/baristore-last.txt`（不存在时不报错）
2. 取它的修改日期，算与当前日期相差的天数（结果为负数：修改日期 − 当前日期）
3. 如果天数 < -5：
   - 启动 Loon VPN → 等待 1 秒
   - rootshell「Open Local Shell」执行 `baristore refresh`
   - 把当前日期写入 `baristore-last.txt`（覆盖），刷新修改日期

续签失败时第 3 步中断，日期不更新，下次触发会重试。

## 前置条件

- BariStore 已配对、已登录 Apple ID
- rootshell：Settings → General → Location Diary Mode 开；定位权限「使用 App 期间」；Terminal Notifications 开；Settings → Terminal → Open Links from Programs 开
- Loon 启用 SideStore 回环插件（替代 LocalDevVPN，`10.7.0.1` reflect）；连 Wi-Fi

## 首次使用

`baristore-last.txt` 不存在时会报「修改日期」为空，先建一次：

1. 临时快捷指令：「文本」（任意内容）→「存储文件」到 `Shortcuts/baristore-last.txt`，打开覆盖，运行一次后删掉
2. rootshell 手动执行一次 `baristore refresh`

## 自动化

快捷指令 → 自动化 → 连接充电器时 → 立即运行，关闭「运行时通知」→ 选「续签」。

锁屏状态下 rootshell 无法被调到前台，续签可能失败；失败会在下次充电重试。只在夜里锁屏充电时，加一条「每周一 12:00 运行续签」兜底。

## 手动打开 BariStore

主屏幕快捷指令：启动 Loon VPN → 等待 1 秒 → Open Local Shell 执行 `baristore`（目录留空）→ 添加到主屏幕。

需要打开的情况：

- 续签需要人工确认（吊销证书、复用 App ID）时会停下并提示，去 My Apps 点 **Refresh all**
- Reloc 等 App 打不开（已过期），同样 Refresh all
