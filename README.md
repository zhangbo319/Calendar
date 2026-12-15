# 元宝日历 隐私政策 · YuanBao Calendar Privacy Policy

生效日期 / Effective date: 2026-12-16

[中文](#中文) · [English](#english)

---

## 中文

元宝日历（以下称“本应用”）是一款运行在 iPhone、iPad 和 Mac 上的跨国节假日、账单与纪念日提醒工具。本应用完全免费，没有广告，没有内购。我们非常重视你的隐私，核心原则只有一句：**你的数据只属于你，开发者收集不到，也不想收集。**

### 1. 我们不收集任何数据

- 本应用没有开发者服务器，不包含任何统计、广告、崩溃收集或第三方 SDK。
- 本应用不追踪你，不会把你的信息出售、出租或分享给任何人。
- 开发者无法查看你在本应用中录入的任何内容。

### 2. 数据保存在哪里

- **本机**：你录入的地区设置、账单与纪念日、付款记录、手动调休、导入的节假日数据，保存在你设备上的应用专用容器中，供本应用和它的桌面小组件读取。
- **iCloud（可选）**：开启“iCloud 同步”后，上述数据会在你的设备上**先加密**（AES-GCM），再存入你本人 Apple 账户的 iCloud 键值存储，用于在你自己的设备之间同步。解密密钥保存在你的 iCloud 钥匙串中，开发者和其他人都无法解密。你可以随时在应用的设置中关闭 iCloud 同步。
- **备份文件**：只有你主动导出时才会生成，保存位置由你选择。备份文件是未加密的 JSON，请妥善保管。

### 3. 系统权限的用途

| 权限 | 用途 | 是否离开设备 |
|---|---|---|
| 通知 | 在账单到期前提醒你 | 否，提醒由系统在本机安排 |
| 闹钟（iOS） | 你为某条账单开启“到期当天闹钟”时使用 | 否 |
| 日历（只读，可选） | 在月历中显示你系统日历里的日程 | 否，日程只用于显示，不保存、不上传 |
| Siri 与快捷指令 | 回答“今天上班吗”“最近要付的账单”，标记账单已付 | 由系统在本机处理；涉及账单的操作需要先解锁设备 |

### 4. 导入的文件

你选择导入的节假日文件（JSON、CSV、iCalendar）只在本机读取和解析，不会上传。

### 5. 外部链接

设置中的“元宝家族”会打开 App Store 页面，这一过程由 Apple 处理，适用 Apple 的隐私政策。

### 6. 删除你的数据

- 删除本应用即可清除本机上的全部数据。
- 在应用的“设置 → iCloud 同步”中选择“删除 iCloud 中的同步数据”，即可删除本应用存放在你 iCloud 中的加密数据，并关闭同步。

### 7. 儿童隐私

本应用不面向儿童收集任何信息，因为它根本不收集任何信息。

### 8. 政策变更

如本政策有变更，会更新本页面并修改生效日期。

### 9. 联系我们

如有任何问题，请在本仓库提交 Issue：<https://github.com/zhangbo319/Calendar/issues>

---

## English

YuanBao Calendar ("the app") helps you track public holidays across countries, recurring bills and anniversaries on iPhone, iPad and Mac. The app is completely free, with no ads and no in-app purchases. Our principle is simple: **your data belongs to you. The developer does not collect it and has no way to see it.**

### 1. We collect no data

- The app has no developer servers and contains no analytics, advertising, crash-reporting or other third-party SDKs.
- The app does not track you and never sells, rents or shares your information.
- The developer cannot see anything you enter in the app.

### 2. Where your data is stored

- **On your device**: your region settings, bills and anniversaries, payment records, manual day adjustments and imported holiday data are stored in the app's private container on your device, shared only with the app's own widgets.
- **iCloud (optional)**: when iCloud Sync is on, this data is **encrypted on your device first** (AES-GCM) and then stored in the iCloud key-value storage of your own Apple Account, so it can sync between your devices. The decryption key is kept in your iCloud Keychain; neither the developer nor anyone else can decrypt it. You can turn iCloud Sync off at any time in the app's settings.
- **Backup files**: created only when you export one, saved where you choose. Backup files are unencrypted JSON, so please keep them safe.

### 3. How system permissions are used

| Permission | Purpose | Leaves your device? |
|---|---|---|
| Notifications | Remind you before a bill is due | No, reminders are scheduled locally by the system |
| Alarms (iOS) | Used when you turn on "Alarm on due date" for a bill | No |
| Calendars (read-only, optional) | Show events from your system calendars in the month view | No, events are only displayed, never stored or uploaded |
| Siri & Shortcuts | Answer "Is it a workday today?" and "Upcoming bills", mark a bill as paid | Handled on device by the system; bill-related actions require unlocking your device |

### 4. Imported files

Holiday files you choose to import (JSON, CSV, iCalendar) are read and parsed on your device only and are never uploaded.

### 5. External links

"YuanBao Family" in Settings opens App Store pages. This is handled by Apple and is covered by Apple's privacy policy.

### 6. Deleting your data

- Deleting the app removes all of its data from your device.
- In the app, go to Settings → iCloud Sync and choose "Delete Synced Data from iCloud" to remove the app's encrypted data from your iCloud and turn sync off.

### 7. Children's privacy

The app does not collect information from children, because it does not collect information from anyone.

### 8. Changes to this policy

If this policy changes, this page will be updated together with its effective date.

### 9. Contact

If you have any questions, please open an issue in this repository: <https://github.com/zhangbo319/Calendar/issues>
