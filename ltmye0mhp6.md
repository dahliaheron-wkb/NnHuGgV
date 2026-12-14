<h1>研发效能度量：DORA 指标与团队改进</h1>
<p>很多团队第一次做研发效能度量，会从一张大屏开始。部署次数、代码提交量、故事点、缺陷数、构建时长，全塞进去。大屏很热闹，团队看完没什么动作。过两周，数据没人维护。再过一个月，大家学会绕开统计口径。度量这件事就变成了“给老板看的装修”。</p>
<p>我见过更糟的。某团队把部署频率做成个人排名，第一名每天部署十几次，最后发现他把配置修改也拆成独立部署。变更失败率确实不高，因为失败定义被改成了“导致 P0 故障的部署”。恢复时间也很漂亮，故障单关闭得很快，故障复盘没人做。指标全绿，交付能力没变。</p>
<p>研发效能度量最容易翻车的地方，不是公式，是使用方式。DORA 指标有价值，价值不在“考核”，在“帮助团队看清交付系统哪里卡住”。这篇文章围绕 DORA 四个指标、数据采集、团队改进实验、常见误用展开。代码示例会给最小可用实现。文章不谈大而全的效能平台，先把口径和动作跑通。</p>
<p>DORA 把软件交付效能拆成四个关键指标：部署频率、变更前置时间、变更失败率、恢复服务时间。两个看吞吐，两个看稳定性。口径不复杂，难的是别把指标用歪。官方指南把定义、计算方式和常见误区放在一起讲，适合当团队共识材料。<a href="https://dora.dev/guides/dora-metrics-four-keys/">DORA 四个关键指标指南</a></p>
<p>部署频率衡量团队把变更送到生产的节奏。它不是“越多越好”。一个高频部署的团队，可能每次只改一行配置，也可能把未完成功能藏在特性开关后面。频率本身不是目标。频率变化要结合变更前置时间、失败率一起看。只看频率，容易把大变更拆碎，制造虚假繁荣。DORA 官方指南强调四个指标要成组使用，不要孤立看一个数。<a href="https://dora.dev/guides/dora-metrics-four-keys/">DORA 四个关键指标指南</a></p>
<p>变更前置时间衡量从代码提交到生产运行的耗时。DORA 的口径是代码提交到成功运行在生产环境。不是需求提出到上线。需求等待、评审排队、测试环境排队，这些属于价值流问题，不直接塞进 DORA 前置时间。口径混在一起，团队会失去改进抓手。前置时间长的原因可能是流水线慢，也可能是发布窗口少。<a href="https://dora.dev/guides/dora-metrics-four-keys/">DORA 四个关键指标指南</a></p>
<p>变更失败率衡量部署后需要修复的比例。失败包括回滚、热修复、紧急补丁。口径要写清楚。有人把“回滚”算失败，把“向前修复”不算失败。有人把“业务方不满意”算失败，把“线上报错但没人发现”不算失败。这些口径都会让数据失真。失败定义要贴近生产影响，不要贴近情绪。<a href="https://dora.dev/guides/dora-metrics-four-keys/">DORA 四个关键指标指南</a></p>
<p>恢复服务时间衡量服务中断到恢复的耗时。它看的是稳定性响应能力。不是故障复盘时长。不是故障单关闭时长。恢复可以是回滚、切流、降级、修复。恢复时间短，不代表故障少。恢复时间短，也不代表团队健康。频繁小故障、快速恢复，和少量大故障、慢速恢复，是两种不同风险画像。<a href="https://dora.dev/guides/dora-metrics-four-keys/">DORA 四个关键指标指南</a></p>
<p><br>https://hw.ijxzvm.cn/
<br>https://hw.axznbh.cn/
<br>https://hw.xzruck.cn/
<br>https://hw.oxzdpn.cn/
<br>https://hw.iisxzf.cn/
<br>https://lm.ijxzvm.cn/
<br>https://lm.axznbh.cn/
<br>https://lm.xzruck.cn/
<br>https://lm.oxzdpn.cn/
<br>https://lm.iisxzf.cn/
<br>https://oc.ijxzvm.cn/
<br>https://oc.axznbh.cn/
<br>https://oc.xzruck.cn/
<br>https://oc.oxzdpn.cn/
<br>https://oc.iisxzf.cn/
<br>https://ss.ijxzvm.cn/
<br>https://ss.axznbh.cn/
<br>https://ss.xzruck.cn/
<br>https://ss.oxzdpn.cn/
<br>https://ss.iisxzf.cn/
<br>https://oi.ijxzvm.cn/
<br>https://oi.axznbh.cn/
<br>https://oi.xzruck.cn/
<br>https://oi.oxzdpn.cn/
<br>https://oi.iisxzf.cn/
<br>https://sy.ijxzvm.cn/
<br>https://sy.axznbh.cn/
<br>https://sy.xzruck.cn/
<br>https://sy.oxzdpn.cn/
<br>https://sy.iisxzf.cn/
<br>https://wo.ijxzvm.cn/
<br>https://wo.axznbh.cn/
<br>https://wo.xzruck.cn/
<br>https://wo.oxzdpn.cn/
<br>https://wo.iisxzf.cn/
<br>https://ae.ijxzvm.cn/
<br>https://ae.axznbh.cn/
<br>https://ae.xzruck.cn/
<br>https://ae.oxzdpn.cn/
<br>https://ae.iisxzf.cn/
<br>https://eu.ijxzvm.cn/
<br>https://eu.axznbh.cn/
<br>https://eu.xzruck.cn/
<br>https://eu.oxzdpn.cn/
<br>https://eu.iisxzf.cn/
<br>https://ik.ijxzvm.cn/
<br>https://ik.axznbh.cn/
<br>https://ik.xzruck.cn/
<br>https://ik.oxzdpn.cn/
<br>https://ik.iisxzf.cn/
<br>https://ma.ijxzvm.cn/
<br>https://ma.axznbh.cn/
<br>https://ma.xzruck.cn/
<br>https://ma.oxzdpn.cn/
<br>https://ma.iisxzf.cn/
<br>https://qq.ijxzvm.cn/
<br>https://qq.axznbh.cn/
<br>https://qq.xzruck.cn/
<br>https://qq.oxzdpn.cn/
<br>https://qq.iisxzf.cn/
<br>https://ug.ijxzvm.cn/
<br>https://ug.axznbh.cn/
<br>https://ug.xzruck.cn/
<br>https://ug.oxzdpn.cn/
<br>https://ug.iisxzf.cn/
<br>https://yw.ijxzvm.cn/
<br>https://yw.axznbh.cn/
<br>https://yw.xzruck.cn/
<br>https://yw.oxzdpn.cn/
<br>https://yw.iisxzf.cn/
<br>https://cm.ijxzvm.cn/
<br>https://cm.axznbh.cn/
<br>https://cm.xzruck.cn/
<br>https://cm.oxzdpn.cn/
<br>https://cm.iisxzf.cn/
<br>https://gc.ijxzvm.cn/
<br>https://gc.axznbh.cn/
<br>https://gc.xzruck.cn/
<br>https://gc.oxzdpn.cn/
<br>https://gc.iisxzf.cn/
<br>https://ks.ijxzvm.cn/
<br>https://ks.axznbh.cn/
<br>https://ks.xzruck.cn/
<br>https://ks.oxzdpn.cn/
<br>https://ks.iisxzf.cn/
<br>https://cn.ijxzvm.cn/
<br>https://cn.axznbh.cn/
<br>https://cn.xzruck.cn/
<br>https://cn.oxzdpn.cn/
<br>https://cn.iisxzf.cn/
<br>https://gd.ijxzvm.cn/
<br>https://gd.axznbh.cn/
<br>https://gd.xzruck.cn/
<br>https://gd.oxzdpn.cn/
<br>https://gd.iisxzf.cn/
<br>https://kt.ijxzvm.cn/
<br>https://kt.axznbh.cn/
<br>https://kt.xzruck.cn/
<br>https://kt.oxzdpn.cn/
<br>https://kt.iisxzf.cn/
<br>https://oj.ijxzvm.cn/
<br>https://oj.axznbh.cn/
<br>https://oj.xzruck.cn/
<br>https://oj.oxzdpn.cn/
<br>https://oj.iisxzf.cn/
<br>https://sz.ijxzvm.cn/
<br>https://sz.axznbh.cn/
<br>https://sz.xzruck.cn/
<br>https://sz.oxzdpn.cn/
<br>https://sz.iisxzf.cn/
<br>https://wx.ijxzvm.cn/
<br>https://wx.axznbh.cn/
<br>https://wx.xzruck.cn/
<br>https://wx.oxzdpn.cn/
<br>https://wx.iisxzf.cn/
<br>https://an.ijxzvm.cn/
<br>https://an.axznbh.cn/
<br>https://an.xzruck.cn/
<br>https://an.oxzdpn.cn/
<br>https://an.iisxzf.cn/
<br>https://ed.ijxzvm.cn/
<br>https://ed.axznbh.cn/
<br>https://ed.xzruck.cn/
<br>https://ed.oxzdpn.cn/
<br>https://ed.iisxzf.cn/
<br>https://it.ijxzvm.cn/
<br>https://it.axznbh.cn/
<br>https://it.xzruck.cn/
<br>https://it.oxzdpn.cn/
<br>https://it.iisxzf.cn/
<br>https://mj.ijxzvm.cn/
<br>https://mj.axznbh.cn/
<br>https://mj.xzruck.cn/
<br>https://mj.oxzdpn.cn/
<br>https://mj.iisxzf.cn/
<br>https://qz.ijxzvm.cn/
<br>https://qz.axznbh.cn/
<br>https://qz.xzruck.cn/
<br>https://qz.oxzdpn.cn/
<br>https://qz.iisxzf.cn/
<br>https://up.ijxzvm.cn/
<br>https://up.axznbh.cn/
<br>https://up.xzruck.cn/
<br>https://up.oxzdpn.cn/
<br>https://up.iisxzf.cn/
<br>https://yf.ijxzvm.cn/
<br>https://yf.axznbh.cn/
<br>https://yf.xzruck.cn/
<br>https://yf.oxzdpn.cn/
<br>https://yf.iisxzf.cn/
<br>https://cv.ijxzvm.cn/
<br>https://cv.axznbh.cn/
<br>https://cv.xzruck.cn/
<br>https://cv.oxzdpn.cn/
<br>https://cv.iisxzf.cn/
<br>https://gl.ijxzvm.cn/
<br>https://gl.axznbh.cn/
<br>https://gl.xzruck.cn/
<br>https://gl.oxzdpn.cn/
<br>https://gl.iisxzf.cn/
<br>https://kb.ijxzvm.cn/
<br>https://kb.axznbh.cn/
<br>https://kb.xzruck.cn/
<br>https://kb.oxzdpn.cn/
<br>https://kb.iisxzf.cn/
<br>https://or.ijxzvm.cn/
<br>https://or.axznbh.cn/
<br>https://or.xzruck.cn/
<br>https://or.oxzdpn.cn/
<br>https://or.iisxzf.cn/
<br>https://kh.ijxzvm.cn/
<br>https://kh.axznbh.cn/
<br>https://kh.xzruck.cn/
<br>https://kh.oxzdpn.cn/
<br>https://kh.iisxzf.cn/
<br>https://ox.ijxzvm.cn/
<br>https://ox.axznbh.cn/
<br>https://ox.xzruck.cn/
<br>https://ox.oxzdpn.cn/
<br>https://ox.iisxzf.cn/
<br>https://sn.ijxzvm.cn/
<br>https://sn.axznbh.cn/
<br>https://sn.xzruck.cn/
<br>https://sn.oxzdpn.cn/
<br>https://sn.iisxzf.cn/
<br>https://wd.ijxzvm.cn/
<br>https://wd.axznbh.cn/
<br>https://wd.xzruck.cn/
<br>https://wd.oxzdpn.cn/
<br>https://wd.iisxzf.cn/
<br>https://at.ijxzvm.cn/
<br>https://at.axznbh.cn/
<br>https://at.xzruck.cn/
<br>https://at.oxzdpn.cn/
<br>https://at.iisxzf.cn/
<br>https://ej.ijxzvm.cn/
<br>https://ej.axznbh.cn/
<br>https://ej.xzruck.cn/
<br>https://ej.oxzdpn.cn/
<br>https://ej.iisxzf.cn/四个指标的关系比单个数字重要。部署频率高、前置时间短、失败率低、恢复快，说明交付系统有较强流动性和反馈能力。部署频率低、前置时间长、失败率高、恢复慢，通常说明批量大、反馈慢、风险高。也有例外。低频部署的强监管系统，失败率可能很低。不能拿一套目标压所有团队。DORA 研究一直强调效能和上下文相关。<a href="https://dora.dev/research/">DORA 研究</a></p>
<p>DORA 不是新概念。它来自 State of DevOps 研究和 Accelerate 一书。研究长期观察到高效能团队在吞吐和稳定性上并不矛盾。快和稳可以同时发生。前提是小批量、自动化、强反馈、松耦合架构。这个结论今天仍然有用。它反对“要快就牺牲稳定”的借口，也反对“要稳就多审批”的惯性。<a href="https://itrevolution.com/product/accelerate/">Accelerate</a></p>
<p>2024 年 DORA 报告把 AI 采用放进交付效能讨论。结论不是“上 AI 就快”。AI 能提升个人生产力，组织交付能力还取决于平台、流程、版本控制、反馈回路。AI 生成代码多了，评审压力、测试压力、部署压力都会变。没有平台能力承接，局部提速会变成新的排队。报告值得团队一起读，不要只读摘要。<a href="https://dora.dev/research/2024/dora-report/">2024 DORA 报告</a></p>
<p>DORA 指标适合团队级、应用级观察。不适合个人绩效考核。个人部署次数可以被拆分。个人前置时间可以被代提交污染。个人失败率会让成员隐藏失败。个人恢复时间会让值班同学不敢升级故障。指标一旦绑定奖金，数据就会变成游戏。DORA 官方材料反复提醒，度量目的是改进，不是排名。<a href="https://dora.dev/guides/dora-metrics-four-keys/">DORA 四个关键指标指南</a></p>
<p>团队改进第一步是基线。没有基线，目标就是拍脑袋。基线要按服务、按团队、按时间段看。至少看八到十二周。看中位数，也看分位数。看趋势，也看异常点。新服务、大促、组织调整都要标注。基线不是一次性的报告。基线是后面实验的对照。没有对照，改进故事全靠感觉。<a href="https://dora.dev/guides/">DORA 指南</a></p>
<p>目标要小。不要写“提升研发效能”。写“把支付服务变更前置时间中位数从 72 小时降到 24 小时”。写“把订单服务变更失败率从 18% 降到 10%”。写“把 P1 故障恢复时间中位数从 4 小时降到 90 分钟”。目标要有口径、有基线、有时间窗、有负责人。目标不要太多。一个季度两三个就够。<a href="https://dora.dev/guides/">DORA 指南</a></p>
<p>实验要具体。前置时间长，先拆等待。等评审、等测试环境、等发布窗口、等安全扫描。找到最大等待项，做一个小实验。比如把发布窗口从每周一次改成每周三次。比如把测试环境按需创建。比如把流水线并行化。实验周期两周。看指标变化，也看团队负担。指标变好，人更累，这不是改进。<a href="https://dora.dev/research/">DORA 研究</a></p>
<p>复盘要固定节奏。双周看一次趋势。月度做一次深度复盘。复盘不看个人，看系统。问三个问题：哪个环节等待最长？哪个失败最容易重复？哪个恢复动作最慢？把答案变成实验。实验要有假设、有数据、有结论。不要开成汇报会。不要用“大家要重视”收尾。改进动作要落到代码、流水线、告警、值班手册。<a href="https://dora.dev/guides/">DORA 指南</a></p>
<p>平台工程是 DORA 改进的放大器。自助流水线、标准部署单元、自动回滚、环境即代码、可观测性默认开启，这些能力让团队不用每次从零搭交付路径。平台团队也要看 DORA。平台团队的部署频率不是业务部署频率。平台团队可以看平台变更前置时间、平台故障恢复时间、平台变更失败率。平台指标要服务业务指标，不要自嗨。<a href="https://cloud.google.com/architecture/devops">Google Cloud DevOps 架构</a></p>
<p>数据采集要从事件开始。部署事件、故障事件、恢复事件。部署事件至少包含服务、版本、提交、部署时间、状态、环境。故障事件至少包含服务、开始时间、恢复时间、影响级别、关联部署。提交事件至少包含提交时间、合并时间、作者、仓库。没有事件，后面只能靠猜。靠猜的数据，团队不会信。<a href="https://dora.dev/guides/">DORA 指南</a></p>
<p>下面给一个最小可用 Python 脚本。它读取部署 CSV 和故障 CSV，计算四个指标。不是平台级实现。它适合做口径验证和早期看板。真实环境要接数据库、去重、处理时区、补数据。代码先跑通，再谈平台。</p>
<pre><code class="language-python">from __future__ import annotations

import csv
import json
from collections import defaultdict
from datetime import datetime, timezone
from statistics import median


def parse_dt(value: str) -&gt; datetime:
    if not value:
        raise ValueError(&quot;empty datetime&quot;)
    return datetime.fromisoformat(value.replace(&quot;Z&quot;, &quot;+00:00&quot;))


def load_deployments(path: str) -&gt; list[dict]:
    rows = []
    with open(path, newline=&quot;&quot;, encoding=&quot;utf-8&quot;) as f:
        for row in csv.DictReader(f):
            rows.append({
                &quot;deploy_id&quot;: row[&quot;deploy_id&quot;],
                &quot;service&quot;: row[&quot;service&quot;],
                &quot;environment&quot;: row.get(&quot;environment&quot;, &quot;prod&quot;),
                &quot;commit_at&quot;: parse_dt(row[&quot;commit_at&quot;]),
                &quot;deployed_at&quot;: parse_dt(row[&quot;deployed_at&quot;]),
                &quot;status&quot;: row[&quot;status&quot;].lower(),  # success / failed / rolled_back
            })
    return rows


def load_incidents(path: str) -&gt; list[dict]:
    rows = []
    with open(path, newline=&quot;&quot;, encoding=&quot;utf-8&quot;) as f:
        for row in csv.DictReader(f):
            rows.append({
                &quot;incident_id&quot;: row[&quot;incident_id&quot;],
                &quot;service&quot;: row[&quot;service&quot;],
                &quot;started_at&quot;: parse_dt(row[&quot;started_at&quot;]),
                &quot;resolved_at&quot;: parse_dt(row[&quot;resolved_at&quot;]),
                &quot;severity&quot;: row.get(&quot;severity&quot;, &quot;unknown&quot;),
            })
    return rows


def dora_metrics(deployments: list[dict], incidents: list[dict]) -&gt; dict:
    by_service = defaultdict(lambda: {
        &quot;deploys&quot;: [],
        &quot;failed&quot;: 0,
        &quot;lead_times_hours&quot;: [],
        &quot;deploy_days&quot;: defaultdict(int),
    })

    for d in deployments:
        if d[&quot;environment&quot;] != &quot;prod&quot;:
            continue
        s = by_service[d[&quot;service&quot;]]
        s[&quot;deploys&quot;].append(d)
        s[&quot;deploy_days&quot;][d[&quot;deployed_at&quot;].date().isoformat()] += 1

        if d[&quot;status&quot;] == &quot;success&quot;:
            delta = d[&quot;deployed_at&quot;] - d[&quot;commit_at&quot;]
            s[&quot;lead_times_hours&quot;].append(delta.total_seconds() / 3600)
        else:
            s[&quot;failed&quot;] += 1

    incident_hours = defaultdict(list)
    for i in incidents:
        delta = i[&quot;resolved_at&quot;] - i[&quot;started_at&quot;]
        incident_hours[i[&quot;service&quot;]].append(delta.total_seconds() / 3600)

    result = {}
    for service, s in by_service.items():
        total = len(s[&quot;deploys&quot;])
        # 部署频率：有部署的自然日平均部署次数，也可换成每周
        active_days = len(s[&quot;deploy_days&quot;]) or 1
        deploy_freq = total / active_days

        # 变更前置时间：成功部署从 commit 到 prod 的中位数
        lead_time = median(s[&quot;lead_times_hours&quot;]) if s[&quot;lead_times_hours&quot;] else None

        # 变更失败率：失败部署 / 全部生产部署
        cfr = s[&quot;failed&quot;] / total if total else None

        # 恢复时间：故障从开始到恢复的中位数
        mttr = median(incident_hours[service]) if incident_hours[service] else None

        result[service] = {
            &quot;deploy_frequency_per_active_day&quot;: round(deploy_freq, 2),
            &quot;lead_time_hours_median&quot;: round(lead_time, 2) if lead_time is not None else None,
            &quot;change_failure_rate&quot;: round(cfr, 4) if cfr is not None else None,
            &quot;mttr_hours_median&quot;: round(mttr, 2) if mttr is not None else None,
            &quot;deploy_count&quot;: total,
            &quot;failed_deploy_count&quot;: s[&quot;failed&quot;],
            &quot;incident_count&quot;: len(incident_hours[service]),
        }
    return result


if __name__ == &quot;__main__&quot;:
    deployments = load_deployments(&quot;deployments.csv&quot;)
    incidents = load_incidents(&quot;incidents.csv&quot;)
    print(json.dumps(dora_metrics(deployments, incidents), ensure_ascii=False, indent=2))
</code></pre>
<p>这段脚本故意保持简单。部署频率按“有部署的自然日”平均。真实看板更常用周维度，或者用每日部署次数的中位数。变更失败率只看生产部署。故障恢复时间只看故障事件。口径要写进文档。代码里的注释就是口径的一部分。团队改口径，要改代码，也要改文档。不要只改报表。</p>
<p>数据库实现更适合长期看板。下面是一段 SQL 示例。它假设有 <code>deployments</code> 和 <code>incidents</code> 两张表。时间字段统一 UTC。失败状态包括 <code>failed</code> 和 <code>rolled_back</code>。生产环境用 <code>environment = 'prod'</code> 过滤。查询按服务聚合。</p>
<pre><code class="language-sql">WITH prod_deploys AS (
    SELECT
        service,
        deploy_id,
        commit_at,
        deployed_at,
        status,
        DATE(deployed_at) AS deploy_date,
        EXTRACT(EPOCH FROM (deployed_at - commit_at)) / 3600.0 AS lead_time_hours
    FROM deployments
    WHERE environment = 'prod'
      AND deployed_at &gt;= NOW() - INTERVAL '84 days'
),
deploy_agg AS (
    SELECT
        service,
        COUNT(*) AS deploy_count,
        COUNT(DISTINCT deploy_date) AS active_days,
        COUNT(*) FILTER (WHERE status IN ('failed', 'rolled_back')) AS failed_deploys,
        PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY lead_time_hours)
            FILTER (WHERE status = 'success') AS lead_time_p50_hours
    FROM prod_deploys
    GROUP BY service
),
incident_agg AS (
    SELECT
        service,
        COUNT(*) AS incident_count,
        PERCENTILE_CONT(0.5) WITHIN GROUP (
            ORDER BY EXTRACT(EPOCH FROM (resolved_at - started_at)) / 3600.0
        ) AS mttr_p50_hours
    FROM incidents
    WHERE started_at &gt;= NOW() - INTERVAL '84 days'
    GROUP BY service
)
SELECT
    d.service,
    ROUND(d.deploy_count::numeric / NULLIF(d.active_days, 0), 2) AS deploy_frequency_per_active_day,
    ROUND(d.lead_time_p50_hours::numeric, 2) AS lead_time_p50_hours,
    ROUND(d.failed_deploys::numeric / NULLIF(d.deploy_count, 0), 4) AS change_failure_rate,
    ROUND(i.mttr_p50_hours::numeric, 2) AS mttr_p50_hours,
    d.deploy_count,
    d.failed_deploys,
    COALESCE(i.incident_count, 0) AS incident_count
FROM deploy_agg d
LEFT JOIN incident_agg i USING (service)
ORDER BY d.service;
</code></pre>
<p>CI 侧要打点。下面是一个 GitHub Actions 片段。部署完成后发送部署事件。成功失败都发。失败也发，变更失败率才有分母。不要只发成功部署。只发成功部署，失败率永远为零。事件字段至少包括服务、版本、提交、时间、状态、环境。</p>
<pre><code class="language-yaml">name: deploy-prod

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Deploy
        id: deploy
        run: |
          ./scripts/deploy.sh
        continue-on-error: true

      - name: Emit DORA deploy event
        if: always()
        env:
          METRICS_ENDPOINT: ${{ secrets.METRICS_ENDPOINT }}
          METRICS_TOKEN: ${{ secrets.METRICS_TOKEN }}
          SERVICE_NAME: payment-api
          COMMIT_SHA: ${{ github.sha }}
          DEPLOY_STATUS: ${{ steps.deploy.outcome == 'success' &amp;&amp; 'success' || 'failed' }}
        run: |
          python - &lt;&lt;'PY'
          import json, os, urllib.request
          from datetime import datetime, timezone

          payload = {
              &quot;service&quot;: os.environ[&quot;SERVICE_NAME&quot;],
              &quot;environment&quot;: &quot;prod&quot;,
              &quot;version&quot;: os.environ[&quot;COMMIT_SHA&quot;][:12],
              &quot;commit_sha&quot;: os.environ[&quot;COMMIT_SHA&quot;],
              &quot;status&quot;: os.environ[&quot;DEPLOY_STATUS&quot;],
              &quot;deployed_at&quot;: datetime.now(timezone.utc).isoformat(),
          }
          req = urllib.request.Request(
              os.environ[&quot;METRICS_ENDPOINT&quot;].rstrip(&quot;/&quot;) + &quot;/deployments&quot;,
              data=json.dumps(payload).encode(),
              headers={
                  &quot;Content-Type&quot;: &quot;application/json&quot;,
                  &quot;Authorization&quot;: f&quot;Bearer {os.environ['METRICS_TOKEN']}&quot;,
              },
              method=&quot;POST&quot;,
          )
          urllib.request.urlopen(req).read()
          PY

      - name: Fail job if deploy failed
        if: steps.deploy.outcome != 'success'
        run: exit 1
</code></pre>
<p>代码解决“有没有数据”。团队改进解决“数据用来干什么”。两件事要分开。先有可信数据，再谈改进实验。数据不可信，实验结论不可信。数据太晚，实验节奏跟不上。数据太细，团队觉得被监控。数据太粗，找不到抓手。度量系统要在可信、及时、可用之间取平衡。<a href="https://dora.dev/guides/">DORA 指南</a></p>
<p>数据质量有几个硬问题。部署事件重复。一次发布多个服务，事件重复上报。提交时间不准。代码从分支合并到主干，提交时间可能是几天前。故障恢复时间不准。恢复动作完成，故障单很久后才关。环境标识混乱。预发环境写成生产。状态定义不统一。回滚算失败还是算成功恢复。这些问题要在口径文档里写清楚。口径文档要能追溯到代码。<a href="https://dora.dev/guides/">DORA 指南</a></p>
<p>指标游戏很常见。部署频率可以被拆小。前置时间可以被代提交。失败率可以被改定义。恢复时间可以被快速关单。团队不是故意造假。指标绑上考核，理性人就会优化数字。解法不是加大审计。解法是减少个人考核，增加系统观察，增加配对指标。部署频率配失败率。前置时间配恢复时间。任何单指标冲刺都要警惕。<a href="https://dora.dev/research/">DORA 研究</a></p>
<p>跨团队排名要谨慎。团队服务不同。支付团队和内容团队发布节奏不同。强监管业务和内部工具失败代价不同。拿一个排名发全员邮件，只会让团队研究口径。可以看同类服务分组。可以看趋势。可以看团队自己和自己比。不要看“谁第一”。DORA 指标是诊断工具，不是奖杯。<a href="https://dora.dev/guides/dora-metrics-four-keys/">DORA 四个关键指标指南</a></p>
<p>只追部署频率，会制造小批量假象。一个需求拆成二十次部署，每次改开关。频率上去了，前置时间没降，失败率可能升。部署频率要和前置时间一起看。前置时间短，说明流动快。频率高但前置时间长，说明在制品多、发布窗口碎。不要用频率掩盖等待。<a href="https://dora.dev/guides/">DORA 指南</a></p>
<p>只追稳定性，会制造慢交付。失败率低，可能因为部署少。恢复时间短，可能因为只处理小故障。稳定性指标要结合吞吐看。一个季度只部署两次，失败率当然低。团队改进不是把变更冻住。是把变更做小、做可观测、做可回滚。稳定性来自反馈能力，不来自审批数量。<a href="https://dora.dev/guides/">DORA 指南</a></p>
<p>MTTR 误用很多。有人把 MTTR 当“故障单平均关闭时间”。这会把行政流程混进恢复能力。有人只看平均值。平均值被长尾拉高。看中位数，也看 P90。有人把计划内维护算进去。计划内维护不是故障。有人不区分严重级别。P0 和 P3 混在一起，恢复策略不同。口径要分层。<a href="https://dora.dev/guides/dora-metrics-four-keys/">DORA 四个关键指标指南</a></p>
<p>变更失败率也有坑。失败定义太窄，只算回滚。向前修复不算。失败定义太宽，任何告警都算。团队会麻木。建议定义：生产部署后需要紧急修复、回滚、热补丁，或造成客户可见影响。把定义写进事件模板。关联部署 ID。没有关联部署 ID，失败率只能靠人工猜。人工猜的数据不适合做趋势。<a href="https://dora.dev/guides/dora-metrics-four-keys/">DORA 四个关键指标指南</a></p>
<p>变更前置时间要防“代提交”。有人用合并提交时间代替原始提交时间。前置时间突然变短。有人用流水线开始时间代替提交时间。等待评审的时间被抹掉。口径要统一：代码提交到生产成功运行。如果 squash merge，要明确用哪个提交。最好在合并请求里记录首次提交时间。数据采集要能追溯。<a href="https://dora.dev/guides/dora-metrics-four-keys/">DORA 四个关键指标指南</a></p>
<p>小样本不要下结论。一个服务一周部署三次，失败一次，失败率 33%。下周部署两次，失败零次，失败率 0%。波动很大。看八到十二周。看置信区间。看绝对数。不要因为一周数据开会问责。不要因为一周数据发喜报。趋势比点值可靠。分位数比均值可靠。<a href="https://dora.dev/research/">DORA 研究</a></p>
<p>多服务聚合要小心。一个团队负责十个服务。简单平均会掩盖长尾。一个核心服务前置时间 200 小时，九个边缘服务 2 小时，平均 22 小时。看起来还行。核心服务其实很痛。聚合要看加权，也要看分服务。部署频率可以按团队汇总。前置时间和失败率最好分服务看。恢复时间按影响级别看。<a href="https://dora.dev/guides/">DORA 指南</a></p>
<p>讲一个 90 天改进案例。团队做订单服务。基线：部署频率每周 1.2 次，变更前置时间中位数 68 小时，变更失败率 22%，恢复时间中位数 3.5 小时。痛点很明显。发布窗口每周四下午。测试环境排队两天。流水线跑 50 分钟。回滚靠手工。告警靠用户投诉。团队人不多，事情不少。<a href="https://dora.dev/research/">DORA 研究</a></p>
<p>第一个月做口径和数据。部署事件接入流水线。故障事件接入值班系统。失败定义写清楚。回滚、热补丁、紧急修复都算失败。恢复时间从故障开始到服务恢复。不是故障单关闭。看板按服务展示。不做个人排名。周会只看趋势和等待项。团队开始信数据。因为数据能解释他们的痛。<a href="https://dora.dev/guides/">DORA 指南</a></p>
<p>第二个月做小实验。发布窗口从每周一次改成每周三次。测试环境按需创建。流水线拆并行。回滚脚本做成一条命令。特性开关接入。每个实验两周。看前置时间、失败率、恢复时间。发布窗口增加后，前置时间从 68 小时降到 30 小时。失败率没升。回滚脚本上线后，恢复时间降到 1.8 小时。团队信心起来了。</p>
<p>第三个月做稳定性。失败率还在 18%。复盘发现失败集中在数据库迁移和配置变更。数据库迁移改成 expand-contract。配置变更加校验和灰度。告警加业务指标。值班手册加升级路径。失败率降到 11%。恢复时间降到 1.2 小时。部署频率升到每周 3.4 次。前置时间中位数 22 小时。没有大跃迁。都是小动作叠加。<a href="https://dora.dev/research/">DORA 研究</a></p>
<p>案例复盘有三条经验。第一，先修数据，再修流程。数据不可信，团队不参与。第二，实验要小。一次改太多，不知道哪个有效。第三，指标要配对。只追前置时间，可能牺牲稳定性。只追失败率，可能减少部署。四指标一起看，改进才稳。<a href="https://dora.dev/guides/">DORA 指南</a></p>
<p>DORA 和 OKR 可以结合。OKR 写方向。DORA 写诊断。比如 O：提升订单交付响应能力。KR：前置时间中位数降到 24 小时。KR：失败率降到 12%。KR：恢复时间中位数降到 90 分钟。KR 要有基线、有口径、有负责人。不要把 DORA 四个指标全塞进 OKR。选当前最痛的两个。其他指标做护栏。<a href="https://dora.dev/research/">DORA 研究</a></p>
<p>价值流分析可以补 DORA 的盲区。DORA 看代码提交到生产。需求提出到代码提交的等待，DORA 不看。那段等待经常最长。需求评审两周，排期三周，开发三天。DORA 前置时间很漂亮。客户等待时间很长。团队改进要同时看价值流。DORA 是交付效能指标，不是端到端价值指标。别拿它解释一切。<a href="https://cloud.google.com/architecture/devops">Google Cloud DevOps 架构</a></p>
<p>AI 编码工具会改变数据分布。代码生成快了，提交多了。评审成为瓶颈。测试成为瓶颈。部署成为瓶颈。DORA 指标会暴露新排队。团队不要只看“AI 让编码快了多少”。要看前置时间有没有降。失败率有没有升。恢复时间有没有变。AI 采用要和平台能力一起评估。否则局部提速变成全局拥堵。<a href="https://dora.dev/research/2024/dora-report/">2024 DORA 报告</a></p>
<p>平台团队要提供“默认正确”的交付路径。新服务创建时自带流水线。部署事件自动上报。回滚脚本自动生成。告警模板默认接入。可观测性默认开启。团队不用每次讨论度量口径。平台把口径固化。平台也要留扩展点。业务团队有特殊发布方式。强监管业务有审批要求。默认路径覆盖八成。剩下两成特殊处理。<a href="https://cloud.google.com/architecture/devops">Google Cloud DevOps 架构</a></p>
<p>文化部分不能省。度量会引发不安全感。团队担心数据被用来裁员。担心失败被记录。担心排名。领导要明确：数据用于改进，不用于个人考核。复盘不追责。失败事件要匿名化聚合。个人名字不进看板。团队可以自己解释异常。管理层看趋势，不看单点。话说清楚，还要做出来。一次问责，数据就废了。<a href="https://dora.dev/guides/">DORA 指南</a></p>
<p>最后给一个落地清单。定义四个指标口径。接部署事件。接故障事件。做八到十二周基线。选两个改进目标。每周看趋势。每两周做实验。每月复盘。不做个人排名。不做跨团队简单排名。指标配对看。数据质量定期审计。平台固化口径。价值流补盲区。AI 采用单独评估。清单不复杂。难在坚持。<a href="https://dora.dev/guides/dora-metrics-four-keys/">DORA 四个关键指标指南</a></p>
<p>研发效能度量不是把团队变成数字。是让团队看清系统。DORA 四个指标是好工具。工具用错，团队会防御。工具用对，团队会拿它做实验。度量最终要回到一个朴素问题：我们能不能更小批量、更快反馈、更稳恢复。能回答这个问题，指标就有价值。回答不了，大屏再漂亮也只是装修。<a href="https://dora.dev/guides/">DORA 指南</a></p>