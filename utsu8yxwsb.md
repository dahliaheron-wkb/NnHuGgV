<h1>Pull Request 模板设计：让评审更高效</h1>
<p>评审慢，很多时候不是评审者不认真。PR 打开以后，评审者看到的是几百行 diff、一个模糊标题、几乎空白的描述。他得先猜这次改动要解决什么问题，再去翻 issue，接着找测试命令，最后还要判断有没有破坏兼容性。信息缺一块，评审就会多一轮问答。PR 模板真正要做的，是把这些原本散落在聊天记录、issue、提交信息里的上下文，提前放到评审者眼前。</p>
<p>模板不是表单主义。它不负责让每个 PR 看起来整齐，它负责减少评审中的信息断层。一个好的模板会让作者在提交前想清楚：为什么改、改到哪、怎么验证、风险在哪、评审者该重点看什么。一个坏模板会让人复制粘贴“已完成”“已自测”，然后所有人继续在评论区里追问。</p>
<p>GitHub 和 GitLab 都提供了 PR/MR 模板机制。GitHub 支持在仓库根目录、<code>docs</code> 目录和 <code>.github</code> 目录放置拉取请求模板，也支持用多个模板配合查询参数选择；GitLab 则通过描述模板目录管理合并请求模板。不同平台的实现细节不一样，设计目标一样：把评审需要的信息结构化，而不是把作者变成填表机器。<a href="https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/about-issue-and-pull-request-templates">GitHub Docs：关于议题和拉取请求模板</a> <a href="https://docs.gitlab.com/ee/user/project/description_templates.html">GitLab Docs：描述模板</a></p>
<h2>先明确模板的边界</h2>
<p>PR 模板能解决的问题有限。它能让作者写清楚变更意图、测试方式、风险点，能让评审者快速建立上下文。它不能强制作者写出高质量代码，不能替代 CI，不能替代代码规范，也不能替代小批量提交。模板是沟通工具，不是质量门禁。</p>
<p>很多团队第一次做模板，会把所有能想到的字段都塞进去：需求链接、设计文档、测试用例、截图、性能报告、安全评估、回滚方案、发布说明、检查清单、代码规范、分支策略。结果作者打开 PR 页面，看到一屏表单，第一反应是删掉大部分内容。模板越长，越容易被绕过。真正有效的模板通常很短，短到作者愿意认真填，短到评审者愿意认真看。</p>
<p>模板应该分成三层。第一层是核心信息，所有 PR 都要有：变更意图、变更范围、验证方式、风险与回滚。第二层是条件信息，按类型出现：UI 改动要截图，API 改动要写兼容性，数据库改动要写迁移和回滚，依赖升级要写变更日志和影响面。第三层是自动化信息，交给 CI、机器人、CODEOWNERS、标签和检查项，不占模板正文。把三层混在一起，模板会迅速膨胀。</p>
<p>GitHub 的 PR 模板本质上是 Markdown 文件，不是 Issue Forms 那种带校验的表单。它不会阻止作者删掉字段，也不会自动验证内容是否真实。想让模板字段真正生效，需要配合 CI 检查、机器人评论、评审规范和团队习惯。模板负责提示，自动化负责兜底。<a href="https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository">GitHub Docs：创建拉取请求模板</a></p>
<br>https://jm.ijxzvm.cn/
<br>https://jm.axznbh.cn/
<br>https://jm.xzruck.cn/
<br>https://jm.oxzdpn.cn/
<br>https://jm.iisxzf.cn/
<br>https://nc.ijxzvm.cn/
<br>https://nc.axznbh.cn/
<br>https://nc.xzruck.cn/
<br>https://nc.oxzdpn.cn/
<br>https://nc.iisxzf.cn/
<br>https://rs.ijxzvm.cn/
<br>https://rs.axznbh.cn/
<br>https://rs.xzruck.cn/
<br>https://rs.oxzdpn.cn/
<br>https://rs.iisxzf.cn/
<br>https://vi.ijxzvm.cn/
<br>https://vi.axznbh.cn/
<br>https://vi.xzruck.cn/
<br>https://vi.oxzdpn.cn/
<br>https://vi.iisxzf.cn/
<br>https://zy.ijxzvm.cn/
<br>https://zy.axznbh.cn/
<br>https://zy.xzruck.cn/
<br>https://zy.oxzdpn.cn/
<br>https://zy.iisxzf.cn/
<br>https://do.ijxzvm.cn/
<br>https://do.axznbh.cn/
<br>https://do.xzruck.cn/
<br>https://do.oxzdpn.cn/
<br>https://do.iisxzf.cn/
<br>https://he.ijxzvm.cn/
<br>https://he.axznbh.cn/
<br>https://he.xzruck.cn/
<br>https://he.oxzdpn.cn/
<br>https://he.iisxzf.cn/
<br>https://lu.ijxzvm.cn/
<br>https://lu.axznbh.cn/
<br>https://lu.xzruck.cn/
<br>https://lu.oxzdpn.cn/
<br>https://lu.iisxzf.cn/
<br>https://pk.ijxzvm.cn/
<br>https://pk.axznbh.cn/
<br>https://pk.xzruck.cn/
<br>https://pk.oxzdpn.cn/
<br>https://pk.iisxzf.cn/
<br>https://lj.ijxzvm.cn/
<br>https://lj.axznbh.cn/
<br>https://lj.xzruck.cn/
<br>https://lj.oxzdpn.cn/
<br>https://lj.iisxzf.cn/
<br>https://pz.ijxzvm.cn/
<br>https://pz.axznbh.cn/
<br>https://pz.xzruck.cn/
<br>https://pz.oxzdpn.cn/
<br>https://pz.iisxzf.cn/
<br>https://tp.ijxzvm.cn/
<br>https://tp.axznbh.cn/
<br>https://tp.xzruck.cn/
<br>https://tp.oxzdpn.cn/
<br>https://tp.iisxzf.cn/
<br>https://xf.ijxzvm.cn/
<br>https://xf.axznbh.cn/
<br>https://xf.xzruck.cn/
<br>https://xf.oxzdpn.cn/
<br>https://xf.iisxzf.cn/
<br>https://bv.ijxzvm.cn/
<br>https://bv.axznbh.cn/
<br>https://bv.xzruck.cn/
<br>https://bv.oxzdpn.cn/
<br>https://bv.iisxzf.cn/
<br>https://fl.ijxzvm.cn/
<br>https://fl.axznbh.cn/
<br>https://fl.xzruck.cn/
<br>https://fl.oxzdpn.cn/
<br>https://fl.iisxzf.cn/
<br>https://jb.ijxzvm.cn/
<br>https://jb.axznbh.cn/
<br>https://jb.xzruck.cn/
<br>https://jb.oxzdpn.cn/
<br>https://jb.iisxzf.cn/
<br>https://nr.ijxzvm.cn/
<br>https://nr.axznbh.cn/
<br>https://nr.xzruck.cn/
<br>https://nr.oxzdpn.cn/
<br>https://nr.iisxzf.cn/
<br>https://rh.ijxzvm.cn/
<br>https://rh.axznbh.cn/
<br>https://rh.xzruck.cn/
<br>https://rh.oxzdpn.cn/
<br>https://rh.iisxzf.cn/
<br>https://vy.ijxzvm.cn/
<br>https://vy.axznbh.cn/
<br>https://vy.xzruck.cn/
<br>https://vy.oxzdpn.cn/
<br>https://vy.iisxzf.cn/
<br>https://zo.ijxzvm.cn/
<br>https://zo.axznbh.cn/
<br>https://zo.xzruck.cn/
<br>https://zo.oxzdpn.cn/
<br>https://zo.iisxzf.cn/
<br>https://ce.ijxzvm.cn/
<br>https://ce.axznbh.cn/
<br>https://ce.xzruck.cn/
<br>https://ce.oxzdpn.cn/
<br>https://ce.iisxzf.cn/
<br>https://gu.ijxzvm.cn/
<br>https://gu.axznbh.cn/
<br>https://gu.xzruck.cn/
<br>https://gu.oxzdpn.cn/
<br>https://gu.iisxzf.cn/
<br>https://ct.ijxzvm.cn/
<br>https://ct.axznbh.cn/
<br>https://ct.xzruck.cn/
<br>https://ct.oxzdpn.cn/
<br>https://ct.iisxzf.cn/
<br>https://gj.ijxzvm.cn/
<br>https://gj.axznbh.cn/
<br>https://gj.xzruck.cn/
<br>https://gj.oxzdpn.cn/
<br>https://gj.iisxzf.cn/
<br>https://kz.ijxzvm.cn/
<br>https://kz.axznbh.cn/
<br>https://kz.xzruck.cn/
<br>https://kz.oxzdpn.cn/
<br>https://kz.iisxzf.cn/
<br>https://op.ijxzvm.cn/
<br>https://op.axznbh.cn/
<br>https://op.xzruck.cn/
<br>https://op.oxzdpn.cn/
<br>https://op.iisxzf.cn/
<br>https://sf.ijxzvm.cn/
<br>https://sf.axznbh.cn/
<br>https://sf.xzruck.cn/
<br>https://sf.oxzdpn.cn/
<br>https://sf.iisxzf.cn/
<br>https://wv.ijxzvm.cn/
<br>https://wv.axznbh.cn/
<br>https://wv.xzruck.cn/
<br>https://wv.oxzdpn.cn/
<br>https://wv.iisxzf.cn/
<br>https://al.ijxzvm.cn/
<br>https://al.axznbh.cn/
<br>https://al.xzruck.cn/
<br>https://al.oxzdpn.cn/
<br>https://al.iisxzf.cn/
<br>https://eb.ijxzvm.cn/
<br>https://eb.axznbh.cn/
<br>https://eb.xzruck.cn/
<br>https://eb.oxzdpn.cn/
<br>https://eb.iisxzf.cn/
<br>https://ir.ijxzvm.cn/
<br>https://ir.axznbh.cn/
<br>https://ir.xzruck.cn/
<br>https://ir.oxzdpn.cn/
<br>https://ir.iisxzf.cn/
<br>https://mh.ijxzvm.cn/
<br>https://mh.axznbh.cn/
<br>https://mh.xzruck.cn/
<br>https://mh.oxzdpn.cn/
<br>https://mh.iisxzf.cn/
<br>https://gr.ijxzvm.cn/
<br>https://gr.axznbh.cn/
<br>https://gr.xzruck.cn/
<br>https://gr.oxzdpn.cn/
<br>https://gr.iisxzf.cn/
<br>https://cc.ijxzvm.cn/
<br>https://cc.axznbh.cn/
<br>https://cc.xzruck.cn/
<br>https://cc.oxzdpn.cn/
<br>https://cc.iisxzf.cn/
<br>https://ym.ijxzvm.cn/
<br>https://ym.axznbh.cn/
<br>https://ym.xzruck.cn/
<br>https://ym.oxzdpn.cn/
<br>https://ym.iisxzf.cn/
<br>https://ys.ijxzvm.cn/
<br>https://ys.axznbh.cn/
<br>https://ys.xzruck.cn/
<br>https://ys.oxzdpn.cn/
<br>https://ys.iisxzf.cn/
<br>https://ci.ijxzvm.cn/
<br>https://ci.axznbh.cn/
<br>https://ci.xzruck.cn/
<br>https://ci.oxzdpn.cn/
<br>https://ci.iisxzf.cn/
<br>https://gy.ijxzvm.cn/
<br>https://gy.axznbh.cn/
<br>https://gy.xzruck.cn/
<br>https://gy.oxzdpn.cn/
<br>https://gy.iisxzf.cn/
<br>https://ko.ijxzvm.cn/
<br>https://ko.axznbh.cn/
<br>https://ko.xzruck.cn/
<br>https://ko.oxzdpn.cn/
<br>https://ko.iisxzf.cn/
<br>https://oe.ijxzvm.cn/
<br>https://oe.axznbh.cn/
<br>https://oe.xzruck.cn/
<br>https://oe.oxzdpn.cn/
<br>https://oe.iisxzf.cn/<h2>评审者到底需要什么</h2>
<p>评审者打开 PR 后，脑子里通常有几个问题：这次改动解决什么问题？影响哪些用户或系统？有没有关联 issue？作者已经验证了什么？哪些地方最值得看？有没有兼容性风险？出问题怎么回滚？这些问题不需要长篇大论，但需要明确答案。</p>
<p>第一个信息是变更意图。标题和第一段要能说清楚“为什么现在要做这件事”。不要只写“优化代码”“修复问题”“更新依赖”。这些词没有信息量。更好的写法是“修复优惠券在跨时区结算时重复抵扣的问题”“把订单查询接口的 P95 从 800ms 降到 300ms”“升级日志库以修复 CVE-2025-xxxx”。评审者看完第一段，应该知道这次改动值不值得存在。</p>
<p>第二个信息是变更范围。作者要说明这次做了什么，也要说明这次不做什么。很多 PR 的争议不在代码本身，而在边界不清。一个“重构支付模块”的 PR 可能顺手改了日志格式、重命名了数据库字段、调整了接口返回结构。评审者很难判断哪些改动是必要的，哪些是夹带的。模板里加一句“本次不包含：数据库迁移、接口协议变更、前端样式调整”，能省掉大量猜测。</p>
<p>第三个信息是关键实现决策。评审者不一定反对复杂方案，但讨厌不知道作者为什么选这个方案。模板可以问：“有没有考虑过替代方案？为什么没有采用？”这个问题不需要每个 PR 都长篇回答，涉及架构、性能、兼容性、数据迁移时尤其重要。把决策写出来，评审才能讨论设计，而不是从 diff 里反推设计。</p>
<p>第四个信息是验证证据。不要写“已自测”。写清楚跑了什么命令、看了什么页面、用了什么数据、观察了什么指标。前端改动放 before/after 截图或录屏。后端改动放接口请求和响应示例。数据库改动放迁移脚本执行结果和回滚演练。依赖升级放构建结果和关键路径回归。测试证据不需要非常正式，但必须可复现。</p>
<p>第五个信息是风险与回滚。任何改动都有风险，区别在于有没有被识别。模板可以要求作者标注风险等级：低风险是文案、注释、内部工具；中风险是普通业务逻辑；高风险是支付、权限、数据迁移、公共 API、基础设施。高风险 PR 要写回滚步骤、监控指标、灰度策略、负责人。评审者看到风险标注，才知道该用多大力气看。</p>
<p>第六个信息是评审焦点。作者最清楚这次改动的难点在哪里。模板可以让作者写“请重点看：并发扣减逻辑、事务边界、失败重试策略”“可以快速看：变量重命名、日志格式调整”。这不是给评审者偷懒的理由，而是帮评审者分配注意力。一个 800 行的 PR，如果作者指出核心逻辑只有 120 行，评审效率会明显不同。</p>
<p>第七个信息是提交结构。大 PR 不可怕，可怕的是提交历史一团乱。模板可以提示作者按逻辑拆分 commit，或者至少说明 commit 顺序。评审者可以按 commit 看，也可以按文件看。提交信息遵循 Conventional Commits 这类约定，能让标题、变更类型、破坏性变更更容易识别。模板不用强制所有团队采用同一套规范，但应该让提交信息可读。<a href="https://www.conventionalcommits.org/en/v1.0.0/">Conventional Commits</a></p>
<h2>最小可用模板长什么样</h2>
<p>一套能落地的默认模板，不需要很长。下面这个版本适合大多数业务仓库。它保留四个核心段落，再加一个评审提示。字段用问句，语气像同事在问，而不是系统在审问。</p>
<pre><code class="language-markdown"> 变更意图

&lt;!-- 这次改动解决什么问题？关联 issue / 需求 / 事故链接。 --&gt;

 变更内容

&lt;!-- 做了什么？明确不包含什么。 --&gt;

 验证方式

&lt;!-- 跑了哪些测试？手工验证步骤？截图 / 录屏 / 请求响应示例。 --&gt;

 风险与回滚

&lt;!-- 影响面、兼容性、数据迁移、监控指标、回滚步骤。没有风险写“无”。 --&gt;

 给评审者的提示

&lt;!-- 请重点看哪里？哪些部分可以快速看？ --&gt;
</code></pre>
<p>这个模板很短，作者不会觉得负担重。评审者也能快速扫到关键信息。短模板的缺点是覆盖不了特殊场景，所以需要多模板。多模板不是把默认模板复制六份，而是按变更类型设计不同问题。功能、缺陷修复、重构、依赖升级、文档、紧急修复，关注点完全不同。</p>
<p>GitHub 支持在 <code>.github/PULL_REQUEST_TEMPLATE/</code> 目录下放置多个模板，创建 PR 时通过 <code>template</code> 查询参数选择。GitLab 使用 <code>.gitlab/merge_request_templates/</code> 目录管理多个合并请求模板。团队可以把默认模板放在根目录，把特殊模板放在模板目录，避免所有人打开 PR 都看到一堆无关字段。<a href="https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository">GitHub Docs：创建拉取请求模板</a> <a href="https://docs.gitlab.com/ee/user/project/description_templates.html">GitLab Docs：描述模板</a></p>
<pre><code class="language-text">.github/
  pull_request_template.md
  PULL_REQUEST_TEMPLATE/
    feature.md
    bugfix.md
    refactor.md
    dependency.md
    hotfix.md
</code></pre>
<pre><code class="language-text">.gitlab/
  merge_request_templates/
    Default.md
    Feature.md
    Bugfix.md
    Refactor.md
    Hotfix.md
</code></pre>
<h2>功能类 PR 模板</h2>
<p>功能类 PR 的重点是目标、用户影响、实现边界和验证证据。评审者需要知道这个功能是否完整，是否有开关，是否影响旧用户，是否有文档和监控。功能 PR 最容易出现的问题是“代码写完了，但没人知道怎么用”。模板可以把使用说明、配置变更、灰度策略提前问出来。</p>
<pre><code class="language-markdown"> 功能目标

&lt;!-- 用户 / 业务 / 系统要达成什么？关联需求文档。 --&gt;

 用户影响

&lt;!-- 新入口、权限变化、默认值变化、兼容旧行为的方式。 --&gt;

 实现要点

&lt;!-- 核心流程、关键数据结构、第三方依赖、开关配置。 --&gt;

 验证证据

&lt;!-- 单元测试、集成测试、手工步骤、截图 / 录屏。 --&gt;

 上线与回滚

&lt;!-- 灰度策略、监控指标、开关名称、回滚步骤。 --&gt;
</code></pre>
<p>功能模板里不要放“请列出所有测试用例”。测试用例应该在测试系统里。PR 描述只需要给出证据和入口。也不要要求作者贴完整设计文档。设计文档链接加三句摘要就够了。评审者不是来读论文的，他是来判断代码是否支撑目标。</p>
<h2>缺陷修复类 PR 模板</h2>
<p>缺陷修复最怕两件事：根因没找到，修复靠猜；回归范围没评估，修一个坏三个。缺陷模板应该强迫作者写现象、根因、修复方案、复现步骤、回归范围。不是为了走流程，而是为了让评审者判断修复是否打在点上。</p>
<pre><code class="language-markdown"> 问题现象

&lt;!-- 用户看到什么？错误日志、请求 ID、影响范围。 --&gt;

 根因

&lt;!-- 为什么会发生？相关代码路径、数据条件、触发时机。 --&gt;

 修复方案

&lt;!-- 改了什么？为什么这样改能解决问题？ --&gt;

 复现与验证

&lt;!-- 修复前如何复现？修复后如何验证？回归了哪些场景？ --&gt;

 风险

&lt;!-- 是否影响旧数据、旧客户端、并发路径、重试逻辑。 --&gt;
</code></pre>
<p>缺陷模板里有一个很实用的字段：修复前如何复现。没有复现步骤的修复，评审者很难判断它是不是偶然生效。另一个实用字段是回归范围。比如修复了订单状态机，就要说明回归了取消、退款、超时关闭、重复支付这些路径。写清楚这些，评审者才知道该看哪些测试。</p>
<h2>重构类 PR 模板</h2>
<p>重构 PR 的评审难点是“行为是否不变”。作者说只是重构，评审者看到几十个文件变化，很难相信。重构模板要把动机、行为不变声明、验证策略写清楚。如果行为确实有变化，应该拆成独立 PR，或者明确标注。</p>
<pre><code class="language-markdown"> 重构动机

&lt;!-- 当前结构有什么问题？不改会怎样？ --&gt;

 行为不变声明

&lt;!-- 对外接口、数据格式、错误码、日志字段是否变化？ --&gt;

 改动范围

&lt;!-- 移动 / 重命名 / 拆分 / 合并了哪些模块？不包含哪些？ --&gt;

 验证策略

&lt;!-- 现有测试是否覆盖？补充了哪些契约测试 / 快照测试？ --&gt;

 评审建议

&lt;!-- 建议按 commit 看，还是按文件看？哪些是机械改动？ --&gt;
</code></pre>
<p>重构模板可以加一句“机械改动请忽略”。比如批量重命名、格式化、移动文件，这些改动会淹没真正的逻辑变化。作者如果能标出“本次 70% 是移动文件，核心逻辑变化在三个文件”，评审者会轻松很多。Google 的代码评审指南也强调小 CL 更容易评审，重构和大功能混在一起会增加风险。<a href="https://google.github.io/eng-practices/review/developer/small-cls.html">Google Engineering Practices：小 CL</a></p>
<h2>依赖升级与紧急修复模板</h2>
<p>依赖升级 PR 经常被当成低风险改动，实际上它可能带来构建失败、运行时行为变化、许可证问题、安全漏洞修复不完整。依赖模板不需要很长，但要有版本变化、变更日志摘要、影响范围、验证结果。紧急修复模板则要短，短到事故处理时愿意填，同时保留事故链接、影响范围、临时方案、后续跟进。</p>
<pre><code class="language-markdown"> 依赖变更

&lt;!-- 包名、旧版本、新版本、升级原因。 --&gt;

 变更日志摘要

&lt;!-- 破坏性变更、弃用 API、运行时要求、安全问题。 --&gt;

 影响范围

&lt;!-- 哪些服务 / 构建目标 / 运行时环境受影响？ --&gt;

 验证结果

&lt;!-- 构建、测试、关键路径回归、打包体积 / 启动时间变化。 --&gt;
</code></pre>
<pre><code class="language-markdown"> 事故链接

&lt;!-- 事件单 / 聊天记录 / 监控面板。 --&gt;

 临时修复

&lt;!-- 改了什么？为什么先这样处理？ --&gt;

 影响范围

&lt;!-- 已影响用户 / 系统，是否仍在扩大。 --&gt;

 后续跟进

&lt;!-- 根因修复 PR、监控补充、回滚计划。 --&gt;
</code></pre>
<p>紧急修复模板最容易被跳过。事故当前，所有人都在救火，没人愿意填表。模板必须足够短，最好只保留事故链接、临时修复、影响范围、后续跟进。不要在这种模板里放“单元测试覆盖率”“设计文档链接”“截图附件”。救火时填不进去的模板，等于没有。</p>
<h2>字段文案比字段数量更重要</h2>
<p>同样一个字段，换一种问法，填写质量差别很大。“描述”这个词几乎没有信息量。作者会写“修改了订单逻辑”。评审者还是不知道改了什么。换成“这次改动解决什么问题？关联 issue 或事故链接”，作者更容易写出上下文。换成“本次明确不包含哪些内容”，作者会主动划边界。</p>
<p>复选框也要谨慎。很多模板喜欢放十几条 checklist：“已自测”“已加测试”“已更新文档”“已通知测试”“已评估性能”“已检查安全”“已确认回滚”。这些复选框的问题是，它们只记录“我点了”，不记录“我做了什么”。真正有用的做法是把检查项变成证据字段。比如“验证命令 / 步骤”比“已自测”有用，“回滚步骤”比“已确认可回滚”有用，“兼容性说明”比“已评估兼容性”有用。</p>
<p>模板语气也会影响填写意愿。命令式文案容易让人抵触。“必须填写根因分析”不如“如果根因不明确，请写下目前判断和排查范围”。后者承认现实：有些缺陷修复时根因就是不确定的。模板要允许作者写“不确定”，然后写清楚不确定在哪里。最怕的是模板逼作者编一个确定答案。</p>
<h2>用自动化补模板的短板</h2>
<p>PR 模板是静态 Markdown，作者可以删字段，也可以写空话。只靠模板无法保证质量。比较稳妥的做法是模板负责提示，CI 负责检查最低要求，机器人负责补充动态信息。检查不要太严，否则作者会想办法绕过。检查标题、必填段落、关联 issue、风险标注，通常就够了。</p>
<p>下面这个 GitHub Actions 示例检查 PR 描述里是否保留核心段落。它不判断内容好坏，只防止模板被整体删掉。真实项目里可以把必填段落改成团队自己的标题，也可以只对高风险标签生效。</p>
<pre><code class="language-yaml">name: pr-template-check

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

jobs:
  check-pr-body:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/github-script@v7
        with:
          script: |
            const body = context.payload.pull_request.body || &quot;&quot;;
            const required = [
              &quot; 变更意图&quot;,
              &quot; 变更内容&quot;,
              &quot; 验证方式&quot;,
              &quot; 风险与回滚&quot;
            ];
            const missing = required.filter((heading) =&gt; !body.includes(heading));

            if (missing.length &gt; 0) {
              core.setFailed(`PR 描述缺少段落：${missing.join(&quot;、&quot;)}`);
            }
</code></pre>
<p>这段检查只做一件事：核心标题不能少。它不要求每个字段都写满，也不阻止小 PR 写“无风险”。团队如果担心作者复制标题但内容为空，可以进一步检查标题后面的正文长度，但不要一开始就做太重。模板检查的目标是提醒，不是审判。</p>
<p>动态信息也可以放进机器人评论。比如自动贴出本次改动的文件列表、受影响的服务、最近一次部署版本、相关监控面板、CODEOWNERS 推荐的评审者。GitHub 的 CODEOWNERS 可以根据文件路径自动请求评审，适合把“该找谁看”从模板里拿出去。模板只留作者需要回答的问题，机器能查到的信息交给机器。<a href="https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners">GitHub Docs：关于 CODEOWNERS</a></p>
<h2>模板和提交流程要配套</h2>
<p>PR 模板不是孤立文件。它和分支策略、提交规范、CI 检查、评审规则、发布流程绑在一起。团队要求小 PR，模板却鼓励把所有内容塞进一个 PR，冲突就会出现。团队要求关联 issue，模板却没有 issue 链接字段，作者就会漏。团队要求高风险改动必须回滚方案，模板却没有风险分级，评审者只能靠猜。</p>
<p>一个比较实用的配套方式是：PR 标题写变更类型和范围，PR 描述写意图和证据，commit 写细粒度变化，changelog 写用户可感知变化。四者不要互相复制。PR 描述不是 changelog，changelog 也不是 commit 列表。Keep a Changelog 这类规范强调面向用户记录变化，PR 模板则面向评审者解释变化，两者目的不同。<a href="https://keepachangelog.com/en/1.1.0/">Keep a Changelog</a></p>
<p>模板上线前，先收集评审者的真实痛点。可以翻最近 20 个 PR 的评论，看看哪些问题反复出现：测试步骤不清楚、截图缺失、影响面没写、回滚方案没有、关联 issue 找不到、变更范围太大。把出现频率最高的三个问题放进模板，比一次性设计二十个字段有效。模板是产品，不是一次性文档。上线两周后看数据：评审轮次有没有下降，评论里“请补充测试步骤”这类话有没有减少，PR 描述平均长度有没有失控。</p>
<h2>常见反模式</h2>
<p>第一种反模式是巨型 checklist。二十个复选框看起来专业，实际会让人麻木。作者全部勾选，评审者一个都不信。checklist 只适合放必须由人确认的合规项，比如“涉及数据库迁移，已附回滚脚本”。普通质量要求交给 CI、测试和代码规范。</p>
<p>第二种反模式是所有 PR 强制截图。后端接口、批处理任务、基础设施改动不一定有界面。模板应该写“UI 改动请附截图或录屏”，而不是“必须附截图”。条件字段比强制字段更容易被认真执行。</p>
<p>第三种反模式是把模板当文档仓库。代码规范、分支策略、发布流程全文塞进 PR 模板，作者每次打开都要滚三屏。模板只放问题，详细说明放团队 wiki 或仓库文档，链接过去。模板里的文字越少，核心问题越突出。</p>
<p>第四种反模式是自动生成 PR 描述后不检查。工具可以根据 commit 生成标题和正文，但生成结果经常是 commit 列表拼贴。作者至少要把变更意图、验证方式、风险与回滚补清楚。自动生成可以省时间，不能省思考。</p>
<p>第五种反模式是模板和 issue 模板重复。issue 里已经写了需求背景、复现步骤、验收标准，PR 里又要求全文复制。更好的做法是 PR 只写“关联 issue”和“与 issue 的差异”，把详细背景留在 issue。评审者需要的是本次代码改动相关的上下文，不是整个项目的需求文档。</p>
<p>第六种反模式是只设默认模板。功能、缺陷、重构、依赖升级、紧急修复的关注点不同。默认模板装所有字段会臃肿，装太少又覆盖不了特殊场景。多模板加一个短默认模板，通常更平衡。</p>
<h2>一个可直接落地的模板集</h2>
<p>下面给出一套偏业务团队的模板集。默认模板保持短，功能、缺陷、重构模板按需选择。字段不追求全，追求作者愿意填、评审者愿意看。团队可以先从默认模板开始，运行两周，再把高频问题拆成专用模板。</p>
<pre><code class="language-markdown">&lt;!-- .github/pull_request_template.md --&gt;

 变更意图

&lt;!-- 这次改动解决什么问题？关联 issue / 需求 / 事故链接。 --&gt;

 变更内容

&lt;!-- 做了什么？明确不包含什么。 --&gt;

 验证方式

&lt;!-- 测试命令、手工步骤、截图 / 录屏、请求响应示例。 --&gt;

 风险与回滚

&lt;!-- 影响面、兼容性、数据迁移、监控指标、回滚步骤。没有风险写“无”。 --&gt;

 给评审者的提示

&lt;!-- 请重点看哪里？哪些部分可以快速看？ --&gt;
</code></pre>
<pre><code class="language-markdown">&lt;!-- .github/PULL_REQUEST_TEMPLATE/feature.md --&gt;

 功能目标

&lt;!-- 用户 / 业务 / 系统要达成什么？关联需求文档。 --&gt;

 用户影响

&lt;!-- 新入口、权限变化、默认值变化、兼容旧行为的方式。 --&gt;

 实现要点

&lt;!-- 核心流程、关键数据结构、第三方依赖、开关配置。 --&gt;

 验证证据

&lt;!-- 单元测试、集成测试、手工步骤、截图 / 录屏。 --&gt;

 上线与回滚

&lt;!-- 灰度策略、监控指标、开关名称、回滚步骤。 --&gt;
</code></pre>
<pre><code class="language-markdown">&lt;!-- .github/PULL_REQUEST_TEMPLATE/bugfix.md --&gt;

 问题现象

&lt;!-- 用户看到什么？错误日志、请求 ID、影响范围。 --&gt;

 根因

&lt;!-- 为什么会发生？相关代码路径、数据条件、触发时机。 --&gt;

 修复方案

&lt;!-- 改了什么？为什么这样改能解决问题？ --&gt;

 复现与验证

&lt;!-- 修复前如何复现？修复后如何验证？回归了哪些场景？ --&gt;

 风险

&lt;!-- 是否影响旧数据、旧客户端、并发路径、重试逻辑。 --&gt;
</code></pre>
<pre><code class="language-markdown">&lt;!-- .github/PULL_REQUEST_TEMPLATE/refactor.md --&gt;

 重构动机

&lt;!-- 当前结构有什么问题？不改会怎样？ --&gt;

 行为不变声明

&lt;!-- 对外接口、数据格式、错误码、日志字段是否变化？ --&gt;

 改动范围

&lt;!-- 移动 / 重命名 / 拆分 / 合并了哪些模块？不包含哪些？ --&gt;

 验证策略

&lt;!-- 现有测试是否覆盖？补充了哪些契约测试 / 快照测试？ --&gt;

 评审建议

&lt;!-- 建议按 commit 看，还是按文件看？哪些是机械改动？ --&gt;
</code></pre>
<p>这套模板有一个共同点：每个段落都在回答评审者的问题，而不是在收集信息。功能模板回答“值不值得做、怎么上线”，缺陷模板回答“根因对不对、会不会回归”，重构模板回答“行为有没有变、怎么看”。模板不试图替代设计文档，也不试图替代测试报告。它只把评审开始前必须知道的上下文摆出来。</p>
<h2>评审效率最终来自工程习惯</h2>
<p>模板能减少信息断层，但不能替代小 PR。一个 2000 行的 PR，即使模板写得再清楚，评审成本也很高。Google 的代码评审指南建议把改动拆小，小 CL 更容易理解、更容易发现问题、更容易回滚。Linux 内核的补丁提交文档也强调清晰的提交说明、拆分逻辑变更、说明影响和测试。模板可以把这些习惯固化下来，但不能代替习惯本身。<a href="https://google.github.io/eng-practices/review/developer/small-cls.html">Google Engineering Practices：小 CL</a> <a href="https://docs.kernel.org/process/submitting-patches.html">Linux Kernel Docs：提交补丁</a></p>
<p>评审者也有责任。模板让作者写清楚“请重点看哪里”，评审者就应该把精力放在核心逻辑上，而不是在格式、命名、无关文件上消耗太多。评论要区分 blocking 和 non-blocking。blocking 问题说清楚为什么阻塞，non-blocking 建议标明“可以不改”。作者回应评论时，不要只说“已改”，要说明改了什么、为什么这样改。模板不负责这些文化，但好的模板会降低沟通成本。</p>
<p>最终，PR 模板设计不是追求一个完美表单。它是在找一个平衡：作者填写成本低，评审者获取上下文快，自动化能兜底，团队愿意长期维护。模板越短，越容易执行；字段越具体，越容易得到有效信息；多模板越贴合变更类型，越不容易被绕过。评审效率的提升，往往就从作者打开 PR 页面时，看到几个真正需要回答的问题开始。</p>