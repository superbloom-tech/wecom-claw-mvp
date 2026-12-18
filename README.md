# 企业微信 × OpenClaw（小龙虾）单实例多租户 MVP 方案展示

在线演示地址：<https://superbloom-tech.github.io/wecom-claw-mvp/>

## 方案核心亮点

1. **只部署 1 只中心“小龙虾”**：通过企业微信智能机器人 WebSocket 长连接（免公网 IP）+ OpenClaw 单实例网关，为全员提供 7×24h 专属数字助理，算力与服务器成本压降 95%+。
2. **四重隔离不串号**：
   - 会话强隔离（`dmScope: per-channel-peer` + 同用户串行队列锁）
   - 记忆物理分目录（`~/.openclaw/workspace-<userid>/` + TTL 内存回收）
   - 普通员工禁用宿主机裸 Shell（代码类任务走 Docker 沙箱）
   - 内部系统通过 MCP 网关透传本人 SSO Token 代办，高危写操作二次确认
3. **主动催办 + 卡片一键办结**：结合 Heartbeat / Cron 与企微交互模板卡片，在流程卡顿时主动推送 AI 决策摘要，点击按钮原地更新状态并回写 OA/ERP。
4. **全员共建私有 SkillHub**：员工通过自然语言教机器人沉淀 `SKILL.md`，经四道自动化安全扫描后上架公司广场，全员一键复用。
