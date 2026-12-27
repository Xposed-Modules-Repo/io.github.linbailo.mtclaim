# 签大师


独立 LSPosed 模块 + 自带控制台 App，应用名 **签大帅**，包名 `io.github.linbailo.mtclaim`，作用域 **微信（com.tencent.mm）**。

在微信进程内取到对应小程序的登录 `code`，完成五个每日签到任务：

| 任务 | 小程序 AppID | 凭证来源（换账号后的刷新方式） |
| --- | --- | --- |
| 美团红包天天领 | `wxde8ac0a21135c07d` | 优先用缓存 `token` 领券；token 失效或换账号时才用 `wx.login code` 登录刷新 |
| 中国移动签到 | `wx43aab19a93a3a6f2` | 完全由 `code` 动态登录，无账号配置 |
| 小米社区签到 | `wx240a4a764023c444` | 优先缓存 `passToken` 签到；失效才用 code → `v2/code` → `tokenLogin` 刷新，登录成功后保留新凭证 |
| 微信提现免费额度 | `wxdb3c0e388702f785` | 优先缓存 `sessionToken`；失效才用 code 登录后领 GT_COUPON 提现免费券 |
| 顺丰速运每日任务 | `wxd4185d00bf7e08ac` | 优先缓存 UCMP Cookie；失效才用 code 登录，跑签到/签到日历/积分任务/会员日 |

定时、重试、唤醒都在模块与 App 内完成，不需要 root、不需要 crond / curl / openssl，也不占本地端口。



## 配置与数据

- App 配置：`/sdcard/Android/data/io.github.linbailo.mtclaim/files/config.json`
- 日志：App 私有目录 `files/logs/mtclaim.log`；界面只显示 `TASK` 级精简日志
- 任务状态：存在微信自己的 SharedPreferences，按当前微信账号隔离；检测到切换时清空
- 小米 seed（wxSToken/wxuserinfo）：首次从 LSPilot XmAuto 捕获文件读取，之后保存在配置里
- 微信提现：`txSessionToken`；顺丰：`sfCookie/sfPhone/sfUserId/sfDeviceId`
- 配置版本：`configSchema=2` 表示已完成「新增 Tx/Sf 默认打开」的一次性迁移（旧任务开关保留原值）
- 内置的账号相关默认值仅作首次种子；换账号后以运行时登录/捕获为准
