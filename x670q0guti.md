<h1>日志规范与集中采集：ELK 与 Loki 实践笔记</h1>
<p>日志这件事，很多团队一开始就做反了。应用先随手打 <code>print</code>，容器 stdout 一坨文本；出故障后再上 Elasticsearch、Loki、Kibana、Grafana，最后发现查不动、存不起、字段对不上。平台不是起点。字段规范、采集链路、保留策略才是。</p>
<p>这篇文章围绕两个问题展开：日志怎么写，采集怎么做。ELK 和 Loki 都讲。代码给可抄片段。平台选型放在工程约束里看，不搞“谁替代谁”的口号。</p>
<h2>一、日志规范：字段先定，平台后选</h2>
<h3>1.1 一行一条结构化日志</h3>
<p>应用日志优先输出 JSON 行。一行一条记录。不要输出多行 Pretty JSON。容器日志驱动、Filebeat、Promtail、Fluent Bit 都按行处理。多行 JSON 会把采集端拖进多行合并的泥潭。</p>
<p>结构化日志的核心不是“好看”。它让日志从字符串变成可查询事件。时间、级别、服务名、追踪 ID、错误类型、HTTP 状态码这些字段要能被稳定提取。消息正文只放人类可读描述。关键上下文放独立字段。</p>
<p>OpenTelemetry 的日志数据模型把一条日志记录拆成时间、严重级别、主体、属性等部分。这个拆法适合跨语言共享，也适合落库。应用侧按这个思路收敛字段，后面换采集器、换存储都省事。（参考：<a href="https://opentelemetry.io/docs/specs/otel/logs/data-model/">OpenTelemetry Logs Data Model</a>）</p>
<pre><code class="language-go">// Go + zap 示例：字段名保持稳定，message 只写描述
logger.Info(&quot;order paid&quot;,
    zap.String(&quot;service.name&quot;, &quot;payment-api&quot;),
    zap.String(&quot;service.version&quot;, &quot;2026.04.18-1&quot;),
    zap.String(&quot;deployment.environment&quot;, &quot;prod&quot;),
    zap.String(&quot;trace_id&quot;, traceID),
    zap.String(&quot;span_id&quot;, spanID),
    zap.String(&quot;request_id&quot;, requestID),
    zap.String(&quot;order_id&quot;, orderID),
    zap.Int64(&quot;duration_ms&quot;, cost.Milliseconds()),
    zap.String(&quot;message&quot;, &quot;order paid&quot;),
)
</code></pre>
<h3>1.2 必备字段表</h3>
<p>字段不要多到没人记得。下面这组够大多数在线服务用。字段名统一，大小写统一，下划线或点号选一种。OpenTelemetry Semantic Conventions 对服务名、主机、HTTP、异常等字段有命名建议，团队可以裁剪，不要自创同义字段。（参考：<a href="https://opentelemetry.io/docs/specs/semconv/">OpenTelemetry Semantic Conventions</a>）</p>
<br>https://iz.ijxzvm.cn/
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
<br>https://fw.iisxzf.cn/<table>
<thead>
<tr>
<th>字段</th>
<th>说明</th>
<th>示例</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>timestamp</code></td>
<td>事件发生时间，UTC</td>
<td><code>2026-04-18T10:21:33.412Z</code></td>
</tr>
<tr>
<td><code>level</code></td>
<td>日志级别</td>
<td><code>INFO</code></td>
</tr>
<tr>
<td><code>service.name</code></td>
<td>服务名</td>
<td><code>payment-api</code></td>
</tr>
<tr>
<td><code>service.version</code></td>
<td>版本或 Git SHA</td>
<td><code>a1b2c3d</code></td>
</tr>
<tr>
<td><code>deployment.environment</code></td>
<td>环境</td>
<td><code>prod</code></td>
</tr>
<tr>
<td><code>host.name</code></td>
<td>主机或 Pod</td>
<td><code>payment-api-7d9f</code></td>
</tr>
<tr>
<td><code>trace_id</code></td>
<td>链路 ID</td>
<td>32 位十六进制</td>
</tr>
<tr>
<td><code>span_id</code></td>
<td>Span ID</td>
<td>16 位十六进制</td>
</tr>
<tr>
<td><code>request_id</code></td>
<td>请求 ID</td>
<td><code>req_01H...</code></td>
</tr>
<tr>
<td><code>message</code></td>
<td>人类可读消息</td>
<td><code>order paid</code></td>
</tr>
<tr>
<td><code>error.type</code></td>
<td>错误类型</td>
<td><code>PaymentTimeout</code></td>
</tr>
<tr>
<td><code>error.stack</code></td>
<td>堆栈</td>
<td>多行字符串</td>
</tr>
<tr>
<td><code>http.method</code></td>
<td>HTTP 方法</td>
<td><code>POST</code></td>
</tr>
<tr>
<td><code>http.route</code></td>
<td>路由模板</td>
<td><code>/v1/orders/:id/pay</code></td>
</tr>
<tr>
<td><code>http.status_code</code></td>
<td>状态码</td>
<td><code>502</code></td>
</tr>
<tr>
<td><code>duration_ms</code></td>
<td>耗时</td>
<td><code>183</code></td>
</tr>
<tr>
<td><code>tenant_id</code></td>
<td>租户</td>
<td><code>t_1024</code></td>
</tr>
<tr>
<td><code>user.id_hash</code></td>
<td>脱敏用户标识</td>
<td><code>sha256:...</code></td>
</tr>
</tbody>
</table>
<p>字段表要进代码库。不要只放 Wiki。日志库封装字段，业务代码少手写字符串键。字段名变更走评审。日志字段是契约，和 API 字段一样需要兼容性。</p>
<h3>1.3 级别别滥用</h3>
<p><code>ERROR</code> 不是“我觉得这里可能有问题”。<code>ERROR</code> 代表需要人处理、影响请求或系统状态。用户输错密码、库存不足、参数校验失败，这类业务拒绝通常用 <code>INFO</code> 或 <code>WARN</code>。<code>WARN</code> 表示可恢复异常、降级、重试成功。<code>DEBUG</code> 只在排障时短时开启。<code>TRACE</code> 更细，生产默认关闭。</p>
<p>级别滥用会直接毁掉告警。ERROR 一天几十万条，值班同学会关通知。日志级别要配采样和聚合。高频重复错误按指纹聚合，不要每条都打。错误指纹可以取 <code>service.name + error.type + http.route + 状态码</code>，再加计数窗口。</p>
<h3>1.4 时间戳统一 UTC</h3>
<p>时间戳用 RFC 3339 风格，带时区，优先 UTC。应用、采集端、存储端不要各自解释本地时间。Kibana 和 Grafana 展示时可以转时区，存储里保持 UTC。日志里的 <code>timestamp</code> 是事件发生时间，不是采集时间。采集时间另存 <code>ingest_time</code>，排查延迟时有用。</p>
<p>RFC 3339 对日期时间格式有明确约束。跨语言解析时，带时区偏移的字符串比“2026-04-18 10:21:33”可靠。（参考：<a href="https://www.rfc-editor.org/rfc/rfc3339">RFC 3339</a>）</p>
<pre><code class="language-json">{
  &quot;timestamp&quot;: &quot;2026-04-18T10:21:33.412Z&quot;,
  &quot;level&quot;: &quot;INFO&quot;,
  &quot;service.name&quot;: &quot;payment-api&quot;,
  &quot;message&quot;: &quot;order paid&quot;,
  &quot;order_id&quot;: &quot;o_8891&quot;,
  &quot;duration_ms&quot;: 183
}
</code></pre>
<h3>1.5 trace_id 和 span_id 必须进日志</h3>
<p>微服务排障靠日志单打独斗很累。请求入口生成或透传 trace_id，日志里带上 trace_id、span_id。网关、服务、消息消费者、定时任务都要有链路标识。W3C Trace Context 定义了 <code>traceparent</code> 的传播格式，HTTP 头和消息属性都能用。（参考：<a href="https://www.w3.org/TR/trace-context/">W3C Trace Context</a>）</p>
<p>trace_id 是 32 位十六进制，span_id 是 16 位十六进制。日志系统里按 trace_id 聚合，能看到一次请求经过哪些服务。Loki 查 <code>{service_name=&quot;payment-api&quot;} |= &quot;trace_id&quot;</code> 不如直接 <code>{service_name=&quot;payment-api&quot;} | json | trace_id=&quot;...&quot;</code>。字段结构化后，查询才稳。</p>
<pre><code class="language-go">// HTTP 中间件片段：从 traceparent 提取 trace_id，注入日志上下文
func TraceMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        tp := r.Header.Get(&quot;traceparent&quot;)
        traceID, spanID := parseTraceparent(tp)
        ctx := context.WithValue(r.Context(), &quot;trace_id&quot;, traceID)
        ctx = context.WithValue(ctx, &quot;span_id&quot;, spanID)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
</code></pre>
<h3>1.6 异常堆栈要结构化</h3>
<p>异常日志至少包含 <code>error.type</code>、<code>error.message</code>、<code>error.stack</code>。堆栈保留原始多行内容，采集端用多行规则合并，或者应用直接转义成单行 JSON 字符串。不要把堆栈拼进 <code>message</code> 后又被采集器拆散。堆栈限制长度，比如 32KB。超长堆栈截断并标记 <code>truncated=true</code>。</p>
<p>多行堆栈在 Kubernetes 里很容易被拆成多条日志。Filebeat 的 <code>multiline</code>、Promtail 的 <code>multiline</code> stage、Fluent Bit 的 multiline parser 都能处理。规则要按日志格式写，不要用“以空格开头”这种模糊规则。</p>
<h3>1.7 脱敏和合规</h3>
<p>日志不是数据保险箱。密码、Token、Cookie、Authorization、身份证、银行卡、手机号、邮箱、地址，默认不进日志。应用侧做第一道脱敏。采集侧做兜底过滤。OWASP Logging Cheat Sheet 明确提醒不要记录敏感数据，日志注入、日志伪造也要防。（参考：<a href="https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html">OWASP Logging Cheat Sheet</a>）</p>
<p>用户 ID 可以哈希后记录。手机号保留前三位后四位。请求体不要整段打印。调试开关要有过期时间。采集端用 Logstash <code>mutate</code>、Promtail <code>replace</code>、Loki <code>drop</code> 做二次清洗。脱敏规则要版本化，和隐私评审一起走。</p>
<pre><code class="language-ruby"># Logstash 片段：兜底删除敏感字段
filter {
  mutate {
    remove_field =&gt; [&quot;password&quot;, &quot;token&quot;, &quot;authorization&quot;, &quot;cookie&quot;]
  }
  mutate {
    gsub =&gt; [
      &quot;message&quot;, &quot;(?i)bearer\s+[a-z0-9\-._~+/]+=*&quot;, &quot;Bearer [REDACTED]&quot;
    ]
  }
}
</code></pre>
<h3>1.8 采样和降噪</h3>
<p>日志量上来后，采样比扩容便宜。采样分几种：按级别采样、按请求比例采样、按错误指纹限流、按租户限流。错误日志尽量全量，成功请求日志可以低比例。高频循环日志用 <code>log once per minute</code> 或聚合计数。采样字段写进日志，比如 <code>sampled=true</code>、<code>sample_rate=0.1</code>，查询时知道数据不完整。</p>
<p>日志降噪不是删日志。先把重复、无上下文、不可行动的日志改成指标。请求计数、耗时分布、错误率放 Prometheus。日志留上下文和异常细节。两者分工清楚，存储成本会好看很多。</p>
<h3>1.9 规范怎么落地</h3>
<p>规范落地靠工具，不靠自觉。提供统一日志库。字段名内置。级别常量内置。trace 上下文自动注入。敏感字段自动脱敏。CI 里跑日志 Schema 校验。Code Review 看新增日志是否有 service、level、timestamp、message。关键服务每月抽样检查字段完整率。</p>
<p>JSON Schema 可以做轻量校验。下面片段只约束核心字段，生产可以扩展。</p>
<pre><code class="language-json">{
  &quot;$schema&quot;: &quot;https://json-schema.org/draft/2020-12/schema&quot;,
  &quot;type&quot;: &quot;object&quot;,
  &quot;required&quot;: [&quot;timestamp&quot;, &quot;level&quot;, &quot;service.name&quot;, &quot;message&quot;],
  &quot;properties&quot;: {
    &quot;timestamp&quot;: { &quot;type&quot;: &quot;string&quot;, &quot;format&quot;: &quot;date-time&quot; },
    &quot;level&quot;: { &quot;enum&quot;: [&quot;TRACE&quot;, &quot;DEBUG&quot;, &quot;INFO&quot;, &quot;WARN&quot;, &quot;ERROR&quot;, &quot;FATAL&quot;] },
    &quot;service.name&quot;: { &quot;type&quot;: &quot;string&quot;, &quot;minLength&quot;: 1 },
    &quot;message&quot;: { &quot;type&quot;: &quot;string&quot;, &quot;minLength&quot;: 1 },
    &quot;trace_id&quot;: { &quot;type&quot;: &quot;string&quot;, &quot;pattern&quot;: &quot;^[0-9a-f]{32}$&quot; }
  }
}
</code></pre>
<h2>二、集中采集架构：别急着上集群</h2>
<h3>2.1 应用只写 stdout</h3>
<p>容器环境里，应用把日志写到 stdout/stderr。Kubernetes 负责落节点文件。采集 Agent 读节点文件或容器日志。应用不要自己管理日志文件轮转。十二要素应用也把日志当成事件流，应用不关心路由和存储。（参考：<a href="https://12factor.net/logs">The Twelve-Factor App: Logs</a>）</p>
<p>Kubernetes 官方文档对节点级日志代理有说明。DaemonSet 采集节点日志是常见做法。Sidecar 适合特殊场景，成本更高。应用写 stdout，采集器统一补 Kubernetes 元数据，比如 namespace、pod、container、node。（参考：<a href="https://kubernetes.io/docs/concepts/cluster-administration/logging/">Kubernetes Logging Architecture</a>）</p>
<h3>2.2 采集链路要能缓冲</h3>
<p>典型链路：应用 stdout → 节点 Agent → 缓冲 → 存储 → 查询/告警。缓冲很重要。后端 Elasticsearch 抖动、Loki 写入限流、网络闪断，没有缓冲就丢日志。Filebeat 有磁盘队列和 registry，Promtail 有 positions 文件，Fluent Bit 有 filesystem buffer。Kafka 适合跨团队大流量缓冲，运维成本也高。</p>
<p>Filebeat 的 registry 记录文件读取位置，重启后从断点继续。Promtail 的 positions 文件类似。配置里要确认路径持久化，容器化 Agent 尤其要挂卷。否则重启全量重读或漏读。（参考：<a href="https://www.elastic.co/guide/en/beats/filebeat/current/index.html">Filebeat 文档</a>）</p>
<h3>2.3 解析边界放在采集端还是应用端</h3>
<p>应用输出 JSON，采集端只做补充字段、路由、脱敏、丢弃。复杂业务解析不要放日志管道。日志管道越复杂，故障面越大。Logstash 的 Grok 正则很灵活，也容易成为 CPU 瓶颈。能应用侧结构化，就不要采集侧正则硬拆。</p>
<p>采集端保留原始日志字段 <code>raw</code> 一段时间，解析失败时能回放。解析失败不要静默丢弃。给管道加失败输出或 dead letter queue。Logstash 可以配置死信队列，Filebeat 也有错误日志和队列指标。</p>
<h3>2.4 索引和标签设计是成本开关</h3>
<p>Elasticsearch 按索引组织数据。按服务、环境、日期做索引或 Data Stream 很常见。索引太多会压垮集群状态。索引太少会查询爆炸。Loki 只索引标签，日志内容压缩存对象存储。标签基数直接决定 Loki 的索引大小和查询速度。高基数标签是 Loki 的第一大坑。</p>
<p>Loki 官方文档把标签基数当成首要约束。不要把 <code>request_id</code>、<code>user_id</code>、<code>pod_name</code> 这种高基数字段做标签。它们放日志内容里，查询时用 parser 过滤。（参考：<a href="https://grafana.com/docs/loki/latest/get-started/labels/">Grafana Loki Labels</a>）</p>
<h2>三、ELK 实践</h2>
<h3>3.1 链路选择</h3>
<p>小规模可以 Filebeat → Elasticsearch → Kibana。需要解析、丰富、路由时加 Logstash。流量大时 Filebeat → Kafka → Logstash → Elasticsearch。Logstash 横向扩展，Kafka 做缓冲。Elastic 官方文档对 Filebeat、Logstash、Elasticsearch 的职责有清晰划分。（参考：<a href="https://www.elastic.co/guide/en/logstash/current/index.html">Elastic Logstash 文档</a>）</p>
<h3>3.2 Filebeat 配置示例</h3>
<p>下面配置采集 Kubernetes 容器日志，解析 JSON，补字段，输出到 Kafka。生产要按集群调整队列、批量、重试。</p>
<pre><code class="language-yaml">filebeat.autodiscover:
  providers:
    - type: kubernetes
      node: ${NODE_NAME}
      hints.enabled: true
      templates:
        - condition:
            contains:
              kubernetes.container.name: payment-api
          config:
            - type: container
              paths:
                - /var/log/containers/*${data.kubernetes.container.id}.log
              json.keys_under_root: true
              json.add_error_key: true
              json.message_key: message
              multiline.type: pattern
              multiline.pattern: '^\s'
              multiline.negate: false
              multiline.match: after

processors:
  - add_host_metadata: ~
  - add_kubernetes_metadata: ~
  - add_fields:
      target: ''
      fields:
        cluster: prod-shanghai
        ingest_pipeline: filebeat-k8s-v1

output.kafka:
  hosts: [&quot;kafka-01:9092&quot;, &quot;kafka-02:9092&quot;]
  topic: &quot;logs-prod&quot;
  partition.hash:
    reachable_only: true
  required_acks: 1
  compression: gzip
</code></pre>
<h3>3.3 Logstash Pipeline 示例</h3>
<p>Logstash 消费 Kafka，解析 JSON，统一时间戳，删除敏感字段，按环境和服务写 Elasticsearch Data Stream。</p>
<pre><code class="language-ruby">input {
  kafka {
    bootstrap_servers =&gt; &quot;kafka-01:9092,kafka-02:9092&quot;
    topics =&gt; [&quot;logs-prod&quot;]
    group_id =&gt; &quot;logstash-prod-v1&quot;
    codec =&gt; json
    consumer_threads =&gt; 4
  }
}

filter {
  date {
    match =&gt; [&quot;timestamp&quot;, &quot;ISO8601&quot;]
    target =&gt; &quot;@timestamp&quot;
    timezone =&gt; &quot;UTC&quot;
  }

  mutate {
    rename =&gt; { &quot;service.name&quot; =&gt; &quot;[service][name]&quot; }
    rename =&gt; { &quot;service.version&quot; =&gt; &quot;[service][version]&quot; }
    rename =&gt; { &quot;deployment.environment&quot; =&gt; &quot;[deployment][environment]&quot; }
    remove_field =&gt; [&quot;password&quot;, &quot;token&quot;, &quot;authorization&quot;, &quot;cookie&quot;]
  }

  if [level] == &quot;DEBUG&quot; and [deployment][environment] == &quot;prod&quot; {
    drop {}
  }
}

output {
  elasticsearch {
    hosts =&gt; [&quot;https://es-01:9200&quot;, &quot;https://es-02:9200&quot;]
    data_stream =&gt; &quot;true&quot;
    data_stream_type =&gt; &quot;logs&quot;
    data_stream_dataset =&gt; &quot;app&quot;
    data_stream_namespace =&gt; &quot;%{[deployment][environment]}&quot;
    user =&gt; &quot;${ES_USER}&quot;
    password =&gt; &quot;${ES_PASSWORD}&quot;
    ssl_certificate_authorities =&gt; [&quot;/etc/logstash/certs/ca.crt&quot;]
  }
}
</code></pre>
<h3>3.4 索引模板、Data Stream 和 ILM</h3>
<p>Elasticsearch 用 Data Stream 管理时间序列日志比较顺。背后是隐藏索引和滚动策略。ILM 管热、温、冷、删除。日志保留期按合规和成本定。热层 7 天，温层 30 天，冷层 90 天，删除 180 天，是常见起点。具体看业务。</p>
<p>Elasticsearch 官方文档说明 ILM 可以按索引年龄、大小、文档数滚动。Data Stream 适合追加写日志。模板里限制字段数，防止 mapping explosion。（参考：<a href="https://www.elastic.co/guide/en/elasticsearch/reference/current/index-lifecycle-management.html">Elasticsearch ILM</a>）</p>
<pre><code class="language-json">PUT _ilm/policy/logs-app-180d
{
  &quot;policy&quot;: {
    &quot;phases&quot;: {
      &quot;hot&quot;: {
        &quot;min_age&quot;: &quot;0ms&quot;,
        &quot;actions&quot;: {
          &quot;rollover&quot;: {
            &quot;max_primary_shard_size&quot;: &quot;30gb&quot;,
            &quot;max_age&quot;: &quot;1d&quot;
          },
          &quot;set_priority&quot;: { &quot;priority&quot;: 100 }
        }
      },
      &quot;warm&quot;: {
        &quot;min_age&quot;: &quot;7d&quot;,
        &quot;actions&quot;: {
          &quot;set_priority&quot;: { &quot;priority&quot;: 50 },
          &quot;forcemerge&quot;: { &quot;max_num_segments&quot;: 1 }
        }
      },
      &quot;cold&quot;: {
        &quot;min_age&quot;: &quot;30d&quot;,
        &quot;actions&quot;: {
          &quot;set_priority&quot;: { &quot;priority&quot;: 10 }
        }
      },
      &quot;delete&quot;: {
        &quot;min_age&quot;: &quot;180d&quot;,
        &quot;actions&quot;: { &quot;delete&quot;: {} }
      }
    }
  }
}
</code></pre>
<pre><code class="language-json">PUT _index_template/logs-app-template
{
  &quot;index_patterns&quot;: [&quot;logs-app-*&quot;],
  &quot;data_stream&quot;: {},
  &quot;template&quot;: {
    &quot;settings&quot;: {
      &quot;index.lifecycle.name&quot;: &quot;logs-app-180d&quot;,
      &quot;index.mapping.total_fields.limit&quot;: 2000
    },
    &quot;mappings&quot;: {
      &quot;dynamic&quot;: &quot;strict&quot;,
      &quot;properties&quot;: {
        &quot;@timestamp&quot;: { &quot;type&quot;: &quot;date&quot; },
        &quot;level&quot;: { &quot;type&quot;: &quot;keyword&quot; },
        &quot;message&quot;: { &quot;type&quot;: &quot;text&quot; },
        &quot;service&quot;: {
          &quot;properties&quot;: {
            &quot;name&quot;: { &quot;type&quot;: &quot;keyword&quot; },
            &quot;version&quot;: { &quot;type&quot;: &quot;keyword&quot; }
          }
        },
        &quot;deployment&quot;: {
          &quot;properties&quot;: {
            &quot;environment&quot;: { &quot;type&quot;: &quot;keyword&quot; }
          }
        },
        &quot;trace_id&quot;: { &quot;type&quot;: &quot;keyword&quot; },
        &quot;span_id&quot;: { &quot;type&quot;: &quot;keyword&quot; },
        &quot;http&quot;: {
          &quot;properties&quot;: {
            &quot;method&quot;: { &quot;type&quot;: &quot;keyword&quot; },
            &quot;route&quot;: { &quot;type&quot;: &quot;keyword&quot; },
            &quot;status_code&quot;: { &quot;type&quot;: &quot;integer&quot; }
          }
        },
        &quot;duration_ms&quot;: { &quot;type&quot;: &quot;long&quot; }
      }
    }
  },
  &quot;priority&quot;: 200
}
</code></pre>
<h3>3.5 Kibana 查询和 DSL</h3>
<p>Kibana 的 KQL 适合日常查。复杂聚合走 DSL。比如查支付服务 5xx 错误按路由聚合。</p>
<pre><code class="language-json">GET logs-app-*/_search
{
  &quot;size&quot;: 0,
  &quot;query&quot;: {
    &quot;bool&quot;: {
      &quot;filter&quot;: [
        { &quot;term&quot;: { &quot;service.name&quot;: &quot;payment-api&quot; } },
        { &quot;term&quot;: { &quot;deployment.environment&quot;: &quot;prod&quot; } },
        { &quot;range&quot;: { &quot;@timestamp&quot;: { &quot;gte&quot;: &quot;now-1h&quot; } } },
        { &quot;range&quot;: { &quot;http.status_code&quot;: { &quot;gte&quot;: 500 } } }
      ]
    }
  },
  &quot;aggs&quot;: {
    &quot;by_route&quot;: {
      &quot;terms&quot;: { &quot;field&quot;: &quot;http.route&quot;, &quot;size&quot;: 20 },
      &quot;aggs&quot;: {
        &quot;p95_duration&quot;: {
          &quot;percentiles&quot;: { &quot;field&quot;: &quot;duration_ms&quot;, &quot;percents&quot;: [95] }
        }
      }
    }
  }
}
</code></pre>
<h3>3.6 ELK 运维坑</h3>
<p>Mapping explosion 很常见。业务把整个 JSON 请求体写进日志，Elasticsearch 动态映射出几千字段。字段上限一碰，写入失败。模板里用 <code>dynamic: strict</code> 或 <code>dynamic: false</code>，请求体放 <code>flattened</code> 或文本字段。Elasticsearch mapping 文档对动态映射有说明。（参考：<a href="https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping.html">Elasticsearch Mapping</a>）</p>
<p>分片不是越多越好。小索引一堆分片会拖垮集群。单分片 30GB 到 50GB 是常见经验，按查询和保留调整。副本至少 1。写入高峰期 <code>refresh_interval</code> 可以调大。Logstash 批量大小和 worker 数要压测。Kibana 大范围查询加时间范围，不要默认查半年。</p>
<h2>四、Loki 实践</h2>
<h3>4.1 Loki 的定位</h3>
<p>Loki 走“只索引标签，内容压缩存对象存储”的路线。成本低，查询靠标签选择器缩小范围，再扫描内容。它不擅长无标签全文检索海量历史数据。适合 Kubernetes 日志、Grafana 生态、成本敏感场景。Loki 官方架构文档把 Distributor、Ingester、Querier、Compactor 等组件职责写得很清楚。（参考：<a href="https://grafana.com/docs/loki/latest/get-started/architecture/">Loki Architecture</a>）</p>
<p>单二进制模式适合小团队。微服务模式适合大流量。后端存储用 S3、MinIO、GCS、Azure Blob。索引用 TSDB 或 BoltDB。生产关注写入限流、查询并发、chunk 缓存、compactor 保留策略。</p>
<h3>4.2 标签设计：低基数</h3>
<p>Loki 标签决定 stream。每个标签组合是一个 stream。<code>service_name</code>、<code>deployment_environment</code>、<code>cluster</code>、<code>namespace</code>、<code>level</code> 这类低基数字段可做标签。<code>pod</code>、<code>container_id</code>、<code>request_id</code>、<code>user_id</code> 不要做标签。高基数标签会让 index 和 stream 数量爆炸。</p>
<p>Loki 日志内容里放结构化 JSON。查询时用 <code>| json</code> 解析字段再过滤。标签只用来定位大范围。Grafana Loki 标签文档明确提醒高基数标签的风险。（参考：<a href="https://grafana.com/docs/loki/latest/get-started/labels/">Grafana Loki Labels</a>）</p>
<h3>4.3 Promtail 配置示例</h3>
<p>下面配置采集 Kubernetes Pod 日志，JSON 解析，时间戳解析，补低基数标签，保留高基数字段在日志内容里。</p>
<pre><code class="language-yaml">server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /var/lib/promtail/positions.yaml

clients:
  - url: http://loki-gateway:3100/loki/api/v1/push
    tenant_id: prod

scrape_configs:
  - job_name: kubernetes-pods
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: ['__meta_kubernetes_namespace']
        target_label: namespace
      - source_labels: ['__meta_kubernetes_pod_label_app']
        target_label: app
      - source_labels: ['__meta_kubernetes_pod_name']
        target_label: pod
      - source_labels: ['__meta_kubernetes_pod_container_name']
        target_label: container
      - source_labels: ['__meta_kubernetes_pod_node_name']
        target_label: node
    pipeline_stages:
      - json:
          expressions:
            timestamp: timestamp
            level: level
            service_name: service.name
            service_version: service.version
            environment: deployment.environment
            trace_id: trace_id
            span_id: span_id
            message: message
      - timestamp:
          source: timestamp
          format: RFC3339Nano
      - labels:
          level:
          service_name:
          environment:
      - output:
          source: message
</code></pre>
<h3>4.4 Alloy 采集示例</h3>
<p>Grafana Alloy 是新采集器，兼容 Promtail 配置思路。下面只是片段，展示 <code>loki.write</code> 和 <code>loki.source.file</code>。生产用 Kubernetes 发现和 pipeline 处理。Alloy 文档有完整配置参考。（参考：<a href="https://grafana.com/docs/alloy/latest/">Grafana Alloy 文档</a>）</p>
<pre><code class="language-hcl">loki.write &quot;default&quot; {
  endpoint {
    url = &quot;http://loki-gateway:3100/loki/api/v1/push&quot;
  }
}

loki.source.file &quot;app&quot; {
  targets = [
    { __path__ = &quot;/var/log/pods/*/*/*.log&quot;, job = &quot;app&quot; },
  ]
  forward_to = [loki.process.app.receiver]
}

loki.process &quot;app&quot; {
  stage.json {
    expressions = {
      level = &quot;level&quot;,
      service_name = &quot;service.name&quot;,
      message = &quot;message&quot;,
    }
  }
  stage.labels {
    values = {
      level = &quot;&quot;,
      service_name = &quot;&quot;,
    }
  }
  forward_to = [loki.write.default.receiver]
}
</code></pre>
<h3>4.5 LogQL 查询</h3>
<p>LogQL 分日志查询和指标查询。先选标签，再过滤内容。不要写 <code>{namespace=&quot;prod&quot;}</code> 然后全量扫。加服务、级别、时间范围。解析 JSON 后过滤字段。</p>
<pre><code class="language-logql"># 最近 30 分钟 payment-api 的错误日志
{namespace=&quot;prod&quot;, service_name=&quot;payment-api&quot;, level=&quot;ERROR&quot;}
| json
| line_format &quot;{{.timestamp}} {{.message}} trace={{.trace_id}}&quot;

# 按 trace_id 查整条链路
{namespace=&quot;prod&quot;}
| json
| trace_id=&quot;4bf92f3577b34da6a3ce929d0e0e4736&quot;

# 统计 5xx 日志速率
sum by (service_name) (
  rate(
    {namespace=&quot;prod&quot;} | json | http_status_code &gt;= 500 [5m]
  )
)

# 提取耗时 P95
quantile_over_time(0.95,
  {namespace=&quot;prod&quot;, service_name=&quot;payment-api&quot;}
  | json
  | unwrap duration_ms [5m]
)
</code></pre>
<h3>4.6 保留策略和 compactor</h3>
<p>Loki 的保留靠 compactor。按租户、stream 设置 retention。对象存储生命周期也能配合。保留策略要写成配置，不要靠人删。Loki 官方保留文档说明 compactor 的 <code>retention_enabled</code>、<code>delete_request_store</code> 等配置。（参考：<a href="https://grafana.com/docs/loki/latest/operations/storage/retention/">Loki Retention</a>）</p>
<pre><code class="language-yaml">limits_config:
  retention_period: 720h
  per_stream_rate_limit: 32MB
  per_stream_rate_limit_burst: 64MB
  ingestion_rate_mb: 32
  ingestion_burst_size_mb: 64
  max_query_series: 1000
  max_query_parallelism: 32

compactor:
  working_directory: /loki/compactor
  retention_enabled: true
  delete_request_store: s3
  compaction_interval: 10m
  retention_delete_delay: 2h
</code></pre>
<h3>4.7 Grafana 告警</h3>
<p>Loki 告警通常走 Grafana Alerting。用 LogQL 指标查询做条件。比如 5 分钟错误日志数超过阈值。</p>
<pre><code class="language-yaml">apiVersion: 1
groups:
  - name: log-alerts
    rules:
      - uid: payment-error-rate
        title: payment-api error logs high
        condition: A
        data:
          - refId: A
            relativeTimeRange:
              from: 600
              to: 0
            datasourceUid: loki-prod
            model:
              expr: |
                sum(rate({namespace=&quot;prod&quot;, service_name=&quot;payment-api&quot;, level=&quot;ERROR&quot;}[5m]))
              instant: true
              range: false
        noDataState: NoData
        execErrState: Error
        for: 5m
        annotations:
          summary: &quot;payment-api ERROR 日志速率过高&quot;
          description: &quot;最近 5 分钟 payment-api ERROR 日志速率超过阈值&quot;
        labels:
          severity: page
          team: payment
</code></pre>
<h3>4.8 Loki 性能坑</h3>
<p>Stream 爆炸是第一坑。高基数标签、动态标签值、每请求一个标签，都会制造大量 stream。Ingester 内存上去，查询变慢。标签值要有限枚举。租户隔离要规划。查询并发和单查询扫描量要限制。<code>max_query_series</code>、<code>max_query_parallelism</code>、<code>split_queries_by_interval</code> 都要按集群调。</p>
<p>第二个坑是乱用正则。<code>|~ &quot;.*error.*&quot;</code> 会扫大量内容。先标签定位，再 <code>|=</code> 字面量过滤，最后 <code>|~</code> 正则。时间范围能小就小。Grafana 面板默认时间范围别设半年。查询失败看 Loki 的 querier 指标和日志，别只看 Grafana 报错。</p>
<h2>五、ELK 和 Loki 怎么选</h2>
<table>
<thead>
<tr>
<th>维度</th>
<th>ELK</th>
<th>Loki</th>
</tr>
</thead>
<tbody>
<tr>
<td>索引方式</td>
<td>全文索引，字段可聚合</td>
<td>只索引标签，内容压缩扫描</td>
</tr>
<tr>
<td>查询能力</td>
<td>强，DSL、聚合、全文检索</td>
<td>够用，LogQL 偏日志和指标</td>
</tr>
<tr>
<td>成本</td>
<td>存储和计算成本高</td>
<td>对象存储成本低</td>
</tr>
<tr>
<td>运维复杂度</td>
<td>较高，分片、副本、ILM、JVM</td>
<td>中等，标签、stream、compactor</td>
</tr>
<tr>
<td>适合场景</td>
<td>审计、复杂检索、安全分析、业务分析</td>
<td>K8s 日志、Grafana 生态、成本敏感</td>
</tr>
<tr>
<td>标签/索引坑</td>
<td>mapping explosion、分片过多</td>
<td>高基数标签、stream 爆炸</td>
</tr>
<tr>
<td>告警</td>
<td>Kibana Alerting / Elastic Alerting</td>
<td>Grafana Alerting</td>
</tr>
<tr>
<td>生态</td>
<td>Elastic Stack 完整</td>
<td>Grafana + Prometheus + Tempo 联动</td>
</tr>
</tbody>
</table>
<p>选型看约束。合规审计、全文检索、复杂聚合、安全分析，ELK 更合适。Kubernetes 全量日志、成本敏感、已经用 Grafana，Loki 更顺手。混合架构也常见：全量日志进 Loki，错误和审计日志进 Elasticsearch。不要为了统一而统一。查询需求、保留期、预算、团队技能一起算。</p>
<h2>六、落地路线图</h2>
<h3>6.1 第一周：字段和日志库</h3>
<p>定字段表。改统一日志库。应用输出 JSON 行。时间戳 UTC。trace_id/span_id 注入。敏感字段脱敏。生产 DEBUG 关闭。选两个服务试点。验收看字段完整率、JSON 解析失败率、日志量变化。</p>
<h3>6.2 第二周：采集和缓冲</h3>
<p>搭测试环境采集链路。Filebeat 或 Promtail 上 DaemonSet。配置磁盘缓冲和 positions 持久化。Kafka 可选。压测日志峰值。验证 Agent 重启不丢日志。验证后端故障时缓冲不爆盘。</p>
<h3>6.3 第三周：存储、索引、标签</h3>
<p>ELK 建 Data Stream、模板、ILM。Loki 建租户、limits、retention、compactor。确定索引/标签规范。做查询看板。验证常见排障查询：按服务、按级别、按 trace_id、按错误类型、按 HTTP 状态码。</p>
<h3>6.4 第四周：告警和值班</h3>
<p>配置 ERROR 速率、采集延迟、丢弃率、存储写入失败告警。告警要能行动。每条告警有 runbook。值班同学演练一次。告警风暴要限流。静默规则要有过期时间。</p>
<h3>6.5 迁移和双写</h3>
<p>老日志系统迁移不要一刀切。新链路双写一段时间。对比日志量、字段、延迟。确认查询覆盖后排旧链路。保留回滚窗口。迁移期间标记 <code>pipeline_version</code>，方便对比。</p>
<h3>6.6 验收指标</h3>
<p>采集延迟 P95 小于 30 秒。日志丢失率小于 0.1%。JSON 解析失败率小于 0.5%。查询 P95 小于 5 秒。单位日志成本按月统计。MTTR 对比上线前下降。告警准确率大于 80%。这些指标进周报，不靠感觉。</p>
<h2>七、常见坑清单</h2>
<p>多行堆栈被拆散。时间戳时区混用。字段名一会儿 <code>service</code> 一会儿 <code>service_name</code>。ERROR 泛滥。trace_id 只在入口服务有。请求体整段进日志。高基数标签进 Loki。动态字段进 Elasticsearch。Logstash Grok 正则回溯爆炸。Filebeat registry 没挂盘。Promtail positions 丢失。Kafka 分区少导致消费瓶颈。Elasticsearch 分片过多。ILM 没生效。Loki compactor 没开 retention。查询不带时间范围。Grafana 面板查半年。告警没有 runbook。日志保留期和合规冲突。</p>
<p>这些坑不新。每个都能在上线前用清单挡掉。日志平台不是装完就结束。它是持续治理。字段、采样、保留、告警每季度复盘一次。</p>
<h2>八、结尾：日志是产品，不是垃圾桶</h2>
<p>日志规范先于平台。字段稳定，采集才稳。采集链路要有缓冲和背压。ELK 强在检索和聚合，Loki 强在成本和云原生集成。选型看查询需求、保留期、预算、团队能力。代码示例能抄，字段契约和运维习惯抄不走。先把一行 JSON 写对，再谈集群规模。</p>