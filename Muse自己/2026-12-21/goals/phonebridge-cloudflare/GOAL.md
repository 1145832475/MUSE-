# phonebridge Cloudflare 长轮询通道

Goal ID: goal_a2ba2f1739bb
Goal slug: phonebridge-cloudflare

## Description
为 root 手机的 phonebridge 新增 Cloudflare Worker 长轮询通道，目标是把命令往返延迟从日历载体约 4.6 秒降到约 1 秒，现有日历载体保留兜底。Worker 只转发加密信封、不解密；部署后还需刷入模块、配置通道并做真机往返测试。
