<h1>代码所有权模型：CODEOWNERS 与团队边界</h1>
<p>CODEOWNERS 很容易被当成一个配置文件。加几行路径，挂几个团队，打开“Require review from Code Owners”，事情看起来就完成了。真实项目里，代码所有权远比这麻烦。它决定谁在什么时候被拉进 PR，决定一个改动要跨几个团队，决定事故发生后谁先看日志，也决定新同学能不能在三天内找到该问的人。</p>
<p>很多团队把 CODEOWNERS 写成通讯录。更合理的理解是：它是团队边界在仓库里的可执行投影。组织怎么分工，系统怎么切，发布节奏怎么定，最后都会落到路径、评审和权限上。CODEOWNERS 只是把这些东西写得足够具体，让 Git 平台能执行。</p>
<h2>CODEOWNERS 是路由表，不是权力证书</h2>
<p>GitHub 的 CODEOWNERS 文件用路径模式匹配文件，再把评审请求路由给个人或团队。文件可以放在仓库根目录、<code>docs/</code> 或 <code>.github/</code>，平台会按约定位置查找。它最常见的用途不是“授权”，而是“找对人看改动”。<a href="https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners">GitHub Docs：About CODEOWNERS</a></p>
<p>这里有个关键细节：GitHub 的 CODEOWNERS 模式遵循类似 <code>.gitignore</code> 的规则，但有差异，最后一个匹配的模式优先级最高。也就是说，文件末尾的兜底规则可能覆盖前面的宽泛规则，顺序写错会出现“明明写了团队，却没被请求评审”的情况。GitHub 也明确说明最后匹配优先。<a href="https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners#codeowners-syntax">GitHub Docs：CODEOWNERS 模式优先级</a></p>
<pre><code class="language-text"># .github/CODEOWNERS

# 兜底：所有未覆盖路径先给核心评审组
* @acme/core-reviewers

# 业务域
/services/accounts/       @acme/accounts
/services/payments/       @acme/payments
/services/payments/risk/  @acme/payments @acme/risk

# 公共库
/libs/shared/             @acme/platform-libs
/libs/protobuf/           @acme/platform-libs @acme/api-governance

# 基础设施
/infra/                   @acme/sre
/.github/workflows/       @acme/platform-ci

# 文档
/docs/                    @acme/docs
</code></pre>
<p>上面这份文件里，<code>/services/payments/risk/</code> 必须放在 <code>/services/payments/</code> 后面。顺序反过来，风险团队的规则会被更宽的模式盖掉。很多“CODEOWNERS 不生效”的工单，最后都是顺序问题。</p>
<p>CODEOWNERS 本身不阻止合并。它需要和分支保护、规则集、审批规则配合。GitHub 的分支保护可以要求 Code Owners 审查，规则集也能做更细的约束。没有这层配置，CODEOWNERS 只是建议，不是门禁。<a href="https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches">GitHub Docs：About protected branches</a></p>
<h2>团队边界先于文件边界</h2>
<p><br>https://wf.ijxzvm.cn/
<br>https://wf.axznbh.cn/
<br>https://wf.xzruck.cn/
<br>https://wf.oxzdpn.cn/
<br>https://wf.iisxzf.cn/
<br>https://nj.ijxzvm.cn/
<br>https://nj.axznbh.cn/
<br>https://nj.xzruck.cn/
<br>https://nj.oxzdpn.cn/
<br>https://nj.iisxzf.cn/
<br>https://ql.ijxzvm.cn/
<br>https://ql.axznbh.cn/
<br>https://ql.xzruck.cn/
<br>https://ql.oxzdpn.cn/
<br>https://ql.iisxzf.cn/
<br>https://sh.ijxzvm.cn/
<br>https://sh.axznbh.cn/
<br>https://sh.xzruck.cn/
<br>https://sh.oxzdpn.cn/
<br>https://sh.iisxzf.cn/
<br>https://xq.ijxzvm.cn/
<br>https://xq.axznbh.cn/
<br>https://xq.xzruck.cn/
<br>https://xq.oxzdpn.cn/
<br>https://xq.iisxzf.cn/
<br>https://ck.ijxzvm.cn/
<br>https://ck.axznbh.cn/
<br>https://ck.xzruck.cn/
<br>https://ck.oxzdpn.cn/
<br>https://ck.iisxzf.cn/
<br>https://es.ijxzvm.cn/
<br>https://es.axznbh.cn/
<br>https://es.xzruck.cn/
<br>https://es.oxzdpn.cn/
<br>https://es.iisxzf.cn/
<br>https://ii.ijxzvm.cn/
<br>https://ii.axznbh.cn/
<br>https://ii.xzruck.cn/
<br>https://ii.oxzdpn.cn/
<br>https://ii.iisxzf.cn/
<br>https://my.ijxzvm.cn/
<br>https://my.axznbh.cn/
<br>https://my.xzruck.cn/
<br>https://my.oxzdpn.cn/
<br>https://my.iisxzf.cn/
<br>https://qo.ijxzvm.cn/
<br>https://qo.axznbh.cn/
<br>https://qo.xzruck.cn/
<br>https://qo.oxzdpn.cn/
<br>https://qo.iisxzf.cn/
<br>https://ue.ijxzvm.cn/
<br>https://ue.axznbh.cn/
<br>https://ue.xzruck.cn/
<br>https://ue.oxzdpn.cn/
<br>https://ue.iisxzf.cn/
<br>https://yu.ijxzvm.cn/
<br>https://yu.axznbh.cn/
<br>https://yu.xzruck.cn/
<br>https://yu.oxzdpn.cn/
<br>https://yu.iisxzf.cn/
<br>https://ga.ijxzvm.cn/
<br>https://ga.axznbh.cn/
<br>https://ga.xzruck.cn/
<br>https://ga.oxzdpn.cn/
<br>https://ga.iisxzf.cn/
<br>https://kq.ijxzvm.cn/
<br>https://kq.axznbh.cn/
<br>https://kq.xzruck.cn/
<br>https://kq.oxzdpn.cn/
<br>https://kq.iisxzf.cn/
<br>https://og.ijxzvm.cn/
<br>https://og.axznbh.cn/
<br>https://og.xzruck.cn/
<br>https://og.oxzdpn.cn/
<br>https://og.iisxzf.cn/
<br>https://sx.ijxzvm.cn/
<br>https://sx.axznbh.cn/
<br>https://sx.xzruck.cn/
<br>https://sx.oxzdpn.cn/
<br>https://sx.iisxzf.cn/
<br>https://wn.ijxzvm.cn/
<br>https://wn.axznbh.cn/
<br>https://wn.xzruck.cn/
<br>https://wn.oxzdpn.cn/
<br>https://wn.iisxzf.cn/
<br>https://zd.ijxzvm.cn/
<br>https://zd.axznbh.cn/
<br>https://zd.xzruck.cn/
<br>https://zd.oxzdpn.cn/
<br>https://zd.iisxzf.cn/
<br>https://dt.ijxzvm.cn/
<br>https://dt.axznbh.cn/
<br>https://dt.xzruck.cn/
<br>https://dt.oxzdpn.cn/
<br>https://dt.iisxzf.cn/
<br>https://hj.ijxzvm.cn/
<br>https://hj.axznbh.cn/
<br>https://hj.xzruck.cn/
<br>https://hj.oxzdpn.cn/
<br>https://hj.iisxzf.cn/
<br>https://lz.ijxzvm.cn/
<br>https://lz.axznbh.cn/
<br>https://lz.xzruck.cn/
<br>https://lz.oxzdpn.cn/
<br>https://lz.iisxzf.cn/
<br>https://pp.ijxzvm.cn/
<br>https://pp.axznbh.cn/
<br>https://pp.xzruck.cn/
<br>https://pp.oxzdpn.cn/
<br>https://pp.iisxzf.cn/
<br>https://tf.ijxzvm.cn/
<br>https://tf.axznbh.cn/
<br>https://tf.xzruck.cn/
<br>https://tf.oxzdpn.cn/
<br>https://tf.iisxzf.cn/
<br>https://xv.ijxzvm.cn/
<br>https://xv.axznbh.cn/
<br>https://xv.xzruck.cn/
<br>https://xv.oxzdpn.cn/
<br>https://xv.iisxzf.cn/
<br>https://bl.ijxzvm.cn/
<br>https://bl.axznbh.cn/
<br>https://bl.xzruck.cn/
<br>https://bl.oxzdpn.cn/
<br>https://bl.iisxzf.cn/
<br>https://fb.ijxzvm.cn/
<br>https://fb.axznbh.cn/
<br>https://fb.xzruck.cn/
<br>https://fb.oxzdpn.cn/
<br>https://fb.iisxzf.cn/
<br>https://jz.ijxzvm.cn/
<br>https://jz.axznbh.cn/
<br>https://jz.xzruck.cn/
<br>https://jz.oxzdpn.cn/
<br>https://jz.iisxzf.cn/
<br>https://fp.ijxzvm.cn/
<br>https://fp.axznbh.cn/
<br>https://fp.xzruck.cn/
<br>https://fp.oxzdpn.cn/
<br>https://fp.iisxzf.cn/
<br>https://jf.ijxzvm.cn/
<br>https://jf.axznbh.cn/
<br>https://jf.xzruck.cn/
<br>https://jf.oxzdpn.cn/
<br>https://jf.iisxzf.cn/
<br>https://nv.ijxzvm.cn/
<br>https://nv.axznbh.cn/
<br>https://nv.xzruck.cn/
<br>https://nv.oxzdpn.cn/
<br>https://nv.iisxzf.cn/
<br>https://rl.ijxzvm.cn/
<br>https://rl.axznbh.cn/
<br>https://rl.xzruck.cn/
<br>https://rl.oxzdpn.cn/
<br>https://rl.iisxzf.cn/
<br>https://vb.ijxzvm.cn/
<br>https://vb.axznbh.cn/
<br>https://vb.xzruck.cn/
<br>https://vb.oxzdpn.cn/
<br>https://vb.iisxzf.cn/
<br>https://zr.ijxzvm.cn/
<br>https://zr.axznbh.cn/
<br>https://zr.xzruck.cn/
<br>https://zr.oxzdpn.cn/
<br>https://zr.iisxzf.cn/
<br>https://dh.ijxzvm.cn/
<br>https://dh.axznbh.cn/
<br>https://dh.xzruck.cn/
<br>https://dh.oxzdpn.cn/
<br>https://dh.iisxzf.cn/
<br>https://hx.ijxzvm.cn/
<br>https://hx.axznbh.cn/
<br>https://hx.xzruck.cn/
<br>https://hx.oxzdpn.cn/
<br>https://hx.iisxzf.cn/
<br>https://ln.ijxzvm.cn/
<br>https://ln.axznbh.cn/
<br>https://ln.xzruck.cn/
<br>https://ln.oxzdpn.cn/
<br>https://ln.iisxzf.cn/
<br>https://pd.ijxzvm.cn/
<br>https://pd.axznbh.cn/
<br>https://pd.xzruck.cn/
<br>https://pd.oxzdpn.cn/
<br>https://pd.iisxzf.cn/
<br>https://tt.ijxzvm.cn/
<br>https://tt.axznbh.cn/
<br>https://tt.xzruck.cn/
<br>https://tt.oxzdpn.cn/
<br>https://tt.iisxzf.cn/
<br>https://xj.ijxzvm.cn/
<br>https://xj.axznbh.cn/
<br>https://xj.xzruck.cn/
<br>https://xj.oxzdpn.cn/
<br>https://xj.iisxzf.cn/
<br>https://bz.ijxzvm.cn/
<br>https://bz.axznbh.cn/
<br>https://bz.xzruck.cn/
<br>https://bz.oxzdpn.cn/
<br>https://bz.iisxzf.cn/CODEOWNERS 写不出来，通常不是语法问题。是团队边界没想清楚。一个目录到底属于支付团队还是风控团队，一段公共库到底由平台团队维护还是业务团队共管，配置仓库到底归 SRE 还是应用团队，这些问题在 CODEOWNERS 里躲不掉。</p>
<p>Conway 那篇老论文说得很直白：组织设计系统的结构，会受组织沟通结构约束。系统架构会复制组织沟通方式。代码所有权是这条规律在仓库层面的体现。团队之间没有稳定的接口和协作路径，CODEOWNERS 只会把混乱固化成审批。<a href="https://www.melconway.com/Home/Committees_Paper.html">Mel Conway：How Do Committees Invent?</a></p>
<p>Team Topologies 把团队类型分成业务流团队、平台团队、赋能团队和复杂子系统团队。这个分法对所有权很有用。业务流团队拥有端到端服务，平台团队拥有自助式平台能力，复杂子系统团队拥有需要深度专业知识的组件。CODEOWNERS 应该反映这种责任，而不是反映谁最近改过文件。<a href="https://teamtopologies.com/key-concepts">Team Topologies：Key Concepts</a></p>
<p>实际项目里，一个服务目录最好由一个团队负责。跨团队共管不是不行，但要写清楚谁是主要所有者，谁是必须评审方。<code>@acme/payments @acme/risk</code> 这种写法很常见，问题是两个团队都觉得自己是“协助”，没人对最终合并负责。更稳的做法是：主要所有者放在前面，必须评审的团队用注释说明触发条件，例如涉及风险规则、密钥、资金流时才拉进来。</p>
<h2>四种常见所有权模型</h2>
<h3>集中式所有权</h3>
<p>所有路径都指向一个核心评审组。优点是简单，缺点是瓶颈。核心组很快变成 PR 消防队，业务团队的责任感也会被稀释。集中式适合早期项目、强合规场景、平台核心库。不适合多个业务域并行迭代的中大型仓库。</p>
<pre><code class="language-text">* @acme/architecture-reviewers
</code></pre>
<p>这种写法最大的风险是“默认有人看”。实际上核心组只看得到自己熟悉的改动，业务语义评审会流于形式。集中式模型必须配明确的退出机制：哪些目录已经成熟，应该下放给业务团队。</p>
<h3>联邦式所有权</h3>
<p>按业务域、服务、目录拆分给多个团队。每个团队拥有自己的边界，跨边界改动需要双方评审。这是大多数中型组织会走到的状态。联邦式的难点在共享层：公共库、协议定义、构建脚本、部署模板。共享层没有明确归属，最后会变成所有人都能改、所有人都不负责。</p>
<pre><code class="language-text">/services/accounts/   @acme/accounts
/services/payments/   @acme/payments
/services/orders/     @acme/orders
/libs/shared/         @acme/platform-libs
</code></pre>
<p>联邦式所有权要配合接口治理。共享库的破坏性变更需要版本策略、弃用窗口、迁移指南。CODEOWNERS 只能拦住 PR，拦不住“改完公共库让十个服务一起崩”的设计问题。</p>
<h3>平台式所有权</h3>
<p>平台团队拥有基础设施、CI/CD、可观测性、公共运行时。业务团队拥有服务代码。这个模型的关键不是平台团队多写代码，而是平台团队提供自助能力。平台团队如果变成审批部门，业务团队会绕过平台，自己搭一套。CODEOWNERS 在这里应该保护平台接口和配置，不是保护每一个业务部署文件。</p>
<pre><code class="language-text">/infra/                 @acme/sre
/.github/workflows/     @acme/platform-ci
/platform/charts/       @acme/platform-delivery
/services/*/deploy/     @acme/platform-delivery
</code></pre>
<p><code>/services/*/deploy/</code> 这种模式会让平台团队被所有服务的部署变更拉进来。更合理的是只保护部署模板和策略，业务参数由业务团队自己拥有。边界画在“平台能力”和“业务配置”之间，不画在“所有跟部署有关的文件”上。</p>
<h3>无主式所有权</h3>
<p>没有 CODEOWNERS，或者只有宽泛的 <code>* @some-team</code>。小仓库可以接受。大仓库里这是组织债务。无主代码的典型症状是：评审等待时间长，PR 被转来转去，事故复盘找不到负责人，重构没人敢动。无主式不是一种模型，是模型缺失。</p>
<h2>CODEOWNERS 语法和目录布局</h2>
<p>GitHub 的 CODEOWNERS 一行一个模式，后面跟一个或多个所有者。所有者可以是用户，也可以是团队。团队需要有写权限。模式支持 <code>*</code>、<code>?</code>、<code></code> 等通配符。具体细节以平台文档为准，因为 GitHub 和 GitLab 的语法有差异。<a href="https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners#codeowners-syntax">GitHub Docs：CODEOWNERS syntax</a></p>
<pre><code class="language-text"># 所有文件默认归核心组
* @acme/core-reviewers

# 根目录下的构建文件
/*.gradle @acme/build-infra
/pom.xml  @acme/build-infra

# 任意层级的 SQL 迁移
/migrations/ @acme/data-platform

# 文档
/docs/ @acme/docs
</code></pre>
<p>GitHub 不支持用 <code>!</code> 做取反。想表达例外，只能靠更具体的模式放在后面。这个限制会让 CODEOWNERS 文件变得依赖顺序。写的时候把宽泛规则放前面，具体规则放后面，兜底规则放最后。团队多了以后，建议在文件顶部写一段注释，说明排序约定。</p>
<pre><code class="language-text"># 约定：
# 1. 宽泛规则在前，具体规则在后
# 2. 兜底规则放最后
# 3. 个人所有者只用于临时过渡，长期使用团队
# 4. 跨团队共管必须写清楚主要所有者

* @acme/core-reviewers

/services/ @acme/service-owners
/services/payments/ @acme/payments
/services/payments/risk/ @acme/payments @acme/risk
</code></pre>
<p>GitLab 的 CODEOWNERS 支持节（section），可以把不同路径分组，还能标记可选审批。跨平台团队迁移时，这一层差异很容易踩坑。GitLab 文档对节和审批规则有完整说明。<a href="https://docs.gitlab.com/ee/user/project/codeowners/">GitLab Docs：Code Owners</a></p>
<pre><code class="language-text"># .gitlab/CODEOWNERS

[Payments]
/services/payments/ @acme/payments

[Risk]
/services/payments/risk/ @acme/risk

^[Documentation]
/docs/ @acme/docs
</code></pre>
<p>上面的 <code>^</code> 表示该节审批可选。这个能力在 GitHub 原生 CODEOWNERS 里没有直接对应物。多平台组织不要假设一份 CODEOWNERS 能原样复制。语法只是表面，审批语义才是关键。</p>
<h2>把团队写进仓库：目录结构要配合</h2>
<p>CODEOWNERS 写得再漂亮，目录结构混乱也会失效。一个服务里同时放业务代码、部署配置、数据库迁移、前端资源、脚本，所有权很难切。更可维护的做法是按变更责任切目录，不按文件类型切目录。</p>
<pre><code class="language-text">repo/
  services/
    payments/
      api/
      domain/
      migrations/
      deploy/
      README.md
    accounts/
      api/
      domain/
      migrations/
      deploy/
  libs/
    shared/
    protobuf/
  infra/
    modules/
    environments/
  docs/
    adr/
    runbooks/
</code></pre>
<p>这种结构下，CODEOWNERS 可以按目录表达责任。支付团队拥有 <code>services/payments/</code>，数据平台拥有 <code>/migrations/</code>，SRE 拥有 <code>infra/</code>，平台团队拥有 <code>libs/protobuf/</code>。边界清晰，评审请求也清晰。</p>
<p>反例是把所有服务的部署文件放在根目录 <code>deploy/</code>，再按服务名建子目录。CODEOWNERS 可以写，但每次部署变更都会跨团队。目录结构和团队边界打架，最后只能靠审批人记忆补洞。</p>
<p>接口层要单独想。API 定义、事件 schema、protobuf 往往被多个团队消费。这些文件的所有者不是“写文件的人”，而是“维护契约的人”。所有权模型里要给契约治理留位置。常见做法是平台团队或架构治理组拥有 schema 目录，业务团队拥有实现。破坏性变更需要消费方评审。</p>
<pre><code class="language-text">/libs/protobuf/ @acme/api-governance @acme/platform-libs
/services/*/api/ @acme/service-owners
</code></pre>
<p>这种配置会让 API 目录同时被服务所有者和治理组评审。注意不要让治理组变成所有 API 的瓶颈。只保护契约文件和版本策略，不保护每个 handler。</p>
<h2>评审流：从指派到 SLA</h2>
<p>CODEOWNERS 解决“找谁”，不解决“多久看”。评审流要定义响应时间、升级路径、冲突处理。没有这些，CODEOWNERS 只是把 PR 放进另一个队列。</p>
<p>一个可用的评审约定：</p>
<ul>
<li>普通业务改动：一个所有者团队评审，24 小时内响应。</li>
<li>跨边界改动：主要所有者 + 受影响团队评审，48 小时内响应。</li>
<li>安全、资金、合规相关：必须加安全团队，按风险等级定 SLA。</li>
<li>紧急修复：允许先合并后补评审，但必须有事故单和回看记录。</li>
</ul>
<p>这些规则不应该只写在 wiki。能自动化的尽量自动化。PR 模板里加检查项，标签触发额外评审，超时提醒，升级到团队负责人。CODEOWNERS 是路由，工作流是调度。</p>
<p>Google 的代码评审实践强调小 CL、快速响应、评审者关注设计而不是格式。所有权模型如果让每个 PR 都排长队，团队会开始拆小 PR、绕过评审，或者把改动藏进“紧急发布”。评审延迟是所有权设计失败的最早信号。<a href="https://google.github.io/eng-practices/review/reviewer/">Google Engineering Practices：Reviewer Guide</a></p>
<p>冲突处理也要提前写。两个团队都认为自己拥有某个目录时，CODEOWNERS 会同时拉人。更糟的是两个团队都认为对方负责。解决方式不是改一行配置，而是回到系统边界：这个目录的变更影响谁，谁有决策权，谁承担 on-call。所有权跟着责任走，不跟着代码位置走。</p>
<h2>代码示例：检查孤儿文件与覆盖率</h2>
<p>CODEOWNERS 需要维护。团队合并、服务下线、目录搬迁，都会留下孤儿路径。可以写一个小脚本，在 CI 里检查所有文件是否至少命中一个所有者。下面示例用 Python 和 <code>pathspec</code>，思路是读取 CODEOWNERS，按最后匹配优先计算每个文件的所有者。</p>
<pre><code class="language-python">#!/usr/bin/env python3
# scripts/check_codeowners.py
import subprocess
import sys
from pathlib import Path
from pathspec import PathSpec
from pathspec.patterns import GitWildMatchPattern

CODEOWNERS = Path(&quot;.github/CODEOWNERS&quot;)

def load_rules():
    rules = []
    for raw in CODEOWNERS.read_text(encoding=&quot;utf-8&quot;).splitlines():
        line = raw.strip()
        if not line or line.startswith(&quot;#&quot;):
            continue
        parts = line.split()
        if len(parts) &lt; 2:
            continue
        pattern, owners = parts[0], parts[1:]
        rules.append((pattern, owners))
    return rules

def compile_rule(pattern):
    # CODEOWNERS 目录模式通常以 / 结尾，转成匹配目录下所有文件
    if pattern.endswith(&quot;/&quot;):
        pattern = pattern + &quot;&quot;
    return PathSpec.from_lines(GitWildMatchPattern, [pattern])

def main():
    rules = load_rules()
    compiled = [(compile_rule(p), p, owners) for p, owners in rules]
    files = subprocess.check_output(
        [&quot;git&quot;, &quot;ls-files&quot;], text=True
    ).splitlines()

    orphans = []
    for file in files:
        winner = None
        for spec, pattern, owners in compiled:
            if spec.match_file(file):
                winner = (pattern, owners)
        if not winner:
            orphans.append(file)

    if orphans:
        print(&quot;以下文件没有 CODEOWNERS 所有者：&quot;)
        for file in orphans:
            print(f&quot;  - {file}&quot;)
        sys.exit(1)

    print(f&quot;CODEOWNERS 覆盖检查通过，共 {len(files)} 个文件&quot;)

if __name__ == &quot;__main__&quot;:
    main()
</code></pre>
<p>这个脚本是示例，不是完整实现。CODEOWNERS 的模式语义和 <code>.gitignore</code> 有细微差异，生产环境要加测试用例，覆盖目录、通配符、根路径、最后匹配优先。脚本的价值不是绝对精确，而是把“孤儿文件”变成 CI 可见的问题。</p>
<p>配套的 GitHub Actions 可以这样写：</p>
<pre><code class="language-yaml">name: codeowners-check

on:
  pull_request:
    paths:
      - &quot;.github/CODEOWNERS&quot;
      - &quot;/*&quot;

jobs:
  ownership:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: &quot;3.12&quot;
      - run: pip install pathspec
      - run: python scripts/check_codeowners.py
</code></pre>
<p>只在 CODEOWNERS 变更时跑不够。新目录加入仓库时也要检查。可以把脚本扩展成检查“新增文件是否命中所有者”，这样不用每次扫描全仓库。大仓库里全量扫描会慢，按变更文件检查更实际。</p>
<h2>反模式清单</h2>
<p><strong>把个人写成所有者。</strong> 个人会休假、转岗、离职。CODEOWNERS 里长期出现个人账号，说明团队没有接住责任。过渡期可以用个人，正式状态用团队。</p>
<p><strong><code>* @everyone</code>。</strong> 看起来所有人负责，实际没人负责。评审请求会变成广播，最后被忽略。</p>
<p><strong>所有目录都挂同一个团队。</strong> 这是集中式所有权的退化版。团队会被 PR 淹没，业务团队失去归属感。</p>
<p><strong>只保护主分支，不保护发布分支。</strong> 发布分支上的热修复同样需要所有权。分支保护策略要覆盖长期分支。</p>
<p><strong>CODEOWNERS 当文档。</strong> 文件里写了很多注释，但没人清理。过期路径比没有路径更危险，因为它制造虚假安全感。</p>
<p><strong>跨团队共管没有主次。</strong> 两个团队并列，没人拍板。合并冲突会升级成人际冲突。</p>
<p><strong>用 CODEOWNERS 解决组织问题。</strong> 两个团队职责不清，写一行配置不会让职责变清。配置只是把问题暴露到 PR 里。</p>
<p><strong>忽略生成文件。</strong> <code>package-lock.json</code>、<code>go.sum</code>、生成代码、快照文件经常被误加所有者。这些文件要么由工具拥有，要么明确排除在人工评审之外。排除方式不是写 <code>!</code>，而是用更具体的路径规则或平台忽略配置。</p>
<h2>迁移路线：从无主到可维护</h2>
<p>第一步做盘点。把仓库按目录列出，标出当前实际维护者、最近三个月主要提交人、on-call 归属、发布负责人。不要直接拿组织架构图填 CODEOWNERS。组织架构图更新慢，提交记录和 on-call 更接近现实。</p>
<p>第二步画边界。找出跨团队高频变更的目录。频繁跨团队评审的路径，要么拆服务，要么调整团队责任，要么指定一个主要所有者。CODEOWNERS 不是用来掩盖高频冲突的。</p>
<p>第三步写影子规则。先不加强制审批，只让 CODEOWNERS 路由评审请求。观察两周，看请求是否落到正确团队，响应时间是否可接受。影子模式能发现大量错误映射。</p>
<p>第四步加门禁。从核心目录开始要求 Code Owners 审查，逐步扩大。不要一次全仓库强制。强制太早，团队会用管理员权限绕过，规则权威性会受损。</p>
<p>第五步建维护机制。每季度检查一次 CODEOWNERS。团队合并、服务下线、目录迁移后更新。把 CODEOWNERS 变更纳入架构评审，不把它当普通配置文件。</p>
<h2>指标：所有权模型是否有效</h2>
<p>看几个指标就够了。</p>
<p><strong>CODEOWNERS 命中率。</strong> 随机抽样 PR，看评审请求是否落到预期团队。低于 90% 说明路径映射有问题。</p>
<p><strong>孤儿文件数量。</strong> CI 检查出的无所有者文件。长期不为零，说明维护机制缺失。</p>
<p><strong>评审等待时间。</strong> 按团队统计首次响应时间。某团队长期超时，可能是所有权过宽或人力不足。</p>
<p><strong>跨团队 PR 比例。</strong> 比例高不一定是坏事。要看是否集中在少数边界。集中说明边界设计有问题。</p>
<p><strong>回滚率与变更失败率。</strong> 所有权清晰不一定带来低失败率，但能缩短定位时间。事故复盘时看“第一个被拉进群的人”是不是 CODEOWNERS 里的团队。</p>
<p><strong>CODEOWNERS 变更频率。</strong> 长期不变可能是没人维护，频繁变更可能是组织不稳定。两者都要看原因。</p>
<p>指标不要做成考核。所有权模型的目的是降低协作成本，不是给团队排名。用指标找结构问题，不用指标压人。</p>
<h2>团队生命周期与所有权清理</h2>
<p>团队会变。合并、拆分、改名、外包转内包。CODEOWNERS 里的团队句柄会失效。GitHub 团队删除后，规则不会自动变合理。需要定期检查团队是否存在、是否有写权限、是否还有活跃成员。</p>
<p>服务生命周期同样重要。服务下线后，目录可能还留在仓库。没人删，CODEOWNERS 还挂着原团队。新同学看到会以为系统还在运行。所有权清理要和仓库清理一起做。</p>
<p>可以维护一份轻量的 ownership manifest，记录服务名、目录、主要团队、备份团队、on-call 链接、退役日期。CODEOWNERS 从这份 manifest 生成，或者至少和它对齐。手写 CODEOWNERS 不是不行，规模大了以后容易漂移。</p>
<pre><code class="language-yaml"># ownership.yaml
services:
  payments:
    paths:
      - services/payments/
    owner: payments
    backup: payments-platform
    oncall: https://oncall.example.com/payments
    status: active
  legacy-settlement:
    paths:
      - services/legacy-settlement/
    owner: settlement
    backup: payments
    status: retiring
    retire_after: 2026-06-30
</code></pre>
<p>生成 CODEOWNERS 的脚本可以很简单。真正难的是让 manifest 保持真实。把它放进架构评审流程，服务新建、迁移、退役时更新。CODEOWNERS 是产物，manifest 是事实源。两者不要各写各的。</p>
<h2>文化：所有权不是门禁</h2>
<p>CODEOWNERS 最容易被误解的地方，是把它当成审批权。所有权真正的内容是：这个团队理解这块代码，愿意为变更负责，事故发生时会站出来，技术债到期时会处理。评审只是外在表现。</p>
<p>好的所有权文化里，评审者会解释为什么，而不只是点“Request changes”。所有者会主动看跨边界改动，而不是等 PR 被指派。业务团队会为平台团队提供反馈，平台团队会把重复痛苦做成自助工具。CODEOWNERS 只是把这些行为固定到工具里。</p>
<p>坏的 ownership 文化里，CODEOWNERS 是甩锅工具。“这是你们目录，你们负责。” 这句话如果经常出现，说明团队边界已经变成墙。墙能挡住变更，也能挡住协作。所有权需要清晰，不需要封闭。</p>
<p>跨团队改动应该有路径。接口变更、共享库升级、数据迁移，都需要双方评审。CODEOWNERS 可以拉人，但不能替代沟通。重要变更先开 issue，写影响范围、迁移方案、回滚计划，再提 PR。PR 里的 CODEOWNERS 只是最后确认。</p>
<h2>一个完整的落地样例</h2>
<p>假设一个中等规模仓库，包含支付、账户、订单三个业务域，一个平台库，一个 SRE 目录。CODEOWNERS 可以这样写：</p>
<pre><code class="language-text"># .github/CODEOWNERS
# 约定：宽泛规则在前，具体规则在后，兜底规则最后

* @acme/core-reviewers

# 业务域
/services/accounts/        @acme/accounts
/services/payments/        @acme/payments
/services/payments/risk/   @acme/payments @acme/risk
/services/orders/          @acme/orders

# 契约与公共库
/libs/protobuf/            @acme/api-governance @acme/platform-libs
/libs/shared/              @acme/platform-libs
/libs/shared/security/     @acme/platform-libs @acme/security

# 数据迁移
/migrations/             @acme/data-platform

# 基础设施与流水线
/infra/                    @acme/sre
/.github/workflows/        @acme/platform-ci
/platform/charts/          @acme/platform-delivery

# 文档与运行手册
/docs/                     @acme/docs
/runbooks/               @acme/sre @acme/service-owners

# 生成文件不拉业务评审，交给对应工具团队
/generated/              @acme/platform-codegen
</code></pre>
<p>这份文件不是标准答案。它体现几个选择：业务目录归业务团队，契约归治理组和平台库团队，迁移归数据平台，基础设施归 SRE，生成文件归代码生成平台。跨团队共管只出现在风险、安全、运行手册这些确实需要双方视角的地方。</p>
<p>分支保护里打开“Require review from Code Owners”。PR 模板里加一行：“跨边界改动请说明影响范围和回滚方案。” CI 里跑 CODEOWNERS 覆盖检查。每季度清理一次失效团队和退役服务。这些动作加起来，才是一套所有权模型。</p>
<p>CODEOWNERS 不是终点。它是团队边界的最小可执行约定。边界清不清楚，看 PR 路由就知道。所有权有没有效，看事故发生时谁先到场就知道。配置文件可以一周写完，团队边界需要持续维护。把它当成架构的一部分，而不是仓库里的一个附属文件，代码所有权才会真正起作用。</p>