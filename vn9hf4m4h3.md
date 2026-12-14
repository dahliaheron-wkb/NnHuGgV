<h1>监控告警设计：把 SLI、SLO 和错误预算落到班次里</h1>
<p>我见过太多告警群。CPU 到 80% 弹一条，磁盘增长弹一条，5xx 超过 10 条弹一条，某个依赖 P99 抖一下又弹一条。值班的人一晚上被叫醒四次，第二天复盘却说不清用户到底受了多大影响。监控很热闹，告警很勤奋，系统可靠性并没有变好。</p>
<p>这篇文章不谈“监控大屏有多漂亮”。我们谈一件更硬的事：用 SLI、SLO 和错误预算，把告警从“指标抽风”拉回到“用户受影响”。这套东西不是 Google 的专利，也不是大厂才配用。一个支付回调接口、一个库存查询服务、一个登录页，都可以用同样思路把告警做干净。</p>
<p>先说我的立场：告警不是监控的全部。告警只该处理那些需要人立刻行动的事。资源指标、日志关键字、依赖延迟，大多数时候应该进仪表盘、进诊断面板、进工单，而不是半夜打电话。真正值得 page 的，是用户正在受苦，而且错误预算在快速燃烧。</p>
<h2>告警多不等于监控好</h2>
<p>很多团队把“监控覆盖度”理解成“每个指标都有告警”。这很危险。告警一多，人就会麻木。麻木之后，真正的故障会被当成噪声。更糟的是，工程师开始给告警加静默、加抑制、加“先观察一下”的规则，最后没人相信告警。</p>
<p>告警质量有三个朴素标准：可行动、稀有、准确。收到告警的人知道下一步做什么；同类告警不会一天来几十次；告警响的时候，用户大概率真的有问题。Google SRE Workbook 在讨论 SLO 告警时，核心也是这个方向：用用户可见的症状来报警，减少原因型指标带来的噪声。参考：<a href="https://sre.google/workbook/alerting-on-slos/">Google SRE Workbook：Alerting on SLOs</a>。</p>
<p>资源指标不是没用。CPU 高、连接池满、GC 时间长，都是诊断故障的好线索。它们适合放在故障排查面板里，适合做容量趋势，适合做工单。把它们直接做成 page 告警，等于把“可能的原因”当成“确定的用户影响”。这不划算。</p>
<h2>三个词先分清：SLI 测量、SLO 承诺、错误预算留余地</h2>
<p><br>https://rm.ijxzvm.cn/
<br>https://rm.axznbh.cn/
<br>https://rm.xzruck.cn/
<br>https://rm.oxzdpn.cn/
<br>https://rm.iisxzf.cn/
<br>https://vc.ijxzvm.cn/
<br>https://vc.axznbh.cn/
<br>https://vc.xzruck.cn/
<br>https://vc.oxzdpn.cn/
<br>https://vc.iisxzf.cn/
<br>https://zs.ijxzvm.cn/
<br>https://zs.axznbh.cn/
<br>https://zs.xzruck.cn/
<br>https://zs.oxzdpn.cn/
<br>https://zs.iisxzf.cn/
<br>https://di.ijxzvm.cn/
<br>https://di.axznbh.cn/
<br>https://di.xzruck.cn/
<br>https://di.oxzdpn.cn/
<br>https://di.iisxzf.cn/
<br>https://hy.ijxzvm.cn/
<br>https://hy.axznbh.cn/
<br>https://hy.xzruck.cn/
<br>https://hy.oxzdpn.cn/
<br>https://hy.iisxzf.cn/
<br>https://lo.ijxzvm.cn/
<br>https://lo.axznbh.cn/
<br>https://lo.xzruck.cn/
<br>https://lo.oxzdpn.cn/
<br>https://lo.iisxzf.cn/
<br>https://pe.ijxzvm.cn/
<br>https://pe.axznbh.cn/
<br>https://pe.xzruck.cn/
<br>https://pe.oxzdpn.cn/
<br>https://pe.iisxzf.cn/
<br>https://tu.ijxzvm.cn/
<br>https://tu.axznbh.cn/
<br>https://tu.xzruck.cn/
<br>https://tu.oxzdpn.cn/
<br>https://tu.iisxzf.cn/
<br>https://xk.ijxzvm.cn/
<br>https://xk.axznbh.cn/
<br>https://xk.xzruck.cn/
<br>https://xk.oxzdpn.cn/
<br>https://xk.iisxzf.cn/
<br>https://ba.ijxzvm.cn/
<br>https://ba.axznbh.cn/
<br>https://ba.xzruck.cn/
<br>https://ba.oxzdpn.cn/
<br>https://ba.iisxzf.cn/
<br>https://fq.ijxzvm.cn/
<br>https://fq.axznbh.cn/
<br>https://fq.xzruck.cn/
<br>https://fq.oxzdpn.cn/
<br>https://fq.iisxzf.cn/
<br>https://jg.ijxzvm.cn/
<br>https://jg.axznbh.cn/
<br>https://jg.xzruck.cn/
<br>https://jg.oxzdpn.cn/
<br>https://jg.iisxzf.cn/
<br>https://nw.ijxzvm.cn/
<br>https://nw.axznbh.cn/
<br>https://nw.xzruck.cn/
<br>https://nw.oxzdpn.cn/
<br>https://nw.iisxzf.cn/
<br>https://lw.ijxzvm.cn/
<br>https://lw.axznbh.cn/
<br>https://lw.xzruck.cn/
<br>https://lw.oxzdpn.cn/
<br>https://lw.iisxzf.cn/
<br>https://pm.ijxzvm.cn/
<br>https://pm.axznbh.cn/
<br>https://pm.xzruck.cn/
<br>https://pm.oxzdpn.cn/
<br>https://pm.iisxzf.cn/
<br>https://tc.ijxzvm.cn/
<br>https://tc.axznbh.cn/
<br>https://tc.xzruck.cn/
<br>https://tc.oxzdpn.cn/
<br>https://tc.iisxzf.cn/
<br>https://xs.ijxzvm.cn/
<br>https://xs.axznbh.cn/
<br>https://xs.xzruck.cn/
<br>https://xs.oxzdpn.cn/
<br>https://xs.iisxzf.cn/
<br>https://bi.ijxzvm.cn/
<br>https://bi.axznbh.cn/
<br>https://bi.xzruck.cn/
<br>https://bi.oxzdpn.cn/
<br>https://bi.iisxzf.cn/
<br>https://xy.ijxzvm.cn/
<br>https://xy.axznbh.cn/
<br>https://xy.xzruck.cn/
<br>https://xy.oxzdpn.cn/
<br>https://xy.iisxzf.cn/
<br>https://bo.ijxzvm.cn/
<br>https://bo.axznbh.cn/
<br>https://bo.xzruck.cn/
<br>https://bo.oxzdpn.cn/
<br>https://bo.iisxzf.cn/
<br>https://fe.ijxzvm.cn/
<br>https://fe.axznbh.cn/
<br>https://fe.xzruck.cn/
<br>https://fe.oxzdpn.cn/
<br>https://fe.iisxzf.cn/
<br>https://ju.ijxzvm.cn/
<br>https://ju.axznbh.cn/
<br>https://ju.xzruck.cn/
<br>https://ju.oxzdpn.cn/
<br>https://ju.iisxzf.cn/
<br>https://nk.ijxzvm.cn/
<br>https://nk.axznbh.cn/
<br>https://nk.xzruck.cn/
<br>https://nk.oxzdpn.cn/
<br>https://nk.iisxzf.cn/
<br>https://rb.ijxzvm.cn/
<br>https://rb.axznbh.cn/
<br>https://rb.xzruck.cn/
<br>https://rb.oxzdpn.cn/
<br>https://rb.iisxzf.cn/
<br>https://vr.ijxzvm.cn/
<br>https://vr.axznbh.cn/
<br>https://vr.xzruck.cn/
<br>https://vr.oxzdpn.cn/
<br>https://vr.iisxzf.cn/
<br>https://zh.ijxzvm.cn/
<br>https://zh.axznbh.cn/
<br>https://zh.xzruck.cn/
<br>https://zh.oxzdpn.cn/
<br>https://zh.iisxzf.cn/
<br>https://dx.ijxzvm.cn/
<br>https://dx.axznbh.cn/
<br>https://dx.xzruck.cn/
<br>https://dx.oxzdpn.cn/
<br>https://dx.iisxzf.cn/
<br>https://hn.ijxzvm.cn/
<br>https://hn.axznbh.cn/
<br>https://hn.xzruck.cn/
<br>https://hn.oxzdpn.cn/
<br>https://hn.iisxzf.cn/
<br>https://ld.ijxzvm.cn/
<br>https://ld.axznbh.cn/
<br>https://ld.xzruck.cn/
<br>https://ld.oxzdpn.cn/
<br>https://ld.iisxzf.cn/
<br>https://pt.ijxzvm.cn/
<br>https://pt.axznbh.cn/
<br>https://pt.xzruck.cn/
<br>https://pt.oxzdpn.cn/
<br>https://pt.iisxzf.cn/
<br>https://tj.ijxzvm.cn/
<br>https://tj.axznbh.cn/
<br>https://tj.xzruck.cn/
<br>https://tj.oxzdpn.cn/
<br>https://tj.iisxzf.cn/
<br>https://xz.ijxzvm.cn/
<br>https://xz.axznbh.cn/
<br>https://xz.xzruck.cn/
<br>https://xz.oxzdpn.cn/
<br>https://xz.iisxzf.cn/
<br>https://bp.ijxzvm.cn/
<br>https://bp.axznbh.cn/
<br>https://bp.xzruck.cn/
<br>https://bp.oxzdpn.cn/
<br>https://bp.iisxzf.cn/
<br>https://ff.ijxzvm.cn/
<br>https://ff.axznbh.cn/
<br>https://ff.xzruck.cn/
<br>https://ff.oxzdpn.cn/
<br>https://ff.iisxzf.cn/
<br>https://jv.ijxzvm.cn/
<br>https://jv.axznbh.cn/
<br>https://jv.xzruck.cn/
<br>https://jv.oxzdpn.cn/
<br>https://jv.iisxzf.cn/
<br>https://nl.ijxzvm.cn/
<br>https://nl.axznbh.cn/
<br>https://nl.xzruck.cn/
<br>https://nl.oxzdpn.cn/
<br>https://nl.iisxzf.cn/
<br>https://rj.ijxzvm.cn/
<br>https://rj.axznbh.cn/
<br>https://rj.xzruck.cn/
<br>https://rj.oxzdpn.cn/
<br>https://rj.iisxzf.cn/
<br>https://vz.ijxzvm.cn/
<br>https://vz.axznbh.cn/
<br>https://vz.xzruck.cn/
<br>https://vz.oxzdpn.cn/
<br>https://vz.iisxzf.cn/
<br>https://zp.ijxzvm.cn/
<br>https://zp.axznbh.cn/
<br>https://zp.xzruck.cn/
<br>https://zp.oxzdpn.cn/
<br>https://zp.iisxzf.cn/
<br>https://dg.ijxzvm.cn/
<br>https://dg.axznbh.cn/
<br>https://dg.xzruck.cn/
<br>https://dg.oxzdpn.cn/
<br>https://dg.iisxzf.cn/SLI 是 Service Level Indicator，服务等级指标。它回答“我们测什么”。SLO 是 Service Level Objective，服务等级目标。它回答“测到什么程度算达标”。错误预算是 1 减去 SLO，回答“允许多少失败”。Google SRE Book 的定义很干脆：SLI 是对服务某个方面的定量测量，SLO 是 SLI 的目标值或范围，错误预算让团队在一个周期内拥有明确的不可靠额度。参考：<a href="https://sre.google/sre-book/service-level-objectives/">Google SRE Book：Service Level Objectives</a>。</p>
<p>这三个词经常被混着用。有人把 SLA 当 SLO，有人把 SLO 写成“系统可用”。SLA 通常是对外合同，带赔偿条款；SLO 是内部目标，用来做工程决策；SLI 是测量口径。三者混在一起，事故复盘就会变成法务讨论。</p>
<p>我更喜欢用一句人话解释：SLI 是体温计，SLO 是“体温不超过 37.5 度”，错误预算是“这个月还能烧几次”。体温计不准，后面全错。目标拍太高，预算永远不够用。预算不参与决策，SLO 就只是墙上的海报。</p>
<h2>SLI 怎么选：从用户动作反推</h2>
<p>选 SLI 不要从现有监控指标出发。先问：用户用这个服务完成什么动作？动作成功了没有？失败时用户看到什么？支付服务的关键动作是“扣款成功且回调可处理”；库存服务的关键动作是“查询返回可售库存”；登录服务的关键动作是“用户拿到有效会话”。从这些动作反推指标，比从 CPU、内存、QPS 里硬凑靠谱得多。</p>
<p>Google Cloud 的 SLO 实践文档把常见 SLI 类型归纳为可用性、延迟、吞吐、新鲜度、正确性等。这个分类很好用。可用性看成功比例，延迟看“在阈值内完成的比例”，吞吐看单位时间处理量，新鲜度看数据更新时间，正确性看结果是否符合业务规则。参考：<a href="https://cloud.google.com/architecture/implementing-slos">Google Cloud Architecture Center：Implementing SLOs</a>。</p>
<p>一个服务不需要几十个 SLI。挑一两个直接影响用户的关键 SLI，先把它们做准。支付 API 先看可用性和延迟；数据同步服务先看新鲜度和正确性；搜索服务先看延迟和结果覆盖率。SLI 多了，告警会散，团队注意力也会散。</p>
<h2>一个 SLI 写不清楚，后面全是吵架</h2>
<p>SLI 最怕“大概”“基本”“差不多”。可用性 SLI 必须写清楚：什么是有效请求，什么是好事件，坏事件怎么算，哪些请求被排除。SRE Workbook 把 SLI 分成规范与实现：规范描述“好事件除以有效事件”，实现描述具体用哪个指标、哪个查询、哪个数据源。参考：<a href="https://sre.google/workbook/implementing-slos/">Google SRE Workbook：Implementing SLOs</a>。</p>
<p>举例。一个订单查询 API，我们把有效请求定义为“到达网关、完成路由、返回 HTTP 响应的请求”。4xx 里的参数错误算不算有效请求？要看业务。如果参数错误是用户输入问题，不应算服务失败，可以从分母里排除。5xx 算坏事件。3xx 如果业务上正常，可以算好事件。每个排除项都要写进文档，不要留在某个人的脑子里。</p>
<p>延迟 SLI 也别偷懒。平均值没有意义。用户不会因为平均值好看就少投诉。延迟 SLI 通常写成“在 300ms 内完成的请求比例”。分母是有效请求，分子是耗时小于等于 300ms 的请求。阈值来自用户体验或业务合同，不是来自“我们当前能做到多少”。</p>
<pre><code># slo.yaml 示例：把口径写进配置，不要只写在文档里
service: order-query-api
slis:
  availability:
    description: &quot;订单查询接口返回非 5xx 的比例&quot;
    valid_events: &quot;status in (2xx, 3xx, 5xx)，排除 4xx 参数错误&quot;
    good_events: &quot;status in (2xx, 3xx)&quot;
    data_source: &quot;prometheus: http_requests_total&quot;
  latency:
    description: &quot;订单查询接口在 300ms 内完成的比例&quot;
    valid_events: &quot;status in (2xx, 3xx, 5xx)，排除 4xx 参数错误&quot;
    good_events: &quot;duration_seconds &lt;= 0.3&quot;
    data_source: &quot;prometheus: http_request_duration_seconds_bucket&quot;
slo:
  availability:
    target: 0.999
    window: 28d
  latency:
    target: 0.99
    window: 28d
</code></pre>
<p>这段 YAML 不是某个工具的强制标准，但它表达了一个原则：SLI 口径要能版本化、能评审、能回滚。口径写在配置里，代码评审能看见，变更历史能追溯。口径只写在 wiki 里，三个月后没人知道 4xx 到底算不算。</p>
<h2>SLO 目标：拍 99.99% 最省事，也最不负责任</h2>
<p>SLO 目标不是越高越光荣。99.99% 听起来很美，背后是架构、发布、值班、成本一起抬上去。一个内部报表服务，用户一天看一次，99.9% 可能足够。一个支付核心链路，99.99% 也不一定过分。目标要从用户容忍度、历史表现、依赖能力、成本四个角度一起看。</p>
<p>先看历史。过去 90 天实际可用性是多少？如果长期 99.95%，直接写 99.99% 等于给自己挖坑。再看依赖。数据库、消息队列、第三方支付通道都有自己的故障率。上游 SLO 不能假设下游永远健康。还要看成本。从 99.9% 到 99.99%，可能需要多活、灰度、快速回滚、专人值班，这些都要钱。</p>
<p>SLO 目标要能驱动决策。预算经常不够，说明目标太激进或者系统欠债。预算长期花不完，说明目标太松，或者 SLI 没测到真实用户影响。目标不是拿来考核个人的。拿错误预算扣绩效，团队会隐藏故障、改口径、调低告警，最后你什么都看不到。参考：<a href="https://sre.google/sre-book/service-level-objectives/">Google SRE Book：Service Level Objectives</a>。</p>
<p>窗口也要选。滚动窗口和日历窗口不一样。滚动 28 天适合持续观察，今天往前看 28 天，预算消耗连续变化。日历月适合财务和汇报，但月初事故和月末事故对团队压力完全不同。很多团队用 28 天滚动窗口做告警，用自然月做管理报表。两个口径可以并存，但要在文档里写清楚，别在复盘会上互相说服。</p>
<h2>错误预算：不是报表，是决策工具</h2>
<p>错误预算的计算不复杂。SLO 99.9%，错误预算就是 0.1%。30 天内有效请求 100 万，允许坏事件 1000 个。坏事件可以是 5xx、超时、返回错误数据，具体看 SLI。预算消耗完，不代表系统立刻不可用，代表团队之前承诺的“可接受不可靠度”用完了。</p>
<p>错误预算最有价值的地方，是让“要不要发版”“要不要降级”“要不要暂停变更”有共同语言。没有预算，发布经理说“这个版本很重要”，SRE 说“最近故障多”，产品说“用户等不了”，三方吵到凌晨。有预算，大家看同一个数字：还剩 12%，这次发布可以走；还剩 2%，先修可靠性，发布排队。</p>
<p>错误预算政策要提前写。写清楚预算低于多少触发什么动作：暂停非紧急发布、增加值班、启动可靠性专项、回滚最近变更、降级非核心功能。政策不是事故现场才写的。事故现场写政策，容易变成追责大会。参考：<a href="https://sre.google/workbook/error-budget-policy/">Google SRE Workbook：Error Budget Policy</a>。</p>
<pre><code>from dataclasses import dataclass

@dataclass
class SLO:
    name: str
    target: float
    window_days: int

def allowed_bad_events(slo: SLO, total_events: int) -&gt; float:
    &quot;&quot;&quot;错误预算：总事件数乘以允许的坏事件比例。&quot;&quot;&quot;
    return total_events * (1 - slo.target)

def burn_rate(slo: SLO, bad_events: int, total_events: int) -&gt; float:
    &quot;&quot;&quot;燃烧率：实际坏事件比例除以允许坏事件比例。&quot;&quot;&quot;
    observed_bad_ratio = bad_events / total_events
    allowed_bad_ratio = 1 - slo.target
    return observed_bad_ratio / allowed_bad_ratio

def remaining_budget(slo: SLO, bad_events: int, total_events: int) -&gt; float:
    &quot;&quot;&quot;剩余预算比例，最低为 0。&quot;&quot;&quot;
    allowed = allowed_bad_events(slo, total_events)
    if allowed == 0:
        return 0.0
    return max(0.0, 1 - bad_events / allowed)

slo = SLO(name=&quot;order-query-availability&quot;, target=0.999, window_days=28)
total = 1_000_000
bad = 300
print(&quot;允许坏事件:&quot;, allowed_bad_events(slo, total))
print(&quot;燃烧率:&quot;, burn_rate(slo, bad, total))
print(&quot;剩余预算:&quot;, remaining_budget(slo, bad, total))
</code></pre>
<p>这段 Python 不是让你手算生产预算。它用来对齐概念。生产里这些数字应该由指标系统持续计算，仪表盘展示，告警消费。手算适合做评审时的 sanity check：目标 99.9%，100 万请求只允许 1000 个坏事件。有人提出“这周 5xx 才 800 个，不多吧”，你把总请求量和预算剩余甩出来，讨论就具体了。</p>
<h2>燃烧率：把预算变成告警信号</h2>
<p>错误预算剩余比例适合看趋势，不适合直接做快速告警。预算从 100% 掉到 99%，可能是一个月慢慢消耗，也可能是十分钟烧掉 2%。告警要抓的是“烧得太快”。燃烧率就是干这个的。</p>
<p>燃烧率等于实际坏事件比例除以允许坏事件比例。SLO 99.9%，允许坏事件比例 0.1%。当前错误率 1%，燃烧率就是 10。燃烧率 10 意味着按这个速度，30 天预算大约 3 天烧完。燃烧率 14.4，意味着 1 小时烧掉 2% 的 30 天预算。这个数字很适合做 page 阈值。</p>
<p>SRE Workbook 推荐多窗口、多燃烧率告警。长窗口确认问题持续存在，短窗口确认问题还在发生，避免“已经恢复了但长窗口还没降下来”的误报。常见组合：1 小时长窗口配 5 分钟短窗口，燃烧率 14.4，page；6 小时配 30 分钟，燃烧率 6，page；3 天配 6 小时，燃烧率 1，工单。参考：<a href="https://sre.google/workbook/alerting-on-slos/">Google SRE Workbook：Alerting on SLOs</a>。</p>
<table>
<thead>
<tr>
<th>长窗口</th>
<th align="right">短窗口</th>
<th align="right">燃烧率阈值</th>
<th align="right">预算消耗</th>
<th>动作</th>
</tr>
</thead>
<tbody>
<tr>
<td>1h</td>
<td align="right">5m</td>
<td align="right">14.4</td>
<td align="right">1 小时约 2%</td>
<td>page</td>
</tr>
<tr>
<td>6h</td>
<td align="right">30m</td>
<td align="right">6</td>
<td align="right">6 小时约 5%</td>
<td>page</td>
</tr>
<tr>
<td>3d</td>
<td align="right">6h</td>
<td align="right">1</td>
<td align="right">3 天约 10%</td>
<td>工单</td>
</tr>
</tbody>
</table>
<p>这张表不是圣旨。业务节奏快、故障恢复快，可以调短窗口。业务影响大、值班资源少，可以把 page 阈值收紧。关键是别用单窗口。单窗口要么太敏感，要么太迟钝。多窗口把“快烧”和“慢烧”分开，值班的人知道该跳起来还是该排期。</p>
<h2>告警策略：症状优先，资源指标退后</h2>
<p>告警分两类：症状告警和原因告警。症状告警说“用户现在失败了”或“用户现在很慢”。原因告警说“某个资源可能有问题”。page 应该优先给症状告警。原因告警适合做诊断、做容量规划、做自动修复的触发器。</p>
<p>举个例子。数据库连接池使用率 95%，这是原因指标。它可能没事，也可能马上导致查询超时。直接 page 会制造噪声。更好的做法是：连接池高使用率进仪表盘，配一条工单告警；同时用“订单查询 API 5xx 比例上升”或“订单查询延迟 SLO 燃烧率过高”做 page。用户症状出现，值班的人起来；起来之后看连接池面板，定位原因。</p>
<p>Prometheus 的告警规则适合做这种分层。表达式定义条件，<code>for</code> 控制持续时间，labels 做路由，annotations 放摘要、描述、runbook。参考：<a href="https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/">Prometheus：Alerting rules</a>。规则本身不难，难的是克制。每条 page 规则都要能回答：用户受了什么影响？值班的人下一步做什么？不做会怎样？</p>
<h2>代码示例：Prometheus 记录规则</h2>
<p>下面这段 Prometheus recording rules 是一个订单查询 API 的可用性 SLI。口径：有效请求包括 2xx、3xx、5xx，排除 4xx 参数错误；好事件是 2xx、3xx；坏事件是 5xx。SLO 目标 99.9%。实际项目里按业务调整。</p>
<pre><code class="language-yaml">groups:
  - name: slo.order_query.availability
    interval: 30s
    rules:
      - record: slo:order_query_valid_requests:rate5m
        expr: |
          sum by (service) (
            rate(http_requests_total{
              job=&quot;order-query-api&quot;,
              status=~&quot;2..|3..|5..&quot;
            }[5m])
          )

      - record: slo:order_query_good_requests:rate5m
        expr: |
          sum by (service) (
            rate(http_requests_total{
              job=&quot;order-query-api&quot;,
              status=~&quot;2..|3..&quot;
            }[5m])
          )

      - record: slo:order_query_error_ratio:ratio5m
        expr: |
          1 - (
            slo:order_query_good_requests:rate5m
            /
            slo:order_query_valid_requests:rate5m
          )

      - record: slo:order_query_burn_rate:1h
        expr: |
          (
            1 - (
              sum by (service) (
                rate(http_requests_total{
                  job=&quot;order-query-api&quot;,
                  status=~&quot;2..|3..&quot;
                }[1h])
              )
              /
              sum by (service) (
                rate(http_requests_total{
                  job=&quot;order-query-api&quot;,
                  status=~&quot;2..|3..|5..&quot;
                }[1h])
              )
            )
          ) / (1 - 0.999)

      - record: slo:order_query_burn_rate:5m
        expr: |
          (
            1 - (
              sum by (service) (
                rate(http_requests_total{
                  job=&quot;order-query-api&quot;,
                  status=~&quot;2..|3..&quot;
                }[5m])
              )
              /
              sum by (service) (
                rate(http_requests_total{
                  job=&quot;order-query-api&quot;,
                  status=~&quot;2..|3..|5..&quot;
                }[5m])
              )
            )
          ) / (1 - 0.999)

      - record: slo:order_query_burn_rate:6h
        expr: |
          (
            1 - (
              sum by (service) (
                rate(http_requests_total{
                  job=&quot;order-query-api&quot;,
                  status=~&quot;2..|3..&quot;
                }[6h])
              )
              /
              sum by (service) (
                rate(http_requests_total{
                  job=&quot;order-query-api&quot;,
                  status=~&quot;2..|3..|5..&quot;
                }[6h])
              )
            )
          ) / (1 - 0.999)

      - record: slo:order_query_burn_rate:30m
        expr: |
          (
            1 - (
              sum by (service) (
                rate(http_requests_total{
                  job=&quot;order-query-api&quot;,
                  status=~&quot;2..|3..&quot;
                }[30m])
              )
              /
              sum by (service) (
                rate(http_requests_total{
                  job=&quot;order-query-api&quot;,
                  status=~&quot;2..|3..|5..&quot;
                }[30m])
              )
            )
          ) / (1 - 0.999)

      - record: slo:order_query_burn_rate:3d
        expr: |
          (
            1 - (
              sum by (service) (
                rate(http_requests_total{
                  job=&quot;order-query-api&quot;,
                  status=~&quot;2..|3..&quot;
                }[3d])
              )
              /
              sum by (service) (
                rate(http_requests_total{
                  job=&quot;order-query-api&quot;,
                  status=~&quot;2..|3..|5..&quot;
                }[3d])
              )
            )
          ) / (1 - 0.999)
</code></pre>
<p>这段规则有个明显代价：多个窗口重复计算。Prometheus 的 recording rules 就是干这个的，把昂贵表达式预计算成新时间序列，告警和仪表盘直接查结果。参考：<a href="https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/">Prometheus：Recording rules</a>。规则多了要关注评估间隔和查询负载，别把 Prometheus 自己压垮。</p>
<h2>代码示例：多窗口燃烧率告警</h2>
<p>告警规则只做三件事：判断条件、打标签、给说明。下面三条对应快速燃烧、中速燃烧、慢速燃烧。<code>for</code> 不要太短，避免瞬时抖动；也不要太长，避免用户已经骂了半小时才告警。</p>
<pre><code class="language-yaml">groups:
  - name: slo.order_query.alerts
    rules:
      - alert: OrderQueryErrorBudgetFastBurn
        expr: |
          slo:order_query_burn_rate:1h &gt; 14.4
          and
          slo:order_query_burn_rate:5m &gt; 14.4
        for: 2m
        labels:
          severity: page
          slo: order-query-availability
          team: order-platform
        annotations:
          summary: &quot;订单查询可用性 SLO 快速燃烧&quot;
          description: &quot;1h 与 5m 燃烧率均超过 14.4，按当前速度约 1 小时烧掉 2% 的 28 天错误预算。先看 5xx 来源和最近发布。&quot;
          runbook_url: &quot;https://runbooks.example.com/order-query/availability-fast-burn&quot;
          dashboard_url: &quot;https://grafana.example.com/d/order-query&quot;

      - alert: OrderQueryErrorBudgetMediumBurn
        expr: |
          slo:order_query_burn_rate:6h &gt; 6
          and
          slo:order_query_burn_rate:30m &gt; 6
        for: 5m
        labels:
          severity: page
          slo: order-query-availability
          team: order-platform
        annotations:
          summary: &quot;订单查询可用性 SLO 中速燃烧&quot;
          description: &quot;6h 与 30m 燃烧率均超过 6，按当前速度 6 小时烧掉约 5% 的 28 天错误预算。检查依赖超时、连接池和流量突增。&quot;
          runbook_url: &quot;https://runbooks.example.com/order-query/availability-medium-burn&quot;
          dashboard_url: &quot;https://grafana.example.com/d/order-query&quot;

      - alert: OrderQueryErrorBudgetSlowBurn
        expr: |
          slo:order_query_burn_rate:3d &gt; 1
          and
          slo:order_query_burn_rate:6h &gt; 1
        for: 30m
        labels:
          severity: ticket
          slo: order-query-availability
          team: order-platform
        annotations:
          summary: &quot;订单查询可用性 SLO 慢速燃烧&quot;
          description: &quot;3d 与 6h 燃烧率均超过 1，错误预算在持续消耗。建工单排查低频错误、数据质量和容量趋势。&quot;
          runbook_url: &quot;https://runbooks.example.com/order-query/availability-slow-burn&quot;
          dashboard_url: &quot;https://grafana.example.com/d/order-query&quot;
</code></pre>
<p>这里有一个细节：快速燃烧和中速燃烧都 page，但值班动作不同。快速燃烧先止血，回滚、降级、切流。中速燃烧查依赖、查容量、查慢查询。慢速燃烧开工单，别半夜叫人。告警标签里带 <code>slo</code> 和 <code>team</code>，路由系统才能把告警送到正确的人。 annotations 里放 runbook 和 dashboard，值班的人不用满世界找链接。</p>
<h2>告警内容：别只给一句“错误率高”</h2>
<p>告警描述要像事故现场的第一张纸条。写清楚：哪个 SLO、当前燃烧率、影响窗口、预算剩余、可能原因、先做什么。不要只写“订单查询错误率高”。值班的人需要知道这是用户影响还是内部指标异常，是快速燃烧还是慢速燃烧，是最近发布导致还是依赖故障。</p>
<p>Prometheus 的 annotations 支持模板变量，可以把当前值、标签、外部链接拼进去。模板别炫技，能读懂就行。链接要稳定。runbook 里写检查步骤：看哪个面板、查哪个日志、执行哪个降级开关、联系谁。没有 runbook 的 page 告警，等于把故障排查成本转嫁给最困的人。</p>
<p>告警路由也要设计。page 只给“必须立刻处理”的告警，工单给“今天处理”的告警，邮件或 IM 群给“知道就行”的告警。路由按服务、团队、严重级别拆开。别把所有告警塞进一个群。一个群一天响两百次，最后所有人都把它静音。参考：<a href="https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/">Prometheus：Alerting rules</a>。</p>
<h2>仪表盘：先回答“用户怎么样”，再回答“哪里坏了”</h2>
<p>SLO 仪表盘第一屏不要放满 CPU、内存、GC。第一屏放 SLI、SLO、错误预算剩余、燃烧率、当前错误预算消耗速度。用户影响一眼可见。第二屏再放依赖延迟、错误码分布、实例健康、发布标记。第三屏放资源指标和日志查询入口。</p>
<p>仪表盘要有时间对齐。发布事件、配置变更、依赖故障、流量突增，都应该能在同一个时间轴上看到。故障复盘时，最痛苦的不是没数据，是数据对不上。Prometheus、日志、追踪系统的时间戳要统一。仪表盘上要有“最近发布”标记，不然每次都要问“几点发的版”。</p>
<p>日志和追踪也别乱。OpenTelemetry 提供了一套厂商中立的 API、SDK 和工具，用来生成、采集、导出 traces、metrics、logs。参考：<a href="https://opentelemetry.io/docs/">OpenTelemetry Documentation</a>。我不建议一开始就上全套。先把关键请求的 trace ID 打通，把错误日志带上 SLO 名称和错误预算消耗字段，够用。可观测性不是工具堆出来的，是问题驱动出来的。</p>
<h2>Runbook：告警的另一半</h2>
<p>告警响的时候，值班的人最怕两件事：不知道看哪里，不知道能做什么。Runbook 就是解决这两件事。它不需要写成教科书。一页纸也行：影响范围、确认步骤、止血动作、升级路径、回滚命令、降级开关、联系名单。</p>
<p>举个例子。订单查询可用性快速燃烧。Runbook 第一步看 5xx 分布，按接口、实例、上游依赖拆分。第二步看最近 30 分钟有没有发布。有发布先回滚。第三步看数据库连接池和慢查询。第四步看第三方库存服务超时。第五步如果短时间无法定位，切到只读降级或限流。每一步都带链接和命令。别写“检查系统状态”这种废话。</p>
<p>Runbook 要跟着告警一起评审。新增 page 告警，必须同时提交 runbook 链接。没有 runbook 的 page 告警不允许上线。这个规矩听起来强硬，执行半年，值班质量会明显不一样。</p>
<h2>发布门禁：错误预算政策要能落地</h2>
<p>错误预算政策不是写在 wiki 里就完了。它要进发布流程。预算充足，正常发布；预算低于阈值，非紧急发布暂停；预算耗尽，只允许修复类发布。紧急修复也要有审批，但审批不是刁难，是让风险可见。</p>
<p>发布门禁可以做得轻。CI 里查一下当前 SLO 预算剩余，低于 20% 给警告，低于 5% 阻断非 hotfix 发布。发布系统里展示本次变更影响的服务和 SLO。Canary 阶段看燃烧率，快速燃烧自动回滚。这些动作不需要一开始全自动，先从“可见”开始，再走到“阻断”。</p>
<p>错误预算政策还要处理例外。大促、合规上线、安全修复，可能需要突破冻结。例外要有记录、有期限、有补偿动作。别让政策变成一句“原则上不行”。原则太多，执行太少，最后没人当真。参考：<a href="https://sre.google/workbook/error-budget-policy/">Google SRE Workbook：Error Budget Policy</a>。</p>
<h2>依赖 SLO：上游不能假装下游永远健康</h2>
<p>一个服务的 SLO 不是孤立的。订单查询依赖数据库、缓存、库存服务、用户服务。上游 SLO 定 99.99%，下游每个都 99.99%，串联起来理论可用性会掉。更现实的是，下游故障会消耗上游预算。上游要明确：哪些依赖故障算自己的预算消耗，哪些不算，哪些要做降级。</p>
<p>依赖 SLO 要签“内部合同”。下游承诺一个目标，上游按这个目标设计降级。比如库存服务承诺查询 99.95%、延迟 200ms 内 99%。订单查询在设计超时和降级时，就按这个承诺来。库存服务长期达不到，订单查询要么加缓存，要么降级显示“库存待确认”，要么推动下游还债。没有内部 SLO，故障复盘就会变成“你为什么不降级”“你为什么不稳定”的互相指责。</p>
<p>依赖 SLO 别照搬上游。下游服务可能影响多个上游，目标要按影响面定。核心支付链路的下游，目标可以高；内部报表的下游，目标可以低。SLO 是分层承诺，不是统一考试。</p>
<h2>常见坑：这些地方最容易翻车</h2>
<p>第一个坑，SLI 分母不干净。把健康检查、内部调用、爬虫流量混进用户请求，SLI 会失真。分母要过滤掉非用户流量，或者单独建 SLI。过滤规则要写进 recording rules，不要靠查询时手工加标签。</p>
<p>第二个坑，延迟 SLI 用平均值。平均值会被大量快请求拉低，少数慢请求被掩盖。用“阈值内完成比例”或高分位数。分位数也要小心，P99 的 P99 不能直接平均。聚合分位数要用直方图或摘要的合适方法。</p>
<p>第三个坑，告警只看短窗口。短窗口灵敏，但容易抖。只看长窗口稳定，但反应慢。多窗口多燃烧率是折中。别把 <code>for</code> 设成 0，也别设成 1 小时。根据故障恢复时间和用户影响调。</p>
<p>第四个坑，SLO 目标从不更新。业务变了、架构变了、依赖变了，SLO 还停在两年前。每季度评审一次。预算长期花不完，考虑收紧目标或检查 SLI 是否漏测。预算长期不够，考虑加投入或调整承诺。SLO 是活文档，不是石碑。</p>
<p>第五个坑，把错误预算当 KPI。预算消耗多就扣绩效，团队会改口径、压告警、藏故障。错误预算是决策工具，不是惩罚工具。复盘看系统改进，不看谁背锅。</p>
<p>第六个坑，数据延迟和采样偏差。日志管道延迟 10 分钟，告警却按 1 分钟窗口算，结果要么漏报要么误报。指标采样、日志采样、追踪采样都会影响 SLI。采样策略要和 SLO 口径对齐。高基数标签别乱加，Prometheus 不是日志数据库。</p>
<h2>落地路线：别一口吃成胖子</h2>
<p>第一周，选一个用户旅程。不要选全站，选一个能说清楚的动作，比如“订单查询”“支付回调”“登录”。拉上产品、研发、SRE，一起写 SLI 规范：有效事件、好事件、坏事件、数据源、排除项。写不出来，说明你们对业务还不够熟。</p>
<p>第二周，上线 recording rules 和仪表盘。先不告警，只看。看一周数据，和历史故障对一对。SLI 曲线能不能解释用户投诉？预算消耗和故障时间对不对得上？对不上就改口径。这个阶段叫 shadow mode，告警先不 page，只发到测试群。</p>
<p>第三周，定 SLO 和错误预算政策草案。目标别拍太高。用过去 90 天数据做基线，留一点改进空间。政策写清楚预算低于 20%、5%、0% 分别做什么。找研发经理、产品经理、值班负责人评审。评审不是签字，是把分歧摆到桌面上。</p>
<p>第四周，上线多窗口燃烧率告警。先 page 一条快速燃烧，观察两周。误报多就调阈值和 <code>for</code>。漏报就查短窗口和标签。同步写 runbook。值班的人要参与规则评审，他们最有发言权。</p>
<p>第二个月，接发布门禁。先做可见，再做阻断。把 SLO 预算剩余展示在发布单上。Canary 阶段看燃烧率。快速燃烧自动回滚可以先手工，跑顺了再自动。第三个月，推依赖 SLO 和季度评审。一个服务一个服务来，别搞运动式推广。</p>
<p>小团队也能做。没有 Prometheus，用云厂商监控也能算 SLI。没有 Grafana，用现有报表也能看预算。没有专职 SRE，研发轮流值班也能用这套语言。关键不是工具多高级，是口径一致、告警克制、预算参与决策。</p>
<h2>结语：SLO 是团队语言，不是监控装饰</h2>
<p>监控告警设计最容易掉进的坑，是把工具当答案。买了 APM，堆了仪表盘，写了五百条告警，故障来了还是手忙脚乱。SLI、SLO、错误预算的价值，是让团队用同一套语言讨论可靠性：用户经历了什么，我们承诺什么，还能承受多少失败，什么时候该停下来修。</p>
<p>这套东西不完美。SLI 会有盲区，SLO 会有争议，错误预算会被业务压力挑战。没关系。只要口径写清楚，数据能回溯，政策能执行，团队就会越来越清楚自己的系统到底靠不靠谱。告警也会越来越安静。安静的告警不是没监控，是监控终于开始说人话。</p>