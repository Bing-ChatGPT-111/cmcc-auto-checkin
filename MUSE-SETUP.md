# 中国移动自动签到 — 部署说明

每天北京时间 08:23 由 GitHub Actions 自动运行 `cmcc_sign.py --tasks --games --wed --delay 1800`
（签到 + 领连签奖励 + AI豆任务 + 拓展活动 + 周三充值日，随机延迟半小时内防风控）。

## 还差两步（仓库主人操作）

### 1. 创建定时任务文件
仓库页面 → Add file → Create new file，文件名填 `.github/workflows/cmcc-sign.yml`，
内容粘贴 Muse 在聊天里给的 YAML，Commit。

### 2. 填凭证（secrets）
手机装抓包工具（iPhone: Stream / Proxyman；安卓: HttpCanary），对中国移动 App 开 HTTPS 抓包，
打开 App → 我的 → 签到领流量，找到 `wx.10086.cn/qwhdsso/appTokenLogin` 请求，
复制请求体里的 `token`、`provinceCode`、`cityCode`。

仓库页面 → Settings → Secrets and variables → Actions → New repository secret，建 4 个：
- `CMCC_APP_TOKEN` = 抓到的 token 全文
- `CMCC_PHONE` = 手机号
- `CMCC_PROVINCE_CODE` = provinceCode
- `CMCC_CITY_CODE` = cityCode

凭证只填进 secrets，不要发聊天、不要提交到仓库文件。

### 3. 先手动试跑
仓库 → Actions → CMCC Auto Check-in → Run workflow，勾选 dry_run 先查状态；
没问题再正式跑一次。之后每天自动。

注意：GitHub Actions 每次是全新环境，jwt 缓存不保留，靠 app_token 重新登录；
在 App 里切换账号登录会使 app_token 失效，失效时重新抓一次更新 secret。
