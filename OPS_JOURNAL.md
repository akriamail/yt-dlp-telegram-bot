# OPS_JOURNAL — yt-dlp-telegram-bot

本服务自己的运维/变更日志。倒序，按日期分节；新的一节插在同一天已有小节之后。
跨服务、上线、事故、需要事后复盘的决策 → 写**根目录**那份 `OPS_JOURNAL.md`。

---

## 2026-12-04

### yt-dlp 停在 107 天前的版本：自更新只在启动时跑（已修）

**起因**：主人在 TG 收到 `ERROR: [twitter] ... Video #1 is unavailable`，同时带
`Your yt-dlp version (2026.08.19) is older than 90 days!`。按 snowflake 解推文 ID
`2128330927709606285`，发帖时间约 2026-12-02 03:30 UTC，是两天前的新帖 —— 不是老帖失效。

**根因**（不是"忘了重启"的一次性事故，是设计缺口）：

- `downloader.update_yt_dlp()` **只在 `main.py:main()` 里调用一次**，即进程启动时。
- 这个 bot 是长期常驻、**没有任何自我重启机制**（systemd 也没有 timer）。所以自更新
  的触发条件实际是"运维手动重启"，而服务已经连续跑了 107 天。
- 结论：**解析器版本 = 装机那天的版本**，X/YouTube 改接口后没有任何自动恢复路径。
  AGENTS.md 里"站点坏了解析通常重启就好"这句话，隐含的正是这个未兑现的前提。

**改法**（`downloader.py:daily_cleanup()`）：

```python
await asyncio.to_thread(update_yt_dlp)
```

- 复用已有的每日 03:00 UTC 维护循环（进程内 task，无 cron、无 systemd timer，形态不变），
  与清理任务同一个唤醒点，**不重启进程**。
- 走 `to_thread`：`update_yt_dlp()` 内部是阻塞的 `subprocess.check_call`，直接 await 会卡住
  事件循环（TG 轮询 + 下载进度全部停摆）。
- 更新的是 venv 里的包，`build_cmd()` 每次都重新 exec `yt-dlp`，所以下一单立即生效；
  正在跑的下载已经 import 完模块，不受影响。

**配套修复：`--cookies` 支持（同日）**

- `build_cmd()` 现在读 `COOKIES_FILE`：文件存在 → 追加 `--cookies <path>`；不存在 → 只告警并照常下载。
- `.env.example` 增加 `COOKIES_FILE=`，`.gitignore` 增加 `cookies.txt`（凭证不入库）。
- 主人需从已登录浏览器导出 Netscape 格式 `cookies.txt` 放到 `/opt/yt-dlp-bot/`，
  在 `.env` 里写绝对路径，重启后生效。
- 本次修复**必须重启一次**才会加载（以及顺带把 2026.08.19 拉到现在）。

**验证（已完成）**：VPS `git pull --ff-only` 到 `8ddc2a0` 后重启，启动日志
`🔄 检查 yt-dlp 更新...` → `Successfully installed yt-dlp-2026.11.23` → `✅ yt-dlp 已更新`；
`.venv/bin/python -m yt_dlp --version` = `2026.11.23`，服务 `active`。自更新链路确认可用。

**但那条推文仍然下不了，且不是解析器版本问题**：用 2026.11.23 直接探测，
错误从 `Video #1 is unavailable` 变成 `No video could be found in this tweet`；
`cdn.syndication.twimg.com/tweet-result?id=...` 返回 `{"__typename":"TweetTombstone"}`。
即该推文对**未登录**访问不可见（已删 / 受限 / 敏感内容需登录），公共 API 拿不到媒体。
要走 cookies 路径（见下），或者确认该推文在登录态浏览器里是否还在。

随后 cookies 支持版本 `2b92078` 也已部署：`git pull` 快进 + 重启，启动日志正常
（`✅ yt-dlp 已更新`、RC login OK），无异常。`cookies.txt` 尚未上传、`COOKIES_FILE`
未配置，因此该功能目前处于**待主人启用**状态，现有下载行为不变。

### cookie 已启用，该推文可下载（同日收尾）

- 主人本机 Chrome 已登录 x.com，用 `browser_cookie3`（macOS 走钥匙串解密 Chrome Safe Storage）
  导出 Netscape 格式，得 68 条 / 13 域，`auth_token` 与 `ct0` 均在。
- 上传到 `/opt/yt-dlp-bot/cookies.txt`，`chmod 600`，`.env` 写入
  `COOKIES_FILE=/opt/yt-dlp-bot/cookies.txt`，重启服务。
- 带 cookie 探测：`yani 🌸🌷 ... | 369.592 s | 720x1280`，媒体可见。
  格式表含 `http-2176`（720x1280，约 95.9 MiB，带音轨），命中现有 `-f` 的 `best[ext=mp4]` 回退。
- **结论**：不是解析器问题，是登录态问题；`--cookies` 到位后正常。
- **过期处理**：X 端登录失效就重新导出一次 `cookies.txt` 覆盖上传，无需改代码。
- **有效期**（本份实测）：`auth_token` / `ct0` 均到 **2027-02-21**；文件里另有少量
  已于 2026-07-13 过期的 cookie，属于无关键（yt-dlp 会自行丢弃）。
  `cookies.txt` 是静态文件，**不会自动续期**；在 X 上登出任一设备、改密码或触发安全校验
  都会让 `auth_token` 立即作废，早于到期日。公开内容不受影响，只有需登录的内容会重新报
  `Video #1 is unavailable` / `No video could be found`。
