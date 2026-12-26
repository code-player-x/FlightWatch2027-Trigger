# FlightWatch2027-Trigger

公开仓库，仅用于每小时给私有仓库 `code-player-x/FlightWatch2027` 的主工作流发 `workflow_dispatch`：
GitHub 的 `schedule` 定时触发在新建私有仓库上注册延迟很长（2026-12 社区普遍现象），
这个公开仓库的定时任务负责兜底触发（私有仓库内仍保留每小时第 20 分的 `schedule`，恢复后会多重保险、脚本幂等）。

- `trigger.yml`：`cron: "25 * * * *"`（UTC，每小时第 25 分），POST workflow dispatch，需要 Secret `DISPATCH_TOKEN`
- `heartbeat.yml`：`cron: "*/5 * * * *"`，仅打印时间，用于确认公开仓库的 schedule 是否正常触发
