<h1>技术文档写作：README、API 文档与架构决策记录</h1>
<p>文档不是代码的附属品。它参与协作，参与交付，也参与事故排查。一个仓库能不能被新人跑起来，一个 API 能不能被外部团队安全接入，一个架构选择半年后还能不能解释清楚，往往不取决于代码写得多漂亮，而取决于文档有没有放在正确的位置、写给正确的人、跟着代码一起维护。</p>
<p>README、API 文档、架构决策记录（ADR）经常被混在一起讨论。它们不是同一种东西。README 解决“我第一次来，这东西是什么，我怎么跑起来”。API 文档解决“你要按什么契约调用我，出错时我会怎么返回”。ADR 解决“当时为什么选这个方案，放弃了什么，后面谁要承担后果”。三份文档的读者不同，生命周期不同，写作方式也不同。把它们写成同一种风格，通常会失败。</p>
<p>先把结论放在前面：README 要短、可执行、持续更新；API 文档要契约化、可验证、示例能跑；ADR 要少而准、不可篡改、能追溯。三件事都做，研发流程不会自动变好；三件事都不做，团队会在某个时间点集中还债。</p>
<h2>一、README：仓库门口的那块牌子</h2>
<h3>README 的第一读者不是领导</h3>
<p>很多 README 一上来写项目愿景、团队介绍、未来规划。真正打开仓库的人通常只想知道四件事：这是什么，能不能解决我的问题，怎么装，怎么验证它真的能跑。GitHub 会把 README 渲染在仓库首页，它天然承担“第一屏”的职责。第一屏写不清，后面的文档再完整也很难被看到。参考：<a href="https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes">GitHub 文档：关于 README</a>。</p>
<p>一个可用的 README 开头应该包含项目名、一句话定位、当前状态、最小运行条件。状态要具体，不要写“生产可用”四个字就结束。写清楚支持哪些版本、依赖什么运行时、有没有破坏性变更、维护者是否接受外部 PR。读者需要判断风险，不是来听口号的。</p>
<h3>最短可用结构</h3>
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
<br>https://ej.iisxzf.cn/README 不需要写成手册。它需要覆盖第一次成功运行所需的信息。常见结构包括：项目名与一句话说明、状态徽章、安装、最小示例、配置、常见问题、贡献方式、许可证。Make a README 把这套结构讲得很直接：README 应该告诉别人项目做什么、为什么有用、怎么开始、从哪里获得帮助。参考：<a href="https://www.makeareadme.com/">Make a README</a>、<a href="https://github.com/RichardLitt/standard-readme">Standard Readme</a>。</p>
<p>下面是一个偏工程化的 README 骨架。它不是唯一答案，但比“项目介绍 + 截图 + 联系方式”更容易维护。</p>
<pre><code class="language-markdown"># order-sync

把上游订单事件同步到本地订单库。支持幂等重放、失败重试、死信队列。

 状态

- 当前版本：v2.4.x
- 运行环境：Go 1.22+、PostgreSQL 15+
- 维护状态：接受 bug 修复，暂不接受新功能 PR
- 兼容性：v2 不兼容 v1 的 webhook 载荷

 快速开始

```bash
cp .env.example .env
docker compose up -d postgres
make migrate
make run
</code></pre>
<p>验证：</p>
<pre><code class="language-bash">curl -s http://localhost:8080/healthz
# {&quot;status&quot;:&quot;ok&quot;,&quot;version&quot;:&quot;2.4.1&quot;}
</code></pre>
<h2>配置</h2>
<table>
<thead>
<tr>
<th>变量</th>
<th>必填</th>
<th>默认值</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>DATABASE_URL</code></td>
<td>是</td>
<td>无</td>
<td>PostgreSQL 连接串</td>
</tr>
<tr>
<td><code>SYNC_BATCH_SIZE</code></td>
<td>否</td>
<td><code>100</code></td>
<td>单批处理事件数</td>
</tr>
<tr>
<td><code>RETRY_MAX_ATTEMPTS</code></td>
<td>否</td>
<td><code>8</code></td>
<td>失败重试上限</td>
</tr>
</tbody>
</table>
<h2>常见问题</h2>
<h3>启动时报 <code>relation &quot;orders&quot; does not exist</code></h3>
<p>先执行 <code>make migrate</code>。迁移脚本在 <code>migrations/</code> 下。</p>
<h3>本地没有 PostgreSQL</h3>
<p>使用 <code>docker compose up -d postgres</code>。不要直接改生产连接串。</p>
<h2>贡献</h2>
<p>提交前运行 <code>make check</code>。PR 需要说明变更范围、验证命令、是否影响 API 契约。</p>
<h2>许可证</h2>
<p>MIT。见 <a href="LICENSE">LICENSE</a>。</p>
<pre><code>
 快速开始必须可复制

“快速开始”不是给人看的装饰。它应该能被复制到终端里执行。命令要完整，版本要明确，预期输出要写出来。很多 README 只写 `npm install`，却不写 Node 版本、包管理器、环境变量、数据库初始化、迁移命令。新人照做失败，只能去翻 issue 或问人。

一个实用做法：在 CI 里增加一个“README smoke test”。用干净容器执行 README 里的命令，检查退出码和关键输出。命令会过期，链接会失效，截图会过时，只有被执行的命令才有机会保持正确。

 配置说明要写默认值和风险

配置表格比散落在段落里的说明更好维护。每个变量写清楚：是否必填、默认值、类型、影响范围、是否包含敏感信息。环境变量管理可以参考 12-Factor App 的配置原则：配置放在环境中，不写进代码。参考：[12-Factor App：Config](https://12factor.net/config)。

敏感配置不要给示例真值。用 `CHANGE_ME`、`replace-with-token` 这类占位符。README 里出现真实密钥是事故，不是小问题。示例文件 `.env.example` 要跟代码里的读取逻辑保持一致，最好由测试或启动校验兜底。

 贡献指南和行为准则不是形式主义

项目只要接受外部贡献，就需要写清楚提交路径：issue 模板、PR 模板、分支策略、代码风格、测试要求、评审时限。Contributor Covenant 提供了行为准则模板，GitHub 也支持在仓库中展示贡献指南。参考：[Contributor Covenant](https://www.contributor-covenant.org/)、[GitHub 文档：贡献指南](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/setting-guidelines-for-repository-contributors)。

贡献指南不要写成法律条文。写清楚“提交前跑什么”“PR 描述里写什么”“什么情况会被拒绝”就够了。维护者时间有限，模糊的贡献流程会把成本转嫁给第一次提交的人。

 许可证、版本和变更日志

README 底部要有许可证入口。没有许可证，别人不知道能不能用。Choose a License 可以帮助选择常见开源许可证。参考：[Choose a License](https://choosealicense.com/)。

版本号建议遵循 Semantic Versioning。破坏性变更、新增功能、修复补丁要有清晰边界。变更日志遵循 Keep a Changelog 的结构，把 Added、Changed、Deprecated、Removed、Fixed、Security 分开。参考：[Semantic Versioning](https://semver.org/)、[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)。

README 不需要复制完整变更日志。它应该链接到 `CHANGELOG.md`，并在版本状态里说明当前大版本是否仍在维护。读者关心的是“我现在用的版本有没有坑”，不是所有历史提交。

 README 的常见反模式

第一种反模式：把 README 写成宣传页。大量截图、口号、架构愿景，缺少安装和验证命令。第二种反模式：假设读者知道上下文。直接写 `make dev`，却不说明依赖什么工具链。第三种反模式：示例过期。代码已经改成异步，README 还在写同步调用。第四种反模式：链接堆砌。几十个外部链接，没有一个说明为什么点进去。

修法不复杂。每次修 bug、加功能、改配置，把 README 相关段落纳入同一个 PR。README 的变更应该跟代码变更一起评审。文档不是发布前最后补的作业，它是变更的一部分。

 二、API 文档：把口头约定变成契约

 API 文档的读者不止外部开发者

API 文档的第一读者可能是调用方，也可能是 SDK 维护者、测试工程师、支持团队、未来的接手人。文档要回答的问题很具体：端点是什么、方法是什么、认证怎么做、请求参数有哪些、响应结构是什么、错误怎么表示、分页怎么翻、限流怎么触发、版本怎么升级、字段什么时候废弃。Google API Design Guide 和 Microsoft REST API Guidelines 都强调一致性、资源导向设计和可预测的错误语义。参考：[Google API Design Guide](https://cloud.google.com/apis/design)、[Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md)。

API 文档不是字段字典。字段字典只告诉你“有什么”，不告诉你“怎么用”。一个可用的 API 文档应该让调用方在不读源码的情况下完成一次成功调用，并且知道失败后怎么处理。

 契约优先，不是文档后补

API 文档最怕“实现改完再补文档”。补出来的文档通常只覆盖 happy path。更稳的做法是契约优先：先写 OpenAPI 描述，再生成文档、客户端、mock server、契约测试。OpenAPI Specification 是当前常见的 REST API 描述格式，Swagger 工具链可以围绕它做渲染、校验和代码生成。参考：[OpenAPI Specification](https://spec.openapis.org/oas/latest.html)、[Swagger 文档：关于规范](https://swagger.io/docs/specification/about/)。

下面是一段 OpenAPI 片段。它同时描述端点、参数、响应和错误。文档工具可以渲染它，测试可以校验它，客户端可以生成它。

```yaml
openapi: 3.1.0
info:
  title: Order Sync API
  version: 2.4.0
  description: 订单事件同步接口。所有时间字段使用 RFC 3339 UTC。
servers:
  - url: https://api.example.com/v2
paths:
  /orders/{orderId}:
    get:
      operationId: getOrder
      summary: 获取订单
      parameters:
        - name: orderId
          in: path
          required: true
          schema:
            type: string
            pattern: '^ord_[a-zA-Z0-9]{12}$'
      responses:
        '200':
          description: 订单存在
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Order'
        '404':
          description: 订单不存在
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/Problem'
        '429':
          description: 触发限流
          headers:
            Retry-After:
              schema:
                type: integer
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/Problem'
components:
  schemas:
    Order:
      type: object
      required: [id, status, createdAt]
      properties:
        id:
          type: string
          example: ord_7f3k9x2m1q8p
        status:
          type: string
          enum: [pending, paid, shipped, cancelled]
        createdAt:
          type: string
          format: date-time
          example: '2025-03-01T08:30:00Z'
    Problem:
      type: object
      required: [type, title, status, detail]
      properties:
        type:
          type: string
          format: uri
          example: https://api.example.com/problems/order-not-found
        title:
          type: string
          example: Order not found
        status:
          type: integer
          example: 404
        detail:
          type: string
          example: Order ord_7f3k9x2m1q8p does not exist.
        instance:
          type: string
          format: uri
          example: /orders/ord_7f3k9x2m1q8p
</code></pre>
<h3>示例要能跑，错误示例也要能跑</h3>
<p>API 文档里的示例经常是伪代码：<code>curl -H &quot;Authorization: Bearer &lt;token&gt;&quot; ...</code>，然后没有说明 token 从哪里来。调用方复制后失败，文档就失去信任。示例要包含认证获取方式、最小请求、成功响应、常见错误响应。敏感值用占位符，但占位符要说明替换规则。</p>
<pre><code class="language-bash"># 1. 获取访问令牌（示例使用 client credentials）
TOKEN=$(curl -s -X POST https://auth.example.com/oauth/token \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'grant_type=client_credentials' \
  -d 'client_id=YOUR_CLIENT_ID' \
  -d 'client_secret=YOUR_CLIENT_SECRET' \
  | jq -r '.access_token')

# 2. 调用订单接口
curl -s https://api.example.com/v2/orders/ord_7f3k9x2m1q8p \
  -H &quot;Authorization: Bearer ${TOKEN}&quot; \
  -H 'Accept: application/json'
</code></pre>
<p>错误示例同样重要。调用方需要知道 400、401、403、404、409、429、5xx 分别代表什么，哪些可以重试，哪些不能。最好给出机器可读的错误码和人类可读的修复建议。Stripe 的 API 文档在示例、错误说明和可操作性上常被拿来参考。参考：<a href="https://docs.stripe.com/api">Stripe API 文档</a>。</p>
<h3>错误格式要统一</h3>
<p>错误响应最忌讳每个端点一套结构。有的返回 <code>{&quot;error&quot;:&quot;not found&quot;}</code>，有的返回 <code>{&quot;code&quot;:404,&quot;message&quot;:&quot;...&quot;}</code>，有的直接返回 HTML。调用方要写一堆分支，支持团队也无法排查。</p>
<p>HTTP API 可以使用 RFC 9457 Problem Details 作为错误格式基线。它定义了 <code>type</code>、<code>title</code>、<code>status</code>、<code>detail</code>、<code>instance</code> 等字段，允许扩展。参考：<a href="https://www.rfc-editor.org/rfc/rfc9457.html">RFC 9457：Problem Details for HTTP APIs</a>。</p>
<pre><code class="language-json">{
  &quot;type&quot;: &quot;https://api.example.com/problems/order-not-found&quot;,
  &quot;title&quot;: &quot;Order not found&quot;,
  &quot;status&quot;: 404,
  &quot;detail&quot;: &quot;Order ord_7f3k9x2m1q8p does not exist.&quot;,
  &quot;instance&quot;: &quot;/orders/ord_7f3k9x2m1q8p&quot;,
  &quot;traceId&quot;: &quot;4bf92f3577b34da6a3ce929d0e0e4736&quot;
}
</code></pre>
<p>错误文档要写清楚：错误码、HTTP 状态、触发条件、是否可重试、调用方应该采取什么动作。不要只写“参数错误”。参数错误是现象，不是修复建议。</p>
<h3>分页、过滤、排序要有固定约定</h3>
<p>分页参数每个端点都不一样，是 API 文档的常见债务。团队可以选 offset/limit，也可以选 cursor。关键是一致。Google API Design Guide 推荐使用标准列表参数和可预测的响应结构。参考：<a href="https://cloud.google.com/apis/design/design_patterns#list_pagination">Google API Design Guide：列表</a>。</p>
<p>一个简单约定：列表响应包含 <code>items</code>、<code>nextPageToken</code>、<code>totalSize</code>（可选）。过滤参数用 <code>filter</code>，排序用 <code>orderBy</code>。文档写清楚允许的字段、最大页大小、默认页大小、超出限制时的行为。调用方不需要猜。</p>
<h3>版本与弃用策略</h3>
<p>API 版本策略要在文档里写清楚。URL 版本、Header 版本、媒体类型版本各有取舍。比“用哪个”更重要的是“什么时候升级、旧版本维护多久、弃用怎么通知”。Microsoft REST API Guidelines 对版本和弃用有较详细讨论。参考：<a href="https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md#versioning">Microsoft REST API Guidelines：版本</a>。</p>
<p>弃用公告至少包含：废弃字段或端点、替代方案、生效日期、移除日期、迁移示例。只在 changelog 里写一句“deprecated”不够。调用方需要时间改代码。</p>
<h3>认证、授权和限流</h3>
<p>认证文档要说明支持哪些流程、token 生命周期、刷新方式、scope 含义。OAuth 2.0 是常见授权框架，OAuth.net 提供了规范入口和资料。参考：<a href="https://oauth.net/2/">OAuth 2.0</a>。</p>
<p>限流文档要说明维度：按 IP、按 token、按租户、按端点。返回 429 时带 <code>Retry-After</code>。文档要给调用方重试建议，包含指数退避和抖动。只写“有限流”没有用，调用方无法设计重试策略。</p>
<h3>API 文档的反模式</h3>
<p>只列字段不写示例，是字段字典，不是文档。只写成功响应不写错误，调用方上线后才发现异常路径。示例使用假域名和假 token，却不说明替换方式。文档与实现脱节，端点已经下线，文档还写着可用。版本变更没有迁移说明，调用方只能读 diff。</p>
<p>修法：把 OpenAPI 文件纳入代码评审；用 Spectral 或 Redocly 做 lint；用契约测试校验实现和描述一致；把示例放进可执行测试。参考：<a href="https://stoplight.io/open-source/spectral">Spectral</a>、<a href="https://redocly.com/docs/cli/">Redocly CLI</a>。</p>
<h2>三、架构决策记录：把“为什么”留在仓库里</h2>
<h3>ADR 记录的是决策，不是设计文档</h3>
<p>架构决策记录（Architecture Decision Record）用来记录一个重要决策的上下文、选项、决定和后果。Michael Nygard 在 2011 年写的文章把这个实践讲得很清楚：每个 ADR 描述一个决策，状态可以变化，旧记录不重写，新决策用新记录取代旧记录。参考：<a href="https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions">Michael Nygard：Documenting Architecture Decisions</a>。</p>
<p>ADR 不是设计文档。设计文档可以很长，包含架构图、接口细节、部署方案。ADR 应该短，回答“为什么选 A 不选 B，选完之后我们接受什么代价”。设计文档可以链接 ADR，ADR 也可以链接设计文档。两者不要互相替代。</p>
<h3>什么时候需要写 ADR</h3>
<p>不是每个 PR 都需要 ADR。适合写 ADR 的场景：引入新的基础设施、改变数据存储方案、确定跨服务通信协议、选择认证授权模型、改变部署拓扑、接受一个难以回滚的技术债、跨团队接口约定。AWS 的架构决策记录指南建议把决策上下文、后果和替代方案记录下来，方便后续审计和复盘。参考：<a href="https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html">AWS 架构决策记录指南</a>。</p>
<p>判断标准可以很直接：这个决定半年后会不会有人问“当时为什么这么干”；如果会，就写。这个决定会不会限制后续选择；如果会，就写。这个决定涉及成本、风险、合规或跨团队协作；如果会，就写。</p>
<h3>一个够用的 ADR 模板</h3>
<p>ADR 模板不需要复杂。标题、状态、日期、上下文、决策、后果、替代方案、参考材料，基本够用。ADR GitHub 组织维护了模板和示例，可以作为起点。参考：<a href="https://github.com/architecture-decision-records">ADR GitHub 组织</a>。</p>
<pre><code class="language-markdown"># ADR-0007：订单事件使用 Kafka 而不是数据库轮询

- 状态：Accepted
- 日期：2025-03-12
- 决策者：订单平台组、SRE、安全团队
- 相关链接：RFC-142、设计文档 `docs/design/order-events.md`

 上下文

订单服务每天产生约 1200 万条状态变更事件。下游有履约、通知、风控、数据仓库四个消费者。
现有方案是下游每 30 秒轮询订单库。高峰期数据库 CPU 长期超过 75%，事件延迟中位数为 42 秒。
业务要求延迟中位数低于 5 秒，且消费者可以独立重放最近 7 天事件。

 决策

订单状态变更写入 Kafka。订单库事务提交后，通过 outbox 表投递事件。
消费者按 `orderId` 分区消费，至少一次语义。消费者必须实现幂等。

 后果

正面：延迟下降到秒级；消费者解耦；支持重放。
负面：增加 Kafka 运维成本；需要 outbox 清理任务；消费者必须处理重复事件。
风险：Kafka 集群故障时事件延迟上升。降级方案是暂停非关键消费者，保留订单主链路。

 替代方案

1. 继续数据库轮询，增加只读副本。成本较低，但延迟和数据库压力无法同时满足。
2. 使用云厂商托管消息队列。运维成本低，但跨云迁移和本地开发成本更高。
3. 直接双写订单库和消息队列。实现简单，但事务一致性差，故障时容易丢事件。

 参考

- RFC-142：订单事件延迟目标
- 压测报告：`docs/benchmarks/2025-02-order-events.md`
- Kafka 官方文档：https://kafka.apache.org/documentation/
</code></pre>
<h3>状态和编号要稳定</h3>
<p>ADR 文件通常按编号存放，例如 <code>docs/adr/0007-use-kafka-for-order-events.md</code>。状态至少包含 proposed、accepted、deprecated、superseded。决策被推翻时，不修改旧 ADR 的结论，新建一条 ADR，并在旧记录里标注 superseded by ADR-00xx。这样历史可追溯，读者能看到决策演变，而不是一份被反复改写的“最终真理”。</p>
<p>编号不需要全局唯一到公司级别。按仓库或领域编号即可。关键是不要复用编号，不要让链接失效。索引文件可以自动生成，避免手工维护。</p>
<h3>ADR 存放在哪里</h3>
<p>最稳的位置是跟代码同仓库，放在 <code>docs/adr/</code> 或 <code>adr/</code>。评审代码时一起评审 ADR。这样决策和实现不会分家。跨仓库的决策可以放在架构仓库，但要在相关代码仓库里链接过去。参考：<a href="https://www.thoughtworks.com/radar/techniques/lightweight-architecture-decision-records">Thoughtworks 技术雷达：轻量级架构决策记录</a>。</p>
<p>不要让 ADR 只存在于 Confluence 的某个角落里。文档平台当然可以用，但代码评审时看不到，更新就会滞后。ADR 的价值在于它跟变更靠得足够近。</p>
<h3>ADR 不是事后政治文件</h3>
<p>ADR 最容易变味的地方，是写成事后证明“我们当时很明智”的材料。好的 ADR 会写清楚限制条件、未知项、被放弃的选项和代价。它不追求正确，它追求可理解。半年后的人需要知道当时掌握了什么信息，而不是看一份完美叙事。</p>
<p>另一个反模式是只写“我们决定用 X”，不写上下文。没有上下文，读者无法判断这个决策今天是否仍然成立。技术选型会过时，业务约束会变化。ADR 要留下判断依据。</p>
<h3>自动生成 ADR 索引</h3>
<p>ADR 数量超过十几个以后，手工维护索引容易漏。可以用脚本扫描 <code>docs/adr/*.md</code>，提取标题、状态、日期，生成索引。下面是一个 Python 示例，够用即可。</p>
<pre><code class="language-python">from pathlib import Path
import re

ADR_DIR = Path(&quot;docs/adr&quot;)
OUT = ADR_DIR / &quot;README.md&quot;

rows = []
for path in sorted(ADR_DIR.glob(&quot;[0-9][0-9][0-9][0-9]-*.md&quot;)):
    text = path.read_text(encoding=&quot;utf-8&quot;)
    title = next(
        (line.lstrip(&quot;# &quot;).strip() for line in text.splitlines() if line.startswith(&quot;# &quot;)),
        path.stem,
    )
    status = re.search(r&quot;^-\s*状态：\s*(.+)$&quot;, text, re.MULTILINE)
    date = re.search(r&quot;^-\s*日期：\s*(.+)$&quot;, text, re.MULTILINE)
    rows.append(
        f&quot;| {path.name} | {title} | {status.group(1) if status else 'Unknown'} | &quot;
        f&quot;{date.group(1) if date else ''} |&quot;
    )

content = &quot;# 架构决策记录索引\n\n&quot;
content += &quot;| 文件 | 标题 | 状态 | 日期 |\n| --- | --- | --- | --- |\n&quot;
content += &quot;\n&quot;.join(rows) + &quot;\n&quot;
OUT.write_text(content, encoding=&quot;utf-8&quot;)
print(f&quot;wrote {OUT} with {len(rows)} records&quot;)
</code></pre>
<p>脚本不需要完美。它解决的是“索引忘了更新”的问题。索引生成可以放进 CI，检查工作区是否有未提交变更。</p>
<h2>四、把三类文档接进研发流程</h2>
<h3>文档即代码</h3>
<p>文档放在仓库里，跟代码一起评审、一起发布、一起回滚。这就是 docs-as-code 的核心。Write the Docs 对 docs-as-code 有系统介绍：使用版本控制、代码评审、自动化测试和持续集成来管理文档。参考：<a href="https://www.writethedocs.org/guide/docs-as-code/">Write the Docs：Docs as Code</a>。</p>
<p>docs-as-code 不等于“把 Markdown 提交到 Git 就完了”。它需要工具链：格式检查、链接检查、拼写检查、API 描述校验、预览构建。没有这些检查，文档会以稳定的速度腐烂。</p>
<h3>CI 里跑哪些检查</h3>
<p>一个轻量组合：markdownlint 检查 Markdown 格式；Vale 检查中文和英文写作风格；Spectral 检查 OpenAPI 规范；lychee 检查链接；cspell 检查拼写。参考：<a href="https://github.com/DavidAnson/markdownlint">markdownlint</a>、<a href="https://vale.sh/">Vale</a>、<a href="https://stoplight.io/open-source/spectral">Spectral</a>、<a href="https://github.com/lycheeverse/lychee">lychee</a>、<a href="https://cspell.org/">cspell</a>。</p>
<p>下面是一个 GitHub Actions 示例。它不是完整流水线，但能覆盖最常见的文档回归。</p>
<pre><code class="language-yaml">name: docs-check

on:
  pull_request:
    paths:
      - &quot;/*.md&quot;
      - &quot;openapi//*.yaml&quot;
      - &quot;openapi//*.yml&quot;
      - &quot;.github/workflows/docs-check.yml&quot;

jobs:
  docs:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Markdown lint
        uses: DavidAnson/markdownlint-cli2-action@v19
        with:
          globs: &quot;/*.md&quot;

      - name: Vale
        uses: errata-ai/vale-action@reviewdog
        with:
          files: all
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      - name: OpenAPI lint
        run: |
          npm install -g @stoplight/spectral-cli
          spectral lint &quot;openapi//*.yaml&quot; --fail-severity=warn

      - name: Link check
        uses: lycheeverse/lychee-action@v2
        with:
          args: --verbose --no-progress &quot;/*.md&quot;
          fail: true

      - name: Spell check
        uses: streetsidesoftware/cspell-action@v6
        with:
          files: &quot;/*.md&quot;
</code></pre>
<h3>文档所有权要写进 CODEOWNERS</h3>
<p>文档没有所有者，就会变成“大家都能改，大家都不负责”。用 CODEOWNERS 给 README、API 描述、ADR 目录指定评审人。参考：<a href="https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners">GitHub 文档：关于 CODEOWNERS</a>。</p>
<pre><code class="language-text"># .github/CODEOWNERS
README.md                 @platform-docs
/docs/adr/                @architecture-reviewers
/openapi/                 @api-reviewers
/docs/runbooks/           @sre
</code></pre>
<p>CODEOWNERS 不是万能的。它解决“谁来 review”，不解决“谁愿意写”。但至少能把文档变更纳入正常评审，而不是发布前临时找人签字。</p>
<h3>度量方式要克制</h3>
<p>文档质量很难用字数衡量。更有意义的指标：新人从克隆到本地运行成功的时间；README 快速开始失败次数；API 文档相关 support ticket 数量；OpenAPI lint 错误数；失效链接数；ADR 覆盖率（重大决策是否有记录）；文档变更与代码变更的同步率。</p>
<p>不要把这些指标做成 KPI。指标一旦变成考核，团队会写“好看的文档”，不是“有用的文档”。文档的目标是降低协作成本，不是让仪表盘变绿。</p>
<h3>发布和变更要连起来</h3>
<p>README 里的版本状态、CHANGELOG、API 变更日志、ADR 状态应该能互相对上。发布新版本时，检查：README 的快速开始是否仍然可用；OpenAPI 版本是否更新；破坏性变更是否有迁移说明；影响架构的决策是否有 ADR。参考：<a href="https://keepachangelog.com/en/1.1.0/">Keep a Changelog</a>。</p>
<p>发布说明不是 changelog 的复制品。发布说明写给使用者，强调影响、迁移步骤和已知问题。changelog 写给维护者，强调变更分类。两者可以互相链接，但不要混成一份。</p>
<h2>五、常见坑和修法</h2>
<h3>坑一：文档写得太多</h3>
<p>文档不是越多越好。README 写成 3000 行，没人读。API 文档复制数据库字段，调用方找不到重点。ADR 每个小决定都写，最后没人维护。修法：README 保留第一次成功所需信息；API 文档保留契约和错误处理；ADR 只记录重要且难回滚的决策。</p>
<h3>坑二：文档和代码分仓</h3>
<p>文档单独一个仓库，更新靠人记得。短期可行，长期一定漂移。修法：文档跟代码同仓；跨仓库文档用链接和自动化检查；API 描述放在代码仓库，随服务发布。</p>
<h3>坑三：示例不可执行</h3>
<p>示例里的命令缺参数、缺环境变量、缺预期输出。修法：把示例放进测试；用脚本执行 README 命令；API 示例用 mock server 或契约测试验证；错误示例也要测试。</p>
<h3>坑四：没有废弃策略</h3>
<p>API 字段直接删，调用方线上崩溃。README 里的旧版本说明突然消失。ADR 被静默改写。修法：API 弃用提前公告；README 保留维护状态；ADR 用新记录取代旧记录，不篡改历史。</p>
<h3>坑五：文档评审变成挑错别字</h3>
<p>文档评审只检查错别字，不检查技术准确性，价值有限。修法：评审时重点看命令是否可执行、示例是否覆盖错误路径、决策上下文是否完整、API 契约是否与实现一致。格式问题交给自动化工具。</p>
<h3>坑六：只写 happy path</h3>
<p>README 只写顺利安装，API 文档只写 200 响应，ADR 只写成功结果。真实世界大量时间花在异常路径。修法：README 写常见错误和排查；API 文档写错误码和重试；ADR 写后果、风险和降级方案。</p>
<h2>结语</h2>
<p>README、API 文档、ADR 的共同点不是格式，而是位置。它们都应该靠近代码，靠近变更，靠近评审。README 让项目可进入，API 文档让契约可验证，ADR 让决策可追溯。三件事都不需要写成宏文，但都需要持续维护。</p>
<p>一个判断标准很实用：如果明天新人入职，他能不能只靠仓库里的文档跑起项目；如果外部团队要接入，他能不能只靠 API 文档完成第一次调用并处理错误；如果半年后有人质疑某个架构选择，他能不能在仓库里找到当时的上下文和代价。三个问题都能回答，文档体系就算及格。剩下的，是把它接进 CI、CODEOWNERS 和发布流程，让文档不再靠个人记忆活着。</p>