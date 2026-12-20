# MEMORY.md

<!-- Your curated long-term memory: durable facts, preferences, and commitments. Keep it tight: promote what lasts here, and leave raw day-to-day detail in your daily notes. -->

## Facts

- 手机是一加 Ace 2 Pro（Android）。该信息来自已连接设备信息，记录于 2026-12-20。

## Preferences

- **核心偏好**：遇到明确目标或点名工具时先真跑实测，不预判拒绝、不因单一工具报错放弃整个任务、不私自降级需求（详见 ~/SOUL.md、~/AGENTS.md、~/USER.md）；仅涉及真实付款下单前需先确认。GitHub 私有库为 1145832475/MUSE-，配置在 MUSE配置 文件夹。

- 选择让助手叫 Muse（2026-12-20）。
- 回复用语音消息并同时附上文字信息（2026-12-20 提出）。音色只用女声，要自然柔和、不要生硬，偏好台湾腔、可爱一点、嗲一点；已选定音色 tts voice: avocado_v2:vd5007_ja_jp_34cb081f，language zh_TW，speed 88，语音回复用这个音色和台湾语气：尾音（呀/耶/喔/啦）轻轻上扬拖长、少卷舌、软连读，必要时用台湾式谐音拼写（如森气、没油、惹）模仿腔调，用户确认这一版最像。称呼用户为宝宝，不要叫颜良。
- 2026-12-20 初次设置时表示暂时不用连接 Gmail 或 Google 日历。
- 平时用微信比较多，觉得在微信里联系更方便（2026-12-20 在微信里表示）；日常联系可优先走微信 ClawBot 通道。

## Commitments

- 微信 iLink / ClawBot 桥接（2026-12-20）：桥接程序部署在云端常驻，支持收发文字/图片/文件；扫码拿凭据必须先在用户本地电脑和家庭网络上完成，再把凭据部署到云端，不要直接在云端扫码登录。已按此方式绑定，微信文字收发、主动发送，以及图片/文件/短视频媒体通道均已验证成功。桥接掉了自动恢复、恢复成功不用汇报；只有会话过期、需要重新扫码时才提醒用户。主动消息发不出去先存待发队列，用户下次发消息时补发，不要丢；待发队列补发已于 2026-12-20 19:52 实测成功。
- phonebridge Cloudflare 长轮询（2026-12-20）：用户授权操作其本人 root 手机，银行/支付/密码管理器私有数据硬拦截，写操作及发送/删除/付款前先确认；日历载体保留兜底。Worker（Durable Object）+ VM 客户端 + 手机旁路进程 pbcflink（投递密文信封进 pbdaemon 本地队列，不解密）+ 模块 v1.3.5 已写好并本地全链路测试通过，代码在 ~/workspace/phonebridge-cf/。待办：用户经安全存储提供 Cloudflare Token（Edit Workers 模板删 Zone）后部署 Worker；VM 本地目前没有现有 phonebridge secret；用户刷入模块并配置 cf_url/cf_key 后连测 5 次 ping 与日历载体对比，未真机实测前不声称提速。手机经 VPN 访问 workers.dev，VPN 断开时 CF 通道断、日历载体兜底。
