<h1>On-Call 轮值制度：告警分级与响应流程</h1>
<p>很多团队把 On-Call 做成了一张排班表。表填得很整齐，告警一响，群里 @所有人，谁看见谁处理。表面看有人负责，实际没人负责。值班表只是入口。真正的 On-Call 制度要解决三件事：什么告警值得把人叫醒，人被叫醒后按什么路径行动，事情结束后怎样让下一次更安静。Google SRE 把 On-Call 看作服务可靠性的组成部分，不是行政负担；值班工程师需要可操作的告警、清晰的升级路径和可持续的负载。（来源：<a href="https://sre.google/sre-book/being-on-call/">Google SRE《Being On-Call》</a>）</p>
<p>On-Call 的第一条边界是授权。值班人能不能回滚发布，能不能摘流量，能不能重启数据库，能不能跳过变更冻结，能不能直接联系依赖团队。没有这些权限，值班人只能“确认问题存在”，不能“缩短故障时间”。GitLab 的 incident management 手册把响应职责、角色和升级写得非常具体，原因很现实：事故中最大的浪费常常不是排查，而是等人批准。（来源：<a href="https://handbook.gitlab.com/handbook/engineering/infrastructure/incident-management/">GitLab Incident Management Handbook</a>）</p>
<p>告警分级不是给告警贴颜色。分级决定通知方式、响应时限、升级路径、沟通节奏、复盘要求。P0 应该打电话，P1 应该打电话或强提醒，P2 应该进工单，P3 应该进待办。所有告警都发 Slack，等于没有告警。PagerDuty 对 severity 的定义强调业务影响和响应动作，不是技术组件的重要性；A 服务的数据库重要，不代表数据库 CPU 高就要半夜打电话。（来源：<a href="https://support.pagerduty.com/docs/incidents">PagerDuty Incident Severity Levels</a>）</p>
<h2>轮值制度先解决“人”的问题</h2>
<p>轮值周期不要太长。一周一换比较常见。一个人连续值两周，第一周靠警惕，第二周靠疲劳。主值班负责第一响应，备值班负责第二升级。主值班 5 分钟不 ack，自动转给备值班；备值班 10 分钟不 ack，转给团队负责人。升级不是不信任，是防止单点。PagerDuty 的 escalation policy 就是把这个时间逻辑固化下来，减少“我以为他看到了”的灰色地带。（来源：<a href="https://support.pagerduty.com/docs/escalation-policies">PagerDuty Escalation Policies</a>）</p>
<p>新人不要直接独立做 primary。先 shadow 两个轮次，再 reverse shadow 一个轮次。shadow 期间新人看告警、查仪表盘、写时间线，不直接操作生产。reverse shadow 期间新人操作，老值班在旁边兜底。培训内容要具体：服务拓扑、核心链路、数据库主从、缓存击穿、消息堆积、发布回滚、限流开关、证书续期、依赖方联系人。只讲架构图不够，要带人走一遍真实告警。Google SRE 提到 On-Call 培训应包括系统知识、故障处理流程和沟通方式，缺一块都会把压力推给个人。（来源：<a href="https://sre.google/sre-book/being-on-call/">Google SRE《Being On-Call》</a>）</p>
<p>跨时区团队更适合 follow-the-sun。亚洲、欧洲、美洲接力，每班 8 小时或 12 小时。交接必须有书面记录：进行中的事故、临时降级、变更冻结、容量风险、未关闭告警、最近发布、正在观察的指标。口头交接容易漏，聊天记录容易沉。用一张交接模板贴在值班频道置顶，比“有问题找我”可靠。GitLab 的 handbook 强调 incident 交接要保留上下文，避免下一班从零开始。（来源：<a href="https://handbook.gitlab.com/handbook/engineering/infrastructure/incident-management/">GitLab Incident Management Handbook</a>）</p>
<p>值班负载要量化。每个班次收到多少 page，多少是 actionable，多少是误报，多少在非工作时间。一个班次超过 2 个 critical page，团队就该做告警治理。连续一个月每周半夜被叫醒三次，人员会开始静音告警，这是系统性风险。Google SRE 明确讨论过 On-Call 负载上限，超过上限不是“大家辛苦一下”，是可靠性债务。（来源：<a href="https://sre.google/sre-book/being-on-call/">Google SRE《Being On-Call》</a>）</p>
<p><br>https://iz.ijxzvm.cn/
<br>https://iz.axznbh.cn/
<br>https://iz.xzruck.cn/
<br>https://iz.oxzdpn.cn/
<br>https://iz.iisxzf.cn/
<br>https://mp.ijxzvm.cn/
<br>https://mp.axznbh.cn/
<br>https://mp.xzruck.cn/
<br>https://mp.oxzdpn.cn/
<br>https://mp.iisxzf.cn/
<br>https://qf.ijxzvm.cn/
<br>https://qf.axznbh.cn/
<br>https://qf.xzruck.cn/
<br>https://qf.oxzdpn.cn/
<br>https://qf.iisxzf.cn/
<br>https://uv.ijxzvm.cn/
<br>https://uv.axznbh.cn/
<br>https://uv.xzruck.cn/
<br>https://uv.oxzdpn.cn/
<br>https://uv.iisxzf.cn/
<br>https://yl.ijxzvm.cn/
<br>https://yl.axznbh.cn/
<br>https://yl.xzruck.cn/
<br>https://yl.oxzdpn.cn/
<br>https://yl.iisxzf.cn/
<br>https://cb.ijxzvm.cn/
<br>https://cb.axznbh.cn/
<br>https://cb.xzruck.cn/
<br>https://cb.oxzdpn.cn/
<br>https://cb.iisxzf.cn/
<br>https://gs.ijxzvm.cn/
<br>https://gs.axznbh.cn/
<br>https://gs.xzruck.cn/
<br>https://gs.oxzdpn.cn/
<br>https://gs.iisxzf.cn/
<br>https://ki.ijxzvm.cn/
<br>https://ki.axznbh.cn/
<br>https://ki.xzruck.cn/
<br>https://ki.oxzdpn.cn/
<br>https://ki.iisxzf.cn/
<br>https://oy.ijxzvm.cn/
<br>https://oy.axznbh.cn/
<br>https://oy.xzruck.cn/
<br>https://oy.oxzdpn.cn/
<br>https://oy.iisxzf.cn/
<br>https://so.ijxzvm.cn/
<br>https://so.axznbh.cn/
<br>https://so.xzruck.cn/
<br>https://so.oxzdpn.cn/
<br>https://so.iisxzf.cn/
<br>https://we.ijxzvm.cn/
<br>https://we.axznbh.cn/
<br>https://we.xzruck.cn/
<br>https://we.oxzdpn.cn/
<br>https://we.iisxzf.cn/
<br>https://au.ijxzvm.cn/
<br>https://au.axznbh.cn/
<br>https://au.xzruck.cn/
<br>https://au.oxzdpn.cn/
<br>https://au.iisxzf.cn/
<br>https://ek.ijxzvm.cn/
<br>https://ek.axznbh.cn/
<br>https://ek.xzruck.cn/
<br>https://ek.oxzdpn.cn/
<br>https://ek.iisxzf.cn/
<br>https://ia.ijxzvm.cn/
<br>https://ia.axznbh.cn/
<br>https://ia.xzruck.cn/
<br>https://ia.oxzdpn.cn/
<br>https://ia.iisxzf.cn/
<br>https://mq.ijxzvm.cn/
<br>https://mq.axznbh.cn/
<br>https://mq.xzruck.cn/
<br>https://mq.oxzdpn.cn/
<br>https://mq.iisxzf.cn/
<br>https://qg.ijxzvm.cn/
<br>https://qg.axznbh.cn/
<br>https://qg.xzruck.cn/
<br>https://qg.oxzdpn.cn/
<br>https://qg.iisxzf.cn/
<br>https://uw.ijxzvm.cn/
<br>https://uw.axznbh.cn/
<br>https://uw.xzruck.cn/
<br>https://uw.oxzdpn.cn/
<br>https://uw.iisxzf.cn/
<br>https://sw.ijxzvm.cn/
<br>https://sw.axznbh.cn/
<br>https://sw.xzruck.cn/
<br>https://sw.oxzdpn.cn/
<br>https://sw.iisxzf.cn/
<br>https://wm.ijxzvm.cn/
<br>https://wm.axznbh.cn/
<br>https://wm.xzruck.cn/
<br>https://wm.oxzdpn.cn/
<br>https://wm.iisxzf.cn/
<br>https://ac.ijxzvm.cn/
<br>https://ac.axznbh.cn/
<br>https://ac.xzruck.cn/
<br>https://ac.oxzdpn.cn/
<br>https://ac.iisxzf.cn/
<br>https://cq.ijxzvm.cn/
<br>https://cq.axznbh.cn/
<br>https://cq.xzruck.cn/
<br>https://cq.oxzdpn.cn/
<br>https://cq.iisxzf.cn/
<br>https://gh.ijxzvm.cn/
<br>https://gh.axznbh.cn/
<br>https://gh.xzruck.cn/
<br>https://gh.oxzdpn.cn/
<br>https://gh.iisxzf.cn/
<br>https://kx.ijxzvm.cn/
<br>https://kx.axznbh.cn/
<br>https://kx.xzruck.cn/
<br>https://kx.oxzdpn.cn/
<br>https://kx.iisxzf.cn/
<br>https://on.ijxzvm.cn/
<br>https://on.axznbh.cn/
<br>https://on.xzruck.cn/
<br>https://on.oxzdpn.cn/
<br>https://on.iisxzf.cn/
<br>https://rd.ijxzvm.cn/
<br>https://rd.axznbh.cn/
<br>https://rd.xzruck.cn/
<br>https://rd.oxzdpn.cn/
<br>https://rd.iisxzf.cn/
<br>https://vt.ijxzvm.cn/
<br>https://vt.axznbh.cn/
<br>https://vt.xzruck.cn/
<br>https://vt.oxzdpn.cn/
<br>https://vt.iisxzf.cn/
<br>https://zj.ijxzvm.cn/
<br>https://zj.axznbh.cn/
<br>https://zj.xzruck.cn/
<br>https://zj.oxzdpn.cn/
<br>https://zj.iisxzf.cn/
<br>https://dz.ijxzvm.cn/
<br>https://dz.axznbh.cn/
<br>https://dz.xzruck.cn/
<br>https://dz.oxzdpn.cn/
<br>https://dz.iisxzf.cn/
<br>https://hp.ijxzvm.cn/
<br>https://hp.axznbh.cn/
<br>https://hp.xzruck.cn/
<br>https://hp.oxzdpn.cn/
<br>https://hp.iisxzf.cn/
<br>https://lf.ijxzvm.cn/
<br>https://lf.axznbh.cn/
<br>https://lf.xzruck.cn/
<br>https://lf.oxzdpn.cn/
<br>https://lf.iisxzf.cn/
<br>https://pv.ijxzvm.cn/
<br>https://pv.axznbh.cn/
<br>https://pv.xzruck.cn/
<br>https://pv.oxzdpn.cn/
<br>https://pv.iisxzf.cn/
<br>https://tl.ijxzvm.cn/
<br>https://tl.axznbh.cn/
<br>https://tl.xzruck.cn/
<br>https://tl.oxzdpn.cn/
<br>https://tl.iisxzf.cn/
<br>https://xb.ijxzvm.cn/
<br>https://xb.axznbh.cn/
<br>https://xb.xzruck.cn/
<br>https://xb.oxzdpn.cn/
<br>https://xb.iisxzf.cn/
<br>https://br.ijxzvm.cn/
<br>https://br.axznbh.cn/
<br>https://br.xzruck.cn/
<br>https://br.oxzdpn.cn/
<br>https://br.iisxzf.cn/
<br>https://fh.ijxzvm.cn/
<br>https://fh.axznbh.cn/
<br>https://fh.xzruck.cn/
<br>https://fh.oxzdpn.cn/
<br>https://fh.iisxzf.cn/
<br>https://jx.ijxzvm.cn/
<br>https://jx.axznbh.cn/
<br>https://jx.xzruck.cn/
<br>https://jx.oxzdpn.cn/
<br>https://jx.iisxzf.cn/
<br>https://nn.ijxzvm.cn/
<br>https://nn.axznbh.cn/
<br>https://nn.xzruck.cn/
<br>https://nn.oxzdpn.cn/
<br>https://nn.iisxzf.cn/
<br>https://ta.ijxzvm.cn/
<br>https://ta.axznbh.cn/
<br>https://ta.xzruck.cn/
<br>https://ta.oxzdpn.cn/
<br>https://ta.iisxzf.cn/
<br>https://bg.ijxzvm.cn/
<br>https://bg.axznbh.cn/
<br>https://bg.xzruck.cn/
<br>https://bg.oxzdpn.cn/
<br>https://bg.iisxzf.cn/
<br>https://fw.ijxzvm.cn/
<br>https://fw.axznbh.cn/
<br>https://fw.xzruck.cn/
<br>https://fw.oxzdpn.cn/
<br>https://fw.iisxzf.cn/补偿制度要写清楚。值班津贴、调休、误餐、交通、节假日倍率，不同公司不同，但规则必须透明。更关键的是“值班后恢复时间”：半夜处理 P0 后第二天是否强制调休，是否允许延迟到岗。没有恢复机制，值班会变成消耗战。制度不是福利装饰，它决定告警响起时人是否愿意接。</p>
<h2>告警分级：用用户影响说话</h2>
<p>告警分级的第一维度是用户影响。核心交易不可用、登录失败、支付成功率跌到阈值以下、数据丢失、安全泄露，这些是 P0。部分用户受影响、核心功能降级但有 workaround、错误预算快速燃烧，这些是 P1。非核心功能异常、慢查询增多、容量接近阈值，这些是 P2 或 P3。技术指标本身不决定 severity，用户看到的失败才决定 severity。Google SRE 的监控章节反复强调：告警应该基于症状，不是基于原因；CPU 高不一定影响用户，错误率高一定影响用户。（来源：<a href="https://sre.google/sre-book/monitoring-distributed-systems/">Google SRE《Monitoring Distributed Systems》</a>）</p>
<p>P0 的定义要窄。P0 是“现在必须有人放下手里的事，立即处理，否则业务持续受损”。例子：支付成功率从 99.9% 跌到 90%，持续 5 分钟；核心 API 5xx 超过 20%；数据库主库不可写；用户数据泄露；全站登录不可用。P0 的响应时限建议：5 分钟内 ack，15 分钟内指定 Incident Commander，15 分钟内发出第一条对外状态更新，30 分钟内给出缓解动作或升级到高管。P0 不是“我觉得很重要”，P0 是“用户已经大面积失败”。</p>
<p>P1 是“核心功能降级，业务还能转，但错误预算在快速消耗”。例子：某个地区支付成功率下降 2%；图片服务超时导致商品详情页变慢；搜索相关性异常但搜索可用；消息队列积压导致通知延迟 15 分钟。P1 建议 15 分钟内 ack，30 分钟内开始缓解，1 小时内给出下一次更新时间。P1 不一定拉高管，但要有明确 owner。Atlassian 的 severity 指南把严重级别和沟通频率绑定，减少事故中“多久更新一次”的争论。（来源：<a href="https://www.atlassian.com/incident-management/kpis/severity-levels">Atlassian Incident Severity Levels</a>）</p>
<p>P2 是“非核心功能异常，有 workaround，或者影响范围小”。例子：报表导出失败；某个后台管理页面 500；非核心区域 CDN 命中率下降；单个租户的 webhook 重试失败。P2 进工单，工作时间处理。P3 是趋势和容量：磁盘 7 天内到 85%；证书 14 天内到期；依赖库有安全通告但没有在野利用。P4 是建议和优化。P2 以下不应该打电话。电话是稀缺资源，滥用一次，下一次真 P0 的信任就少一分。</p>
<p>Severity inflation 很常见。团队怕漏事，把所有告警标成 critical。结果值班人每天被叫醒，开始麻木。治理方法：每季度 review 一次告警量 Top 20，逐个问三个问题——这条告警对应什么用户影响？收到后值班人具体做什么？不做会怎样？答不上来就降级、合并、删除。PagerDuty 的告警治理资料里有一个朴素观点：可操作的告警才值得通知，不可操作的告警是噪音。（来源：<a href="https://response.pagerduty.com/">PagerDuty Incident Response</a>）</p>
<p>告警和工单要分开。告警是“现在需要人行动”，工单是“需要有人安排时间处理”。自动恢复的、无用户影响的、可以等到工作日的，全部进工单。P0/P1 走告警，P2/P3 走工单，P4 进 backlog。这个分流做不好，告警系统会变成第二个任务列表，最后没人看。Prometheus 的 alerting rules 文档也强调 alert 应该表达“当前有异常需要关注”，不是所有指标的阈值快照。（来源：<a href="https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/">Prometheus Alerting Rules</a>）</p>
<p>SLO burn rate 是更现代的分级依据。99.9% 的可用性 SLO，错误预算每月约 43 分钟。5 分钟窗口燃烧率 14.4 倍，1 小时窗口 6 倍，适合 page；6 小时窗口 1 倍，适合工单。多窗口多燃烧率能同时降低误报和漏报。Google SRE Workbook 的《Alerting on SLOs》给了具体公式和窗口组合，适合直接抄作业再按业务调整。（来源：<a href="https://sre.google/workbook/alerting-on-slos/">Google SRE Workbook《Alerting on SLOs》</a>）</p>
<p>告警内容必须自解释。一条 critical 告警至少包含：发生了什么、影响谁、影响范围、从什么时候开始、相关仪表盘、runbook、owner、静默入口、最近变更。没有 runbook 的 critical 告警不允许上线。没有 dashboard 的告警等于让值班人盲猜。Prometheus 的 annotations 支持 summary、description、runbook_url 等字段，别只写 <code>value &gt; threshold</code>。（来源：<a href="https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/">Prometheus Alerting Rules</a>）</p>
<h2>响应流程：先止血，再找根因</h2>
<p>响应流程可以压缩成七步：发现、确认、分诊、缓解、沟通、恢复、复盘。每一步都要有时限和责任人。MTTA 衡量确认速度，MTTR 衡量恢复速度。MTTA 长，说明通知链路有问题；MTTR 长，说明诊断、权限、回滚或依赖协调有问题。PagerDuty 的 incident response 文档把响应阶段和角色拆得很细，小团队不用全抄，但时间盒和角色要保留。（来源：<a href="https://response.pagerduty.com/">PagerDuty Incident Response</a>）</p>
<p>Acknowledge 不等于解决。Ack 只表示“我收到了，我开始处理”。很多团队把 ack 当关闭，告警停了，问题还在。正确做法：ack 后 5 分钟内发一条简短状态——“已确认，正在看支付成功率，当前怀疑最近发布，下一步检查回滚”。这条消息让其他人知道有人在驾驶，避免重复排查。PagerDuty 的 escalation policy 支持未确认自动升级，减少“看见了但没空”的沉默失败。（来源：<a href="https://support.pagerduty.com/docs/escalation-policies">PagerDuty Escalation Policies</a>）</p>
<p>分诊要快速定 severity。先看用户影响，再看范围，再看持续时间，再看是否数据丢失或安全事件。定级后指定 Incident Commander。IC 不一定技术最强，IC 负责协调、决策、沟通、守时间盒。技术负责人做 Ops lead，专注排查和操作。小团队 IC 和 Ops lead 可以同一人，P0 最好不要。Atlassian 的 incident management 指南强调角色清晰能减少事故中的重复劳动和决策瘫痪。（来源：<a href="https://www.atlassian.com/incident-management">Atlassian Incident Management</a>）</p>
<p>缓解优先于根因。能回滚就回滚，能切流就切流，能降级就降级，能限流就限流，能关功能就关功能。根因可以事后查，用户不能等。Google SRE 的《Managing Incidents》里有一句话很实用：事故中要做的是恢复服务，不是证明谁对。值班人最容易掉进的坑是“再查五分钟”，五分钟变成五十分钟，用户还在失败。（来源：<a href="https://sre.google/sre-book/managing-incidents/">Google SRE《Managing Incidents》</a>）</p>
<p>沟通要有固定节奏。P0 每 15 到 30 分钟更新一次，P1 每 60 分钟更新一次。模板四行：当前状态、用户影响、正在做什么、下次更新时间。不要写“正在排查”这种没有信息量的话。状态更新发给谁要提前定：内部事故频道、客户支持、状态页、高管。不同受众不同颗粒度，技术细节留在内部，客户影响放状态页。Atlassian 建议把沟通节奏写进 incident process，避免事故中临时决定。（来源：<a href="https://www.atlassian.com/incident-management">Atlassian Incident Management</a>）</p>
<p>升级要同时用时间驱动和条件驱动。时间驱动：5 分钟未 ack 升备值班，15 分钟未缓解升经理，30 分钟 P0 未缓解升高管。条件驱动：需要数据库 DBA、需要网络团队、需要安全团队、需要法务、需要云厂商支持。升级不是承认失败，升级是调用更多资源。PagerDuty 的 escalation policy 支持多级升级和并行通知，关键是把“找谁”提前写死。（来源：<a href="https://support.pagerduty.com/docs/escalation-policies">PagerDuty Escalation Policies</a>）</p>
<p>事故角色按需启用。IC 管全局，Ops lead 管技术操作，Comms lead 管对内对外沟通，Scribe 记时间线，Liaison 对接依赖团队和客户支持。小团队可以合并，但 P0 至少要有 IC 和 Comms。没有 Scribe，复盘时全靠记忆，时间线一定失真。没有 Comms，IC 会被群聊撕碎，没人做决策。PagerDuty 的 incident response 角色文档可以直接当模板。（来源：<a href="https://response.pagerduty.com/">PagerDuty Incident Response</a>）</p>
<p>恢复不是告警消失。缓解后要观察 30 到 60 分钟，确认 SLI 稳定，错误预算不再燃烧，队列消化，延迟回落。保留现场：日志、指标截图、发布记录、变更单、聊天记录。关闭告警前确认没有关联告警还在响。GitLab 的 incident 流程要求记录时间线和后续动作，目的是让复盘有证据，不是写作文。（来源：<a href="https://handbook.gitlab.com/handbook/engineering/infrastructure/incident-management/">GitLab Incident Management Handbook</a>）</p>
<p>复盘要 blameless，但 action item 要有牙。24 到 48 小时出草稿，5 个工作日内 review。每个行动项有 owner、截止时间、优先级、验证方式。告警治理类行动项要进迭代，不能只写“加强监控”。Google SRE 的 postmortem culture 强调对事不对人，同时要求行动项可追踪，否则复盘会变成故事会。（来源：<a href="https://sre.google/sre-book/postmortem-culture/">Google SRE《Postmortem Culture》</a>）</p>
<h2>工具链与自动化</h2>
<p>最基础的链路是 Prometheus + Alertmanager + PagerDuty/Opsgenie/Grafana OnCall。Prometheus 负责规则计算，Alertmanager 负责去重、分组、抑制、路由，值班工具负责排班、通知、升级、确认。Slack 可以做人机交互，不要做唯一告警通道。手机推送会延迟，桌面通知会静音，电话和短信才是 P0 的兜底。Alertmanager 的 route 配置支持按 severity、team、service 路由到不同 receiver，这是分级落地的关键。（来源：<a href="https://prometheus.io/docs/alerting/latest/configuration/">Alertmanager Configuration</a>）</p>
<p>分组和抑制能救命。同一集群同一服务的 50 条告警应该合并成一条通知。critical 告警应该抑制同服务的 warning 告警。维护窗口要 silence，但 silence 要审批、要有到期时间、要发通知。没有抑制规则，告警风暴会把值班人埋掉。Alertmanager 的 <code>group_by</code>、<code>group_wait</code>、<code>group_interval</code>、<code>repeat_interval</code> 和 <code>inhibit_rules</code> 就是为这类场景设计的。（来源：<a href="https://prometheus.io/docs/alerting/latest/configuration/">Alertmanager Configuration</a>）</p>
<p>自动诊断能显著降 MTTR。告警触发时自动附上最近 30 分钟错误日志、相关 dashboard、最近 10 次发布、依赖服务健康状态、runbook 链接。更进一步的 runbook 可以半自动执行：检查副本延迟、检查证书、检查 DNS、检查队列积压。自动化不是替代人，是把人从重复点击里捞出来。AWS 的 Operational Excellence 指南把 runbook 和自动化当作运维成熟度的一部分，思路通用。（来源：<a href="https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html">AWS Well-Architected Operational Excellence</a>）</p>
<p>值班工具要定期测试。电话能不能打通，短信有没有被拦截，推送有没有被系统省电策略杀掉，升级策略有没有指向离职员工，节假日 override 有没有人负责。每季度做一次“告警演练”：发一条测试 P0，看多久 ack，多久升级，多久有人进频道。没演练过的 On-Call 流程，真事故时一定露馅。</p>
<p>指标看板要固定。MTTA、MTTR、每班 page 数、误报率、actionable 比例、有 runbook 的告警比例、P0/P1 数量、SLO 达标率、告警到事故转化率。数据不用多，关键要能驱动行动。连续两周 page 数上升，先查新发布；误报率超过 30%，先治理规则；MTTA 超过 10 分钟，先查通知链路。Google SRE 的监控原则同样适用于 On-Call 治理：监控要能回答“系统现在健康吗”，不是堆仪表盘。（来源：<a href="https://sre.google/sre-book/monitoring-distributed-systems/">Google SRE《Monitoring Distributed Systems》</a>）</p>
<h2>代码示例：一套最小可落地的分级路由</h2>
<p>下面给一套最小示例。Prometheus 规则负责产生带 severity、team、runbook 的告警；Alertmanager 负责按 severity 路由和抑制；Python 脚本负责在 CI 里校验告警标签，防止 critical 告警缺 runbook。</p>
<pre><code class="language-yaml"># prometheus-rules.yaml
groups:
  - name: api-slo-alerts
    rules:
      - alert: APIHighErrorBudgetBurn
        expr: |
          (
            sum(rate(http_requests_total{job=&quot;api&quot;,status=~&quot;5..&quot;}[5m]))
            /
            sum(rate(http_requests_total{job=&quot;api&quot;}[5m]))
          ) &gt; (14.4 * 0.001)
          and
          (
            sum(rate(http_requests_total{job=&quot;api&quot;,status=~&quot;5..&quot;}[1h]))
            /
            sum(rate(http_requests_total{job=&quot;api&quot;}[1h]))
          ) &gt; (6 * 0.001)
        for: 2m
        labels:
          severity: critical
          team: payments
          service: api
          slo: api-availability
        annotations:
          summary: &quot;API error budget burn is high&quot;
          description: &quot;5m error ratio is {{ $value | humanizePercentage }}. Check dashboard and recent deploys.&quot;
          runbook_url: &quot;https://runbooks.example.com/api/error-budget&quot;
          dashboard_url: &quot;https://grafana.example.com/d/api-slo&quot;

      - alert: APILatencyWarning
        expr: |
          histogram_quantile(
            0.99,
            sum(rate(http_request_duration_seconds_bucket{job=&quot;api&quot;}[5m])) by (le)
          ) &gt; 0.8
        for: 10m
        labels:
          severity: warning
          team: payments
          service: api
        annotations:
          summary: &quot;API p99 latency above 800ms&quot;
          description: &quot;p99 latency is {{ $value }}s for 10m.&quot;
          runbook_url: &quot;https://runbooks.example.com/api/latency&quot;
          dashboard_url: &quot;https://grafana.example.com/d/api-latency&quot;
</code></pre>
<pre><code class="language-yaml"># alertmanager.yml
route:
  receiver: ticket
  group_by: [alertname, cluster, service]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers:
        - severity=&quot;critical&quot;
      receiver: pager
      continue: true
    - matchers:
        - severity=&quot;warning&quot;
      receiver: ticket
    - matchers:
        - alertname=&quot;Watchdog&quot;
      receiver: blackhole

inhibit_rules:
  - source_matchers:
      - severity=&quot;critical&quot;
    target_matchers:
      - severity=&quot;warning&quot;
    equal: [alertname, service, cluster]

receivers:
  - name: pager
    pagerduty_configs:
      - routing_key: &quot;YOUR_PAGERDUTY_ROUTING_KEY&quot;
        severity: critical

  - name: ticket
    webhook_configs:
      - url: &quot;https://tickets.example.com/api/alerts&quot;
        send_resolved: true

  - name: blackhole
</code></pre>
<pre><code class="language-python"># severity_policy.py
# CI 中校验告警规则：critical 必须有 runbook_url 和 dashboard_url。
import re
import sys
from pathlib import Path

REQUIRED_CRITICAL_ANNOTATIONS = {&quot;runbook_url&quot;, &quot;dashboard_url&quot;}
REQUIRED_LABELS = {&quot;severity&quot;, &quot;team&quot;, &quot;service&quot;}

def parse_alert_blocks(text: str):
    blocks = []
    current = []
    in_alert = False
    for line in text.splitlines():
        if re.match(r&quot;\s*-\s+alert:&quot;, line):
            if current:
                blocks.append(&quot;\n&quot;.join(current))
            current = [line]
            in_alert = True
        elif in_alert:
            current.append(line)
    if current:
        blocks.append(&quot;\n&quot;.join(current))
    return blocks

def validate_block(block: str) -&gt; list[str]:
    errors = []
    for label in REQUIRED_LABELS:
        if not re.search(rf&quot;^\s+{label}:\s*\S+&quot;, block, re.M):
            errors.append(f&quot;missing label: {label}&quot;)

    severity_match = re.search(r&quot;^\s+severity:\s*(\S+)&quot;, block, re.M)
    severity = severity_match.group(1) if severity_match else &quot;&quot;
    if severity == &quot;critical&quot;:
        for annotation in REQUIRED_CRITICAL_ANNOTATIONS:
            if not re.search(rf&quot;^\s+{annotation}:\s*\S+&quot;, block, re.M):
                errors.append(f&quot;critical alert missing annotation: {annotation}&quot;)
    return errors

def main(path: str) -&gt; int:
    text = Path(path).read_text(encoding=&quot;utf-8&quot;)
    blocks = parse_alert_blocks(text)
    failed = False
    for block in blocks:
        errors = validate_block(block)
        if errors:
            failed = True
            alert_name = re.search(r&quot;alert:\s*(\S+)&quot;, block).group(1)
            print(f&quot;[FAIL] {alert_name}&quot;)
            for error in errors:
                print(f&quot;  - {error}&quot;)
    if failed:
        return 1
    print(f&quot;[OK] validated {len(blocks)} alert rules&quot;)
    return 0

if __name__ == &quot;__main__&quot;:
    sys.exit(main(sys.argv[1]))
</code></pre>
<p>这套示例的重点不在配置本身，在约束。critical 必须带 runbook、dashboard、team、service；Alertmanager 按 severity 分流；critical 抑制同服务 warning；CI 校验防止有人上线一条“裸告警”。Prometheus 的规则语法和 Alertmanager 的路由语法都以官方文档为准，生产环境还要考虑高可用、静默审批、通知模板和密钥管理。（来源：<a href="https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/">Prometheus Alerting Rules</a>；<a href="https://prometheus.io/docs/alerting/latest/configuration/">Alertmanager Configuration</a>）</p>
<h2>常见坑</h2>
<p>第一个坑是“按原因告警”。CPU 90%、内存 85%、磁盘 80% 全部 page。用户没感觉，值班人先崩溃。原因指标适合做诊断和容量工单，症状指标才适合做 page。错误率、延迟、饱和度、可用性、业务成功率，这些和用户影响更近。（来源：<a href="https://sre.google/sre-book/monitoring-distributed-systems/">Google SRE《Monitoring Distributed Systems》</a>）</p>
<p>第二个坑是“runbook 是摆设”。链接点开是 2021 年的截图，命令里的服务名已经改了，回滚步骤缺了数据库迁移。runbook 要版本化、要演练、要过期提醒。每季度抽 5 条 critical 告警，按 runbook 走一遍，走不通就改。没演练的 runbook 只是心理安慰。</p>
<p>第三个坑是“值班没权限”。值班人能看日志，不能回滚；能看数据库，不能切主；能看流量，不能摘节点。事故中每件事都要找经理审批，MTTR 必然长。预授权 break-glass 机制要有：谁在什么条件下可以执行什么操作，事后如何审计。权限不是信任问题，是流程问题。</p>
<p>第四个坑是“告警风暴”。一个机房网络抖动，300 条告警同时响。没有分组、没有抑制、没有去重，值班人只能关通知。Alertmanager 的 group 和 inhibit 是基础设施，不是高级功能。维护窗口 silence 也要有，但必须到期自动失效，避免“永久静默”。</p>
<p>第五个坑是“只修告警，不修系统”。同一类告警每周响三次，团队把阈值调高，世界安静了，问题还在。反复 page 的根因通常是架构单点、容量不足、发布流程缺失、依赖没有隔离。告警治理要和架构治理一起做，否则只是把疼痛藏起来。</p>
<p>第六个坑是“P0 通胀”。市场活动、老板关注、客户投诉都标 P0。真正的 P0 反而没人信。Severity 要有评审机制，P0 事后必须复盘定级是否合理。定高了要降，定低了要改，不能拍脑袋。</p>
<p>第七个坑是“没有交接”。上一班处理到一半，下一班不知道临时改了什么配置，不知道哪个开关被关了，不知道客户支持已经发了什么公告。交接模板不复杂，关键是强制写、强制读、强制确认。跨时区团队尤其需要。</p>
<p>第八个坑是“复盘变批斗”。一出事就问“谁改的”“谁没看到”。结果大家开始隐藏信息，时间线失真，行动项没人认领。Blameless 不是不追责，是把注意力放在系统改进上。人都会犯错，系统要能接住错误。（来源：<a href="https://sre.google/sre-book/postmortem-culture/">Google SRE《Postmortem Culture》</a>）</p>
<h2>落地路线</h2>
<p>30 天先做最小闭环。第一周定义 P0 到 P3，写清通知方式和响应时限。第二周梳理现有告警 Top 20，补 runbook、dashboard、owner，删掉不可操作的。第三周配置 escalation policy、主备值班、交接模板。第四周做一次告警演练，记录 MTTA、MTTR、误报率。不要一上来搞全自动，先把“有人接、有人管、有人升级”跑通。</p>
<p>90 天做治理。把核心服务接 SLO，用 burn rate 替代部分阈值告警。建立告警评审会，每两周过一遍新增和变更。把高频告警的根因排进架构迭代。自动化常见诊断，减少值班人重复点击。培训新人 shadow，建立 IC 轮训。指标看板上墙，用数据说话。</p>
<p>On-Call 制度不是 HR 表格，也不是运维组内部规范。它连接告警设计、服务架构、发布流程、权限体系、沟通机制和复盘文化。告警分级是产品决策：什么影响值得叫醒人。响应流程是组织能力：人被叫醒后能不能快速止血。轮值制度是可持续性：值班人能不能长期保持判断力。三件事都做好，On-Call 才是可靠性工程的一部分；只做排班表，On-Call 就是轮流背锅。</p>